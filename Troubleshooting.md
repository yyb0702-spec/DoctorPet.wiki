# 트러블슈팅

개발·배포·검증 중 실제로 겪은 문제와 해결 방법을 모읍니다. 다시 발생할 가능성이 있는 문제라면 아래 형식으로 기록합니다.

항목은 **접이식(`<details>`)**으로 씁니다. 평소엔 제목(증상 한 줄)만 보이고 클릭하면 펼쳐지므로, 항목이 쌓여도 페이지는 목록 길이로 유지됩니다.

## 작성 규칙

- 재발 가능성이 있는 것만 적습니다. 일회성·개인 환경 한정 문제는 제외합니다.
- 원문 로그·에러 메시지를 근거로 원인을 확인한 뒤 적습니다.
- 클래스명·메서드명·명령어·에러 메시지는 원문 그대로 둡니다.
- 정본(SA·정책·github-rules)이 바뀌어야 하는 문제라면, 여기 적기 전에 정본부터 고치고 여기에는 링크만 남깁니다.
- 항목이 오래돼 더는 유효하지 않으면 지우지 말고 제목에 `(해소됨 — YYYY-MM-DD, 사유)`를 붙여 남깁니다.
- `<summary>`에는 증상을 한 줄로 적습니다. 상세(증상·환경·원인·해결·관련)는 접힌 안쪽에 둡니다.

## 항목 형식 (복사해서 사용)

```
<details>
<summary><b>&lt;한 줄 증상&gt;</b></summary>

- **증상**: 무엇이 어떻게 실패하는가(에러 메시지 원문 포함).
- **환경**: OS / 프로파일(local·test·prod) / 관련 서비스(MySQL·Redis·PortOne·LLM 등).
- **원인**: 확인된 근본 원인(추측이면 "추정"이라고 표시).
- **해결**: 실제로 통한 조치. 명령어는 코드블록으로.
- **관련**: PR·이슈·정본 문서 링크.

</details>
```

> `<summary>` 다음에는 빈 줄을 한 줄 넣어야 안쪽 마크다운(목록·코드·다이어그램)이 렌더됩니다.

---

## 공통 / 환경

<!-- 예시 (형식 참고용) — 실제 항목으로 대체하거나 아래에 이어 추가하세요.
<details>
<summary><b>로컬 bootRun이 게이트웨이 provider 미설정으로 부팅 실패</b></summary>

- **증상**: 로컬 `bootRun` 기동 시 `UnsatisfiedDependencyException`으로 컨텍스트 로딩 실패.
- **환경**: local 프로파일.
- **원인**: mail/ai/payment/image 게이트웨이 provider가 `application-local.yml`에 없어 구현체가 등록되지 않음.
- **해결**: `application-local.yml`에 각 게이트웨이 provider를 Fake 등으로 명시.
- **관련**: (PR·이슈 링크)

</details>
-->

## A 도메인 — 인증·회원·프로필·공통설정·배포

<!-- 여기에 항목 추가 ([[A 도메인 - 인증·회원·프로필·공통설정·배포]]) -->

## B 도메인 — 병원·검색·공공데이터·AI

<!-- 여기에 항목 추가 ([[B 도메인 - 병원·검색·공공데이터·AI]]) -->

## C 도메인 — 예약·스케줄러

<details>
<summary><b>자동 노쇼와 체크인·수동 노쇼가 경합해 예약 상태·이력·알림이 중복될 위험</b></summary>

- **증상**: 자동 노쇼 배치가 예약을 처리하는 순간 보호자 체크인 또는 병원 직원의 수동 노쇼 처리가 함께 실행되면, 마지막 요청이 상태를 덮어쓰거나 이력·알림이 중복 저장될 수 있다.
- **환경**: prod / Spring Scheduler / MySQL / 예약 상태 전이.
- **원인**: 후보 조회 시점의 `CONFIRMED` 상태만 믿고 나중에 무조건 상태를 변경하면, 조회와 UPDATE 사이에 다른 요청이 상태를 바꾼 경쟁 조건(TOCTOU)이 발생한다.
- **해결**: 상태 전이는 `WHERE id = :reservationId AND status = :expectedStatus` 조건부 UPDATE로만 성공하게 했다. 0건 갱신이면 다른 요청이 먼저 처리한 것이므로 건너뛴다. 상태 변경·예약 이력·알림 저장은 같은 트랜잭션으로 묶고, SSE 전송은 커밋 후 수행한다.
- **결과**: 자동 노쇼·체크인·수동 노쇼 중 먼저 성공한 한 경로만 최종 상태와 이력·알림을 남긴다.
- **관련**: `ReservationStatus`, 자동 노쇼 스케줄러, SA 예약 상태 머신.

```mermaid
sequenceDiagram
    participant S as 자동 노쇼 배치
    participant G as 보호자·병원 체크인
    participant DB as MySQL

    S->>DB: UPDATE ... WHERE status=CONFIRMED
    G->>DB: CHECKED_IN 상태 전이 요청
    alt 체크인이 먼저 성공
        DB-->>G: 1건 갱신
        DB-->>S: 0건 갱신
        Note over S: 상태를 덮어쓰지 않고 건너뜀
    else 자동 노쇼가 먼저 성공
        DB-->>S: 1건 갱신
        DB-->>G: 상태 전이 불가
    end
```

</details>

<details>
<summary><b>여러 서버에서 자동 노쇼 배치가 동시에 실행되어 같은 예약을 중복 처리할 위험</b></summary>

- **증상**: 다중 인스턴스 환경에서 같은 스케줄러가 동시에 실행되면 동일한 노쇼 후보를 여러 서버가 조회·처리해 DB 부하와 중복 처리 위험이 커진다.
- **환경**: prod / 다중 EC2 인스턴스 가능 환경 / MySQL / Spring Scheduler.
- **원인**: `@Scheduled`는 애플리케이션 인스턴스마다 독립 실행된다. 애플리케이션 코드만으로는 어느 인스턴스가 배치를 수행할지 조정할 수 없다.
- **해결**: 배치 시작 전 MySQL named lock(`GET_LOCK`)을 획득한 인스턴스만 실행하고, 락을 얻지 못한 인스턴스는 이번 주기를 스킵한다. 다만 named lock은 배치 실행 중복만 막으므로, 예약 행 상태 경쟁은 별도의 조건부 UPDATE로 2차 방어한다.
- **결과**: 인스턴스 단위 중복 실행과 사용자 요청 단위 상태 경합을 분리해 제어했다.
- **관련**: `ReservationNoShowLock`, `ReservationApprovalTimeoutLock`, SA 스케줄러 설계.

```mermaid
flowchart LR
    A[인스턴스 A: 스케줄러 실행] --> C{GET_LOCK 획득?}
    B[인스턴스 B: 스케줄러 실행] --> D{GET_LOCK 획득?}
    C -->|성공| E[후보 예약 배치 처리]
    D -->|실패| F[이번 주기 스킵]
    E --> G[예약별 조건부 UPDATE]
```

</details>

<details>
<summary><b>예약 취소 뒤 빈 슬롯과 기존 대기 보호자가 연결되지 않는 문제</b></summary>

- **증상**: 기존에는 예약 취소·거절·승인 타임아웃 이후 슬롯만 `OPEN`으로 반환됐다. 이미 같은 시간대를 기다리던 보호자는 새로고침을 반복해야 취소 자리를 알 수 있었다.
- **환경**: 예약 슬롯 / 보호자 대기 수요 / 알림.
- **원인**: 빈 슬롯 반환과 대기열이 독립돼 있어, 먼저 대기 의사를 표현한 보호자에게 예약 기회를 보장할 수 없었다.
- **해결**: `WAITING → OFFERED → ACCEPTED / REJECTED / EXPIRED / CANCELED` 대기열 상태 머신을 도입했다. 슬롯이 반환되면 FIFO 첫 대기자 한 명만 `OFFERED`로 전이하고, 최대 10분 동안 슬롯을 `RESERVED`로 유지한다. 수락하면 기존 예약을 되살리지 않고 새 `REQUESTED` 예약을 생성한다. 활성 대기자가 없을 때만 슬롯을 `OPEN`으로 반환한다.
- **결과**: 빈 슬롯을 FIFO 대기자에게 자동 연결하고, 보호자의 반복 조회 행동을 줄였다.
- **관련**: 이슈 #161, `RESERVATION_WAITLIST_OFFERED`, `ReservationWaitlistPromotionService`.

```mermaid
flowchart TD
    A[예약 취소·거절·승인 타임아웃] --> B{활성 WAITING 존재?}
    B -->|없음| C[슬롯 OPEN]
    B -->|있음| D[FIFO 첫 대기자 OFFERED]
    D --> E[슬롯 RESERVED 유지]
    D --> F[승급 알림 저장]
    F --> G{보호자 응답}
    G -->|수락| H[새 REQUESTED 예약 생성]
    G -->|거절·만료| B
```

</details>

<details>
<summary><b>대기열 수락·만료·등록·슬롯 반환이 경합해 예약 또는 슬롯 정합성이 깨질 위험</b></summary>

- **증상**: 수락과 만료·거절이 동시에 실행되면 새 `REQUESTED` 예약이 생긴 뒤 다른 트랜잭션이 슬롯을 `OPEN`으로 돌리거나 다음 대기자를 승급할 수 있다. 또 등록과 슬롯 반환이 엇갈리면 `OPEN` 슬롯에 `WAITING`만 남을 수 있다.
- **환경**: MySQL / JPA `@Version` / 대기열 만료 스케줄러 / 예약 취소 API.
- **원인**: 오래 조회한 `OFFERED` 엔티티가 수락 이후에도 flush될 수 있고, 대기열 INSERT와 슬롯 반환이 서로 다른 순간의 조회 결과를 기준으로 판단하면 고아 상태가 생긴다.
- **해결**: 수락은 `OFFERED AND expiresAt > now` 조건부 UPDATE가 성공할 때만 처리하고, `version = version + 1`을 함께 증가시킨다. 만료·거절 요청이 이전 엔티티를 들고 있으면 낙관적 락 충돌로 실패한다. 슬롯 반환은 승급을 먼저 시도하고, 활성 대기열이 없을 때만 `openIfNoActiveWaitlist()`로 `OPEN` 전이를 허용한다. 어느 결과도 성립하지 않으면 예외를 던져 앞선 예약 취소까지 롤백한다.
- **결과**: 수락·만료·거절 중 한 전이와 한 후속 처리만 성립하며, `OPEN` 슬롯에 활성 대기열이 고아로 남지 않는다.
- **검증**: 실제 MySQL 다중 스레드 테스트로 수락↔만료, 수락↔거절, 등록↔슬롯 반환 경합에서 정확히 한 결과만 성공하는지 확인했다.
- **관련**: `acceptIfActive()`, `openIfNoActiveWaitlist()`, `ReservationSlotReleaseService`, SA 동시성 설계.

```mermaid
sequenceDiagram
    participant A as 수락 요청
    participant B as 만료·거절 배치
    participant DB as MySQL

    A->>DB: OFFERED 조건부 UPDATE + version 증가
    DB-->>A: ACCEPTED 성공
    B->>DB: 이전 version 엔티티 flush
    DB-->>B: 낙관적 락 충돌
    Note over A,DB: 새 REQUESTED 예약 생성은 A만 수행
```

</details>

<details>
<summary><b>자동 노쇼의 시간 경계를 정확히 처리하고, 실패 한 건이 전체 배치를 멈추지 않게 하는 문제</b></summary>

- **증상**: 예약 시작 직후 바로 노쇼를 확정하면 실제 도착 확인 입력이 늦은 보호자를 잘못 처리할 수 있다. 또한 한 후보 처리 오류가 전체 배치를 중단하면 미처리 예약이 누적된다.
- **환경**: Spring Scheduler / MySQL / 서울 시간대 / 예약 이력·알림.
- **원인**: 자동화가 실제 내원 여부를 완벽히 판단할 수 없고, 전체 예약 스캔·무제한 처리·예외 전파는 성능과 운영 안정성을 해친다.
- **해결**: 예약 시각 +10분에 `CONFIRMED → NO_SHOW_PENDING`으로 전이하고, 추가 5분 동안 `CHECKED_IN` 복구를 허용한 뒤 `NO_SHOW`로 최종 확정한다. 후보만 인덱스 기반 `LIMIT` 조회하고, 예약별 트랜잭션 실패는 기록·재시도 대상으로 남긴 뒤 다음 후보 처리를 계속한다. 모든 시간 계산은 명시적 서울 시간대 기준으로 검증한다.
- **결과**: 도착 확인의 현실적 지연을 반영하면서 배치 처리량을 제한하고, 부분 실패가 전체 자동화를 멈추지 않게 했다.
- **관련**: `NO_SHOW_PENDING`, `ReservationNoShowScheduler`, `SEOUL_ZONE_ID`, 노쇼 후보 조회 인덱스.

</details>



## D 도메인 — 결제·알림·채팅

<details>
<summary><b>결제 승인 타임아웃 시 재시도로 인한 이중 청구 위험</b></summary>

- **증상**: PortOne 승인 요청이 타임아웃되면 재시도가 승인을 다시 전송해 동일 금액이 이중 청구될 수 있다.
- **환경**: prod / PortOne 청구.
- **원인**: 타임아웃을 실패로 간주해 재시도했으나, 타임아웃은 승인 결과가 미확정인 상태다. 첫 요청이 이미 승인됐을 수 있어 재시도 시 중복 승인이 된다.
- **해결**: 타임아웃 시 상태를 바꾸지 않고 `PENDING`으로 유지하고, 정산 스케줄러가 단건 조회로 확정한다. 재시도는 네트워크 오류 등 유효한 경우에만 수행하며, 소진 후에도 결과가 미확정이면 `OFFLINE_REQUIRED`로 전환하지 않고 `PENDING`을 유지한다.
- **관련**: SA §9-4 · 전체 분기는 [[State Transitions]]의 "결제 청구·실패·재청구 흐름" 플로우차트 참고

</details>

<details>
<summary><b>알림 유형 추가 후 기존 DB에서 해당 유형 INSERT 실패 (MySQL 1265)</b></summary>

- **증상**: `notifications.type`에 값을 추가해 배포하면 신규 DB에서는 정상이나 기존 DB에서만 해당 유형 INSERT가 `Data truncated for column 'type'`(MySQL 1265)로 실패한다.
- **환경**: prod(기존 스키마) / MySQL.
- **원인**: enum이 native ENUM 컬럼으로 생성돼 있고 `ddl-auto=update`는 기존 ENUM 정의를 확장하지 않는다. 추가한 값이 기존 DB의 허용 목록에 없어 해당 값 저장만 실패한다.
- **해결**: 컬럼을 `VARCHAR(40)`으로 전환했다(`@JdbcTypeCode(SqlTypes.VARCHAR)`). 기존 DB는 마이그레이션 러너가 한 번 전환하고, Hibernate가 함께 생성한 CHECK 제약도 제거한다(제거하지 않으면 값 추가 시 오류가 3819로 바뀔 뿐이다). 전환 후에는 유형 추가에 DDL이 필요 없다.
- **관련**: 이슈 #176, PR #199

</details>

<details>
<summary><b>비밀번호 재설정 후에도 STOMP 채팅이 이전 토큰으로 유지됨</b></summary>

- **증상**: 비밀번호를 재설정하면 HTTP API는 즉시 차단되지만, 기존에 연결된 채팅 WebSocket은 이전 Access Token으로 계속 송수신된다.
- **환경**: prod / STOMP `/ws/chat`.
- **원인**: `/ws/chat`은 HTTP Upgrade 단계가 permitAll이라 `JwtAuthenticationFilter`를 거치지 않는다. 무효화 검사가 HTTP 필터에만 있어 채팅 경로에는 적용되지 않았다.
- **해결**: `ChatChannelInterceptor`(CONNECT)와 `ChatSessionAuthenticationStore`(프레임별)에 동일한 무효화 검사를 적용해, 무효 토큰이면 이후 송신·구독·수신을 모두 차단한다.
- **관련**: 이슈 #181, SA §6-4·§9-12

```mermaid
sequenceDiagram
    participant U as 옛 세션(재설정 이전 토큰)
    participant H as HTTP API
    participant W as 채팅 /ws/chat (STOMP)
    Note over U,W: 피해자가 비밀번호 재설정
    U->>H: 옛 Access Token으로 요청
    H-->>U: 401 (JwtAuthenticationFilter가 무효화)
    U->>W: 옛 토큰으로 메시지 전송
    W-->>U: 수정 전 — 그대로 전달 (필터 미적용)
    Note over W: 수정 후 — 인터셉터가 프레임마다 무효화 검사
    U->>W: 옛 토큰으로 메시지 전송
    W-->>U: 차단
```

</details>

## 배포 / 인프라

<!-- 여기에 항목 추가 ([[System Architecture]]) — Docker·AWS·blue/green·ALB·모니터링 -->

---

## 관련 문서

- 검증 Level·판정값: `docs/testing/verification-guide.md`
- 반복 실수 기록: `docs/ai/agent-mistakes.md`
- 도메인별 상세: [[Domain Overview]], A~D 도메인 문서
