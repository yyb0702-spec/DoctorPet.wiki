# 컨벤션
 
Git 컨벤션 + 코드 컨벤션(DoctorPet 코드 컨벤션 v1.0) 통합본 · 최종 개정: 2026-07-22
 
---
 
## 1. Git 브랜치 전략
 
- `main`에는 바로 병합하지 않는다. `feature/도메인명` → `develop`으로 병합해 통합·검증하고, **배포 시점에만** `develop` → `main`을 반영한다.
- 각 기능 작업은 `feature/도메인명` 브랜치에서 진행한다.
- PR merge는 **2명 이상 승인** 시 가능하며, 승인 조건이 충족되면 **팀원 누구나** merge 할 수 있다.
- PR 작성자는 본인 PR을 직접 merge하지 않는다.
### 브랜치 구조
 
| 브랜치 | 역할 | 병합 대상 |
|---|---|---|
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
3. 2명 이상 승인되면 팀원 누구나 merge 한다.
4. 배포 시점에 `develop` → `main` PR을 별도로 올려 병합한다.
### 브랜치 네이밍
 
- 소문자와 슬래시(`/`)만 사용, `feature/도메인명` 형식(기능명 접미사 없음)
- 도메인명은 패키지 구조를 그대로 따른다.
---
 
## 2. 커밋 컨벤션
 
```
feat: 제목
세부 구현 사항: body 생략 가능
```
 
| 타입 | 설명 | 예시 |
|---|---|---|
| `feat` | 새로운 기능 추가 | `feat: 로그인 페이지 구현` |
| `fix` | 버그 수정 | `fix: 비밀번호 유효성 검사 오류 수정` |
| `docs` | 문서 수정 | `docs: API 명세서 업데이트` |
| `style` | 포맷팅(기능 변경 없음) | `style: 들여쓰기 정리` |
| `refactor` | 리팩토링(기능 변경 없음) | `refactor: 유저 서비스 함수 분리` |
| `test` | 테스트 추가·수정 | `test: 로그인 유닛 테스트 추가` |
| `chore` | 빌드·패키지 관리 등 | `chore: eslint 설정 추가` |
| `remove` | 파일·코드 삭제 | `remove: 사용하지 않는 컴포넌트 삭제` |
| `build` | Gradle 의존성·빌드 설정 변경 | |
| `rename` | 파일·폴더 이동/이름 변경 | |
 
**제목 규칙**: 한국어 통일 · 50자 이내 · 마침표 없음 · 명령문/현재형
 
---
 
## 3. Pull Request 컨벤션
 
**제목 형식**: `[타입] 작업 내용 요약` (예: `[feat] 예약 승인 API 구현`)
 
**PR 제출 전 체크리스트**
- [ ] 로컬 환경에서 정상 실행 확인
- [ ] 테스트 코드 실행 완료
- [ ] `./gradlew build` 성공 확인
- [ ] 불필요한 코드 및 주석 제거
- [ ] 충돌(Conflict) 여부 확인
- [ ] API 동작 테스트 완료
**승인 규칙**
- PR 작성자는 본인 PR을 직접 merge하지 않는다.
- 2명 이상의 Approve를 받은 후 merge한다.
- 리뷰 의견 반영 후 merge하며, 승인 조건 충족 시 팀원 누구나 merge할 수 있다.
---
 
## 4. 코드 리뷰 규칙
 
- 리뷰 코멘트는 건설적으로 작성한다(비난 금지).
- Approve 없이 본인이 직접 merge하지 않는다.
- 하나의 PR은 하나의 기능 또는 하나의 버그 수정에 집중한다.
---
 
## 5. 패키지 구조
 
- 패키지는 도메인 기준으로 분리한다.
- 공통 설정/응답/예외는 `global` 패키지에 둔다.
- 도메인 내부는 역할별 패키지로 분리한다.
```
global/
 ├─ config/
 ├─ exception/
 ├─ response/
 ├─ security/
 └─ gateway/        (외부 연동 추상화: PaymentGateway, AiGateway, PublicDataGateway)
 
domain/
 ├─ reservation/
 │   ├─ controller/
 │   ├─ service/
 │   ├─ repository/
 │   ├─ entity/
 │   ├─ dto/
 │   │   ├─ request/
 │   │   └─ response/
 │   └─ exception/
 │
 ├─ member/
 ├─ pet/
 ├─ hospital/
 ├─ search/
 ├─ payment/
 ├─ ai/
 ├─ notification/
 └─ publicdata/
```
 
---
 
## 6. 클래스 네이밍 규칙
 
| 클래스 | 규칙 |
|---|---|
| Controller | `XxxController` |
| Service | `XxxService` |
| ApplicationService(여러 도메인 조합) | `XxxApplicationService` |
| Repository | `XxxRepository` |
| Entity | `Xxx` |
| Request DTO | `XxxRequest` |
| Response DTO | `XxxResponse` |
| ErrorCode | `XxxErrorCode` |
| Exception | `XxxException` |
 
---
 
## 7. Controller 규칙
 
- 요청/응답만 담당, 비즈니스 로직은 Service에 위임한다.
- Entity를 직접 반환하지 않고 Request/Response DTO를 사용한다.
- API 응답은 공통 Response 형식을 사용한다.
- 사용자 식별은 `@AuthenticationPrincipal`로만 한다(요청 body의 memberId·hospitalId는 신뢰하지 않음).
- 생성은 `201`, 조회·수정은 `200`, 본문 없는 응답은 `204`.
```java
@RestController
@RequestMapping("/api/reservations")
@RequiredArgsConstructor
public class ReservationController {
    private final ReservationService reservationService;
 
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ApiResponse<ReservationResponse> createReservation(
            @AuthenticationPrincipal MemberPrincipal principal,
            @Valid @RequestBody ReservationCreateRequest request
    ) {
        return ApiResponse.success(
                reservationService.request(principal.memberId(), request)
        );
    }
}
```
 
---
 
## 8. Service 규칙
 
- 비즈니스 로직을 담당한다.
- 여러 도메인의 흐름 조합은 별도 `ApplicationService`(Facade)로 분리한다.
- 트랜잭션은 필요한 범위에서만 사용, 조회 전용은 `@Transactional(readOnly = true)`.
- 외부 시스템 호출(PortOne·LLM·공공데이터)은 트랜잭션 안에 두지 않는다.
- Entity 상태 변경은 setter보다 도메인 메서드를 사용한다.
```java
reservation.confirm();
payment.markPaid();
```
 
---
 
## 9. Entity 규칙
 
- `@Setter` 사용을 지양한다.
- Entity 필드에 `final`을 사용하지 않는다(JPA 기본 생성자·더티체킹과 충돌).
- JPA 기본 생성자는 `protected`로 설정한다.
- 객체 생성은 정적 팩토리 메서드(`create()`, `of()`, `from()`, 도메인 의미에 맞는 이름)를 권장한다.
- 상태 변경은 의미 있는 메서드로 처리하며, 비즈니스 규칙을 Entity 내부에서 최대한 관리한다.
- 불변성은 `final`이 아니라 **setter 미제공 + private 생성자**로 확보한다.
```java
@Entity
@Table(name = "reservations")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Reservation {
 
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
 
    private Long memberId;
    private Long petId;
    private Long hospitalId;
    private Long slotId;
    private Long paymentMethodId;
 
    // 프로필 삭제(Soft Delete) 대비 이력 보존 스냅샷
    private String petNameSnapshot;
    private String petSpeciesSnapshot;
 
    @Enumerated(EnumType.STRING)
    private ReservationStatus status;
 
    private LocalDateTime requestedAt;
    private LocalDateTime confirmedAt;
    private LocalDateTime canceledAt;
 
    private Reservation(
            Long memberId, Long petId, Long hospitalId, Long slotId,
            Long paymentMethodId, String petNameSnapshot, String petSpeciesSnapshot
    ) {
        this.memberId = memberId;
        this.petId = petId;
        this.hospitalId = hospitalId;
        this.slotId = slotId;
        this.paymentMethodId = paymentMethodId;
        this.petNameSnapshot = petNameSnapshot;
        this.petSpeciesSnapshot = petSpeciesSnapshot;
        this.status = ReservationStatus.REQUESTED;
        this.requestedAt = LocalDateTime.now();
    }
 
    /** 예약 요청 생성 (프로필·빌링키·리드타임 검증은 Service에서 선행) */
    public static Reservation request(
            Long memberId, Long petId, Long hospitalId, Long slotId,
            Long paymentMethodId, String petNameSnapshot, String petSpeciesSnapshot
    ) {
        return new Reservation(
                memberId, petId, hospitalId, slotId,
                paymentMethodId, petNameSnapshot, petSpeciesSnapshot
        );
    }
 
    /** 병원 승인 */
    public void confirm() {
        if (status != ReservationStatus.REQUESTED) {
            throw new ServiceException(ReservationErrorCode.INVALID_STATUS);
        }
        this.status = ReservationStatus.CONFIRMED;
        this.confirmedAt = LocalDateTime.now();
    }
 
    /** 사용자 취소 (예약 2시간 전까지, 시각 검증은 Service에서 수행) */
    public void cancel(LocalDateTime now) {
        if (status != ReservationStatus.REQUESTED && status != ReservationStatus.CONFIRMED) {
            throw new ServiceException(ReservationErrorCode.INVALID_STATUS);
        }
        this.status = ReservationStatus.CANCELED;
        this.canceledAt = now;
    }
 
    public boolean isOwnedBy(Long memberId) {
        return this.memberId.equals(memberId);
    }
}
```
 
---
 
## 10. Lombok 사용 규칙
 
| 어노테이션 | 규칙 |
|---|---|
| `@Getter` | 사용 |
| `@Setter` | Entity 사용 지양 |
| `@NoArgsConstructor(access = AccessLevel.PROTECTED)` | Entity JPA 기본 생성자 |
| `@RequiredArgsConstructor` | Service·Controller 생성자 주입(Entity에는 사용하지 않음) |
| `@Builder` | 필요한 경우 사용 |
| `@Data` | 사용 지양 |
| `@AllArgsConstructor` | 사용 지양 |
 
> Entity 생성 제한은 명시적 `private` 생성자 + 정적 팩토리로 강제한다.
 
---
 
## 11. DTO 규칙
 
- Request DTO와 Response DTO를 분리한다.
- Entity를 직접 반환하지 않고, Entity → Response DTO 변환은 `from()`을 사용한다.
- 필요 시 Record 타입을 사용한다.
- Request DTO에는 `memberId`·`hospitalId`를 두지 않는다(인증 주체에서 획득).
```java
public record ReservationResponse(
        Long reservationId,
        Long hospitalId,
        ReservationStatus status
) {
    public static ReservationResponse from(Reservation reservation) {
        return new ReservationResponse(
                reservation.getId(),
                reservation.getHospitalId(),
                reservation.getStatus()
        );
    }
}
```
 
---
 
## 12. Exception / ErrorCode 규칙
 
- 공통 예외는 `global.exception`, 도메인 예외는 각 도메인 `exception` 패키지에서 관리한다.
- ErrorCode 기반 예외 처리를 사용하며, `ServiceException(ErrorCode)`로 던지고 `GlobalExceptionHandler`가 일괄 처리한다.
- 모든 ErrorCode enum은 공통 `ErrorCode` 인터페이스를 구현하고 `httpStatus`/`code`/`message`를 가진다.
- 코드값은 `{DOMAIN}_{3자리 숫자}` 형식. 도메인별 ErrorCode는 각 도메인에서만 관리하며, 하나의 글로벌 enum에 모으지 않는다.
```
global/
 └─ exception/
      ├─ ErrorCode.java            (인터페이스)
      ├─ CommonErrorCode.java      (공통·기술적 예외 enum)
      ├─ ServiceException.java
      └─ GlobalExceptionHandler.java
 
domain/
 ├─ reservation/exception/ReservationErrorCode.java
 ├─ payment/exception/PaymentErrorCode.java
 └─ hospital/exception/HospitalErrorCode.java
```
 
```java
public interface ErrorCode {
    HttpStatus getHttpStatus();
    String getCode();
    String getMessage();
 
    /** 프론트 파싱용 정수 상태값 (예: 200, 400, 404) */
    default int getStatus() {
        return getHttpStatus().value();
    }
}
```
 
```java
@Getter
@RequiredArgsConstructor
public enum CommonErrorCode implements ErrorCode {
    VALIDATION_FAILED(HttpStatus.BAD_REQUEST, "COMMON_001", "입력값이 올바르지 않습니다."),
    UNAUTHORIZED(HttpStatus.UNAUTHORIZED, "COMMON_002", "로그인이 필요합니다."),
    FORBIDDEN(HttpStatus.FORBIDDEN, "COMMON_003", "접근 권한이 없습니다."),
    NOT_FOUND(HttpStatus.NOT_FOUND, "COMMON_004", "요청한 리소스를 찾을 수 없습니다."),
    INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "COMMON_005", "서버 내부 오류가 발생했습니다.");
 
    private final HttpStatus httpStatus;
    private final String code;
    private final String message;
}
```
 
```java
@Getter
@RequiredArgsConstructor
public enum PaymentErrorCode implements ErrorCode {
    PAYMENT_NOT_FOUND(HttpStatus.NOT_FOUND, "PAYMENT_001", "결제 정보를 찾을 수 없습니다."),
    ALREADY_PAID(HttpStatus.CONFLICT, "PAYMENT_002", "이미 결제된 건입니다."),
    DUPLICATE_PAYMENT(HttpStatus.CONFLICT, "PAYMENT_003", "중복 결제 요청입니다."),
    INVALID_AMOUNT(HttpStatus.BAD_REQUEST, "PAYMENT_004", "청구 금액이 올바르지 않습니다."),
    OFFLINE_PRECONDITION_FAILED(HttpStatus.CONFLICT, "PAYMENT_005", "오프라인 정산 대상 상태가 아닙니다.");
 
    private final HttpStatus httpStatus;
    private final String code;
    private final String message;
}
```
 
```java
@Getter
public class ServiceException extends RuntimeException {
    private final ErrorCode errorCode;
 
    public ServiceException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}
```
 
```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {
 
    @ExceptionHandler(ServiceException.class)
    public ResponseEntity<ApiResponse<Void>> handleServiceException(ServiceException e) {
        ErrorCode errorCode = e.getErrorCode();
        return ResponseEntity.status(errorCode.getHttpStatus())
                .body(ApiResponse.error(errorCode));
    }
 
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse<Void>> handleValidation(MethodArgumentNotValidException e) {
        return ResponseEntity.status(CommonErrorCode.VALIDATION_FAILED.getHttpStatus())
                .body(ApiResponse.error(CommonErrorCode.VALIDATION_FAILED));
    }
 
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleUnexpected(Exception e) {
        log.error("처리되지 않은 예외", e);
        return ResponseEntity.status(CommonErrorCode.INTERNAL_SERVER_ERROR.getHttpStatus())
                .body(ApiResponse.error(CommonErrorCode.INTERNAL_SERVER_ERROR));
    }
}
```
 
**에러 코드 작성 기준**
 
| 구분 | 위치 | 예시 |
|---|---|---|
| 공통/기술적 예외 | `CommonErrorCode` | Validation 실패, 인증 실패, 서버 오류 |
| 도메인/비즈니스 예외 | `{Domain}ErrorCode` | 예약 없음, 결제 상태 오류, 슬롯 점유됨 |
 
```java
throw new ServiceException(PaymentErrorCode.PAYMENT_NOT_FOUND);
throw new ServiceException(CommonErrorCode.INTERNAL_SERVER_ERROR);
```
 
---
 
## 13. Validation 규칙
 
- Request DTO에서 `@Valid`로 처리한다.
- Validation 실패 응답은 공통 예외 처리에서 관리한다.
- 금액·권한·상태 전이처럼 비즈니스 판단이 필요한 검증은 Service·Entity에서 한다.
```java
public record ReservationCreateRequest(
        @NotNull(message = "반려동물을 선택해주세요.")
        Long petId,
        @NotNull(message = "예약 슬롯을 선택해주세요.")
        Long slotId,
        @NotNull(message = "결제수단을 선택해주세요.")
        Long paymentMethodId
) { }
```
 
---
 
## 14. Response 규칙
 
- 공통 응답 포맷을 사용하고, 성공/실패 응답 구조를 통일한다. 실패 시 `data`는 `null`.
```java
public record ApiResponse<T>(
        String code,
        String message,
        T data
) {
    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>("SUCCESS", "요청이 처리되었습니다.", data);
    }
 
    public static ApiResponse<Void> success() {
        return new ApiResponse<>("SUCCESS", "요청이 처리되었습니다.", null);
    }
 
    public static ApiResponse<Void> error(ErrorCode errorCode) {
        return new ApiResponse<>(errorCode.getCode(), errorCode.getMessage(), null);
    }
}
```
 
```json
{ "code": "SUCCESS", "message": "요청이 처리되었습니다.", "data": {} }
```
```json
{ "code": "SLOT_002", "message": "이미 예약된 시간대입니다.", "data": null }
```
 
---
 
## 15. API 규칙
 
- RESTful 스타일 지향, URL은 복수형 사용.
- 상태 변경은 HTTP Method 의미에 맞게 사용.
- 일반 사용자 API는 `/api/**`, 병원 스태프 운영 API는 `/api/hospital/**`.
- 권한은 URL만으로 신뢰하지 않고, 인증 주체·소속 병원 일치를 서버에서 재검증한다.
```
GET   /api/hospitals
GET   /api/reservations
POST  /api/reservations
PATCH /api/reservations/{reservationId}/cancel
PATCH /api/hospital/reservations/{reservationId}/approve
POST  /api/hospital/reservations/{reservationId}/payments
```
 
---
 
## 16. 테스트 규칙
 
- 핵심 비즈니스 로직은 테스트 작성을 권장한다.
- 테스트 코드는 given / when / then 패턴을 사용한다.
- 테스트 이름은 동작을 서술한다.
- **동시성(필수 과제)**은 다중 스레드 시나리오(`ExecutorService` + `CountDownLatch`)로 "동시 요청 시 1건만 성립"을 검증한다.
```java
@Test
void 동일_슬롯에_동시_예약_요청시_한_건만_성립한다() throws InterruptedException {
    int threadCount = 10;
    ExecutorService executorService = Executors.newFixedThreadPool(threadCount);
    CountDownLatch latch = new CountDownLatch(threadCount);
    AtomicInteger successCount = new AtomicInteger();
    AtomicInteger failCount = new AtomicInteger();
 
    for (int i = 0; i < threadCount; i++) {
        executorService.submit(() -> {
            try {
                reservationService.request(memberId, request);
                successCount.incrementAndGet();
            } catch (ServiceException e) {
                failCount.incrementAndGet();
            } finally {
                latch.countDown();
            }
        });
    }
 
    latch.await();
 
    assertThat(successCount.get()).isEqualTo(1);
    assertThat(failCount.get()).isEqualTo(threadCount - 1);
}
```