# API 계약

요청/응답 상세, 에러코드, 상태 전이 조건은 `docs/architecture/DoctorPet-SA.md` §8이 정본이며, 이 문서는 그 요약입니다. 정책 배경은 [[Policies]], Entity 관계는 [[ERD]]를 함께 확인합니다.

## 공통 규칙

- Base Path는 `/api`, 병원 운영 API는 `/api/hospital/**`.
- 인증 필요 API는 `Authorization: Bearer {accessToken}` 헤더 필수. `JwtAuthenticationFilter`가 검증 후 인증 주체를 `SecurityContext`에 저장하고, Controller는 `@AuthenticationPrincipal`로 주입받습니다.
- 사용자 식별은 항상 토큰에서 옵니다 — 요청 body/query/path의 `memberId`·`hospitalId`는 신뢰하지 않습니다.
- 경로 변수는 의미 명시형(`{reservationId}`, `{paymentId}`, `{petId}`, `{hospitalId}`, `{notificationId}`). 사용자용·병원용 `{reservationId}`는 같은 PK이며 인가 규칙만 다릅니다.
- 응답은 모두 `ApiResponse<T>{ code, message, data }`. 성공은 `code="SUCCESS"`, 실패는 예외 → `GlobalExceptionHandler`.
- 목록 조회는 페이징(`page`, `size`, `sort`) 기본.
- 삭제는 Soft Delete 우선(`members`, `pet_profiles`, `payment_methods`). 조회는 활성 행만 노출.

## 인증·회원

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/auth/signup` | 회원가입(email·password·nickname·phone) | 비인증 |
| POST | `/api/auth/login` | 로그인 | 비인증 |
| POST | `/api/auth/reissue` | 토큰 재발급 | 비인증(Refresh Token) |
| POST | `/api/auth/logout` | 로그아웃 | 인증 |
| GET | `/api/auth/verify-email` | 이메일 인증 확인(`?token=`) | 비인증 |
| POST | `/api/auth/verify-email/resend` | 인증 메일 재발송 | 비인증 |
| POST | `/api/auth/password-reset/request` | 비밀번호 재설정 요청 | 비인증 |
| POST | `/api/auth/password-reset/confirm` | 비밀번호 재설정 확인 | 비인증 |
| GET | `/api/members/me` | 내 정보 조회 | 인증 |
| PATCH | `/api/members/me` | 프로필 수정(닉네임) | 인증 |
| DELETE | `/api/members/me` | 회원 탈퇴 | 인증 |

가입은 활성 회원 이메일 중복 시 409, `phone` 필수. 로그인은 이메일 미인증 시 403. 재발송·재설정 요청은 계정 존재 여부와 무관하게 항상 200. 재설정 성공 시 기존 세션·이전 발급 Access Token을 무효화합니다(§6-4).

## 반려동물 프로필

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/pets` | 등록 | 보호자 |
| GET | `/api/pets` | 목록 조회 | 보호자 |
| GET | `/api/pets/{petId}` | 상세 조회 | 보호자(본인) |
| PATCH | `/api/pets/{petId}` | 수정(이미지 URL 확정 포함) | 보호자(본인) |
| POST | `/api/pets/{petId}/image/upload-url` | 이미지 업로드 URL 발급 | 보호자(본인) |
| DELETE | `/api/pets/{petId}` | 삭제(Soft Delete) | 보호자(본인) |

사진은 presigned URL 2단계(발급 → S3 직접 PUT → PATCH로 `imageUrl` 확정). `image/jpeg`·`png`·`webp`만 허용. 삭제는 Soft Delete이며 과거 예약은 이름·종 스냅샷으로 이력 유지.

## 병원 검색·찜·리뷰

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| GET | `/api/hospitals` | 병원 검색 | 공개 |
| GET | `/api/hospitals/{hospitalId}` | 병원 상세(평점·응답지표 포함) | 공개 |
| GET | `/api/hospitals/{hospitalId}/slots` | 병원 슬롯 조회(`?date=`) | 공개 |
| PUT | `/api/hospitals/{hospitalId}/favorite` | 병원 찜 등록(멱등) | 보호자 |
| DELETE | `/api/hospitals/{hospitalId}/favorite` | 병원 찜 해제(멱등) | 보호자 |
| GET | `/api/members/me/favorite-hospitals` | 내 찜 병원 목록 | 보호자 |
| POST | `/api/reservations/{reservationId}/reviews` | 리뷰 작성 | 보호자(예약 본인) |
| GET | `/api/reservations/{reservationId}/review` | 내 리뷰 상태 조회 | 보호자(예약 본인) |
| GET | `/api/hospitals/{hospitalId}/reviews` | 병원 리뷰 목록 | 공개 |
| PUT | `/api/reviews/{reviewId}` | 리뷰 수정 | 보호자(작성자) |
| DELETE | `/api/reviews/{reviewId}` | 리뷰 삭제(Hard) | 보호자(작성자) |

검색 파라미터: `region`, `distance`, `requiredCapabilities`(복수), `supportedSpecies`(복수), `surgery`, `hospitalization`, `nightCare`, `emergency`, `partnerOnly`, `page`, `size`, `sort`. 응답에 `partnershipStatus`·`favorite`. 슬롯 조회는 `date` 필수(Asia/Seoul), `availabilityStatus`(AVAILABLE/RESERVED/LEAD_TIME_CLOSED) 계산 반환. 리뷰는 결제 완료 예약당 1회, 1.0~5.0 0.5 단위. 병원 상세에 `averageRating`·`reviewCount`, 제휴 병원엔 `reservationResponseRate`·`averageApprovalMinutes`(90일 집계).

## AI 상담

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/ai/consultations` | 증상 기반 진료역량 추천·검색 | 공개(임시 정보 허용) |

요청 `{ symptomText, species, region?, latitude?, longitude? }`. 응답 `{ structured{...}, hospitals[], disclaimer, message, fallback, locationRequired, locationRecommended }`. `disclaimer`는 서버 고정 주입. 검색 Tool/LLM 실패 시 `structured` 없이 서버 고정 안내 + `fallback=true`(초기 문서 충돌 해소, [[Policies]] §4). 요청 제한 초과 시 429.

## 예약 (보호자) · 대기열

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/reservations` | 예약 요청 | 보호자 |
| GET | `/api/reservations` | 내 예약 목록 | 보호자 |
| GET | `/api/reservations/{reservationId}` | 예약 상세 | 보호자(본인) |
| PATCH | `/api/reservations/{reservationId}/cancel` | 예약 취소 | 보호자(본인) |
| POST | `/api/reservation-waitlists` | 대기열 등록(마감 슬롯) | 보호자 |
| GET | `/api/reservation-waitlists` | 내 대기열 목록 | 보호자 |
| GET | `/api/reservation-waitlists/{waitlistId}` | 대기열 상세 | 보호자(본인) |
| DELETE | `/api/reservation-waitlists/{waitlistId}` | 대기열 취소(WAITING만) | 보호자(본인) |
| POST | `/api/reservation-waitlists/{waitlistId}/accept` | 승급 제안 수락 | 보호자(본인) |
| PATCH | `/api/reservation-waitlists/{waitlistId}/reject` | 승급 제안 거절 | 보호자(본인) |

예약 요청 `{ petId, slotId, paymentMethodId }` → 201 `REQUESTED`. 프로필·빌링키·리드타임(4시간 전까지) 검증 후 스냅샷 확정·슬롯 점유. 실패: 프로필 없음 400, 빌링키 없음 400, 리드타임 위반 400, 슬롯 점유됨 409. 타인 예약 403, 없는 예약 404. 대기열은 슬롯 시작 4시간 전까지, 승급 제안 유효 최대 10분.

## 예약·진료 운영 (병원 스태프)

| Method | Path | 상태 전이 |
|---|---|---|
| GET | `/api/hospital/reservations?status=` | 자병원 목록(예약자 이력·`guardianPhone` 포함) |
| GET | `/api/hospital/reservations/{reservationId}/member-history` | 대상 보호자의 자병원 진료·결제 이력 |
| PATCH | `.../{reservationId}/approve` | REQUESTED → CONFIRMED |
| PATCH | `.../{reservationId}/reject` | REQUESTED → REJECTED, 슬롯 반환 |
| PATCH | `.../{reservationId}/check-in` | CONFIRMED/NO_SHOW_PENDING → CHECKED_IN |
| PATCH | `.../{reservationId}/start` | CHECKED_IN → IN_TREATMENT |
| PATCH | `.../{reservationId}/complete` | IN_TREATMENT → TREATMENT_COMPLETED |
| PATCH | `.../{reservationId}/no-show` | CONFIRMED/NO_SHOW_PENDING → NO_SHOW (수동 우선) |
| PATCH | `.../{reservationId}/restore` | NO_SHOW → CHECKED_IN, 이력 append |
| PATCH | `.../{reservationId}/cancel` | CONFIRMED → HOSPITAL_CANCELED, 슬롯 반환·보호자 알림 |
| GET | `/api/hospital/operating-hours` | 현재 적용 진료시간 1건 |
| GET | `/api/hospital/operating-hours/scheduled` | 적용 예정 진료시간 전체 |
| PUT | `/api/hospital/operating-hours` | 진료시간 저장(CREATE/UPDATE, 충돌 시 409) |

권한은 모두 병원 스태프(자병원 검증). 목록은 `status` 생략 시 `REQUESTED` 기본. 예약자 이력 `{ totalReservationCount, completedCount, cancelCount, noShowCount }`(전 병원 통합), `guardianPhone`은 진행 중 상태에서만 노출. `member-history`는 대상 예약으로 보호자를 해석해 **자병원 이력만** 슬롯 시작 시각 최근순으로 반환하며, 활성 결제를 LEFT JOIN해 함께 보여 줍니다. 병원 취소·노쇼·정정 요청은 `{ reason }`(255자 이하 필수). 신규 요청·승인은 병원 영업상태 `OPEN`일 때만(병원 행 `FOR UPDATE`). 진료 완료와 진료비 청구는 별개 요청.

## 결제

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| POST | `/api/payment-methods/billing-key-issues` | 빌링키 발급 시도(1회성 issueId) | 보호자 |
| GET | `/api/payment-methods/billing-key-issues/{issueId}/callback` | 모바일 콜백(검증) | PortOne |
| POST | `/api/payment-methods/billing-key-issues/{issueId}/complete` | iframe 완료 | 보호자 |
| GET | `/api/payment-methods` | 결제수단 조회 | 보호자 |
| DELETE | `/api/payment-methods/{paymentMethodId}` | 결제수단 삭제(Soft) | 보호자(본인) |
| PATCH | `/api/payment-methods/{paymentMethodId}/default` | 기본 결제수단 지정 | 보호자(본인) |
| PATCH | `/api/reservations/{reservationId}/payment-method` | 예약 결제수단 재지정 | 보호자(본인) |
| GET | `/api/hospital/reservations/{reservationId}/payment-items` | 청구 항목 초안 조회 | 병원 스태프(자병원) |
| PUT | `/api/hospital/reservations/{reservationId}/payment-items` | 청구 항목 초안 저장(전체 교체) | 병원 스태프(자병원) |
| POST | `/api/hospital/reservations/{reservationId}/payments` | 진료비 청구(`draftToken`) | 병원 스태프(자병원) |
| POST | `/api/reservations/{reservationId}/payments/recharge` | 결제 실패 셀프 재청구 | 보호자(본인) |
| POST | `/api/hospital/reservations/{reservationId}/payments/correction` | 정정 재청구 | 병원 스태프(자병원) |
| GET | `/api/reservations/{reservationId}/payments` | 결제 내역 조회 | 보호자(본인) |
| GET | `/api/hospital/reservations/{reservationId}/payments` | 결제 내역 조회(병원) | 병원 스태프(자병원) |
| GET | `/api/hospital/payments` | 자병원 활성 결제·미수금 목록(페이지) | 병원 스태프(자병원) |
| GET | `/api/payments/{paymentId}/receipt` | 영수증 조회 | 보호자(본인) |
| GET | `/api/hospital/payments/{paymentId}/receipt` | 영수증 조회(병원) | 병원 스태프(자병원) |
| PATCH | `/api/hospital/payments/{paymentId}/offline-settle` | 오프라인 정산 | 병원 스태프(자병원) |
| POST | `/api/payments/webhook` | 결제 웹훅 | 서명 검증 |

청구는 body에 `amount`·항목을 받지 않고 `{ draftToken }`만 받아 서버가 초안 항목 합계로 산출(0 초과 & 300만원 이하, 위반 시 `INVALID_AMOUNT`). `merchant_payment_id` 멱등 + 단건 조회 검증. 실패 시 원인별 분기(재시도/오프라인). 오프라인 정산 전제 `status==OFFLINE_REQUIRED` AND 활성(`superseded_at IS NULL`). 셀프 재청구는 `{ paymentMethodId }`, 정정 재청구는 새 초안 `{ draftToken }` → 둘 다 201(새 결제 행). 영수증은 `PAID`·`OFFLINE_PAID`·`REFUNDED`만(그 외 409). **전액 환불(#37)** API는 오청구 취소 경로로 제공됩니다. 병원 결제 목록은 자병원 예약의 활성 결제만 슬롯 시작 시각 최근순으로 반환하는 읽기 전용 API이며, 결제 관리 화면·대시보드 미수금 카드에서 사용합니다.

## 알림

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| GET | `/api/notifications` | 목록 조회 | 인증 |
| GET | `/api/notifications/unread-count` | 미읽음 개수(`{unreadCount}`) | 인증 |
| PATCH | `/api/notifications/read-all` | 모두 읽음(`{updatedCount}`) | 인증 |
| PATCH | `/api/notifications/{notificationId}/read` | 읽음 처리 | 인증(수신자 본인) |

네 API 모두 호출자 recipient를 서버가 해석(회원→MEMBER, 스태프→소속 HOSPITAL)해 회원↔병원 격리. 병원 알림은 병원 단위 공유 읽음. 실시간 push는 SSE(티켓 인증·회원당 연결 상한, 커밋 후 전송).

## 예약 채팅

| Method | Path | 기능 | 권한 |
|---|---|---|---|
| GET | `/api/reservations/{reservationId}/chat/messages` | 메시지 조회(`?afterMessageId=&size=`) | 예약 보호자/자병원 스태프 |
| PATCH | `/api/reservations/{reservationId}/chat/messages/read` | 읽음 처리(`{throughMessageId}`) | 예약 보호자/자병원 스태프 |

실시간 송수신은 STOMP(`/ws/chat` CONNECT 시 JWT 검증). 위 REST는 재연결 후 누락 복구용 조회·읽음. 조회는 종료 상태에서도 가능하나 신규 전송은 허용 상태에서만(SA §9-12). 병원 스태프 읽음은 병원 단위 공유.

## 관련 문서

- 요청/응답 상세, 에러코드, ERD, 상태 머신, 시퀀스: `docs/architecture/DoctorPet-SA.md` §8
- 정책 배경: [[Policies]]
- Entity 관계: [[ERD]]
- 각 도메인 구현 기준: [[Domain Overview]], A~D 도메인 문서
- API 표기 규칙: [[API Spec Decisions]]
