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

<!-- 여기에 항목 추가 ([[C 도메인 - 예약·스케줄러]]) -->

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
