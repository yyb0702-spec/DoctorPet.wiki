# 깃허브 규칙
 
세부 근거는 `docs/collaboration/github-rules.md`(팀 합의 정본)를 따르며, 이 문서는 그 요약입니다. 코드 스타일 자체는 [[CodeConvention]]·[[Code Convention Examples]]를 참고합니다.
 
## 핵심 규칙 요약
 
- `main`에는 바로 병합하지 않습니다. `feature/도메인명` → `develop`으로 병합해 통합·검증하고, **배포 시점에만** `develop` → `main`을 반영합니다.
- 각 기능 작업은 `feature/도메인명` 브랜치에서 진행합니다.
- PR merge는 **2명 이상 승인** 시 가능하며, 승인 조건이 충족되면 **팀원 누구나** merge할 수 있습니다(특정 인물 고정 아님).
- PR 작성자는 본인 PR을 직접 merge하지 않습니다.
## 브랜치 구조
 
| 브랜치 | 역할 | 병합 대상 |
| --- | --- | --- |
| `main` | 배포 기준 브랜치. 배포 시점에만 `develop`을 병합받음 | — |
| `develop` | 기능 통합·검증 브랜치 | `main` (배포 시점) |
| `feature/도메인명` | 도메인별 기능 개발 | `develop` |
 
```
main
  develop
    ├── feature/member
    ├── feature/pet
    ├── feature/hospital
    ├── feature/search
    ├── feature/reservation
    ├── feature/payment
    ├── feature/ai
    ├── feature/notification
    └── feature/publicdata
```
 
### 작업 흐름
 
1. `develop`에서 `feature/도메인명` 브랜치를 딴다.
2. 기능 개발 후 `develop`으로 PR을 올린다.
3. 팀원이 코드 리뷰 후 2명 이상 승인되면, 팀원 누구나 merge한다.
4. 배포 시점에 `develop` → `main` PR을 별도로 올려 병합한다.
### 브랜치 네이밍
 
- 소문자와 슬래시(`/`)만 사용합니다.
- `feature/도메인명` 형식(예: `feature/member`, `feature/reservation`) — 기능명 접미사는 붙이지 않습니다.
- 도메인명은 패키지 구조(`member, pet, hospital, search, reservation, payment, ai, notification, publicdata`)를 그대로 따릅니다.
- **병렬 작업 예외**: 같은 도메인 이슈가 동시에 2명 이상에게 배정되면 전원이 각자 `feature/도메인명-작업키`를 만듭니다(예: `feature/reservation-cancel`, `feature/reservation-noshow`). 접미사 없는 `feature/도메인명`은 단독 작업일 때만 씁니다. 브랜치 생성 전 `git fetch`로 같은 도메인 브랜치가 원격에 이미 있는지 확인하고, 있으면 만든 사람과 협의합니다.
## 커밋 컨벤션
 
```
feat: 제목
 
세부 구현 사항: body 생략 가능
```
 
| 타입 | 설명 | 예시 |
| --- | --- | --- |
| `feat` | 새로운 기능 추가 | `feat: 로그인 페이지 구현` |
| `fix` | 버그 수정 | `fix: 비밀번호 유효성 검사 오류 수정` |
| `docs` | 문서 수정(README 등) | `docs: API 명세서 업데이트` |
| `style` | 코드 포맷팅, 세미콜론 누락 등(기능 변경 없음) | `style: 들여쓰기 정리` |
| `refactor` | 코드 리팩토링(기능 변경 없음) | `refactor: 유저 서비스 함수 분리` |
| `test` | 테스트 코드 추가·수정 | `test: 로그인 유닛 테스트 추가` |
| `chore` | 빌드 설정, 패키지 관리 등 기타 | `chore: eslint 설정 추가` |
| `remove` | 파일·코드 삭제 | `remove: 사용하지 않는 컴포넌트 삭제` |
| `build` | Gradle 의존성·빌드 설정 변경 | |
| `rename` | 파일·폴더 이동 또는 이름 변경 | |
 
제목 규칙: 한국어로 통일 · 50자 이내 · 마침표 없음 · 명령문/현재형(`추가한다` ❌ → `추가` ✅).
 
좋은 예시:
 
```
feat: 회원가입 이메일 인증 기능 추가
 
- 이메일 인증 코드 발송 API 연동
- 인증 코드 만료 시간 5분으로 설정
- 인증 완료 시 가입 처리 로직 구현
```
 
나쁜 예시: `수정함`, `ㅇㅇ`, `asdfasdf`, `고침`, `작업중`
 
## Pull Request 컨벤션
 
PR 제목 형식: `[타입] 작업 내용 요약` (예: `[feat] 예약 승인 API 구현`, `[fix] 결제 재시도 로직 오류 수정`)
 
PR 템플릿(`.github/pull_request_template.md`)에는 개요·작업 내용·Test·Docs·변경 유형·주요 검증 내용·[[AI Workflow]]가 참조하는 `검증 가이드` 양식(Level·명령·결과·미검증 항목)·AI 사용 내역 표·체크리스트·관련 이슈·비고를 담습니다.
 
### PR 제출 전 체크리스트
 
- 로컬 환경에서 정상 실행 확인
- 테스트 코드 실행 완료
- `./gradlew build` 성공 확인
- 불필요한 코드 및 주석 제거
- 충돌(Conflict) 여부 확인
- API 동작 테스트 완료
### PR 승인 규칙
 
- PR 작성자는 본인 PR을 직접 merge하지 않습니다.
- 2명 이상의 Approve를 받은 후 merge합니다.
- 리뷰 의견 반영 후 merge합니다.
- 승인 조건이 충족되면 팀원 누구나 merge할 수 있습니다(특정 인물 고정 아님).
## 코드 리뷰 규칙
 
- 리뷰 코멘트는 건설적으로 작성합니다(비난 금지).
- Approve 없이 본인이 직접 merge하지 않습니다.
- 하나의 PR은 하나의 기능 또는 하나의 버그 수정에 집중합니다.
## 관련 문서
 
- 코드 스타일·클래스 규약: [[CodeConvention]]
- 실제 코드 예시: [[Code Convention Examples]]
- AI에게 커밋·PR 작성을 맡길 때: [[AI Workflow]]