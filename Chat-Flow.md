# 예약 채팅 플로우

병원↔회원 예약당 채팅의 흐름·인증·전송 계약 정본은 `docs/architecture/DoctorPet-SA.md` §8-9(API)·§9-12(설계)입니다. 이 문서는 그 요약이며, 구현 승격 이력은 `docs/enhancement/채팅.md`(PR #151)입니다.

## 개요

예약 1건마다 보호자와 병원이 하나의 대화 스레드로 소통합니다. 연결이 끊긴 경우에는 REST 조회로 누락 메시지를 다시 가져옵니다.

## 지원 범위

- **범위**: 예약당 1스레드, 텍스트 최대 1,000자, 실시간 송수신, 재연결 복구 조회, 읽음 처리(병원 단위 공유).
- **비범위**: 상시 병원-회원 1:1 대화, 메시지 수정·사용자 삭제, 이미지·파일 첨부, 신고·차단, 자동응답, 타이핑 인디케이터, 다중 인스턴스 fan-out(후속).

## 접근·인가

- 회원은 자신이 보호자인 예약 스레드만, 병원 스태프는 소속 병원의 예약 스레드만 접근합니다. 병원 측 접근·읽음의 공유 단위는 **병원 단위**입니다.
- 구독·전송 모두 서버가 인증 주체와 예약 관계로 인가하고, 요청 body·구독 경로의 `memberId`·`hospitalId`를 신뢰하지 않습니다.
- 발신자는 인증 주체로 결정하고 감사용 `memberId`를 저장합니다. 표시명은 서버가 해석합니다 — 보호자는 nickname, 병원 발신자는 병원명(스태프 개인 nickname 미노출).

## 허용 상태

- **송수신 가능**: `REQUESTED`, `CONFIRMED`, `NO_SHOW_PENDING`, `CHECKED_IN`, `IN_TREATMENT`.
- **읽기 전용(조회만)**: `REJECTED`, `CANCELED`, `HOSPITAL_CANCELED`, `TREATMENT_COMPLETED`, `NO_SHOW`.
- 종료 상태 전이와 메시지 저장은 같은 예약 행에서 직렬화합니다 — 종료가 먼저 확정되면 메시지를 저장하지 않고, 메시지 저장이 먼저면 종료 전이와 직렬화된 메시지가 남습니다.

## 연결과 전송 (STOMP)

- 전용 `/ws/chat` HTTP Upgrade 경로만 HTTP 단계에서 JWT 없이 STOMP CONNECT까지 도달하도록 permitAll. native WebSocket + STOMP(SockJS fallback 없음).
- 인증은 URL 쿼리 파라미터가 아니라 **STOMP CONNECT 프레임의 `Authorization: Bearer <accessToken>` 헤더**로. `ChatChannelInterceptor`가 검증해 인증 주체를 등록하고 만료·위조·Refresh Token·블랙리스트·미인증 CONNECT를 거부합니다.
- **CONNECT 이후에도 매 프레임 재검증**(`ChatSessionAuthenticationStore`) — 로그아웃 블랙리스트, 탈퇴 블랙리스트, 비밀번호 재설정 이전 발급(§6-4), 만료가 확인되면 이후 송신·신규 구독·기존 구독 수신을 모두 차단합니다. `/ws/chat`은 `JwtAuthenticationFilter`를 거치지 않으므로 이 무효화 검사를 STOMP 경로에 직접 구현했습니다.
- 참여자는 `/topic/chat/reservations/{reservationId}`만 SUBSCRIBE, `/app/chat/reservations/{reservationId}/messages`만 SEND. 서버 전용 명령(`MESSAGE`·`CONNECTED`·`ERROR`)은 거부.
- 메시지는 **저장 트랜잭션 AFTER_COMMIT 이후에만** 구독자에게 전달합니다(롤백 메시지 미전송). 전달 실패가 저장·예약 트랜잭션을 되돌리지 않습니다.
- 기본 broker는 단일 인스턴스 Spring SimpleBroker. 다중 인스턴스 fan-out(Redis pub/sub·외부 broker)은 후속.

## 재연결 복구 (REST)

| Method | Path | 기능 |
|---|---|---|
| GET | `/api/reservations/{reservationId}/chat/messages?afterMessageId=&size=` | 누락 메시지 커서 조회 |
| PATCH | `/api/reservations/{reservationId}/chat/messages/read` | 읽음 처리(`{throughMessageId}`) |

- 조회는 종료 상태에서도 가능(신규 전송은 허용 상태에서만). `afterMessageId`는 같은 스레드 소속 검증 후 `createdAt ASC, id ASC` 반환, `size` 1~100.
- 읽음은 **상대 발신 메시지 중 `id <= throughMessageId`인 미읽음만** 갱신(클라이언트가 실제 병합한 마지막 메시지 상한). 병원 스태프 읽음은 병원 단위 공유.
- 메시지 항목은 `messageId`, `senderType`, `content`, `createdAt`, 표시용 `senderName`, 재전송 식별 UUID `clientMessageId`. 재전송 멱등키는 `UNIQUE(reservation_id, member_id, client_message_id)`.

## 보존

- 채팅 본문은 생성일부터 1년 보존, 정확히 1년 경과 시 공통 Clock 기준 hard delete(개인정보·진료 내용 포함 가능). 법적 보존 의무 확인 시 별도 정책 변경.

## 관련 문서

- API: [[API Contracts]] 예약 채팅 / 상태 전이: [[State Transitions]]
- Entity: [[ERD]], [[ERD Spec Decisions]] #15 / 담당 도메인: [[D 도메인 - 결제·알림·채팅]] / 예약 도메인: [[C 도메인 - 예약·스케줄러]]
- 정책: [[Policies]] §7 / 최신 근거: `docs/enhancement/채팅.md`
- SA: §8-9, §9-12
