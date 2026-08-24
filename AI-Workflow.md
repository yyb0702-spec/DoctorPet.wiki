# AI 워크플로우
 
이 문서는 Claude Code, Codex 같은 AI Agent에게 DoctorPet 작업을 맡길 때 어떻게 요청해야 하는지 설명합니다.
 
AI는 "정답을 대신 쓰는 사람"이 아니라 "문서를 읽고, 현재 코드를 확인하고, 팀 규칙에 맞게 작업을 도와주는 인턴 개발자"처럼 다룹니다. 저장소의 `AGENTS.md`와 `docs/ai/`가 이 원칙을 실제로 강제하는 정본이고, 이 페이지는 그걸 어떻게 실전에서 쓰는지 보여주는 사용 안내서입니다.
 
## 1. 규칙 정본 지도 — 어디에 무엇이 있는지
 
세부 규칙은 아래 문서들이 정본이며, 같은 내용을 이 Wiki 페이지에 복제하지 않습니다(저장소의 `docs/ai/rule-source-map.md` 원칙).
 
| 확인할 것 | 문서 |
|---|---|
| 진입점 · 작업 순서 · STRICT 신호 | `AGENTS.md` |
| 이번 작업에서 읽을 문서(hot path) | `docs/ai/context-router.md` |
| 리뷰 판정 기준 | `docs/ai/review-gate.md` |
| 구현 경계 · 범위 제한 | `docs/ai/implementation-guardrails.md` |
| PR 전 완료 체크리스트 | `docs/ai/completion-checklist.md` |
| 반복 실수 기록 | `docs/ai/agent-mistakes.md` |
| AI 산출물 품질 기준(슬롭 패턴) | `docs/ai/remove-ai-slop.md` |
| 검증 Level · 판정값 | `docs/testing/verification-guide.md` |
 
## 2. 작업 흐름
 
```
AGENTS.md 확인
→ context-router.md에서 이번 작업의 hot path 선택 (docs/ 전체를 재귀적으로 읽지 않음)
→ hot path가 지정한 문서 3~5개만 읽기
→ 미확정 정책([결정 필요])이 나오면 구현하지 않고 질문 Issue로 분리
→ 구현 (implementation-guardrails 경계 준수)
→ 검증 (verification-guide, Level별 PASS/FAIL/PARTIAL/BLOCKED로 기록)
→ completion-checklist 확인
→ 커밋 · PR ([[Github Rules]])
→ 리뷰 (review-gate 기준)
```
 
## 3. 공통 사용 원칙
 
- AI가 제안한 코드는 팀원이 직접 설명할 수 있어야 합니다.
- 미확정 정책(SA 부록 A의 `[결정 필요]` 항목)은 AI가 임의로 확정하지 않습니다 — 질문 Issue로 분리합니다.
- `AGENTS.md`의 확정된 핵심 결정은 재논의하거나 우회 구현하지 않습니다. 예: 낙관적 락 대신 Redis 분산 락 도입, Caffeine 로컬 캐시 추가, 예약 상태에 결제 상태 통합.
- 실행하지 않은 검증을 완료라고 말하지 않습니다. 완료 근거로는 PASS만 인정합니다.
- Mock 테스트 PASS는 실제 MySQL·Redis·PortOne·LLM이 동작한다는 증거가 아닙니다 — 기록에서 구분합니다.
- 한 Issue에는 목표 하나만 둡니다. 범위 밖 파일 수정이나 요청받지 않은 리팩토링은 하지 않습니다.
## 4. 요청 유형별 프롬프트 예시
 
### 기능을 정리하고 싶을 때
 
```
docs/ai/context-router.md에서 [기능명]에 해당하는 hot path를 확인하고,
그 문서들을 읽어줘.
[기능명]의 요구사항, 상태 전이, API, 예외 케이스를 정리해줘.
추측한 내용은 확정하지 말고 확인 필요로 분리해줘.
```
 
### Issue를 만들고 싶을 때
 
```
docs/product/DoctorPet-PRD.md와 이슈 계획을 기준으로
[도메인명] 작업을 GitHub Issue 단위로 쪼개줘.
각 Issue에 구현 범위, 수용 기준, 검증 Level, 선행 작업을 넣어줘.
```
 
### 구현을 맡기고 싶을 때
 
```
AGENTS.md와 docs/ai/context-router.md에서 [작업명]의 hot path 문서를 먼저 읽어줘.
그 다음 현재 코드 구조를 확인하고 [Issue 번호]만 구현해줘.
STRICT 신호에 해당하면 동시성·통합 테스트(Level 3)까지 작성하고,
요청 범위를 벗어난 리팩토링은 하지 말고
검증 결과를 verification-guide 양식(Level·명령·결과·미검증 항목)으로 알려줘.
```
 
### 코드 리뷰를 맡기고 싶을 때
 
```
현재 변경사항을 docs/ai/review-gate.md 기준으로 리뷰해줘.
슬롯 이중 점유, 이중 청구, 상태 머신 위반, noShowCount 오집계,
Soft Delete 조회 누락, 인가 누락 순서로 우선 확인하고
문제 없으면 남은 위험만 말해줘.
```
 
## 5. 도메인별 AI 작업 기준
 
| 도메인 | 먼저 읽을 hot path(context-router.md) | AI에게 맡길 수 있는 작업 |
|---|---|---|
| A. 인증·회원·프로필·공통설정·배포 (윤영범) | "회원·인증·탈퇴", "반려동물 프로필", "배포·인프라" | 회원가입·로그인·토큰 재발급, 반려동물 프로필 CRUD, 무중단 배포·CI/CD |
| B. 병원·검색·공공데이터·AI (라예실) | "병원 검색·캐싱", "AI 상담", "공공데이터·슬롯 생성", "리뷰" | QueryDSL 검색 API, Redis 캐싱, `AiGateway` 구현, 공공데이터 배치, 병원 리뷰 |
| C. 예약·스케줄러 (박송이) | "예약 요청·승인·취소", "슬롯·동시성", "노쇼·스케줄러" | 예약 상태 머신, 낙관적 락, 노쇼·타임아웃·정산 스케줄러 |
| D. 결제·알림·채팅 (김준형) | "결제·오프라인 정산", "알림", "채팅" | 빌링키 결제, 실패 원인별 분기, 알림 SSE, 예약 채팅 |
 
## 6. AI 결과 검수 체크리스트
 
상세 기준은 `docs/ai/review-gate.md`가 정본이며, 리뷰 시 최소 아래를 확인합니다.
 
- 상태 머신(SA §5)에 없는 전이를 만들지 않았는가 (예: 폐기된 `PAYMENT_COMPLETED` 상태 재도입, 재청구 시 역방향 전이·새 상태값 추가)
- 활성 결제(`superseded_at IS NULL`)·활성 기본 결제수단 UNIQUE 불변식을 우회하지 않았는가
- 슬롯 이중 점유·결제 이중 청구를 막는 테스트가 있는가
- Soft Delete 조회(`deleted_at IS NULL`) 필터가 빠지지 않았는가
- 요청 body·query·path의 `memberId`·`hospitalId`를 그대로 신뢰하지 않는가 (`@AuthenticationPrincipal`로만 식별)
- AI 응답에 진단·처방·질환명 생성 경로를 허용하지 않고, disclaimer가 서버에서 주입되는가
- 외부 호출(PortOne·LLM)이 트랜잭션 안에 있지 않은가
- 실행하지 않은 테스트를 실행했다고 보고하지 않는가
## 7. 잘못된 요청 / 좋은 요청 예시
 
**잘못된 예**
 
```
결제 기능 다 만들어줘.
```
 
범위가 너무 커서 AI가 세부 설계를 임의로 정할 위험이 큽니다.
 
**좋은 예**
 
```
docs/ai/context-router.md의 "결제·오프라인 정산" hot path 문서를 먼저 읽고,
이슈 #42(빌링키 결제 실패 원인별 분기)만 구현해줘.
재시도 소진 시 OFFLINE_REQUIRED 전환과 이중 청구 방지 테스트를 Level 3로 작성해줘.
```
 
범위, 기준 문서, 구현 대상, 검증 기준이 명확합니다.