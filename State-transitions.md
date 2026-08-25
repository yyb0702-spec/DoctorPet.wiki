# 상태 전이 (State Transitions)

정본은 `docs/architecture/DoctorPet-SA.md` §5입니다. 예약과 결제 상태는 서로 분리해서 관리하고(한쪽에 다른 쪽 상태를 넣지 않음), 전체 진행 상태는 두 상태를 조합해 계산합니다. 상태 전이 자체의 동시성 보호는 [[Concurrency Strategy]] 참고.

## 예약 상태 (ReservationStatus)

```mermaid
stateDiagram-v2
    [*] --> REQUESTED : 예약 요청(프로필+빌링키, 예약 4시간 전까지)
    REQUESTED --> CONFIRMED : 병원 승인
    REQUESTED --> REJECTED : 병원 거절 / 승인 데드라인까지 미승인(자동 거절)
    REQUESTED --> CANCELED : 사용자 취소(예약 2시간 전까지)
    CONFIRMED --> CHECKED_IN : 직원 도착 확인(+15분 내)
    CONFIRMED --> CANCELED : 사용자 취소(예약 2시간 전까지)
    CONFIRMED --> HOSPITAL_CANCELED : 병원 취소(사유 필수) / 휴·폐업 자동 취소
    CONFIRMED --> NO_SHOW_PENDING : +10분 초과 자동 대기
    CONFIRMED --> NO_SHOW : 예약 시작 후 병원 수동 확정
    NO_SHOW_PENDING --> CHECKED_IN : 추가 유예 5분 내 직원 도착 확인
    NO_SHOW_PENDING --> NO_SHOW : +15분 초과 자동 최종 판정
    CHECKED_IN --> IN_TREATMENT : 진료 시작
    IN_TREATMENT --> TREATMENT_COMPLETED : 진료 완료
    NO_SHOW --> CHECKED_IN : 병원 정정("사실 도착") + 이력 append
    REJECTED --> [*]
    CANCELED --> [*]
    HOSPITAL_CANCELED --> [*]
    TREATMENT_COMPLETED --> [*]
```

| from \ to | CONFIRMED | REJECTED | CANCELED | HOSPITAL_CANCELED | CHECKED_IN | NO_SHOW_PENDING | NO_SHOW | IN_TREATMENT | TREATMENT_COMPLETED |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQUESTED | ✅ 병원 승인 | ✅ 거절/타임아웃 | ✅ 사용자 취소 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| CONFIRMED | — | ❌ | ✅ 사용자 취소 | ✅ 병원 취소/휴·폐업 | ✅ 도착 확인 | ✅ +10분 경과 | ✅ 예약 시작 후 수동 | ❌ | ❌ |
| NO_SHOW_PENDING | ❌ | ❌ | ❌ | ❌ | ✅ +5분 내 도착 | — | ✅ +15분 초과 자동/수동 | ❌ | ❌ |
| CHECKED_IN | ❌ | ❌ | ❌ | ❌ | — | ❌ | ❌ | ✅ 진료 시작 | ❌ |
| NO_SHOW | ❌ | ❌ | ❌ | ❌ | ✅ 병원 정정 | ❌ | — | ❌ | ❌ |
| IN_TREATMENT | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | — | ✅ 진료 완료 |
| REJECTED / CANCELED / HOSPITAL_CANCELED / TREATMENT_COMPLETED | — | — | — | — | — | — | — | — | 종료 상태(더 이상 전이 없음) |

- **REQUESTED 진입 전제**: 프로필 + 빌링키 등록 완료, 예약시각 4시간 전까지만 요청 가능. 병원 영업상태가 `OPEN`일 때만 성립(병원 행 `FOR UPDATE` 잠금 아래 확인).
- **REJECTED**: 병원 거절 또는 승인 데드라인(`min(요청시각+1시간, 예약시각-2시간)`) 경과 시 스케줄러 자동 거절(이력 `TIMEOUT_REJECTED`). 슬롯 반환, 후불 구조라 환불 불필요.
- **CANCELED**: 사용자 취소. REQUESTED·CONFIRMED 두 상태 모두 예약시각 2시간 전까지만 가능. 슬롯 반환.
- **HOSPITAL_CANCELED**: 병원 스태프가 자병원의 `CONFIRMED` 예약을 진료 불가 사유(필수)와 함께 취소하거나, 공공데이터 갱신에서 병원이 `OPEN → CLOSED_TEMP/CLOSED`로 전환될 때 시스템이 진료 시작 전(`slot.start_at > now`) `CONFIRMED` 예약을 자동 취소합니다. `hospital_cancel_reason`·`hospital_canceled_at` 저장, 슬롯 `OPEN` 반환, 보호자에게 `RESERVATION_HOSPITAL_CANCELED` 알림. 자동 취소 이력의 `processed_by`는 NULL. 보호자 진행 상태에는 `RESERVATION_CANCELED`로 매핑하고 취소 사유는 예약 상세로 제공합니다.
- **NO_SHOW_PENDING**: 예약시각 +10분 초과 시 자동 진입, 기본 5분 추가 유예 동안 도착 확인 허용. 이 단계에서는 최종 노쇼 알림을 만들지 않습니다. 보호자 목록·상세에는 대기 중으로 노출합니다.
- **NO_SHOW**: 병원은 예약 시작 시각부터 수동 확정 가능(수동 우선), 자동은 +15분 초과 시 최종 판정. 정정 시 CHECKED_IN 재전이(이력 append).
- **종료 상태**: REJECTED, CANCELED, HOSPITAL_CANCELED, TREATMENT_COMPLETED는 더 이상 전이가 없습니다.
- `PAYMENT_COMPLETED`는 예약 상태에 없습니다 — 진료 완료(TREATMENT_COMPLETED)가 예약의 종착이고, 결제 완료 여부는 Payment 상태로 별도 표현합니다([[ERD Spec Decisions]] #5 참고).
- **노쇼 집계**: `reservationHistory.noShowCount`는 현재 상태가 NO_SHOW인 예약만 셉니다(전 병원 통합). 정정으로 CHECKED_IN이 된 건은 세지 않습니다. `cancelCount`는 현재 상태가 CANCELED 또는 HOSPITAL_CANCELED인 예약을 합산합니다.

## 예약 대기열 상태 (WaitlistStatus, 고도화)

슬롯이 이미 찬(`RESERVED`) 경우 보호자가 대기열에 등록하고, 슬롯이 반환되면 FIFO 순서로 승급 제안을 받습니다(고도화 `예약.md`, PR #161).

```mermaid
stateDiagram-v2
    [*] --> WAITING : 대기열 등록(RESERVED 슬롯, 시작 4시간 전까지)
    WAITING --> OFFERED : 슬롯 반환 시 FIFO 승급 제안
    WAITING --> CANCELED : 본인 취소 / 시스템 종료
    OFFERED --> ACCEPTED : 제안 수락(REQUESTED 예약 생성)
    OFFERED --> REJECTED : 제안 거절
    OFFERED --> EXPIRED : 제안 유효시간(최대 10분) 경과
    ACCEPTED --> [*]
    REJECTED --> [*]
    EXPIRED --> [*]
    CANCELED --> [*]
```

- `OFFERED`가 있는 동안 슬롯은 `RESERVED`를 유지해 일반 예약 경로가 가로챌 수 없습니다. 거절·만료 시 같은 트랜잭션에서 FIFO 다음 대기자에게 즉시 제안하고, `WAITING`이 더 없을 때만 슬롯을 `OPEN`으로 반환합니다.
- 등록·승급·수락은 모두 슬롯 시작 4시간 전까지만 허용합니다. 승급 제안은 슬롯 시작 4시간 전보다 늦게 만료될 수 없습니다.
- `ACCEPTED`·`EXPIRED`·`REJECTED`는 `OFFERED`에서만 갈라지는 서로 다른 종착이며 역전이하지 않습니다.

## 결제 상태 (PaymentStatus)

```mermaid
stateDiagram-v2
    [*] --> PENDING : 청구 준비(멱등키·선기록)
    PENDING --> PAID : 빌링키 승인 성공
    PENDING --> OFFLINE_REQUIRED : 재시도 무의미 실패 / 재시도 소진(성공 아님 확인)
    PENDING --> PENDING : 결과 미확정(타임아웃·PG 정합성 오류) — 정산 스케줄러가 단건 조회로 재확정
    OFFLINE_REQUIRED --> OFFLINE_PAID : 병원 오프라인 수납 기록
    PAID --> REFUNDED : 오청구 전액 환불(#37)
    PAID --> [*]
    OFFLINE_PAID --> [*]
    REFUNDED --> [*]
```

| from \ to | PAID | OFFLINE_REQUIRED | PENDING(유지) | OFFLINE_PAID | REFUNDED |
| --- | --- | --- | --- | --- | --- |
| PENDING | ✅ 승인 성공 | ✅ 재시도 무의미/소진(성공 아님 확인) | ✅ 미확정(재확정 대기) | ❌ | ❌ |
| OFFLINE_REQUIRED | ❌ | — | ❌ | ✅ 오프라인 수납 | ❌ |
| PAID | — | — | — | — | ✅ 오청구 전액 환불(#37) |
| OFFLINE_PAID / REFUNDED | — | — | — | — | 종료 상태 |

- `payment_channel`: 자동 결제 성공은 `BILLING_KEY`, 오프라인 수납은 `OFFLINE`.
- **멱등**: 청구 시작 시 `merchant_payment_id`(UNIQUE)를 생성·저장하고 PortOne 요청·재시도·조회에 동일하게 씁니다. `active_reservation_id` 활성 결제 UNIQUE(행 중복 방지)와 `merchant_payment_id`(외부 중복 승인 방지)가 함께 이중 청구를 막습니다.
- **타임아웃**: 응답 유실 시 별도 상태 없이 `PENDING`에 머뭅니다. 무조건 재시도 금지(이미 승인됐을 수 있음) — 정산 스케줄러가 단건 조회로 `PAID`/`OFFLINE_REQUIRED`를 확정합니다. `OFFLINE_REQUIRED`(현장 수납을 여는 상태)는 자동결제가 성공하지 않았음이 **확인된** 경우에만 확정합니다.
- **REFUNDED**: 오청구 전액 환불(#37). 빌링키 자동결제(`PAID`)만의 종착 상태이며, `OFFLINE_PAID`는 환불 대상이 아닙니다(현장 수납분 환불은 범위 밖). 환불 진행 중을 나타내는 중간 상태는 두지 않습니다.
- **재청구(대체)와 활성 결제**: 정정 재청구·셀프 복구가 도입되어 예약당 결제는 **1:N**입니다. "활성"은 상태가 아니라 **`superseded_at IS NULL`**로 판정합니다. 대체는 `OFFLINE_REQUIRED`(셀프 복구, `recovery_of`)와 `REFUNDED`(정정 재청구, `correction_of`)에서만 허용하며, `PAID`·`OFFLINE_PAID`는 대체하지 않습니다. 재청구는 새 상태값이나 역방향 전이를 만들지 않고, 원 결제를 `superseded_at`으로 비활성화한 뒤 새 `PENDING` 결제 행을 만듭니다([[ERD Spec Decisions]] #5, [[Policies]] §5).

### 결제 청구·실패·재청구 흐름

상태 머신만으로는 드러나지 않는 청구 시도의 분기(타임아웃·재시도·오프라인 전환·정산 스케줄러 확정)와 재청구(셀프 복구·정정) 경로입니다(SA §9-4).

```mermaid
flowchart TD
    A[진료 완료 · 병원 청구<br/>draftToken] --> B[merchant_payment_id 생성<br/>PENDING 선기록]
    B --> C{결제수단 ACTIVE?}
    C -- 아니오 --> OR[OFFLINE_REQUIRED]
    C -- 예 --> D[PortOne 빌링키 승인 요청<br/>트랜잭션 밖]
    D --> E{승인 결과}
    E -- 성공·금액 일치 --> PAID[PAID]
    E -- PAID이나 금액 불일치·pgId 없음 --> P1[사유 기록 후 PENDING 유지]
    E -- 타임아웃·미확정 --> P2[PENDING 유지]
    E -- 재시도 유효<br/>네트워크·일시장애 --> R[제한 재시도 최대 3회]
    E -- 재시도 무의미<br/>한도초과·만료·비활성 --> OR
    R --> R2{소진 후 단건 조회}
    R2 -- PAID --> PAID
    R2 -- 실패 확인 --> OR
    R2 -- 여전히 미확정 --> P2
    P1 --> S[정산 스케줄러<br/>단건 조회로 확정]
    P2 --> S
    S -- PAID --> PAID
    S -- 실패 확인 --> OR
    OR --> OS[병원 오프라인 수납] --> OP[OFFLINE_PAID]
    OR -. 보호자 셀프 복구<br/>recovery_of .-> NEW[새 PENDING 결제<br/>원 결제 supersede]
    PAID -. 오청구 전액 환불 .-> REF[REFUNDED]
    REF -. 정정 재청구<br/>correction_of .-> NEW
    NEW --> B

    classDef ok fill:#e6f4ea,stroke:#34a853,color:#1a2027;
    classDef off fill:#fff3e0,stroke:#ef6c00,color:#1a2027;
    classDef pend fill:#fffde7,stroke:#f9a825,color:#1a2027;
    class PAID,OP ok;
    class OR,OS off;
    class P1,P2,S pend;
```

- 타임아웃·미확정은 무조건 재시도하거나 오프라인으로 넘기지 않고 `PENDING`으로 두며, 정산 스케줄러가 단건 조회로 확정합니다. `OFFLINE_REQUIRED`는 자동결제 실패가 확인됐을 때만 확정합니다.
- 재청구(셀프 복구·정정)는 원 결제를 `superseded_at`으로 대체한 뒤 새 `PENDING` 결제로 다시 들어갑니다. 대체·재청구는 조건부 UPDATE로 예약당 활성 결제 1건만 성립합니다([[ERD Spec Decisions]] #5).

## 예약 슬롯 상태 (SlotStatus)

`OPEN → RESERVED`(예약 요청 성립) / `RESERVED → OPEN`(거절·보호자 취소·병원 확정 예약 취소 시 반환). NO_SHOW 시엔 슬롯을 반환하지 않습니다 — 예약시각이 이미 지나 재판매 가치가 없으므로 `RESERVED`(소비)로 유지합니다. 정정(NO_SHOW→CHECKED_IN) 때도 슬롯 상태는 그대로입니다. 대기열 `OFFERED`가 남아 있는 동안에도 `RESERVED`를 유지합니다.

- 슬롯 자체는 2개 상태뿐이라 매트릭스가 필요 없지만, `OPEN → RESERVED` 전이는 동시 요청 경쟁이 발생하는 지점이라 낙관적 락으로 보호합니다([[Concurrency Strategy]]).
- 슬롯과 예약의 관계는 1:N입니다 — 같은 슬롯이 반환·재사용을 반복할 수 있습니다([[ERD Spec Decisions]] #6).

## 전체 진행 상태 (조합 계산)

예약·결제 상태를 합치지 않으므로, 사용자·병원에 보여줄 전체 진행 상태는 응답 DTO에서 두 상태를 조합해 계산합니다.

| 표시 상태 | 조합 |
| --- | --- |
| 결제완료 | `Reservation = TREATMENT_COMPLETED` AND `Payment ∈ {PAID, OFFLINE_PAID}` |
| 미수금(수납 필요) | `Reservation = TREATMENT_COMPLETED` AND `Payment = OFFLINE_REQUIRED` |
| 결제 진행중 | `Reservation = TREATMENT_COMPLETED` AND `Payment = PENDING` |
| 진료 완료(청구 전) | `Reservation = TREATMENT_COMPLETED` AND 활성 Payment 없음 |

`ReservationProgressStatus` 응답 값은 `RESERVATION_REQUESTED`, `RESERVATION_CONFIRMED`, `NO_SHOW_PENDING`, `CHECKED_IN`, `IN_TREATMENT`, `TREATMENT_COMPLETED`, `PAYMENT_COMPLETED`, `RESERVATION_REJECTED`, `RESERVATION_CANCELED`, `NO_SHOW`입니다. 내부 상태 `HOSPITAL_CANCELED`는 `RESERVATION_CANCELED`로 매핑합니다. 이렇게 두면 "진료완료 + 결제실패(미수금)"가 자연히 표현되고, 두 상태 머신을 동기화할 필요가 없습니다.

## 관련 문서

- 상태 전이 동시성 보호(조건부 UPDATE): [[Concurrency Strategy]]
- Entity·설계 결정: [[ERD]], [[ERD Spec Decisions]]
- 정책 배경: [[Policies]]
- API 상태 전이 표기 규칙: [[API Spec Decisions]]
