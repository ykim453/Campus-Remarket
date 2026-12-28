# API 문서

**캠퍼스 리마켓 (Campus ReMarket)**의 REST API 엔드포인트 상세 설명입니다.  
Spring Boot 4.0.2 기반의 단일 애플리케이션에서 React 19 SPA(`/react/index.html`)가 호출하는 `/api/*` 엔드포인트를 도메인별로 정리했습니다.

> **공통 인증 및 보안**
> - 세션 기반 인증(`Spring Security Session`)을 사용하며, 역할은 `STUDENT`, `OWNER`, `MANAGER`, `ADMIN`으로 구분됩니다.
> - 상태 변경 요청(`POST`, `PUT`, `DELETE`) 시 `GET /api/security/csrf` 또는 도메인별 세션 엔드포인트에서 발급받은 토큰을 `X-CSRF-Token` 헤더에 포함합니다.
> - 직거래 예약(`POST /api/trades`)은 `Idempotency-Key` 헤더를 통해 중복 요청을 방지합니다.

---

## 🔐 인증 및 계정 (Auth & Member)

### CSRF 토큰 발급
- **GET** `/api/security/csrf`
- **Response**: `{ headerName, parameterName, token }`

### 현재 로그인 세션 조회
- **GET** `/api/session`
- **Response**: `{ authenticated: boolean, member?: { id, name, role, schoolName, ... } }`

### 가입 가능 학교 목록 조회
- **GET** `/api/members/schools`
- **Response**: `[{ id, name, campusCode, emailDomain, ... }]`

### 대학 이메일 인증 코드 발송 / 검증
- **POST** `/api/members/email/code` — 대학 이메일로 6자리 인증 코드 발송
- **POST** `/api/members/email/verify` — 발송된 인증 코드 검증

### 회원가입 (학생 / 사장)
- **POST** `/api/members/signup` — 학생 회원가입
- **POST** `/api/members/signup/owner` — 사장 회원가입 (`application/json` 또는 `multipart/form-data`)

### 로그인 / 로그아웃
- **POST** `/api/members/login` — 역할별 로그인 (세션 생성)
- **POST** `/api/members/logout` — 세션 종료

### 내 계정 정보 조회·수정·탈퇴
- **GET** `/api/members/me` — 내 계정 상세 조회
- **PUT** `/api/members/me` — 내 계정 정보 수정
- **PUT** `/api/members/me/name` — 이름 변경
- **PUT** `/api/members/me/status` — 학적 상태 변경 (`ENROLLED` / `GRADUATED`)
- **POST** `/api/members/me/withdraw` — 회원 탈퇴

### 매니저 계정 관리 (사장 전용)
- **GET** `/api/members/managers` — 내 가게 매니저 목록 조회
- **POST** `/api/members/managers` — 매니저 계정 생성
- **DELETE** `/api/members/managers/{id}` — 매니저 계정 삭제

### 계정 복구 및 비밀번호 재설정
- **GET** `/api/account/status` — 계정 복구·이메일 인증 상태 확인
- **POST** `/api/account/code` — 계정 복구용 인증 코드 발송
- **POST** `/api/account/verify` — 인증 코드 검증
- **POST** `/api/account/password` — 비밀번호 재설정

### 관리자 회원 목록 조회
- **GET** `/api/members/admin/list` — 전체 회원 목록 조회 (`ADMIN` 전용)

---

## 👤 프로필 (Profiles)

### 내 거래 프로필 조회
- **GET** `/api/profiles/me`
- **Response**: `{ member, temperature, sales, reviews, ... }`

### 판매자 프로필 조회
- **GET** `/api/products/{id}/seller-profile`
- **Response**: 해당 판매글 작성자의 거래 프로필 및 매너온도

---

## 🛒 중고거래 상품 및 사진 (Products & Photos)

> 같은 학교 범위(`CampusScope`) 내에서만 조회·거래할 수 있으며, 등록·수정 시 `ContentModerationService`를 통해 비속어·불법 품목을 자동 필터링합니다.

### 상품 목록 조회
- **GET** `/api/products`
- **Response**: `[{ selno, name, category, oprice, currentPrice, discount, endtime, status, location, photo1, freetimeBookingEnabled, sellerName, sellerTemperature, ... }]`

### 상품 상세 조회
- **GET** `/api/products/{id}`
- **Response**: 단일 `SalesDto` 객체

### 상품 등록 / 수정 / 삭제
- **POST** `/api/products` — 판매글 등록 (`X-CSRF-Token` 필요)
- **PUT** `/api/products/{id}` — 본인 판매글 수정 (사진 교체 시 커밋 후 미참조 사진 정리)
- **DELETE** `/api/products/{id}` — 본인 판매글 삭제 (진행 중 예약·거래 완료 글은 보호, 취소 이력만 남은 글은 연관 FK 역순 정리 후 삭제)

### 타임 할인 및 끌어올리기
- **POST** `/api/products/{id}/discount` — 24시간 타임 할인 시작 (`Body: { rate: 1~99 }`)
- **POST** `/api/products/{id}/discount-end` — 타임 할인 조기 종료
- **POST** `/api/products/{id}/bump` — 목록 상단 끌어올리기 (24시간 쿨다운)

### 상품 사진 업로드 및 조회
- **POST** `/api/products/photos` — `multipart/form-data` (`photo` 파일, 10MB 미만, `jpg/png/webp/gif`)
- **GET** `/api/products/photo/{name}` — 업로드된 상품 사진 바이너리 조회

---

## 🕒 공강 시간표 및 매칭 (FreeTime)

### 내 공강 시간표 조회 / 저장
- **GET** `/api/freetime/me` — 내 공강 슬롯(`월~금`, `09~17시`) 및 연속 구간 요약 조회
- **PUT** `/api/freetime/me` — 내 공강 시간표 저장 (`Body: { slots: [{ dayOfWeek, hourSlot }] }`)

### 공강 매칭 조회
- **GET** `/api/freetime/matches/products` — 내 공강과 겹치는 판매중 상품 ID 및 겹치는 구간 목록 조회
- **GET** `/api/freetime/matches/products/{saleId}` — 특정 상품 판매자와 겹치는 공강 구간 및 원클릭 예약용 `nextMeetingTime` 제안 조회

---

## 🤝 직거래 예약 · 매너온도 · 후기 (Trades & Reviews)

### 내 거래 목록 조회
- **GET** `/api/trades`
- **Response**: 내가 구매자 또는 판매자인 `TradeDto` 배열

### 직거래 예약 생성
- **POST** `/api/trades`
- **Headers**: `X-CSRF-Token`, `Idempotency-Key`
- **Body**: `{ selno, meetingPlace, meetingTime }`
- **Response**: `{ orderId, selno, status, agreedPrice, meetingPlace, meetingTime, ... }`
- **동작**: 동일 구매자가 동일 `Idempotency-Key`와 동일 내용으로 재시도하면 기존 예약을 반환하며, 다른 내용으로 재시도 시 `409 Conflict`를 반환합니다.

### 약속 변경 · 거래 완료 · 예약 취소
- **PUT** `/api/trades/{id}/meeting` — 약속 장소·시간 변경
- **POST** `/api/trades/{id}/complete` — 대면 거래 완료 처리
- **POST** `/api/trades/{id}/cancel` — 예약 취소 및 판매글 `판매중` 상태 복구

### 매너온도 평가
- **GET** `/api/trades/{id}/rating` — 해당 거래의 매너 평가 가능 여부 및 상태 조회
- **POST** `/api/trades/{id}/rating` — 상대방 매너 평가 제출 (`Body: { feedback }`)

### 거래 후기
- **POST** `/api/reviews` — 거래 완료 건에 대한 별점·후기 작성
- **GET** `/api/reviews/user/{userId}` — 특정 사용자의 받은 거래 후기 목록 조회

---

## 🏪 주변 가게 및 AI 리뷰 요약 (Shops & AI Reviews)

### 캠퍼스 주변 가게 목록 및 사진
- **GET** `/api/shops` — 현재 캠퍼스의 승인된 가게 목록, 실시간 영업상태, 리뷰 요약 조회
- **GET** `/api/shops/photo/{name}` — 가게 사진 조회

### 가게 리뷰 및 AI 요약
- **GET** `/api/shops/{shopId}/reviews` — 가게 리뷰 목록 + 캐시된 AI 요약(`GEMINI` / `OPENAI` / `FALLBACK`) 조회
- **POST** `/api/shops/{shopId}/reviews` — 학생 리뷰 등록/수정 (`Body: { rating, tags, content }`)
- **DELETE** `/api/shops/{shopId}/reviews/{reviewId}` — 본인 리뷰 삭제
- **POST** `/api/shops/{shopId}/reviews/summary/refresh` — AI 리뷰 요약 수동 재생성

---

## 💬 커뮤니티 게시판 (Boards)

### 게시글 CRUD
- **GET** `/api/boards?categoryId=...` — 같은 학교 게시글 목록 조회 (카테고리 필터 선택)
- **GET** `/api/boards/session` — 게시판 쓰기용 CSRF 토큰 조회
- **GET** `/api/boards/{id}` — 게시글 상세 조회
- **POST** `/api/boards` — 게시글 작성 (`Body: { categoryId, title, content }`)
- **PUT** `/api/boards/{id}` — 본인 게시글 수정
- **DELETE** `/api/boards/{id}` — 본인 게시글 삭제

### 댓글 CRUD
- **GET** `/api/boards/{id}/comments` — 게시글 댓글 목록 조회
- **POST** `/api/boards/{id}/comments` — 댓글 작성 (`Body: { content }`)
- **DELETE** `/api/boards/{id}/comments/{commentId}` — 본인 댓글 삭제

---

## 📅 학교 일정 및 캠퍼스 카탈로그 (Campus & Location)

### 학교 일정 달력
- **GET** `/api/campus/events` — 로그인 학생 소속 학교의 학생 등록 행사 목록 및 `csrfToken` 조회
- **POST** `/api/campus/events` — 학생 행사 등록 (`Body: { title, start, category, location, audience }`)

### 캠퍼스 메타 정보 및 위치 검색
- **GET** `/api/campus` — 현재 캠퍼스 이름·코드 등 기본 정보 조회
- **GET** `/api/business-categories` — 공개 업종 카테고리 목록 조회
- **GET** `/api/school-images/{name}` — 학교 이미지 조회
- **GET** `/api/location/search` — 주소/좌표 검색
- **PUT** `/api/owner/shop/location` — 사장님 가게 좌표·주소 저장 (`version` 낙관적 락)

---

## ❤️ 좋아요 · 북마크 및 🔔 알림 (Engagement & Notifications)

### 통합 좋아요 · 북마크 (`SALE` / `POST` / `SHOP` / `COMMENT`)
- **GET** `/api/engagement/state?targets=...` — 대상별 좋아요·북마크 상태 및 카운트 일괄 조회
- **GET** `/api/engagement/session` — 반응 토글용 CSRF 토큰 조회
- **PUT** `/api/engagement/{type}/{id}/{kind}` — 좋아요(`LIKE`)/북마크(`BOOKMARK`) 설정 (`Body: { active: boolean }`)
- **GET** `/api/engagement/likes` — 내가 좋아요한 항목 목록
- **GET** `/api/engagement/bookmarks` — 내가 북마크한 항목 목록

### 예약 알림 (Outbox)
- **GET** `/api/notifications` — 내 알림 목록 조회
- **GET** `/api/notifications/settings` — 알림 채널 설정 조회 (`SMS` / `EMAIL` / `KAKAO`)
- **PUT** `/api/notifications/settings` — 알림 채널 설정 변경
- **POST** `/api/notifications/{id}/read` — 알림 읽음 처리
- **POST** `/api/notifications/{id}/retry` — 실패한 외부 알림 발송 재시도

---

## 🏢 사장 · 매니저 포털 (Owner Portal)

- **GET** `/api/owner/dashboard` — 내 가게 정보, 운영 상태, CSRF 토큰 조회
- **GET** `/api/owner/shop/history` — 가게 정보 변경 감사 이력 조회
- **POST** `/api/owner/shop` — 가게 신규 등록
- **PUT** `/api/owner/shop` — 가게 기본 정보 수정 (`version` 낙관적 락)
- **PUT** `/api/owner/shop/operations` — 영업시간·학생 혜택 등 운영 정보 수정
- **PUT** `/api/owner/shop/status` — 실시간 영업상태 변경 (`Body: { status, version }`)

---

## 🛠 관리자 포털 (Admin Portal)

- **GET** `/api/admin/dashboard` — 학교·가게·회원(ADMIN 제외 집계)·거래 현황 조회
- **GET** `/api/admin/history` — 관리자 심사·처리 이력 조회
- **PUT** `/api/admin/shops/{id}/approval` — 가게 공개 승인/반려 (`Body: { approved, version, note }`)
- **PUT** `/api/admin/shops/{id}/owner` — 가게 소유 사장 배정 (`Body: { ownerId, version, note }`)
- **GET / POST / PUT / DELETE** `/api/admin/catalog/schools` (`/{id}`) — 학교 카탈로그 관리
- **GET / POST / PUT / DELETE** `/api/admin/catalog/categories` (`/{id}`) — 업종 카탈로그 관리
- **POST** `/api/admin/catalog/images` — 학교 이미지 업로드

---

## 🩺 헬스체크 · 연동 · 호환 페이지

- **GET** `/api/health` — 애플리케이션 및 DB 연결 상태 헬스체크 (`200 OK: { "database": "UP", "status": "UP" }`)
- **GET** `/api/integrations/config` — 클라이언트 외부 지도 연동 설정 조회
- **레거시 Thymeleaf 호환 경로**: `/sales/*`, `/board/*`, `/trades/*`, `/shops/*`, `/owner/`, `/admin/`, `/account.html`
