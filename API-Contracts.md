# API 계약
 
Issue 생성 전 검토용 API 목록입니다. 요청/응답 상세, 에러코드, 상태 전이 조건은 `docs/architecture/DoctorPet-SA.md` §8이 정본이며, 이 문서는 그 요약입니다. 정책 배경은 [[Policies]], Entity 관계는 [[ERD]]를 함께 확인합니다.
 
## 공통 규칙
 
- Base Path는 `/api`, 병원 운영 API는 `/api/hospital/**`.
- 인증 필요 API는 `Authorization: Bearer {accessToken}` 헤더가 필수입니다.
- 인증은 Spring Security Filter Chain의 `JwtAuthenticationFilter`에서 처리합니다. 검증 성공 시 인증 주체를 `SecurityContext`에 저장하고, Controller에서는 이를 `@AuthenticationPrincipal`로 주입받아 사용합니다(`SecurityContext` 대신이 아니라, `SecurityContext` → `@AuthenticationPrincipal` 순서).
- 사용자 식별은 항상 토큰에서 옵니다 — 요청 body/query/path의 `memberId`·`hospitalId`는 신뢰하지 않습니다.
- 경로 변수는 의미 명시형(`{reservationId}`, `{paymentId}`, `{petId}`, `{hospitalId}`, `{notificationId}`)입니다. `/api/reservations/{reservationId}`와 `/api/hospital/reservations/{reservationId}`의 `{reservationId}`는 같은 예약 PK이며, 사용자용/병원용으로 id가 따로 있지 않습니다. 인가 규칙만 다릅니다(사용자: 본인 `member_id` 검증 / 병원: 자병원 `hospital_id` 검증).
- 응답은 모두 `ApiResponse<T>{ code, message, data }`로 감쌉니다. 성공은 `code="SUCCESS"`, 실패는 예외 → `GlobalExceptionHandler`가 일괄 처리합니다.
- 목록 조회는 페이징(`page`, `size`, `sort`)을 기본으로 합니다.
- 삭제는 Soft Delete를 우선합니다(`members`, `pet_profiles`). 조회는 `deleted_at IS NULL` 행만 노출합니다.
## 인증
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/auth/signup` | 회원가입 | 비인증 |
| POST | `/api/auth/login` | 로그인 | 비인증 |
| POST | `/api/auth/reissue` | 토큰 재발급 | 비인증(Refresh Token) |
| POST | `/api/auth/logout` | 로그아웃 | 인증 |
| GET | `/api/members/me` | 내 정보 조회 | 인증 |
| DELETE | `/api/members/me` | 회원 탈퇴 | 인증 |
 
회원가입은 활성 회원 기준 이메일 중복 시 409. 재발급은 Refresh Token 재사용이 감지되면 해당 사용자 전체 세션을 무효화하고 401을 반환합니다.
 
## 반려동물 프로필
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/pets` | 등록 | 보호자 |
| GET | `/api/pets` | 목록 조회 | 보호자 |
| GET | `/api/pets/{petId}` | 상세 조회 | 보호자(본인) |
| PATCH | `/api/pets/{petId}` | 수정 | 보호자(본인) |
| DELETE | `/api/pets/{petId}` | 삭제 | 보호자(본인) |
 
삭제는 Soft Delete이며, 과거 예약은 `reservations`의 이름·종 스냅샷으로 이력을 유지합니다.
 
## 병원 검색
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| GET | `/api/hospitals` | 병원 검색 | 공개 |
| GET | `/api/hospitals/{hospitalId}` | 병원 상세 | 공개 |
| GET | `/api/hospitals/{hospitalId}/slots` | 병원 슬롯 조회 | 공개 |
 
검색은 QueryDSL 동적 조합 + 페이징이며 제휴/비제휴를 모두 반환합니다. 쿼리 파라미터: `region`, `distance`, `requiredCapabilities`(복수), `species`(DOG/CAT), `surgery`, `hospitalization`, `nightCare`, `emergency`, `page`, `size`, `sort`. 응답에 `partnershipStatus`를 담고, 비제휴는 예약 버튼 비활성 플래그와 배지 정보가 붙습니다.
 
## AI 상담
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/ai/consultations` | 증상 기반 진료역량 추천·검색 | 공개(임시 정보 허용) |
 
요청 `{ symptomText, species?, region? }`. 응답 `{ structured: { possibleFocusAreas, requiredCapabilities, urgencyLevel, preVisitCheckpoints, recommendVetVisit }, hospitals: [...], disclaimer, message }`. `disclaimer`는 서버가 항상 고정 주입합니다.
 
> **[결정 필요 — 문서 충돌]** 검색/예약 API 실패(타임아웃 등) 시 안내 응답을 누가 만드는지 정본 간 표현이 다릅니다. PRD §5-4·정책 §3.9는 실패 컨텍스트를 LLM에 전달해 안내를 생성한다고 되어 있고, SA §8-4·§9-5는 `structured` 없이 서버가 `fallback=true` + 고정 문구로 직접 검색을 유도한다고 되어 있습니다. 팀 합의 전까지는 이 실패 응답 로직을 구현하지 않습니다. 상세는 [[Policies]], [[ERD Spec Decisions]] #8-1 참고.
 
## 예약 (보호자)
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/reservations` | 예약 요청 | 보호자 |
| GET | `/api/reservations` | 내 예약 목록 | 보호자 |
| GET | `/api/reservations/{reservationId}` | 예약 상세 | 보호자(본인) |
| PATCH | `/api/reservations/{reservationId}/cancel` | 예약 취소 | 보호자(본인) |
 
예약 요청 `{ petId, slotId, paymentMethodId }` → 201, 상태 `REQUESTED`. 프로필·빌링키·리드타임(예약 4시간 전까지) 검증 후 스냅샷 확정·슬롯 점유. 실패: 프로필 없음 400, 빌링키 없음 400, 리드타임 위반 400, 슬롯 이미 점유 409.
 
## 예약·진료 운영 (병원 스태프)
 
| Method | Path | 상태 전이 |
|---|---|---|
| GET | `/api/hospital/reservations` | (자병원 요청 목록, 예약자 이력 포함) |
| PATCH | `/api/hospital/reservations/{reservationId}/approve` | REQUESTED → CONFIRMED |
| PATCH | `/api/hospital/reservations/{reservationId}/reject` | REQUESTED → REJECTED, 슬롯 반환 |
| PATCH | `/api/hospital/reservations/{reservationId}/check-in` | CONFIRMED → CHECKED_IN |
| PATCH | `/api/hospital/reservations/{reservationId}/start` | CHECKED_IN → IN_TREATMENT |
| PATCH | `/api/hospital/reservations/{reservationId}/complete` | IN_TREATMENT → TREATMENT_COMPLETED |
| PATCH | `/api/hospital/reservations/{reservationId}/no-show` | → NO_SHOW (자동보다 수동이 우선) |
| PATCH | `/api/hospital/reservations/{reservationId}/restore` | NO_SHOW → CHECKED_IN, 이력 append |
 
권한은 모두 병원 스태프(자병원 검증). 목록 응답에 예약자 이력 `{ reservationHistory: { totalReservationCount, completedCount, cancelCount, noShowCount } }` 포함(`noShowCount`는 현재 상태가 `NO_SHOW`인 건만 전 병원 통합 집계, 정정 건 제외). 거절 요청 바디는 `{ rejectReason }`(직원 부족/슬롯 오류/진료 불가/기타). 진료 완료와 진료비 청구는 별개 요청입니다.
 
## 결제
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/payment-methods` | 결제수단(빌링키) 등록 | 보호자 |
| GET | `/api/payment-methods` | 결제수단 조회 | 보호자 |
| POST | `/api/hospital/reservations/{reservationId}/payments` | 진료비 청구 | 병원 스태프(자병원) |
| GET | `/api/reservations/{reservationId}/payments` | 결제 내역 조회 | 보호자(본인) |
| GET | `/api/hospital/reservations/{reservationId}/payments` | 결제 내역 조회(병원) | 병원 스태프(자병원) |
| PATCH | `/api/hospital/payments/{paymentId}/offline-settle` | 오프라인 정산 | 병원 스태프(자병원) |
| POST | `/api/payments/webhook` | 결제 웹훅 (확장) | 서명 검증 |
 
청구 `{ amount }`는 0 초과 & 절대 상한(300만원, 설정값) 이하만 허용(위반 시 `INVALID_AMOUNT` 400). 서버가 `merchant_payment_id`로 멱등 처리하고 단건 조회로 검증합니다. 실패 시 재시도 유효/무의미 원인별로 분기해 `OFFLINE_REQUIRED`로 전환합니다. 오프라인 정산은 전제조건이 `status==OFFLINE_REQUIRED`(위반 시 409)이고, 처리 후 `OFFLINE_PAID`+`offline_settled_at/by` 감사 기록, 자동 재시도 중단. **환불(REFUNDED)은 MVP 제외**이며 확장 단계에서 별도 결제 이력 테이블과 함께 도입합니다.
 
## 알림
 
| Method | Path | 기능 | 권한 |
|---|---|---|---|
| GET | `/api/notifications` | 목록 조회 | 인증 |
| PATCH | `/api/notifications/{notificationId}/read` | 읽음 처리 | 인증(본인) |
 
MVP는 폴링 기준입니다. 실시간 push(SSE/WebSocket+STOMP)는 도전 과제로 보류합니다.
 
## 관련 문서
 
- 요청/응답 상세, 에러코드, ERD, 상태 머신, 핵심 시퀀스: `docs/architecture/DoctorPet-SA.md`
- 정책 배경: [[Policies]]
- Entity 관계: [[ERD]]
- 각 도메인 구현 기준: [[Domain Overview]], A~D 도메인 문서
- API 구현 작업 후보: [[Issue Plan]]
- AI에게 API 구현을 맡길 때 읽을 hot path: [[AI Workflow]]