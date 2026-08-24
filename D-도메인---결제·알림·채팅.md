# D 도메인 - 결제·알림·채팅 (김준형)

결제·알림·채팅 도메인 인수인계 문서입니다. 상태 머신 원본은 [[State Transitions]], 스키마 원본은 [[ERD]]·[[ERD Spec Decisions]], API 상세는 [[API Contracts]]와 `docs/architecture/DoctorPet-SA.md` §8-7·§8-8·§8-9·§9-4·§9-12를 따릅니다. MVP 이후 고도화의 최신 근거는 `docs/enhancement/결제.md`·`알림.md`·`채팅.md`입니다. 보호자·병원 프론트엔드도 이 담당(김준형)이 맡습니다.

## 개요

진료가 끝난 뒤 등록된 빌링키로 후불 청구하고, 실패·오청구·정정 상황을 처리합니다. 예약과 결제 상태 변화는 알림으로 전달하고, 병원↔회원의 예약당 대화는 채팅으로 제공합니다.

## 왜 중요한가?

돈이 오가고, 실패·중복·환불 경합이 모두 동시성 문제입니다. 클라이언트가 보낸 금액·결과를 믿지 않고 서버가 PortOne 단건 조회로 검증하며, 이중 청구·이중 수납·이중 환불을 DB 제약과 조건부 UPDATE로 막습니다. 알림·채팅은 커밋 이후에만 전달해 롤백된 내용이 새어 나가지 않게 합니다.

## 주요 책임

- 결제수단(빌링키) 등록·조회·삭제, 기본 결제수단 지정, 예약 결제수단 재지정
- 청구 항목 초안 작성(청구 전), 진료비 청구(선기록 + PortOne 승인), 영수증
- 결제 실패 원인별 분기(재시도/오프라인 전환), 결제 정산 스케줄러(`PENDING` 확정), 오프라인 정산
- 전액 환불(#37), 정정 재청구, 결제 실패 셀프 복구
- 알림 저장·조회·읽음·미읽음 수·모두 읽음, 실시간 SSE push(수신자 회원/병원)
- 예약당 채팅(병원↔회원, WebSocket+STOMP), 재연결 복구 조회·읽음

## 결제 상태 (PaymentStatus)

```
PENDING → PAID → (REFUNDED)
PENDING → OFFLINE_REQUIRED → OFFLINE_PAID
PENDING → PENDING (미확정 시 정산 스케줄러가 재확정)
```

전체 다이어그램·매트릭스는 [[State Transitions]]. 활성은 상태가 아니라 `superseded_at IS NULL`로 판정합니다.

## 주요 API

- `POST /api/payment-methods/billing-key-issues` · `.../{issueId}/callback` · `.../{issueId}/complete` (빌링키 발급 1회성 검증)
- `GET /api/payment-methods`, `DELETE /api/payment-methods/{id}`, `PATCH /api/payment-methods/{id}/default`
- `PATCH /api/reservations/{id}/payment-method` (예약 결제수단 재지정)
- `GET|PUT /api/hospital/reservations/{id}/payment-items` (청구 항목 초안)
- `POST /api/hospital/reservations/{id}/payments` (진료비 청구, `draftToken`)
- `POST /api/reservations/{id}/payments/recharge` (셀프 재청구) · `POST /api/hospital/reservations/{id}/payments/correction` (정정 재청구)
- `GET /api/reservations/{id}/payments` · `GET /api/hospital/reservations/{id}/payments`
- `GET /api/payments/{paymentId}/receipt` · `GET /api/hospital/payments/{paymentId}/receipt`
- `GET /api/hospital/payments` (자병원 활성 결제·미수금 목록, 결제 관리 대시보드)
- `PATCH /api/hospital/payments/{paymentId}/offline-settle`
- `POST /api/payments/webhook`
- 알림: `GET /api/notifications`, `GET /api/notifications/unread-count`, `PATCH /api/notifications/read-all`, `PATCH /api/notifications/{id}/read`
- 채팅(REST 복구): `GET /api/reservations/{id}/chat/messages`, `PATCH /api/reservations/{id}/chat/messages/read` — 실시간 송수신은 STOMP(`/ws/chat`)

## 구현 시 참고

- **금액은 서버가 산출한다.** 청구는 body로 `amount`를 받지 않고 `draftToken`만 받아 초안 항목 합계로 계산한다(0 초과 & 300만원 이하). 클라이언트 총액을 신뢰하지 않는다.
- **멱등.** `merchant_payment_id`(UNIQUE)를 요청·재시도·조회에 동일 사용하고, 예약당 활성 결제 1건은 생성 컬럼 `active_reservation_id` UNIQUE로 DB가 강제한다.
- **PortOne·LLM 호출은 트랜잭션 밖.** 선기록(`PENDING`)은 트랜잭션 안에서, 승인 요청은 밖에서 한다.
- **`OFFLINE_REQUIRED`는 자동결제가 성공하지 않았음이 확인된 경우에만 확정.** 미확정(타임아웃·조회 실패)은 `PENDING` 유지 → 정산 스케줄러가 확정(무조건 재시도·무조건 오프라인 전환 모두 금지).
- **청구 항목은 청구 선기록 전까지만 수정.** `WHERE payment_id IS NULL` 조건부 UPDATE/DELETE로만 반영하고, 스탬프된 항목 수정은 `PAYMENT_ITEM_ALREADY_CHARGED`(409). 할인·조정은 음수 금액 항목(`unit_price`·`amount`는 signed, UNSIGNED 금지).
- **환불·정정·복구는 승자 규칙을 DB로 못박는다.** 대체(`supersede`)는 `OFFLINE_REQUIRED`·`REFUNDED`에서만, 조건부 UPDATE(`superseded_at IS NULL`)로 먼저 커밋한 쪽만 성립한다. `PAID`·`OFFLINE_PAID`는 대체하지 않는다(받은 돈의 근거 보존). 정정 재청구는 새 상태값·역방향 전이를 만들지 않고 `correction_of`/`recovery_of` 체인으로 표현한다.
- **금액 정정은 항목 수정이 아니라 정정 재청구 절차만 쓴다** — 이 경계가 이력 정합성과 우회 구현 방지를 함께 지킨다.
- **알림은 스냅샷.** 목록 조회 시 연결 리소스를 조인·확장하지 않는다. 멱등 발행은 `dedup_key`(NULL 허용 UNIQUE)로 1건만 저장한다. 수신자는 `recipient_type`+`recipient_id`(병원은 병원 단위 공유 읽음). SSE는 커밋 후 티켓 인증으로 전송한다.
- **채팅은 예약당 1스레드.** `/ws/chat`은 HTTP Upgrade permitAll이되 STOMP CONNECT `Authorization` 헤더 JWT를 `ChatChannelInterceptor`가 검증하고 매 프레임 재검증(로그아웃·탈퇴·비밀번호 재설정 무효화 포함). 메시지는 저장 트랜잭션 AFTER_COMMIT 이후에만 전달하고, 재전송은 `UNIQUE(reservation_id, member_id, client_message_id)`로 멱등. 상세는 [[Chat Flow]].

## 주의할 점

- 결제 결과 미확정(타임아웃) — `PENDING` 유지, 정산 스케줄러 확정
- 재시도 무의미 실패(한도초과·빌링키 만료·비활성 결제수단) — 즉시 `OFFLINE_REQUIRED`
- PG 정합성 오류(금액 불일치·`pgPaymentId` 없음) — `OFFLINE_REQUIRED`가 아니라 사유 기록 후 `PENDING`
- 자동결제와 현장 수납 이중 수납 경합 — 활성 조건부 UPDATE로 하나만 성립
- 환불 대상이 아닌 상태(`OFFLINE_PAID`) 환불 요청 / 이미 환불된 결제 재환불
- 대체된(비활성) 결제의 오프라인 정산 시도 — 활성 전제 위반 409
- 영수증 발급 대상 아님(`PENDING`·`OFFLINE_REQUIRED`) — `RECEIPT_NOT_AVAILABLE`(409)
- 종료 상태 전이와 채팅 저장 경합 — 같은 예약 행에서 직렬화(종료 먼저면 저장 안 함)

## 검증 기준

- 동일 예약 동시 청구에서 활성 결제 1건만 성립(실제 MySQL)
- 셀프 복구·정정 재청구 동시 요청에서 활성 결제 1건만 성립, 원 결제는 이력 보존
- 활성 결제 UNIQUE 제약 교체(expand→contract)에서 구버전 INSERT 성공 + 신버전 동시 재청구 1건 성립
- 타임아웃 후 무조건 재시도 금지·정산 스케줄러 확정 경로
- 알림 멱등 발행(dedup_key)에서 동시 발행 1건만 저장, `PAYMENT_PENDING`과 완료 순서 역전 방지
- 채팅 허용 상태 외 전송 차단, 재연결 후 REST 조회로 누락 복구, 무효화된 토큰의 프레임 거부

## 향후 고도화

- 이메일 알림 채널과 유형별 수신 설정
- 결제 확정과 알림 저장 사이의 유실 창을 줄이기 위한 아웃박스 기반 발행
- 운영 현황·장애 신호를 통합 조회하는 관리자 관제 기능

설계 방향은 [[Future Enhancements]]를 따르고, 상태·API·스키마는 착수 시 확정합니다.

## 관련 문서

- 상태 전이: [[State Transitions]] / Entity·결정: [[ERD]], [[ERD Spec Decisions]] #4·#5·#11·#15·#16
- 채팅 플로우: [[Chat Flow]] / API: [[API Contracts]] / 정책: [[Policies]] §5·§7
- 최신 구현 근거: `docs/enhancement/결제.md`, `docs/enhancement/알림.md`, `docs/enhancement/채팅.md`
- SA: §5-2·§8-7·§8-8·§8-9·§9-4·§9-7·§9-8·§9-12
