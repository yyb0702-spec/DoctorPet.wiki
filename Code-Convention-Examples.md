# 코드 컨벤션 예시
 
[[CodeConvention]]을 실제 코드로 이해하기 위한 예시입니다.
 
## Controller 예시
 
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
 
## Service 예시
 
```java
reservation.confirm();
payment.markPaid();
```
 
## Entity 예시
 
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
 
## DTO 예시
 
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
 
## Exception 예시
 
```java
throw new ServiceException(ReservationErrorCode.RESERVATION_NOT_FOUND);
```
 
## ErrorCode 인터페이스 예시
 
```java
package com.doctorpet.global.exception;
 
import org.springframework.http.HttpStatus;
 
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
 
## CommonErrorCode 예시 (공통·기술적 예외)
 
```java
package com.doctorpet.global.exception;
 
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
 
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
 
## DomainErrorCode 예시
 
```java
package com.doctorpet.domain.payment.exception;
 
import com.doctorpet.global.exception.ErrorCode;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
 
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
 
> 필드명은 인터페이스 게터(`getHttpStatus`)에 맞춰 세 enum 모두 `httpStatus` / `code` / `message`로 통일합니다.
 
## ServiceException 예시
 
```java
package com.doctorpet.global.exception;
 
import lombok.Getter;
 
@Getter
public class ServiceException extends RuntimeException {
 
    private final ErrorCode errorCode;
 
    public ServiceException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}
```
 
## GlobalExceptionHandler 예시
 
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
 
## 사용 예시
 
```java
throw new ServiceException(PaymentErrorCode.PAYMENT_NOT_FOUND);
```
 
```java
throw new ServiceException(CommonErrorCode.INTERNAL_SERVER_ERROR);
```
 
## Validation 예시
 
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
 
## Response 예시
 
```java
package com.doctorpet.global.response;
 
import com.doctorpet.global.exception.ErrorCode;
 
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
{
  "code": "SUCCESS",
  "message": "요청이 처리되었습니다.",
  "data": {}
}
```
 
```json
{
  "code": "SLOT_002",
  "message": "이미 예약된 시간대입니다.",
  "data": null
}
```
 
## API 예시
 
```
GET   /api/hospitals
GET   /api/reservations
POST  /api/reservations
PATCH /api/reservations/{reservationId}/cancel
PATCH /api/hospital/reservations/{reservationId}/approve
POST  /api/hospital/reservations/{reservationId}/payments
```
 
## 테스트 예시
 
```java
@Test
void 동일_슬롯에_동시_예약하면_1건만_성립한다() throws InterruptedException {
    // given
    int threadCount = 100;
    ExecutorService executor = Executors.newFixedThreadPool(32);
    CountDownLatch latch = new CountDownLatch(threadCount);
    AtomicInteger success = new AtomicInteger();
    AtomicInteger failure = new AtomicInteger();
 
    // when
    for (int i = 0; i < threadCount; i++) {
        long memberId = i + 1L;
        executor.submit(() -> {
            try {
                reservationService.request(memberId, request);
                success.incrementAndGet();
            } catch (ServiceException e) {
                failure.incrementAndGet();
            } finally {
                latch.countDown();
            }
        });
    }
    latch.await();
    executor.shutdown();
 
    // then
    assertThat(success.get()).isEqualTo(1);
    assertThat(failure.get()).isEqualTo(threadCount - 1);
}
```