# API 명세 사전 결정
 
API를 만들기 전에 팀이 헷갈리지 않도록 미리 정한 규칙입니다.
 
이 문서는 API를 어떤 형식으로 만들지 정하는 문서입니다. 어떤 API가 필요한지는 [[API Scope]]·[[API Contracts]]를 기준으로 확인하고, 상태 변경 가능 여부는 [[Policies]]를 기준으로 확인합니다. 세부 근거는 `docs/architecture/DoctorPet-SA.md`(§6·§7·§8)가 정본입니다.
 
## 1. 경로 규칙
 
- REST API는 `/api`로 시작합니다. 병원 운영 API는 `/api/hospital/**`로 둡니다.
- 리소스 이름은 복수형을 사용합니다 (`/api/pets`, `/api/reservations`, `/api/payment-methods`).
- 경로 변수는 의미 명시형으로 씁니다 (`{reservationId}`, `{paymentId}`, `{petId}`, `{hospitalId}`, `{notificationId}`).
- 경로 변수에 `{memberId}`를 쓰는 API는 없습니다. 사용자 식별은 항상 토큰(`@AuthenticationPrincipal`)에서만 옵니다.
- 같은 리소스를 보호자용/병원용 두 경로에서 접근하는 경우(`/api/reservations/{reservationId}` vs `/api/hospital/reservations/{reservationId}`) `{reservationId}`는 항상 같은 PK입니다. 리소스가 따로 있는 게 아니라 인가 규칙만 다릅니다.
## 2. 응답 규칙
 
성공/실패 응답 모두 공통 `ApiResponse<T>{ code, message, data }` 레코드로 감쌉니다.
 
```json
{
  "code": "SUCCESS",
  "message": "요청이 처리되었습니다.",
  "data": {}
}
```
 
실패 응답도 같은 포맷이며, 예외는 `ServiceException(ErrorCode)`로 던지고 `GlobalExceptionHandler`가 일괄 처리합니다.
 
```json
{
  "code": "RESERVATION_003",
  "message": "이미 점유된 슬롯입니다.",
  "data": null
}
```
 
에러코드는 공통 `CommonErrorCode`와 도메인별 `{Domain}ErrorCode`로 나누고, 코드값 형식은 `{DOMAIN}_{3자리}`입니다(예: `SlotErrorCode.ALREADY_RESERVED` → `SLOT_002`). 도메인을 하나의 전역 enum으로 통합하지 않습니다.
 
## 3. 인증 규칙
 
- Public으로 명시된 API를 제외하면 JWT 인증이 필요합니다.
- REST API 인증은 Spring Security Filter Chain의 `JwtAuthenticationFilter`에서 처리합니다.
- `JwtAuthenticationFilter`는 `Authorization: Bearer {accessToken}` 헤더를 읽어 서명·만료를 검증하고, 성공 시 `MemberPrincipal`을 인증 주체로 설정합니다.
- 병원 스태프가 호출하는 `/api/hospital/**` API는 토큰 인증 외에, 로그인 계정의 소속 병원과 대상 리소스의 병원이 일치하는지 서버에서 반드시 재검증합니다.
- 실시간 알림(WebSocket+STOMP 또는 SSE)의 인증 방식은 push 방식 자체가 아직 `[결정 필요]`(SA 부록 A)이므로 함께 미정입니다. WebSocket으로 정해지면 STOMP `CONNECT` 시점에 `ChannelInterceptor`에서 JWT를 검증하고, SSE로 정해지면 `EventSource`가 커스텀 헤더를 못 실으므로 단기 발급 티켓 등 별도 인증을 설계합니다.
## 4. 페이지네이션
 
목록 조회 API는 offset 기반 페이지네이션을 사용합니다.
 
```
page=0&size=20&sort=createdAt,desc
```
 
병원 검색(`GET /api/hospitals`)처럼 필터 조건이 많은 API도 같은 파라미터 규칙을 따르되, `region`·`distance`·`requiredCapabilities`·`species` 등 검색 조건 파라미터를 추가로 받습니다.
 
## 5. 상태 전이
 
상태를 변경하는 API는 반드시 아래를 명확히 합니다.
 
- 변경 전 필요한 상태
- 변경 후 상태
- 누가 요청할 수 있는지
- 실패할 수 있는 조건
예:
 
```
Reservation REQUESTED
→ 병원 스태프(자병원) approve
→ Reservation CONFIRMED
 
실패 조건: 이미 CONFIRMED/REJECTED/CANCELED인 건 재승인 시 INVALID_STATUS(409)
```
 
노쇼·결제처럼 스케줄러가 자동으로 상태를 바꾸는 경우, "병원 수동 처리가 자동 처리보다 우선"하는 규칙을 코드 컨벤션대로 조건부 UPDATE(`WHERE status = 기대값`)의 갱신 행 수로 판단합니다 — 0행이면 이미 처리된 것으로 보고 조용히 건너뜁니다.
 
## 6. 미정 항목 처리
 
미정 항목은 임의로 구현하지 않습니다. `docs/architecture/DoctorPet-SA.md` 부록 A와 같은 형식으로 남기고 질문 Issue로 분리합니다.
 
```
결정 필요(문서 충돌): 검색 Tool 실패 응답 생성 주체 — LLM 재생성(PRD·정책) vs 서버 fallback 고정 문구(SA)
결정 필요: LLM 모델/제공자, 프롬프트 외부화 저장 방식
결정 필요: 실시간 push 방식(SSE vs WebSocket+STOMP)
결정 필요: 탈퇴 시 활성 예약·미수금 보유 회원 처리(탈퇴 보류 vs 종결 후 익명화)
확정: 진료역량 화이트리스트는 소수 고정 카테고리 방식(구체 값은 시드 작성 시)
확정: 병원 매핑 키는 UNIQUE(local_gov_code, mgmt_no) 복합 키
확정: 슬롯–예약 관계는 1:N(활성 예약 1건은 낙관적 락으로 보장)
확정: AI 구조화 출력 5필드는 structured_result(JSON)에 전체 저장
MVP 제외: 환불(REFUNDED), 비제휴 병원 예약, 노쇼 수수료
```
 
## 관련 문서
 
- API 목록과 MVP/Plus 범위: [[API Scope]]
- 경로·권한·요청/응답 상세: [[API Contracts]]
- 상태 enum과 정책 배경: [[Policies]]
- Entity 관계: [[ERD]]
- 도메인별 인증·인가 구현 기준: A~D 도메인 문서
- AI에게 API 구현을 맡길 때 읽을 문서: [[AI Workflow]]
 