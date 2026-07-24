# 상태 전이 (State Transitions)
 
정본은 `docs/architecture/DoctorPet-SA.md` §5입니다. 예약과 결제 상태는 서로 분리해서 관리하고(한쪽에 다른 쪽 상태를 넣지 않음), 전체 진행 상태는 두 상태를 조합해 계산합니다. 상태 전이 자체의 동시성 보호는 [[Concurrency Strategy]] 참고.
 
## 예약 상태 (ReservationStatus)
 
```mermaid
stateDiagram-v2
    [*] --> REQUESTED : 예약 요청(프로필+빌링키, 예약 4시간 전까지)
    REQUESTED --> CONFIRMED : 병원 승인
    REQUESTED --> REJECTED : 병원 거절 / 승인 데드라인까지 미승인(자동 거절)
    REQUESTED --> CANCELED : 사용자 취소(예약 2시간 전까지)
    CONFIRMED --> CHECKED_IN : 병원 체크인(그레이스타임 +10분 내)
    CONFIRMED --> CANCELED : 사용자 취소(예약 2시간 전까지)
    CONFIRMED --> NO_SHOW : 체크인 없이 그레이스타임 경과
    CHECKED_IN --> IN_TREATMENT : 진료 시작
    IN_TREATMENT --> TREATMENT_COMPLETED : 진료 완료
    NO_SHOW --> CHECKED_IN : 병원 정정("사실 도착") + 이력 append
    REJECTED --> [*]
    CANCELED --> [*]
    TREATMENT_COMPLETED --> [*]
```
 
| from \ to | CONFIRMED | REJECTED | CANCELED | CHECKED_IN | NO_SHOW | IN_TREATMENT | TREATMENT_COMPLETED |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REQUESTED | ✅ 병원 승인 | ✅ 거절/타임아웃 | ✅ 사용자 취소(2시간 전까지) | ❌ | ❌ | ❌ | ❌ |
| CONFIRMED | — | ❌ | ✅ 사용자 취소(2시간 전까지) | ✅ 체크인(그레이스타임 내) | ✅ 그레이스타임 경과 | ❌ | ❌ |
| CHECKED_IN | ❌ | ❌ | ❌ | — | ❌ | ✅ 진료 시작 | ❌ |
| NO_SHOW | ❌ | ❌ | ❌ | ✅ 병원 정정(이력 append) | — | ❌ | ❌ |
| IN_TREATMENT | ❌ | ❌ | ❌ | ❌ | ❌ | — | ✅ 진료 완료 |
| REJECTED / CANCELED / TREATMENT_COMPLETED | — | — | — | — | — | — | 종료 상태(더 이상 전이 없음) |
 
- **REQUESTED 진입 전제**: 프로필 + 빌링키 등록 완료, 예약시각 4시간 전까지만 요청 가능.
- **REJECTED**: 병원 거절 또는 승인 데드라인(`min(요청시각+1시간, 예약시각-2시간)`) 경과 시 스케줄러 자동 거절(이력 `TIMEOUT_REJECTED`). 슬롯 반환, 후불 구조라 환불 불필요.
- **CANCELED**: 사용자 취소. REQUESTED·CONFIRMED 두 상태 모두 예약시각 2시간 전까지만 가능. 슬롯 반환.
- **NO_SHOW**: 예약시각+10분 경과 시 스케줄러 자동 판정, 또는 병원 수동 판정(자동보다 항상 우선). 정정 시 CHECKED_IN으로 재전이.
- **종료 상태**: REJECTED, CANCELED, TREATMENT_COMPLETED는 더 이상 전이가 없습니다.
- `PAYMENT_COMPLETED`는 예약 상태에 없습니다 — 진료 완료(TREATMENT_COMPLETED)가 예약의 종착이고, 결제 완료 여부는 Payment 상태로 별도 표현합니다([[ERD Spec Decisions]] #5 참고).
- **노쇼 집계**: `reservationHistory.noShowCount`는 현재 상태가 NO_SHOW인 예약만 셉니다(전 병원 통합). 정정으로 CHECKED_IN이 된 건은 세지 않습니다.
## 결제 상태 (PaymentStatus)
 
```mermaid
stateDiagram-v2
    [*] --> PENDING : 청구 준비(멱등키·선기록)
    PENDING --> PAID : 빌링키 승인 성공
    PENDING --> OFFLINE_REQUIRED : 재시도 무의미 실패 / 최대 3회 재시도 소진
    PENDING --> PENDING : 결과 미확정(타임아웃) — 정산 스케줄러가 단건 조회로 재확정
    OFFLINE_REQUIRED --> OFFLINE_PAID : 병원 오프라인 수납 기록
    PAID --> [*]
    OFFLINE_PAID --> [*]
```
 
| from \ to | PAID | OFFLINE_REQUIRED | PENDING(유지) | OFFLINE_PAID |
| --- | --- | --- | --- | --- |
| PENDING | ✅ 승인 성공 | ✅ 재시도 무의미/소진 | ✅ 타임아웃(재확정 대기) | ❌ |
| OFFLINE_REQUIRED | ❌ | — | ❌ | ✅ 오프라인 수납 |
| PAID / OFFLINE_PAID | — | — | — | 종료 상태(환불 없음, MVP 제외) |
 
- `payment_channel`: 자동 결제 성공은 `BILLING_KEY`, 오프라인 수납은 `OFFLINE`.
- **멱등**: 청구 시작 시 `merchant_payment_id`를 생성·저장(UNIQUE)하고 PortOne 요청·재시도·조회에 동일하게 씁니다. `reservation_id` UNIQUE(행 중복 방지)와 `merchant_payment_id`(외부 중복 승인 방지)가 함께 이중 청구를 막습니다.
- **타임아웃**: 응답 유실 시 별도 상태 없이 `PENDING`에 머뭅니다. 무조건 재시도는 금지(이미 승인됐을 수 있음) — 정산 스케줄러가 일정 시간 후 단건 조회로 `PAID`/`OFFLINE_REQUIRED`를 확정합니다.
- **종료 상태**: `PAID`, `OFFLINE_PAID` 모두 종료 상태입니다. `REFUNDED`는 MVP에 없습니다([[ERD Spec Decisions]] #5, [[Policies]] §5).
## 예약 슬롯 상태 (SlotStatus)
 
`OPEN → RESERVED`(예약 요청 성립) / `RESERVED → OPEN`(거절·취소·타임아웃 시 반환). NO_SHOW 시엔 슬롯을 반환하지 않습니다 — 예약시각이 이미 지나 재판매 가치가 없으므로 `RESERVED`(소비)로 유지합니다. 정정(NO_SHOW→CHECKED_IN) 때도 슬롯 상태는 그대로입니다.
 
- 슬롯 자체는 2개 상태뿐이라 매트릭스가 필요 없지만, `OPEN → RESERVED` 전이는 동시 요청 경쟁이 발생하는 지점이라 낙관적 락으로 보호합니다([[Concurrency Strategy]]).
- 슬롯과 예약의 관계는 1:N입니다 — 같은 슬롯이 반환·재사용을 반복할 수 있습니다([[ERD Spec Decisions]] #6).
## 전체 진행 상태 (조합 계산)
 
예약·결제 상태를 합치지 않으므로, 사용자·병원에 보여줄 전체 진행 상태는 응답 DTO에서 두 상태를 조합해 계산합니다.
 
| 표시 상태 | 조합 |
| --- | --- |
| 결제완료 | `Reservation = TREATMENT_COMPLETED` AND `Payment ∈ {PAID, OFFLINE_PAID}` |
| 미수금(수납 필요) | `Reservation = TREATMENT_COMPLETED` AND `Payment = OFFLINE_REQUIRED` |
| 결제 진행중 | `Reservation = TREATMENT_COMPLETED` AND `Payment = PENDING` |
| 진료 완료(청구 전) | `Reservation = TREATMENT_COMPLETED` AND Payment 없음 |
 
이렇게 두면 "진료완료 + 결제실패(미수금)"가 자연히 표현되고, 두 상태 머신을 동기화할 필요가 없습니다.
 
## 관련 문서
 
- 상태 전이 동시성 보호(조건부 UPDATE): [[Concurrency Strategy]]
- Entity·설계 결정: [[ERD]], [[ERD Spec Decisions]]
- 정책 배경: [[Policies]]
- API 상태 전이 표기 규칙: [[API Spec Decisions]]