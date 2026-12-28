# 🏫 Campus ReMarket (캠퍼스 리마켓)

4인 팀이 **핵심 거래 구축 → 공강 매칭·다중 포털 고도화 → 클라우드 운영·안전 필터링 완성**까지 단계적으로 발전시켜온 **대학 캠퍼스 생활 통합 플랫폼**입니다.<br/>
대학 이메일 인증과 학교 범위(`CampusScope`) 격리를 기반으로,<br/>
**공강 시간 매칭 직거래 · 24시간 타임 할인 · 학교 일정 · 커뮤니티 · 주변 가게(AI 리뷰 요약) · 사장/관리자 포털**을<br/>
**Java 25 · Spring Boot 4 · MyBatis · MySQL/TiDB · React 19 단일 통합 앱**으로 구축했습니다.

[![실서비스 데모](https://img.shields.io/badge/Live%20Demo-Render%20%2B%20TiDB-1A5646?style=for-the-badge&logo=render&logoColor=white)](https://campus-remarket-t6vk.onrender.com)
[![API 문서](https://img.shields.io/badge/API%20문서-REST%20API-4285F4?style=for-the-badge&logo=swagger&logoColor=white)](./docs/API.md)
[![개발일지](https://img.shields.io/badge/개발일지-DAY%201~8-000000?style=for-the-badge&logo=markdown&logoColor=white)](./docs/개발일지%20요약.md)
[![트러블슈팅](https://img.shields.io/badge/트러블슈팅-핵심%20사례-EA4335?style=for-the-badge&logo=git&logoColor=white)](./docs/트러블슈팅.md)

> *(원본 4인 팀 저장소 [`eorha456/Campus-Remarket`](https://github.com/eorha456/Campus-Remarket)의 포크 저장소로, 팀 전체 아키텍처와 본인 담당 구현·검증 내용을 포트폴리오 형식으로 정리했습니다.)*

---

## 🎬 핵심 기능 시연

### 1) 공강 시간표 매칭 & 교내 직거래 예약
![공강 시간표 매칭 및 직거래 예약 시연](./docs/gifs/01-freetime-trade.gif)

### 2) 주변가게('가게온') AI 리뷰 요약
![주변가게 AI 리뷰 요약 시연](./docs/gifs/02-shops-ai-review.gif)

### 3) 사장님 · 관리자 통합 포털
![사장님 및 관리자 통합 포털 시연](./docs/gifs/03-portals.gif)

---

## 📌 프로젝트 소개

**캠퍼스 리마켓(Campus ReMarket)**은 수업이 끝난 뒤 전공책이나 생활용품을 직거래할 때 서로 만날 시간을 맞추기 어렵다는 불편에서 출발했습니다.<br/>
개인 공강 시간표를 등록하면 같은 학교 판매자와 겹치는 공강 시간을 자동 계산해 클릭 한 번으로 직거래를 예약할 수 있으며,<br/>
학교 학사일정 · 커뮤니티 · 주변 제휴 가게(AI 리뷰 요약)부터 사장·매니저 센터, 관리자 심사 센터까지 **캠퍼스 안의 거래와 생활을 하나의 플랫폼으로 통합**했습니다.

- **도메인**: 대학 캠퍼스 직거래 · 공강 매칭 · 학사일정 · 커뮤니티 · 주변 가게(AI 리뷰 요약) · 다중 포털
- **대상 사용자**: 대학생(`STUDENT`) / 제휴 가게 사장님(`OWNER`) / 매장 매니저(`MANAGER`) / 플랫폼 관리자(`ADMIN`)
- **주요 규모**: 13개 통합 SPA 화면 · 12개 백엔드 도메인 패키지 · 25개 테이블 + 2개 뷰 · 자동화 테스트 151건 + E2E 5건
- **팀 구성**: 4인 팀 프로젝트 (2026.11.04 ~ 2026.12.18)

---

## 🚀 프로젝트 진화 과정

| 단계 | 기간 | 핵심 변화 | 상세 문서 |
|:---:|:---:|---|:---:|
| **1단계 · 핵심 구축** | 2026.11.04 ~ 11.24 | Spring Boot 4 + MyBatis + MySQL 기반 4역할 인증, `CampusScope` 학교 격리, 중고거래·타임할인·예약·매너온도 핵심 구현 | [DAY 1~3](./docs/DAY1_개발일지.md) |
| **2단계 · 도메인 확장** | 2026.11.25 ~ 12.08 | 공강 시간 매칭(`(day_of_week, hour_slot)` 단일 조인), React 19 + TanStack Query 5 통합 SPA, 학교 일정 달력, 주변 가게 AI 리뷰 요약, 사장/관리자 포털 완성 | [DAY 4~6](./docs/DAY4_개발일지.md) |
| **3단계 · 운영·안전 고도화** | 2026.12.09 ~ 12.18 | Render + TiDB Cloud Serverless 상시 배포, `ContentModerationService` 비속어·불법 품목 차단, `afterCommit()` 사진 정리, Windows 로컬 시연 패키징(`실행하기.cmd`) 및 151건+5 E2E 검증 | [DAY 7~8](./docs/DAY7_개발일지.md) |

> 일자별 커밋 내역과 세부 구현 기록은 [개발일지 요약](./docs/개발일지%20요약.md)에서 확인할 수 있습니다.

---

## 🛠 기술 스택

### Backend

![Java](https://img.shields.io/badge/Java%2025-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%204.0.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis%204.0.1-DC382C?style=for-the-badge&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

### Frontend

![React](https://img.shields.io/badge/React%2019.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite%208.3.8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query%205-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router%207-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)

### Database & Infra

![MySQL](https://img.shields.io/badge/MySQL%208.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![TiDB](https://img.shields.io/badge/TiDB%20Cloud%20Serverless-E30C34?style=for-the-badge&logoColor=white)
![H2](https://img.shields.io/badge/H2%20(Local%20Demo)-0000BB?style=for-the-badge&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Multi--Stage-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

### Testing & External API

![JUnit5](https://img.shields.io/badge/JUnit%205%20(136)-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright%20E2E%20(5)-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20%2F%20OpenAI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🧩 시스템 구조

`school_id` 기준 **캠퍼스 범위(`CampusScope`) 격리 구조**를 유지하며, 회원·학교 기준정보를 중심으로 중고거래·공강 매칭·직거래 예약·주변 가게·커뮤니티·포털 도메인을 연결했습니다.

- **MEMBER / CAMPUS**: `school`, `member`, `email_verification`, `campus_notice`, `campus_event`
- **MARKET / FREETIME**: `product`, `product_image`, `sale_listing`(View), `member_free_time`
- **TRADE / REVIEW**: `trade_reservation`, `trade_review`, `notification_outbox`
- **SHOP / AI**: `shop`, `shop_category`, `shop_review`, `shop_review_summary`, `shop_audit_log`
- **BOARD / ENGAGEMENT**: `board_post`, `board_comment`, `user_like`, `user_bookmark`

![Campus ReMarket ERD](./docs/db-erd.png)

```text
[ React 19 + TanStack Query 5 (static/react) ]
        │  REST API + Session Cookie + CSRF Token + Idempotency-Key
        ▼
[ Spring Security (4-Role RBAC · CampusScope 격리) ]
        │
        ▼
[ 도메인별 Service Layer (FOR UPDATE 행 잠금 · 낙관적 락 · afterCommit 파일 정리 · TransactionTemplate AI 분리) ]
        │
        ▼
[ MyBatis DAO / XML Mapper ] ──► [ MySQL 8.4 / TiDB Cloud Serverless (로컬 시연: H2) ]
```

- **단일 아티팩트 배포**: Gradle/Dockerfile이 `frontend/`를 Vite로 번들링해 Spring Boot `static/react`에 내장하므로 운영 시 별도 Node.js 서버가 필요 없습니다.
- **동시성·정합성 제어**: 직거래 예약 `SELECT ... FOR UPDATE` 행 잠금 및 `Idempotency-Key` 멱등성 보장, 포털 `version` 낙관적 락, DB 커밋 후(`afterCommit`) 이미지 정리, 외부 LLM 호출 트랜잭션 분리.

---

## ✨ 핵심 기능

- **공강 시간 매칭 & 원클릭 직거래 예약**: 개인 공강 시간표(`월~금`, `09~17시`)를 `(day_of_week, hour_slot)` 복합 인덱스 단일 조인으로 매칭해 N+1을 제거하고, 겹치는 공강 칩 클릭 한 번으로 약속 일시를 자동 기입
- **중고거래 · 24시간 타임 할인 · 매너온도**: 같은 학교(`CampusScope`) 판매글 CRUD, `sale_listing` 뷰 기반 실시간 할인가 계산, 24시간 쿨다운 끌어올리기, 예약 취소 이력만 남은 글 안전 삭제, 매너온도(`36.5°C`)·후기
- **학교 일정 달력 & 캠퍼스 커뮤니티**: 학교 공식 학사 공지와 학생 등록 행사(축제·MT·동아리)를 월별 달력에 병합 표시하고, 등록 직후 캐시 무효화 및 해당 날짜 포커스 이동
- **캠퍼스 주변 가게 & AI 리뷰 요약**: 4색 실시간 영업상태 배지(`영업중`/`혼잡`/`영업종료`/`휴무`), 학생 할인 혜택, Gemini/OpenAI 기반 리뷰 AI 요약(DB 캐싱 + API 키 미설정 시 로컬 분석기 폴백)
- **전 도메인 신뢰·안전 필터링**: `ContentModerationService`로 판매글·게시판·댓글·일정·리뷰의 비속어 및 불법 거래금지 품목 자동 차단
- **4역할 다중 포털 (`STUDENT` / `OWNER` / `MANAGER` / `ADMIN`)**: 대학 이메일 6자리 인증 회원가입, 사장·매니저 매장 운영 센터(`/owner`), 관리자 학교·업종·가게 승인 센터(`/admin`)

<details>
<summary>📸 실서비스 화면 미리보기 (클릭하여 펼치기)</summary>

#### 중고거래 홈 & 상품 상세(공강 예약)

<p align="center">
  <img src="./screenshot/cr-home.png" width="49%" alt="중고거래 홈" />
  <img src="./screenshot/cr-productDetail.png" width="49%" alt="상품 상세 및 공강 예약" />
</p>

#### 캠퍼스 커뮤니티 & 학교 일정 달력

<p align="center">
  <img src="./screenshot/cr-community.png" width="49%" alt="캠퍼스 커뮤니티" />
  <img src="./screenshot/cr-calendar.png" width="49%" alt="학교 일정 달력" />
</p>

#### 주변 가게 & 역할별 로그인 · 회원가입

<p align="center">
  <img src="./screenshot/cr-shops.png" width="32%" alt="주변 가게" />
  <img src="./screenshot/cr-login.png" width="32%" alt="로그인" />
  <img src="./screenshot/cr-signup.png" width="32%" alt="회원가입" />
</p>

</details>

---

## 👥 팀 구성 및 역할

4인 팀 프로젝트로 진행했으며, **본인(`김예솔 · ykim453`)**은 서비스 기획과 React 구매자·학생 화면 구현 및 상태 검증, 시연 환경 패키징·발표를 담당했습니다.

| 구분 | 담당 내용 |
|:---:|---|
| **김예솔 (`ykim453`)** | • **서비스 기획**: 교내 공강 매칭 직거래·캠퍼스 생활 통합 플랫폼 아이디어 제안 및 사용자 흐름 설계<br>• **React 구매자 화면 (`ProductDetail.jsx`)**: 전공책 가격·거래 장소 API 응답 대조 검증, 예약 API 성공 시 목록(`['products']`)·상세(`['product']`)·거래내역(`['trades']`) TanStack Query 캐시 일괄 무효화로 3개 화면 상태 동기화<br>• **학교 일정 달력 (`CalendarPage.jsx`)**: 공식 공지 + 학생 등록 행사 병합 조회, `POST /api/campus/events` 행사 등록 후 캐시 무효화 및 날짜 포커스 이동 흐름 구현·검증<br>• **시연 패키징 및 발표**: 경량 공유본 가이드(`36fd10b`), Windows 원클릭 실행 스크립트 `실행하기.cmd` 구성(`7305b9f`), 최종 발표 및 실서비스 시연 진행 |
| **팀 공동 (4인)** | • **Spring Boot 4 + MyBatis 백엔드**: 4역할 인증·`CampusScope` 격리, 공강 매칭 단일 조인, `FOR UPDATE` 멱등 예약, 사장·관리자 포털, AI 리뷰 요약, `ContentModerationService` 필터링<br>• **DB · 인프라 · QA**: MySQL/TiDB 25T·2V 스키마 설계, Docker Multi-stage & Render 배포, JUnit 5(136) + `node:test`(15) + Playwright E2E(5) 구축 |

---

## 🔧 트러블슈팅 하이라이트

상세 원인 분석과 수정 코드는 [트러블슈팅 문서](./docs/트러블슈팅.md)에서 확인할 수 있습니다.

| 영역 | 사례 | 요약 |
|:---:|---|---|
| **프론트엔드 상태** | 예약 성공 후 3개 화면 상태 불일치 | 상품 목록·상세·거래내역이 서로 다른 쿼리 키를 사용해 예약 직후 `판매 중`이 남던 문제를, 예약 API 성공 콜백에서만 `['products']`·`['product']`·`['trades']` 캐시를 일괄 무효화하도록 통일해 해결 |
| **도메인 정합성** | 예약 취소 후 판매글 삭제 불가 | 취소된 주문까지 활성 거래로 집계해 삭제가 막히던 문제를, 활성 예약/완료 거래만 차단하고 취소 이력만 남은 판매글은 FK 역순으로 안전 삭제하도록 정책·SQL을 수정 |
| **파일 · 트랜잭션** | DB 롤백 시 업로드 사진 고아 파일 | DB 커밋 전 파일을 삭제·정리하던 문제를 `TransactionSynchronization.afterCommit()` 콜백과 24시간 고아 파일 정리 배치로 분리해 데이터·파일 일관성 확보 |
| **외부 API 동시성** | AI 리뷰 요약 호출 중 DB 커넥션 점유 | 외부 Gemini/OpenAI 호출을 `TransactionTemplate` 밖으로 분리하고 DB 캐싱 + 로컬 규칙 폴백을 적용해 응답 지연 및 커넥션 풀 고갈 차단 |

---

## 💡 프로젝트 종합 회고

| 구분 | 내용 |
|:---:|---|
| ✅ **잘한 점** | • 단일 Spring Boot + React 19 통합 배포 구조로 운영 복잡도를 낮추고 Render Free + TiDB Cloud에 상시 배포 완료<br>• 예약·거래·일정처럼 한 번의 액션이 여러 화면에 영향을 미치는 흐름을 TanStack Query 캐시 무효화와 E2E/단위 테스트(151+5건)로 검증<br>• 발표 심사 피드백(비속어·불법 품목)을 즉시 전 도메인 필터링(`ContentModerationService`)으로 반영하고, `실행하기.cmd`로 누구나 1분 안에 시연 가능한 환경 구성 |
| ⚠️ **아쉬운 점** | • 무료 티어(Render Free) 특성상 유휴 시간 후 첫 접속에 콜드 스타트 대기(30~60초)가 발생<br>• 동시 예약 경합 시 거절된 사용자의 화면·거래내역 상태까지 검증하는 프론트엔드 E2E 시나리오가 아직 부족 |
| 🚀 **다음 개선 방향** | • 동시 예약 경합(2인 동시 요청) 시 거절 측 UI와 에러 피드백을 자동 검증하는 Playwright 회귀 테스트 추가<br>• 학기별 대학 이메일 재인증, 커뮤니티 신고 누적 블라인드 및 이미지 유해성 검사, 제휴 가게 쿠폰 발급 기능 고도화 |

---

## 🚀 실행 방법

### 1) 로컬 즉시 시연 (H2 내장 DB · MySQL 불필요)

```powershell
git clone https://github.com/ykim453/Campus-Remarket.git
cd Campus-Remarket
.\gradlew.bat demo   # 또는 루트의 실행하기.cmd 더블클릭
```

- 접속: `http://127.0.0.1:8091/` (시연 계정 및 상세 안내는 [실행과 시연 가이드](./docs/실행과-시연.md) 참고)

### 2) Docker Compose 실행 (MySQL 8.4 + 앱)

```powershell
Copy-Item .env.example .env
docker compose up --build -d
```

- 접속: `http://localhost:8080/` (클라우드 배포는 [Render + TiDB 배포 가이드](./docs/Render-TiDB-배포.md) 참고)

---

## 📂 레포지토리 구조

```text
Campus-Remarket/
├── src/main/java/com/campus/remarket/
│   ├── freetime/       # 공강 시간표 · 매칭 서비스 · API
│   ├── market/         # 판매글 · 타임할인 · 사진 업로드/afterCommit 정리
│   ├── trade/          # 멱등 직거래 예약 · 완료/취소
│   ├── review/         # 매너온도 · 거래 후기
│   ├── shop/           # 주변 가게 · 학생 리뷰 · AI 리뷰 요약
│   ├── member/         # 4역할 인증 · CampusScope · 이메일 인증
│   ├── board/          # 캠퍼스 커뮤니티 · 댓글
│   ├── campus/         # 학교 학사일정 달력 · 위치 검색
│   ├── engagement/     # 통합 좋아요 · 북마크
│   ├── notification/   # 예약 알림 Outbox
│   ├── portal/         # 사장·매니저 센터 · 관리자 센터
│   └── shared/         # 헬스체크 · ContentModerationService
├── src/main/resources/ # schema.sql (25T·2V), MyBatis XML Mapper, Render 프로파일
├── frontend/           # React 19 + Vite + TanStack Query 5 통합 SPA
├── e2e/                # Playwright E2E 테스트 (5 specs)
├── screenshot/         # 실서비스 화면 스크린샷 (7장)
├── docs/               # API, DAY1~8 개발일지, 트러블슈팅, DB ERD(PNG), DDL/DML SQL
└── 실행하기.cmd        # Windows 로컬 즉시 시연 스크립트
```

---

## 📚 상세 문서

- **포트폴리오 문서**: [API 문서](./docs/API.md) · [개발일지 요약](./docs/개발일지%20요약.md) · [DAY 1~8 개발일지](./docs/DAY1_개발일지.md) · [트러블슈팅](./docs/트러블슈팅.md)
- **DB & 아키텍처**: [DB ERD (PNG)](./docs/db-erd.png) · [DDL SQL](./docs/sql/01_create_tables.sql) · [DML SQL](./docs/sql/02_insert_data.sql) · [코드·API 설명서](./docs/코드와-API.md) · [React 실행 흐름](./docs/React-실행.md)
- **실행 & 배포**: [실행과 시연](./docs/실행과-시연.md) · [Render + TiDB 배포](./docs/Render-TiDB-배포.md) · [MySQL 연결](./docs/MySQL-연결.md)

---

## 📄 라이선스

본 프로젝트는 4인 팀의 교육용 협업 프로젝트입니다. (`eorha456/Campus-Remarket` 포크)
