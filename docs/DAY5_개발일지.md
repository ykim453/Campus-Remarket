# DAY 5 개발일지 - 주변 가게 리뷰 및 AI 분석·요약 시스템 구축

**날짜**: 2026년 12월 02일  
**목표**: 캠퍼스 주변 가게 학생 리뷰 CRUD와 Gemini/OpenAI 기반 AI 리뷰 요약(DB 캐싱 + 로컬 규칙 폴백) 구현

---

## 📋 오늘의 목표

1. `shop_reviews` 및 `shop_review_summaries` 데이터베이스 테이블 설계 및 MyBatis Mapper 구현
2. 가게 리뷰 조회·등록·수정·삭제 및 요약 갱신 REST API 구현 (`ShopReviewApiController`)
3. Gemini / OpenAI LLM 연동 분석기 및 API 키 미설정 시 로컬 규칙 기반 폴백 분석기(`ShopReviewAiAnalyzer`) 구현
4. React 프론트엔드 `ShopReviewSection.jsx` 컴포넌트 및 주변 가게/사장님 포털 연동
5. `ShopReviewAiTests` 통합 테스트 및 초기 리뷰 시드 데이터(`CampusShopReviewSeed`) 작성

---

## ✅ 완료 작업

### 1. 가게 리뷰 및 AI 요약 백엔드 구축 (`b26d5ca`)
- `schema.sql`에 `shop_reviews`, `shop_review_summaries` 테이블 추가 및 `ShopReviewMapper.xml`, `ShopReviewDao`, `ShopReviewService` 구현
- `ShopReviewApiController` 엔드포인트 추가:
  - `GET /api/shops/{shopId}/reviews`
  - `POST /api/shops/{shopId}/reviews`
  - `DELETE /api/shops/{shopId}/reviews/{reviewId}`
  - `POST /api/shops/{shopId}/reviews/summary/refresh`
- `ShopReviewAiAnalyzer`: `GEMINI_API_KEY` / `OPENAI_API_KEY` 설정 시 외부 LLM으로 학생 리뷰를 요약하고, 미설정·오류 시 로컬 규칙 기반 분석기(`FALLBACK`)로 자동 전환

### 2. 프론트엔드 리뷰 UI 및 캐싱 연동
- `frontend/src/components/ShopReviewSection.jsx` 구현 (별점, 태그, 리뷰 작성/수정/삭제, AI 요약 카드, 수동 요약 갱신 버튼)
- `ShopsPage.jsx`와 `OwnerPortalPage.jsx`에 평균 별점·리뷰 수·AI 요약 표시 연동
- `ShopReviewAiTests` 및 `CampusShopReviewSeed` 추가

---

## 🐛 주요 이슈 및 해결

### 이슈 1: 외부 AI API 키가 없는 로컬·시연 환경에서의 기능 단절 방지
**문제**:
- 평가·로컬 시연 환경에 `GEMINI_API_KEY`나 `OPENAI_API_KEY`가 설정되지 않으면 AI 요약 영역이 빈 화면이나 오류로 깨질 수 있음

**해결 과정**:
- `ShopReviewAiAnalyzer`에 프로바이더 폴백 체인(`GEMINI` → `OPENAI` → `FALLBACK`)을 구현하고, 요약 결과를 `shop_review_summaries` 테이블에 캐싱(`stale` 플래그 기반 갱신)해 불필요한 외부 호출도 최소화

---

## 📝 코드 구조

```text
src/main/java/com/campus/remarket/shop/
├── controller/ShopReviewApiController.java
├── dao/ShopReviewDao.java
├── dto/ShopReviewDto.java, ShopReviewSummaryDto.java, ShopRatingStatDto.java
└── service/ShopReviewService.java, ShopReviewAiAnalyzer.java

frontend/src/components/
└── ShopReviewSection.jsx
```

---

## 💡 배운 점

1. **AI 기능의 우아한 저하(Graceful Degradation)**: 외부 LLM API에 강하게 결합하지 않고 DB 캐싱과 로컬 폴백을 두어 어떤 환경에서도 서비스가 안정적으로 동작하도록 설계하는 방법 습득

---

## 📊 작업 통계

- **관련 커밋**: `b26d5ca` (`feat: 가게 리뷰 및 AI 분석·요약 기능 추가 (Gemini/OpenAI + DB 캐싱 + 폴백) 및 README 아키텍처·ERD 갱신`)
- **변경된 파일 수**: 25개
- **코드 변경량**: +2,208줄 / -82줄

---

## 🎯 내일 계획

1. 공강 시간 매칭 & 원클릭 직거래 예약 기능 구현
2. 상품 사진 업로드(10MB 미만) 및 커밋 후 고아 파일 정리 배치 구현
3. 가게 리뷰 AI 요약 DB 동시성 패치 및 예약 취소 판매글 삭제 정책 개선
