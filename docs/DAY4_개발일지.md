# DAY 4 개발일지 - React 19 통합 SPA 전환, 포털 모듈화 및 E2E 검증 (v1.0.0)

**날짜**: 2026년 11월 30일  
**목표**: 전체 13개 화면을 React 19 + Vite + TanStack Query 5 통합 SPA로 구축하고, 단일 JAR 번들링·코드 스플리팅·Playwright E2E 검증 및 아키텍처·ERD 문서화 완료

---

## 📋 오늘의 목표

1. `frontend/` React 19.3 + Vite 8.3 + React Router 7(`HashRouter`) + TanStack Query 5 SPA 구축
2. 학생 구매자/판매자 화면(중고거래 목록·상세·등록/수정, 학교 일정, 커뮤니티, 주변 가게, 거래·알림, 프로필, 마이페이지) 및 인증 화면 구현
3. 사장·매니저 센터(`pages/owner/`) 및 관리자 센터(`pages/admin/`) 탭 단위 모듈화
4. `ErrorBoundary`, `React.lazy`/`Suspense` 코드 스플리팅, CSRF 이중 헤더 자동 주입 적용
5. Playwright E2E 테스트 구축 및 README 시스템 아키텍처·DB ERD(Mermaid) 작성

---

## ✅ 완료 작업

### 1. React 19 통합 SPA 구축 및 단일 JAR 번들링 (`e90b328`, `a25c52d`)
- Gradle `frontendInstall` → `frontendBuild` → `processResources` 파이프라인을 구성해 Vite 빌드 산출물을 Spring Boot `static/react`에 자동 포함 (운영 시 별도 Node.js 서버 불필요)
- 도메인별 API 클라이언트 모듈화(`client.js`, `auth.js`, `products.js`, `trades.js`, `boards.js`, `shops.js`, `social.js`, `events.js`, `portal.js`) 및 `node:test` 기반 API 단위 테스트 작성
- **구매자·학생 핵심 화면 검증**:
  - `ProductList.jsx` / `ProductDetail.jsx`: 판매글 탐색·상세 조회, 24시간 타임 할인·끌어올리기, 직거래 예약 및 성공 시 `['products']`·`['product']`·`['trades']` TanStack Query 캐시 무효화
  - `CalendarPage.jsx`: 학교 공식 공지 일정과 학생 등록 행사를 병합 표시하고, `POST /api/campus/events` 등록 후 `eventsKey` 캐시 무효화 및 해당 날짜 포커스 이동
  - `TradesPage.jsx` / `CommunityPage.jsx` / `ShopsPage.jsx` / `ProfilePage.jsx` / `MyPage.jsx`: 거래 상태 관리·미읽음 알림 15초 폴링 배지·커뮤니티·주변 가게 연동

### 2. 포털 모듈화 및 안정성 강화 (`a25c52d`)
- 사장·매니저 센터 5개 탭 컴포넌트(`OwnerBasicLocationTab`, `OwnerCreateShopForm`, `OwnerHistoryTab`, `OwnerManagersTab`, `OwnerOpsTab`) 및 관리자 센터 5개 탭 컴포넌트(`AdminCategoriesTab`, `AdminHistoryTab`, `AdminOverviewTab`, `AdminSchoolsTab`, `AdminShopsTab`) 분리
- 최상위 `ErrorBoundary`와 라우트별 `React.lazy` 코드 스플리팅 적용
- Playwright E2E 테스트 스위트(`e2e/`) 5개 스펙 구축

### 3. 아키텍처 및 ERD 문서화 (`d8e983a`, `ecf8b33`)
- `README.md`에 Mermaid 기반 시스템 아키텍처 및 도메인별 ERD를 가로형(`LR`) 레이아웃으로 정리

---

## 🐛 주요 이슈 및 해결

### 이슈 1: 예약·등록 후 연관 화면의 TanStack Query 캐시 동기화
**문제**:
- 상품 상세에서 직거래 예약을 완료한 직후 거래내역(`/trades`)이나 목록(`/`)으로 이동할 때, 이전 캐시 데이터로 인해 상품 상태가 갱신되지 않는 불일치 가능성

**해결 과정**:
- `ProductDetail.jsx`의 `reserve` 뮤테이션 성공 콜백에서 `['products']`, `['product']`, `['trades']` 쿼리 키를 모두 `invalidateQueries`로 무효화한 뒤 `/trades`로 이동하도록 구현
- `CalendarPage.jsx` 역시 행사 등록 성공 시 `eventsKey`를 무효화하고 등록한 월·일로 즉시 이동하도록 처리

---

## 📝 코드 구조

```text
frontend/src/
├── App.jsx                 # 전역 세션, 네비게이션, 알림 배지, ErrorBoundary, React.lazy
├── api/                    # 도메인별 REST API 클라이언트 & client.test.js
├── components/             # ErrorBoundary, Feedback, ProductImage, EngagementBar
└── pages/
    ├── ProductList.jsx, ProductDetail.jsx, ProductForm.jsx
    ├── CalendarPage.jsx, CommunityPage.jsx, ShopsPage.jsx
    ├── TradesPage.jsx, ProfilePage.jsx, MyPage.jsx, LoginPage.jsx, SignupPage.jsx
    ├── owner/              # 사장·매니저 센터 5개 탭
    └── admin/              # 관리자 센터 5개 탭
```

---

## 💡 배운 점

1. **TanStack Query 캐시 무효화 설계**: 서버 상태(목록·상세·거래·알림·일정)를 분리 캐싱할 때 쓰기 작업의 영향 범위를 정확히 파악해 연관 쿼리 키를 함께 무효화해야 화면 일관성이 보장됨
2. **단일 아티팩트 배포의 장점**: Spring Boot + React 19를 Gradle 빌드 단계에서 통합해 CORS·세션 쿠키·배포 파이프라인 복잡도를 크게 낮출 수 있었음

---

## 📊 작업 통계

- **관련 커밋**: `e90b328`, `a25c52d`, `d8e983a`, `ecf8b33` (4건)
- **변경된 파일 수**: 203개 (커밋 합산)
- **코드 변경량**: +11,081줄 / -611줄

---

## 🎯 내일 계획

1. 캠퍼스 주변 가게 학생 리뷰 CRUD 구현
2. Gemini / OpenAI 기반 AI 리뷰 요약 및 DB 캐싱·로컬 폴백 분석기 구현
