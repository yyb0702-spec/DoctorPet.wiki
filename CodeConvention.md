# 코드 컨벤션
 
세부 근거는 `docs/architecture/DoctorPet-코드컨벤션.md`가 정본이며, 이 문서는 그 요약입니다. 실제 코드 예시는 [[Code Convention Examples]]를 함께 확인합니다.
 
## 패키지 구조
 
- 패키지는 도메인 기준으로 분리합니다.
- 공통 설정·응답·예외·보안·외부 연동 추상화는 `global` 패키지에 둡니다.
- 도메인 내부는 역할별 패키지(controller/service/repository/entity/dto/exception)로 분리합니다.
```
global/
 ├─ config/
 ├─ exception/
 ├─ response/
 ├─ security/
 └─ gateway/        (외부 연동 추상화: PaymentGateway, AiGateway, PublicDataGateway)
domain/
 ├─ member/
 ├─ pet/
 ├─ hospital/
 ├─ search/
 ├─ reservation/
 │   ├─ controller/
 │   ├─ service/
 │   ├─ repository/
 │   ├─ entity/
 │   ├─ dto/
 │   │   ├─ request/
 │   │   └─ response/
 │   └─ exception/
 ├─ payment/
 ├─ ai/
 ├─ notification/
 └─ publicdata/
```
 
## 클래스 네이밍 규칙
 
| 클래스 | 규칙 |
| --- | --- |
| Controller | `XxxController` |
| Service | `XxxService` |
| ApplicationService(여러 도메인 조합) | `XxxApplicationService` |
| Repository | `XxxRepository` |
| Entity | `Xxx` |
| Request DTO | `XxxRequest` |
| Response DTO | `XxxResponse` |
| ErrorCode | `XxxErrorCode` |
| Exception | `XxxException` |
 
## Controller 규칙
 
- 요청/응답만 담당하고, 비즈니스 로직은 Service에 위임합니다.
- Entity를 직접 반환하지 않고 Request/Response DTO를 사용합니다.
- API 응답은 공통 `ApiResponse` 형식을 사용합니다.
- 사용자 식별은 요청 body가 아니라 `@AuthenticationPrincipal`로만 합니다 — 요청의 `memberId`·`hospitalId`는 신뢰하지 않습니다.
- 생성은 `201`, 조회·수정은 `200`, 본문 없는 응답은 `204`.
## Service 규칙
 
- 비즈니스 로직을 담당합니다.
- 여러 도메인의 흐름 조합은 별도 `XxxApplicationService`(Facade)로 분리합니다.
- 트랜잭션은 필요한 범위에서만 사용합니다. 조회 전용은 `@Transactional(readOnly = true)`.
- 외부 시스템 호출(PortOne·LLM·공공데이터)은 트랜잭션 안에 두지 않습니다.
- Entity 상태 변경은 setter보다 도메인 메서드를 사용합니다.
## Entity 규칙
 
- `@Setter` 사용을 지양합니다.
- Entity 필드에 `final`을 사용하지 않습니다(JPA 기본 생성자·더티체킹과 충돌).
- JPA 기본 생성자는 `protected`로 설정합니다.
- 객체 생성은 정적 팩토리 메서드를 권장합니다. 생성 의도가 명확하면 `create()`, `of()`, `from()`(또는 도메인 의미에 맞는 이름)을 사용합니다.
- 상태 변경은 의미 있는 메서드로 처리하고, 비즈니스 규칙은 Entity 내부에서 최대한 관리합니다.
- 불변성은 `final`이 아니라 setter 미제공 + private 생성자로 확보합니다.
## Lombok 사용 규칙
 
| 어노테이션 | 규칙 |
| --- | --- |
| `@Getter` | 사용 |
| `@Setter` | Entity 사용 지양 |
| `@NoArgsConstructor(access = AccessLevel.PROTECTED)` | Entity JPA 기본 생성자 |
| `@RequiredArgsConstructor` | Service·Controller의 생성자 주입에 사용 (Entity에는 사용하지 않음) |
| `@Builder` | 필요한 경우 사용 |
| `@Data` | 사용 지양 |
| `@AllArgsConstructor` | 사용 지양 |
 
## DTO 규칙
 
- Request DTO와 Response DTO를 분리합니다.
- Entity를 직접 반환하지 않고, Entity → Response DTO 변환은 `from()`을 사용합니다.
- 필요하면 Record 타입을 사용합니다.
- Request DTO에는 `memberId`·`hospitalId`를 두지 않습니다(인증 주체에서 획득).
## Exception 규칙
 
- 공통 예외는 `global.exception` 패키지, 도메인 예외는 각 도메인 `exception` 패키지에서 관리합니다.
- 예외는 `ServiceException(ErrorCode)`로 던지고 `GlobalExceptionHandler`가 일괄 처리합니다.
## ErrorCode 규칙
 
- 모든 ErrorCode enum은 공통 `ErrorCode` 인터페이스를 구현합니다(`HttpStatus`, `code`, `message`).
- 에러 코드는 `{DOMAIN}_{3자리 숫자}` 형식입니다.
- 도메인별 에러 코드는 각 도메인에서만 관리하고, 하나의 글로벌 enum에 모든 도메인 예외를 모으지 않습니다.
- 공통/기술적 예외(Validation 실패, 인증 실패, 서버 오류)는 `CommonErrorCode`, 도메인/비즈니스 예외(예약 없음, 결제 상태 오류, 슬롯 점유됨)는 `{Domain}ErrorCode`로 분리합니다.
## Validation 규칙
 
- Request DTO에서 `@Valid`로 처리합니다.
- Validation 실패 응답은 공통 예외 처리에서 관리합니다.
- 금액·권한·상태 전이처럼 비즈니스 판단이 필요한 검증은 Service·Entity에서 합니다.
## Response 규칙
 
- 공통 응답 포맷(`ApiResponse<T>{ code, message, data }`)을 사용합니다.
- 성공/실패 응답 구조를 통일합니다. 실패 시 `data`는 `null`입니다.
## API 규칙
 
- RESTful API 스타일을 지향하고, URL은 복수형을 사용합니다.
- 상태 변경은 HTTP Method 의미에 맞게 사용합니다.
- 일반 사용자 API는 `/api/**`, 병원 스태프 운영 API는 `/api/hospital/**`로 둡니다. 경로 상세는 [[API Contracts]] 참조.
- 권한은 URL만으로 신뢰하지 않고, 인증 주체·소속 병원 일치를 서버에서 재검증합니다.
## 테스트 규칙
 
- 핵심 비즈니스 로직은 테스트 작성을 권장하고, given/when/then 패턴을 사용합니다.
- 테스트 이름은 동작을 서술합니다.
- 동시성(필수 과제)은 `ExecutorService` + `CountDownLatch` 다중 스레드 시나리오로 "동시 요청 시 1건만 성립"을 검증합니다. 검증 Level·판정 기준은 [[AI Workflow]]가 참조하는 `docs/testing/verification-guide.md`를 따릅니다.
## 관련 문서
 
- 실제 코드 예시: [[Code Convention Examples]]
- Git 브랜치·커밋·PR 규칙: [[Convention]]
- API 경로·권한: [[API Contracts]]
- AI에게 구현을 맡길 때 지키는 경계: [[AI Workflow]]