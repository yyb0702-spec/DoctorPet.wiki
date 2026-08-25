# A 도메인 - 인증·회원·프로필·공통설정·배포 (윤영범)

인증·회원·반려동물 프로필·공통 설정과 배포(인프라) 인수인계 문서입니다. 정본은 `docs/architecture/DoctorPet-SA.md` §6·§8-1·§8-2, 배포는 `docs/architecture/DoctorPet-무중단배포.md`·`DoctorPet-ALB-수평확장.md`, 스키마는 [[ERD]]·[[ERD Spec Decisions]] #1·#2, 최신 근거는 `docs/enhancement/회원.md`입니다.

## 개요

회원 가입·로그인·토큰·탈퇴와 반려동물 프로필을 담당하고, 다른 도메인에는 인증 주체(`@AuthenticationPrincipal`)를 제공합니다. 또한 nginx·CI/CD·무중단 배포와 백엔드 공개 도메인(`api.doctorpet.click`) 등 배포 환경을 담당합니다.

## 왜 중요한가?

모든 도메인이 이 도메인의 인증 결과를 사용합니다. 요청의 `memberId`·`hospitalId`는 신뢰하지 않고 토큰에서만 신원을 확인합니다. 세션 무효화가 채팅 WebSocket 같은 경로에서 빠지면 계정 탈취 복구가 불완전해집니다. 배포는 서비스 중단 없이 나가야 하고, 배포 중 구버전/신버전이 섞여도 스키마가 깨지면 안 됩니다.

## 주요 책임

- 회원가입(email·password·nickname·phone), 로그인, 로그아웃, 토큰 재발급
- 이메일 인증(가입 필수), 비밀번호 재설정
- 내 정보 조회·프로필 수정(닉네임), 회원 탈퇴(Soft Delete + 익명화)
- 반려동물 프로필 CRUD(Soft Delete), 프로필 이미지 업로드(presigned URL)
- 공통 설정: `ApiResponse`, `GlobalExceptionHandler`, `CommonErrorCode`, JWT 필터·Principal
- 배포: GitHub Actions(SSH) 자동 배포·GHCR 이미지, Docker Compose blue/green(app-blue/app-green)·nginx 컷오버, `api.doctorpet.click` HTTPS(Let's Encrypt), ALB 수평확장(설계), Prometheus+Grafana 모니터링, 관리 포트(8081) 분리

## 주요 API

- `POST /api/auth/signup` · `/login` · `/reissue` · `/logout`
- `GET /api/auth/verify-email` · `POST /api/auth/verify-email/resend`
- `POST /api/auth/password-reset/request` · `/password-reset/confirm`
- `GET|PATCH|DELETE /api/members/me`
- `POST|GET /api/pets`, `GET|PATCH|DELETE /api/pets/{petId}`, `POST /api/pets/{petId}/image/upload-url`
- 운영: Actuator 헬스체크(`/healthz`), 관리 포트 8081(permitAll)

## 구현 시 참고

- **신원은 토큰에서만.** `JwtAuthenticationFilter`가 검증 후 `MemberPrincipal`을 세우고 Controller는 `@AuthenticationPrincipal`로 받는다. 요청 body/query/path의 `memberId`를 신뢰하지 않는다.
- **가입 필수 4종**: email·password·nickname·phone(국내 휴대폰 형식, 정규식은 두 하이픈 자리를 독립 허용하지 않는다). phone 컬럼은 NULL 허용(기존 회원 백필 없음).
- **이메일 인증 필수.** 인증 전 로그인 403(계정 존재 확인 뒤 체크해 존재 여부 비노출). 토큰은 Redis 24h·1회용, 키는 SHA-256 해시.
- **비밀번호 재설정 = 세션 전면 무효화.** 성공 시 로그인 잠금 초기화 + Refresh Token 삭제 + 이미 발급된 Access Token 무효화(발급 시각 비교, 밀리초 커스텀 클레임). 같은 검사를 STOMP 채팅에도 적용. 재설정 확인은 회원 행 `findByIdForUpdate()`로 로그인과 직렬화.
- **Refresh Token**: SHA-256 해시로 저장, 회전·재사용 감지 시 전체 세션 무효화. 재발급은 `refresh-lock` + `refresh-fence` 펜싱 토큰으로 직렬화(#100).
- **로그아웃**은 `at-blacklist:{jti}`로 토큰 단위 무효화(재로그인 새 토큰은 영향 없음).
- **로그인 잠금**: 5회 실패 시 30분(`failed_login_attempts`·`locked_until`), 시간 경과 자동 해제.
- **탈퇴**: Soft Delete + email 익명화 + phone null. 활성 예약·미수금 있으면 보류(409). 재가입은 활성 기준 이메일 검사로 허용.
- **반려동물 프로필**: Soft Delete, 예약에 이름·종 스냅샷 보존. 이미지는 발급→S3 직접 PUT→PATCH 확정 2단계, 저장 직전 스킴·호스트·petId 네임스페이스 검증(`INVALID_IMAGE_URL`).
- **배포·인프라 상세는 아래 "배포 상세" 절 참고.** 스키마 마이그레이션 안전장치만 여기 남긴다 — 일회성 백필·제약은 `schema_migrations` 마커 + MySQL `GET_LOCK`으로 최초 기동을 직렬화하고, 마커와 실제 스키마가 다르면 부팅을 실패시킨다(구버전/신버전 혼재 안전장치).

## 배포 상세

- **자동 배포(CD)**: GitHub Actions. `develop` 브랜치 push → CI 통과 → 이미지 빌드 → **GHCR** 푸시 → EC2에 **SSH 접속**해 자동 배포.
- **무중단 blue/green**: Docker Compose로 `app-blue`·`app-green` 두 색을 운영한다. 새 버전을 비활성 색에 띄운 뒤 **10초 간격 최대 18회(최대 3분) 헬스체크**를 통과해야 nginx가 트래픽을 그쪽으로 전환한다(실패 시 전환하지 않음). 리버스 프록시는 nginx.
- **도메인·HTTPS**: 백엔드 공개 도메인은 `https://api.doctorpet.click`. nginx가 HTTP(80)·구 포트(8080) 요청을 모두 HTTPS(443)로 리다이렉트하고, Let's Encrypt 인증서 + crontab 자동 갱신을 쓴다.
- **관리형 서비스 이관**: MySQL은 AWS RDS, 캐시는 AWS ElastiCache(**Valkey** — 비용 절감을 위해 Redis OSS 대신 선택). 둘 다 로컬 Docker 컨테이너에서 관리형 서비스로 이관 완료.
- **모니터링**: Prometheus+Grafana는 별도 compose 프로젝트(`docker-compose.monitoring.yml`)로 분리, 관리 포트 8081 분리.
- **프론트(Vercel)** — 확정: `api.doctorpet.click`이 백엔드 도메인. **확인 필요**: 프론트 커스텀 도메인(`doctorpet.click`) Vercel 등록·`VITE_API_BASE_URL` 전환 완료 여부는 문서상 미완료 체크가 남아 Vercel 설정에서 재확인 후 반영한다.

## 주의할 점

- 활성 회원 이메일 중복 가입(409) / 미인증 로그인(403) / 폐기 Refresh Token 재사용(전체 세션 무효화 401)
- 계정 탈취 복구 시나리오 — 재설정 후 공격자 잔존 세션·Access Token·채팅 연결 차단
- 재설정과 재로그인 동시 발생 시 세션 무효화 무력화(행 락으로 방지)
- 탈퇴 시 phone 미삭제·활성 예약/미수금 보유
- 임의 외부 URL·타 반려동물 오브젝트 URL을 프로필 이미지로 저장 시도
- 배포 중 구버전/신버전 혼재 시 스키마 불일치(마이그레이션 러너·트리거로 흡수)

## 검증 기준

- 재설정 후 이전 Access Token·Refresh Token·채팅 CONNECT 거부(실제 검증)
- 탈퇴 시 email 익명화 + phone null 동시 반영(Level 3 실제 MySQL)
- 재발급 펜싱 토큰 레이스에서 정상 세션 미삭제
- 프로필 이미지 URL 네임스페이스 위반 400, Soft Delete 후 예약 스냅샷 유지
- 무중단 배포: 비활성 색 헬스체크(10초×최대 18회) 통과 후에만 nginx 전환, 컷오버·롤백에서 요청 유실 없음
- 마이그레이션 러너 멱등·다중 인스턴스 직렬화, api.doctorpet.click HTTPS·자동 갱신 동작

## 도메인 세부 정책 결정

- **A #1**: 로그인 5회 실패 시 30분 잠금, 비밀번호 재설정 성공 시 즉시 잠금 해제(SA §4 members).

## 관련 문서

- 정책: [[Policies]] §1·§2 / API: [[API Contracts]] / Entity: [[ERD]], [[ERD Spec Decisions]] #1·#2
- 인증·인가 구조: [[System Architecture]] / 최신 근거: `docs/enhancement/회원.md`
- 배포: `docs/architecture/DoctorPet-무중단배포.md`, `DoctorPet-ALB-수평확장.md`
- SA: §6-1~§6-6, §8-1, §8-2, §9-11
