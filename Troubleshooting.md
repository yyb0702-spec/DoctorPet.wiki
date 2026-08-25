# 트러블슈팅

개발·빌드·배포·검증 중 실제로 겪은 문제와 해결 방법을 모읍니다. 다시 발생할 가능성이 있는 문제라면 아래 형식으로 기록합니다.

## 작성 규칙

- 재발 가능성이 있는 것만 적습니다. 일회성·개인 환경 한정 문제는 제외합니다.
- 원문 로그·에러 메시지를 근거로 원인을 확인한 뒤 적습니다.
- 클래스명·메서드명·명령어·에러 메시지는 원문 그대로 둡니다.
- 정본(SA·정책·github-rules)이 바뀌어야 하는 문제라면, 여기 적기 전에 정본부터 고치고 여기에는 링크만 남깁니다.
- 항목이 오래돼 더는 유효하지 않으면 지우지 말고 `(해소됨 — YYYY-MM-DD, 사유)`를 붙여 남깁니다.

## 항목 형식 (복사해서 사용)

```
### <한 줄 증상>

- **증상**: 무엇이 어떻게 실패하는가(에러 메시지 원문 포함).
- **환경**: OS / 프로파일(local·test·prod) / 관련 서비스(MySQL·Redis·PortOne·LLM 등).
- **원인**: 확인된 근본 원인(추측이면 "추정"이라고 표시).
- **해결**: 실제로 통한 조치. 명령어는 코드블록으로.
- **관련**: PR·이슈·정본 문서 링크.
```

---

## 공통 / 환경

<!-- 예시 항목 (형식 참고용) — 실제 항목으로 대체하거나 아래에 이어서 추가하세요.

### 로컬 bootRun이 게이트웨이 provider 미설정으로 부팅 실패

- **증상**: 로컬 `bootRun` 기동 시 `UnsatisfiedDependencyException`으로 컨텍스트 로딩 실패.
- **환경**: local 프로파일.
- **원인**: mail/ai/payment/image 게이트웨이 provider가 `application-local.yml`에 명시되지 않아 어떤 구현체도 등록되지 않음.
- **해결**: `application-local.yml`에 각 게이트웨이 provider를 Fake 등으로 명시.
- **관련**: (PR·이슈 링크)
-->

## A 도메인 — 인증·회원·프로필·공통설정·배포

<!-- 여기에 항목 추가 ([[A 도메인 - 인증·회원·프로필·공통설정·배포]]) -->

## B 도메인 — 병원·검색·공공데이터·AI

<!-- 여기에 항목 추가 ([[B 도메인 - 병원·검색·공공데이터·AI]]) -->

## C 도메인 — 예약·스케줄러

<!-- 여기에 항목 추가 ([[C 도메인 - 예약·스케줄러]]) -->

## D 도메인 — 결제·알림·채팅

### 결제 타임아웃에 무조건 재시도했다가 이중 청구 위험

- **증상**: PortOne 승인 요청이 타임아웃 나면 재시도 로직이 승인을 다시 보내, 같은 진료비가 두 번 청구될 수 있었다.
- **환경**: prod / PortOne 청구 경로.
- **원인**: 타임아웃은 "실패"가 아니라 "결과 미확정"인데 이를 실패로 보고 재시도했다. 첫 요청이 이미 승인됐으면 중복 승인이 된다.
- **해결**: 타임아웃이면 상태를 건드리지 않고 `PENDING`으로 둔다. 정산 스케줄러가 나중에 단건 조회로 `PAID`/`OFFLINE_REQUIRED`를 확정한다. 재시도가 유효한 원인(네트워크 등)만 제한 횟수 재시도하고, 소진 뒤에도 성공이 확인 안 되면 `OFFLINE_REQUIRED`로 넘기지 말고 `PENDING`을 유지한다.
- **관련**: SA §9-4, [[D 도메인 - 결제·알림·채팅]]

### 알림 유형을 추가하니 기존 DB에서만 그 유형 저장이 실패

- **증상**: `notifications.type`에 새 값을 추가한 뒤 신규 DB는 멀쩡한데 기존 배포 DB에서만 해당 유형 INSERT가 `Data truncated for column 'type'`(MySQL 1265)로 깨졌다.
- **환경**: prod(기존 스키마) / MySQL.
- **원인**: `@Enumerated(STRING)`이 Hibernate에서 native ENUM 컬럼으로 만들어져 있었고 `ddl-auto=update`는 기존 ENUM 정의를 넓혀주지 않는다. enum에 값만 추가하면 기존 DB의 허용 목록에는 그 값이 없어 저장만 실패한다.
- **해결**: 컬럼을 `VARCHAR(40)`으로 바꿨다(`@JdbcTypeCode(SqlTypes.VARCHAR)`). 기존 DB는 전용 러너가 한 번 전환하고, Hibernate가 같이 만든 CHECK 제약도 드롭한다(안 지우면 값 추가 시 오류가 3819로 이름만 바뀐다). 전환 후로는 유형 추가에 DDL이 필요 없다.
- **관련**: 이슈 #176, PR #199 / SA §4 notifications

### 비밀번호를 재설정해도 채팅은 옛 토큰으로 계속 연결됨

- **증상**: 계정 탈취 대응으로 비밀번호를 재설정하면 HTTP API는 막히는데, 이미 열려 있던 채팅 WebSocket은 재설정 이전 Access Token으로 계속 메시지를 주고받았다.
- **환경**: prod / STOMP `/ws/chat`.
- **원인**: `/ws/chat`은 HTTP Upgrade 단계에서 permitAll이라 `JwtAuthenticationFilter`를 타지 않는다. 재설정 무효화 검사가 HTTP 필터에만 있어 채팅 경로엔 걸리지 않았다.
- **해결**: `ChatChannelInterceptor`(CONNECT)와 `ChatSessionAuthenticationStore`(프레임마다 재검사)에 같은 무효화 검사(로그아웃·탈퇴·비밀번호 재설정 이전 발급)를 직접 넣어, 무효 토큰이면 이후 송신·구독·수신을 모두 끊었다.
- **관련**: 이슈 #181 / SA §6-4·§9-12

## 빌드 / 테스트 / CI

<!-- Gradle·JUnit·통합 테스트(실제 MySQL+Redis 필요)·CI 관련 항목 -->

## 배포 / 인프라

<!-- Docker·AWS·blue/green·ALB·모니터링 관련 항목 ([[System Architecture]]) -->

---

## 관련 문서

- 검증 Level·판정값: `docs/testing/verification-guide.md`
- 반복 실수 기록: `docs/ai/agent-mistakes.md`
- 도메인별 상세: [[Domain Overview]], A~D 도메인 문서
