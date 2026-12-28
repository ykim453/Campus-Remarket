# DAY 8 개발일지 - Render + TiDB 클라우드 배포 및 비속어·불법 품목 필터링

**날짜**: 2026년 12월 17일 ~ 12월 18일  
**목표**: Render Free Tier + TiDB Cloud Serverless 상시 배포 구성, 시연 가게 4색 상태 배지 동기화, 발표 피드백 기반 전 도메인 비속어·불법 품목 자동 필터링 구현

---

## 📋 오늘의 목표

1. `render.yaml` Blueprint 및 `application-render.properties`(512MB RAM JVM 튜닝, TiDB TLS·HikariCP 설정) 구성
2. `GET /api/health` 헬스체크 엔드포인트 및 `RenderTidbConfigTests` 작성
3. 비배포용 대용량 발표 바이너리 정리 및 인하대 시연 가게 4색 영업상태 배지 동기화
4. 발표 피드백 반영: `ContentModerationService` 전 도메인 비속어·불법 거래금지 품목 필터링 구현 및 차후 고도화 설계 정리

---

## ✅ 완료 작업

### 1. Render + TiDB Cloud Serverless 상시 배포 구축 (`db386b9`, `b77975f`, `e3ad8c0`)
- 저장소 루트 `render.yaml` 및 `src/main/resources/application-render.properties` 추가 (`SPRING_PROFILES_ACTIVE=hosted,render`)
- `HealthController` (`GET /api/health`) 구현: DB 연결 상태를 검증해 `{"database":"UP","status":"UP"}` 반환
- `docs/Render-TiDB-배포.md` 배포 가이드 작성 및 `RenderTidbConfigTests` 검증 완료
- 실서비스 배포 URL 개통: `https://campus-remarket-t6vk.onrender.com`
- 저장소 경량화를 위해 비배포용 발표 바이너리 파일 정리 (`e3ad8c0`)

### 2. 인하대 시연 가게 4색 상태 배지 멱등 동기화 (`7079923`)
- 인하대 시연 가게 4곳(`멘지`, `양귀푸마라탕`, `고수찜닭`, `이태리부대찌개`)의 영업 상태(`휴무` / `영업종료` / `혼잡` / `영업중`) 배지가 앱 시작 시 멱등적으로 정렬되도록 보완

### 3. 발표 피드백 반영 — 비속어·불법 품목 자동 필터링 (`5cc76ce`)
- `ContentModerationService` 구현 및 전 도메인 연동:
  - 판매글(`SalesService`), 커뮤니티 게시글·댓글(`BoardService`), 학교 일정(`CampusEventService`), 가게 리뷰(`ShopReviewService`), 거래 후기(`TradeReviewService`)
- 공백·특수문자 우회 입력 정규화 검사 및 `시발점`·`전자공학` 등 정상 캠퍼스 어휘 오탐 방지
- 담배·주류, 의약품·마약류, 위조품, 무기류, 개인정보·학사부정(대리시험·과제대행 등) 거래금지 품목 등록 시 `HTTP 400` 즉시 차단
- `ContentModerationTests` 통합 테스트 추가 및 5가지 중장기 고도화 로드맵 문서화

---

## 🐛 주요 이슈 및 해결

### 이슈 1: 무료 티어(Render 512MB RAM) + TiDB Serverless 유휴 연결 관리
**문제**:
- 제한된 메모리(512MB)와 클라우드 서버리스 DB 유휴 타임아웃 환경에서 기본 JVM·커넥션 풀 설정으로는 OOM이나 끊긴 커넥션 오류가 발생할 수 있음

**해결 과정**:
- `application-render.properties`와 `Dockerfile`에서 Render 512MB 환경에 맞춘 JVM 힙 설정과 HikariCP 유휴 커넥션/TLS 옵션을 분리 구성하고, `HealthController`(`/api/health`)로 DB 상태를 상시 점검하도록 구축

---

## 📝 코드 구조

```text
├── render.yaml                                        # Render Blueprint
├── docs/Render-TiDB-배포.md                           # Render + TiDB 배포 가이드
└── src/main/
    ├── java/com/campus/remarket/shared/
    │   ├── controller/HealthController.java           # /api/health
    │   └── service/ContentModerationService.java      # 비속어·불법 품목 필터링
    └── resources/application-render.properties        # Render + TiDB 프로파일
```

---

## 💡 배운 점

1. **운영 환경 맞춤형 튜닝**: 로컬에서 잘 도는 애플리케이션도 클라우드 무료 티어(512MB 메모리, TLS, 유휴 슬립)에 올릴 때는 프로파일 분리와 헬스체크 설계가 필수적임을 확인
2. **피드백 기반 빠른 개선**: 발표 심사 피드백 중 즉시 적용 가능한 신뢰·안전 필터(`ContentModerationService`)를 코드와 테스트로 바로 반영하며 완성도를 끌어올림

---

## 📊 작업 통계

- **관련 커밋**: `db386b9`, `6b334ec`, `b77975f`, `e3ad8c0`, `7079923`, `5cc76ce` (6건)
- **변경된 파일 수**: 46개 (커밋 합산)
- **코드 변경량**: +1,525줄 / -2,717줄

---

## 🎯 향후 고도화 계획

1. 학기 단위(6개월) 학교 이메일 재인증 및 학적 상태 확장(`ON_LEAVE`, `TRANSFERRED`, `WITHDRAWN`)
2. 신고 누적 자동 블라인드 + 외부 이미지 유해성 검사 API 이중 검증
3. 첫 공강 거래·후기 작성 연계 주변 가게 제휴 쿠폰 발급
4. `school` 도메인의 `organization` 일반화를 통한 지역·어린이집 등 폐쇄형 신뢰 커뮤니티 확장
