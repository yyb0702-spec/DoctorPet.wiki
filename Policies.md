# Policies

정본은 `docs/domain/반려동물병원예약-정책정리본.md`이며 이 문서는 그 요약입니다. 상태 머신·API·스키마 상세는 `docs/architecture/DoctorPet-SA.md`(현재 v1.63)를 정본으로 합니다. 문서와 어긋나면 PRD > SA > 정책정리본 순으로 따릅니다. 초기 MVP 이후의 고도화·신규 정책은 `docs/enhancement/` 델타 레이어에서 확정된 뒤 SA로 승격됐습니다([[Home]] 운영 원칙 참고).

---

## 1. 회원/인증 정책

**가입 시점**
- 필수 정보: 이메일, 휴대폰(`phone`), 비밀번호, 닉네임 — 네 가지 모두 필수입니다(SA §6-6, PRD 갱신 반영). `phone`은 국내 휴대폰 형식(010/011/016~019, 하이픈 유무 무관)이며, 컬럼 자체는 NULL을 허용해 기존 회원은 백필 없이 null로 남습니다.
- 반려동물 정보는 가입 스키마에서 제외 → 별도 PetProfile로 분리, 선택 등록

**이메일 인증(가입 시 필수, SA §6-4)**
- 가입 직후 `email_verified=false`로 생성되고 인증 메일이 발송됩니다. 인증 전에는 이메일·비밀번호가 맞아도 로그인 403.
- 인증 토큰은 Redis 24시간 TTL·1회용(키는 SHA-256 해시). 만료와 "이미 사용됨"을 구분하지 않고 같은 오류로 응답합니다. 메일 발송 실패해도 가입은 실패하지 않습니다.

**비밀번호 재설정(SA §6-4)**
- 이메일 소유 확인만으로 재설정(토큰 Redis 1시간 TTL·1회용). 요청 API는 가입 여부와 무관하게 항상 200(계정 존재 비노출).
- 재설정 성공 시 로그인 잠금 초기화 + **기존 Refresh Token 삭제** + **이미 발급된 Access Token 무효화**(발급 시각 비교, 밀리초 정밀도 커스텀 클레임). 계정 탈취 복구 시나리오에서 공격자 세션이 이어지는 것을 막습니다. 같은 무효화 검사를 STOMP 채팅 경로에도 적용합니다.

**JWT 정책**

| 구분 | 내용 |
|---|---|
| Access Token | 짧은 만료(30분~1시간). 로그아웃은 `at-blacklist:{jti}`로 토큰 단위 무효화 |
| Refresh Token | 긴 만료(14일), 서버 저장(SHA-256 해시)·회전(rotate) |
| 재사용 감지 | 폐기된 Refresh Token 재사용 시 해당 사용자 전체 세션 로그아웃 |
| 재발급 직렬화 | `refresh-lock:{memberId}` 락 + `refresh-fence:{memberId}` 펜싱 토큰으로 TTL 만료 레이스 방지(#100) |

**로그인 잠금**: 연속 5회 실패 시 30분 잠금(`failed_login_attempts`·`locked_until`). 시간 경과 시 자동 해제. 미인증 401 / 권한 없음 403.

---

## 2. 반려동물 프로필 정책

- 가입 후 마이페이지에서 언제든 등록/수정(이름, 종, 나이, 체중, 중성화 여부). 종은 8종 화이트리스트(DOG/CAT/BIRD/RABBIT/HAMSTER/GUINEA_PIG/FERRET/REPTILE).
- 프로필 사진은 presigned URL 2단계 흐름(발급 → S3 직접 PUT → PATCH로 확정, SA §8-2·§9-11). 저장 직전 스킴·호스트·petId 네임스페이스를 검증합니다.
- 증상검색은 프로필 없이 임시 정보로도 가능(가입 장벽 최소화).
- **예약 확정 조건**: 반려동물 프로필 등록을 예약 생성의 필수 조건으로 합니다.

---

## 3. 병원 검색·예약 정책

**데이터 소스**
- 동물병원 공공데이터를 배치 수집해 자체 DB에 적재하고 **전국 데이터를 주 1회(매주 월요일 03:00)** 갱신합니다. 검색은 항상 자체 DB 대상, 공공데이터 실시간 호출 없음.
- 매칭 키는 **지자체코드+관리번호 복합 키**(`local_gov_code + mgmt_no`)([[ERD Spec Decisions]] #7).
- **2계층 노출**: 제휴 병원(상세정보·역량 보강, 예약 가능) / 비제휴 병원(원본 그대로, 참고용, 예약 불가, "제휴 전 병원" 배지).

**QueryDSL 기반 동적 검색**
- 조건: 지역·거리·진료역량·검사·처치·시설·운영시간, 축종 필터(`supportedSpecies`). 페이징·정렬. 최초 진입 시 제휴 병원 우선 정렬.
- 진료역량 화이트리스트는 **19개 값으로 확정**(SPECIES 8 + EXAM 3 + TREATMENT 5 + EQUIPMENT 3). 병원 시드·검색 조건·AI `requiredCapabilities`가 이 목록을 단일 계약으로 공유합니다.
- AI 경로도 같은 검색 API를 Tool Calling으로 호출합니다.

**병원 찜(SA §8-3)**: 보호자가 병원을 멱등 등록/해제하고, 검색·상세 응답에 `favorite`, 내 찜 목록 API를 제공합니다.

**병원 리뷰(#114, SA §8-3·§9-10)**: 결제 완료(`PAID`/`OFFLINE_PAID`) 예약당 1회 작성권. 1.0~5.0 0.5 단위 평점, Hard Delete, 병원 상세에 `averageRating`·`reviewCount` 집계. 자세한 정합성은 [[ERD Spec Decisions]] #12.

**예약 동시성 제어**: 낙관적 락(`version`) 실채택. 조건부 UPDATE는 비교 기준선. 상세는 [[Concurrency Strategy]].

**예약 상태 전이 (병원 승인형)** — 전체 다이어그램·매트릭스는 [[State Transitions]].

```
REQUESTED → CONFIRMED → CHECKED_IN → IN_TREATMENT → TREATMENT_COMPLETED(종착)
   ↘ REJECTED(거절/타임아웃)      ↘ HOSPITAL_CANCELED(병원 취소/휴·폐업)
   ↘ CANCELED(사용자 취소)         ↘ NO_SHOW_PENDING → NO_SHOW
```

- **REQUESTED 생성 조건**: 빌링키 등록 + 반려동물 프로필 등록 + 예약시각 **4시간 전까지**. 병원 영업상태 `OPEN`일 때만 성립(병원 행 `FOR UPDATE`).
- **병원 확정 예약 취소(HOSPITAL_CANCELED)**: 병원이 `CONFIRMED` 예약을 사유(필수)와 함께 취소하거나, 휴·폐업 갱신 시 진료 시작 전 `CONFIRMED` 예약을 자동 취소. 슬롯 반환 + 보호자 알림(`RESERVATION_HOSPITAL_CANCELED`).
- **예약 대기열(고도화, PR #161)**: 마감(`RESERVED`) 슬롯에 대기열 등록 → 슬롯 반환 시 FIFO 승급 제안(유효 최대 10분, 시작 4시간 전까지). 상세는 [[State Transitions]] 대기열 상태·`docs/enhancement/예약.md`.
- **"결제완료" 표시**: 예약 상태에 별도 값 없음. 예약 상태 + 활성 결제 상태 조합으로 계산(SA §5-4). `PAYMENT_COMPLETED`는 예약 상태에 존재하지 않습니다.

**슬롯–예약 관계**: 1:N(반환·재사용). 같은 시점 활성 예약 1건은 `reservation_slots.version` 낙관적 락으로 보장([[ERD Spec Decisions]] #6).

**병원 승인 타임아웃**: 데드라인 = `min(요청시각+1시간, 예약슬롯시각−2시간)`. 경과 시 자동 REJECTED. 거절 사유: 직원 부족 / 슬롯 등록 오류 / 진료 불가 / 기타.

**취소 정책**: 사용자 취소는 예약시각 2시간 전까지(REQUESTED·CONFIRMED 모두). 병원 취소는 페널티 없음.

**진료시간 운영(#115, SA §8-6·§9-9)**: 병원 스태프가 현재/예정 진료시간을 관리하고 임시 휴무를 등록·취소합니다. 전 병원 30분 고정 슬롯이며 기존 예약은 보존됩니다. 예정 시간표는 낙관적 토큰(`updatedAt`)으로 오래된 저장이 덮어쓰지 못하게 합니다.

**Tool 실패 처리 — 해소됨**: 검색/AI 실패 시 서버가 고정 안내 + `fallback=true`로 직접 검색을 유도합니다(§4, [[ERD Spec Decisions]] #8-1). 초기 문서 충돌은 SA §8-4에서 확정됐습니다.

---

## 4. AI 증상검색·방문안내 정책

**역할 정의**: AI는 병명·진료과를 직접 판단하지 않습니다. 증상을 "필요 진료역량" 단위로 구조화하고 그 값으로 검색 API를 Tool Calling으로 호출합니다. 최종 병원 선택은 사용자가 합니다.

**입출력 스키마**

```json
{
  "possibleFocusAreas": ["소화기", "피부"],
  "requiredCapabilities": ["XRAY", "ORTHOPEDIC_CARE"],
  "urgencyLevel": "MODERATE",
  "preVisitCheckpoints": ["최근 식이 변화 여부", "구토·설사 지속 시간"],
  "recommendVetVisit": true
}
```

- 5필드 전체를 `ai_consultations.structured_result`(JSON)에 저장([[ERD Spec Decisions]] #8).
- `disclaimer`는 스키마에 없고 서버가 응답 조립 마지막에 항상 주입합니다.
- **환각 방어**: disclaimer 서버 강제 주입, 응급 키워드 고정 라우팅, 화이트리스트 카테고리 제한, `urgencyLevel:HIGH` 강제 분기, 질환명·처치 지시 생성 차단.
- **위치·요청 제한**: `species` 필수, `symptomText` 1~1,000자. 좌표는 검색 조건으로만 사용하고 저장·인가에 쓰지 않습니다. 로그인 memberId당·비로그인 IP당 요청 제한(429).
- **법적 리스크**: 수의사법 제10·12조 — 진단·처방 표현·기능 배제. `requiredCapabilities`는 검색 필터라 리스크 영역 밖.

---

## 5. 결제 정책 (PortOne 빌링키, 후불)

**결제수단 등록**: 카드 인증 후 빌링키를 암호화 저장(금액 이동 없음). 모바일은 서버 발급 1회성 `issueId` + PortOne 단건 조회 검증으로 원문 빌링키가 URL·로그에 노출되지 않게 합니다(SA §8-7·v1.63). 회원별 **활성 기본 결제수단 1건**, **예약 결제수단 재지정**(결제 선기록 전·진료 시작 전, PR #152).

**청구 항목화·영수증(PR #158)**: 병원 스태프가 진료 완료 후 **청구 선기록 전까지만** 청구 항목 초안(`payment_items`)을 작성·수정합니다(전체 교체 PUT). 총액은 서버가 항목 합계로 산출하고 클라이언트 총액을 신뢰하지 않습니다. 할인·조정은 음수 금액 항목으로 기록합니다. 청구 선기록 후에는 절대 수정하지 않으며, 금액 정정은 항목 수정이 아니라 정정 재청구 절차만 씁니다([[ERD Spec Decisions]] #11). 영수증은 `PAID`·`OFFLINE_PAID`·`REFUNDED`에 구조화 JSON으로 제공하며 보호자/병원 조회 인가를 분리합니다.

**결제 시점**: 빌링키는 예약 요청 전에 등록. 진료 완료 후 병원이 청구하면 확정된 결제수단으로 자동 청구.

**결제 실패 원인별 처리(SA §9-4)**
- 결과 미확정(타임아웃): `PENDING` 유지 → 정산 스케줄러가 단건 조회로 확정(무조건 재시도는 이중 청구 위험).
- 재시도 유효(네트워크·일시 장애): `PENDING` 내 제한 재시도(최대 3회) → 소진 후에도 성공 아님 확인 시 `OFFLINE_REQUIRED`. 여전히 미확정이면 `PENDING` 유지.
- 재시도 무의미(한도초과·정지·빌링키 만료·비활성 결제수단): 즉시 `OFFLINE_REQUIRED`.
- PG 정합성 오류(금액 불일치·`pgPaymentId` 없음): `OFFLINE_REQUIRED`가 아니라 사유 기록 후 `PENDING` 유지.

**오프라인 정산**: `PATCH /api/hospital/payments/{paymentId}/offline-settle`, 전제 `status==OFFLINE_REQUIRED` **AND `superseded_at IS NULL`(활성)**, 처리 후 `OFFLINE_PAID`. 자동 재시도 중단.

**전액 환불(#37, MVP+ 도입)**: 오청구 시 빌링키 자동결제(`PAID`)를 전액 취소해 `REFUNDED`로 종결하고 `payment_refunds` 이력을 남깁니다. 사유만 입력받아 결제 금액 그대로 취소하며, 사유는 감사용이라 보호자에게 노출하지 않습니다. `OFFLINE_PAID`(현장 수납분) 환불과 부분 환불은 여전히 확장입니다.

**정정 재청구·셀프 복구(SA §9-4)**: 금액 정정은 기존 `PAID`를 전액 환불한 뒤 새 결제 행을 만들어 `correction_of`로 연결합니다. 결제 실패 셀프 복구는 `OFFLINE_REQUIRED`에서만, 보호자가 ACTIVE 결제수단 지정 후 명시적 재청구로 시작하며 새 결제를 `recovery_of`로 연결합니다(`PENDING`에서는 불가). 예약당 활성 결제는 1건이며, 대체·재청구는 조건부 `supersede` UPDATE로 먼저 커밋한 쪽만 성립합니다([[ERD Spec Decisions]] #5).

**금액 검증·보안**: 진료비는 0 초과 & 절대 상한(300만원) 이하(`INVALID_AMOUNT`). 클라이언트 결과를 믿지 않고 서버가 PortOne 단건 조회로 검증. 빌링키 암호화 저장, 카드 원본 미저장(표시는 brand·last4만).

---

## 6. 노쇼 정책

- 그레이스타임: 예약시각 +10분 초과 시 `NO_SHOW_PENDING` 자동 진입, 기본 5분 추가 유예. +15분 초과 시 자동 `NO_SHOW` 최종 판정.
- 병원 수동 판정이 항상 자동보다 우선(예약 시작 시각부터 수동 확정 가능). 정정 시 CHECKED_IN 재전이, 이력 append-only.
- **노쇼 수수료·서비스 전체 자동 예약제한 없음**. 대신 예약 요청 시 병원에 예약자 이력(`reservationHistory`: 총예약/완료/취소/노쇼 수)과 보호자 연락처(`guardianPhone`, 진행 중 상태만)를 제공합니다. 집계는 전 병원 통합.
- **노쇼 카운트 기준**: 현재 상태가 NO_SHOW인 건만 집계, 정정 건 제외.

---

## 7. 실시간·채팅

- **알림 실시간 push는 단방향 SSE로 확정·구현**(#40). 예약 승인/거절·노쇼·결제 결과 등을 저장 후 커밋 이후 SSE로 전달합니다(티켓 인증·회원당 연결 상한). 수신자는 회원/병원 둘 다(고도화 3.10). 초기 위키의 "MVP는 폴링, push는 도전과제"는 폐기됐습니다.
- **병원↔회원 예약당 채팅은 native WebSocket + STOMP로 구현**(PR #151). 전용 `/ws/chat` 경로만 CONNECT까지 허용하고 인증은 STOMP CONNECT `Authorization` 헤더 JWT로 강제합니다. 단일 인스턴스 SimpleBroker 기준, 저장 커밋 후 전달. 다중 인스턴스 fan-out은 후속. 상세 정본은 SA §8-9·§9-12.

---

## 8. 결정 현황

| 항목 | 결론 |
|---|---|
| 반려동물 프로필 등록 필수 | 예약 시 필수 |
| 가입 필수 정보 | 이메일·휴대폰·비밀번호·닉네임 **모두 필수**(PRD 갱신) |
| 이메일 인증 | 가입 시 필수, 인증 전 로그인 차단 |
| AI 역할 | 진료역량 추천 + Tool Calling |
| 병원 매핑 키 | 복합 UNIQUE(local_gov_code, mgmt_no) |
| 진료역량 화이트리스트 | **19개 값으로 확정** |
| 공공데이터 갱신 | **전국 주 1회(월 03:00) 배치** |
| 슬롯–예약 관계 | 1:N(활성 1건은 낙관적 락) |
| AI 구조화 출력 저장 | 5필드 전체 `structured_result` |
| 검색 Tool 실패 응답 주체 | **해소 — 서버 고정 fallback(SA §8-4)** |
| 병원 승인 타임아웃 | 하이브리드(`min(요청+1h, 슬롯-2h)`) |
| 예약 리드타임 | 예약 4시간 전까지 |
| 병원 확정 예약 취소 | 도입(HOSPITAL_CANCELED, 슬롯 반환·알림) |
| 예약 대기열 | 도입(마감 슬롯 FIFO 승급, PR #161) |
| 결제수단 기본값·재지정 | 도입(PR #152) |
| 청구 항목화·영수증 | 도입(PR #158) |
| 환불 | **전액 환불 도입(#37)**. 부분 환불은 확장 |
| 정정 재청구·셀프 복구 | 도입(활성 결제 UNIQUE, `correction_of`/`recovery_of`) |
| 실시간 알림 | **SSE 확정·구현(#40)**, 수신자 회원/병원 |
| 예약 채팅 | **WebSocket+STOMP 확정·구현(PR #151)** |
| 예약 동시성 제어 | 낙관적 락(조건부 UPDATE는 비교 기준선) |
| 검색 캐시 | Redis(원격), Caffeine 미채택 |

## 9. 남은 확인 항목 (SA 부록 A)

| # | 항목 | 성격 |
|---|---|---|
| 1 | 미인증 계정 장기 미완료 처리 | 미확정 |
| 2 | SNS 로그인 도입 범위 | 확장 검토(§6-5) |
| 3 | 이메일 인증·비밀번호 재설정 토큰 소비 순서 개선 | 부록 A-1 상세 설계 |
| 4 | 탈퇴 트랜잭션과 Redis 부수효과 순서 | 미확정 |

> 초기 위키의 남은 항목 다수(실시간 push 방식, 환불, 진료비 상한, 탈퇴 시 활성 예약 처리 등)는 이미 확정·구현됐습니다.

## 관련 문서

- 정본: `docs/domain/반려동물병원예약-정책정리본.md`, `docs/architecture/DoctorPet-SA.md`, `docs/enhancement/`
- Entity 구조와 설계 결정: [[ERD]], [[ERD Spec Decisions]]
- 상태 전이 다이어그램·조합표: [[State Transitions]]
- API 목록: [[API Contracts]]
- 동시성·캐싱: [[Concurrency Strategy]], [[Caching Strategy]]
