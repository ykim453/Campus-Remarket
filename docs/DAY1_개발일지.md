# DAY 1 개발일지 - 프로젝트 초기 구축 및 도메인 아키텍처 기반 설계

**날짜**: 2026년 11월 04일  
**목표**: 캠퍼스 리마켓(Campus ReMarket) 4인 팀 프로젝트 초기 저장소 구축, Spring Boot + MyBatis 백엔드 아키텍처 및 데이터베이스 스키마 기반 설정

---

## 📋 오늘의 목표

1. Spring Boot 4.0.2 / Java 25 / Gradle 프로젝트 초기 구성
2. MyBatis XML Mapper 기반 데이터 접근 계층 설계
3. 캠퍼스 중고거래·회원·학교·가게·게시판·거래 도메인 패키지 구조 수립
4. 초기 데이터베이스 스키마(`schema.sql`) 및 시드 데이터 정의
5. 역할 기반 접근 제어(`STUDENT`, `OWNER`, `MANAGER`, `ADMIN`) 기본 틀 마련

---

## ✅ 완료 작업

### 1. 프로젝트 및 빌드 환경 구성
- Java 25 툴체인, Spring Boot 4.0.2, MyBatis Spring Boot Starter 4.0.1, Spring Security, Thymeleaf, MySQL Connector/J, H2(테스트/데모) 의존성 설정
- `CampusApplication` 진입점 및 프로파일별 설정(`application.properties`) 구성

### 2. 도메인 패키지 및 데이터베이스 기반 설계
- 도메인별 패키지 분리: `market`(판매글), `trade`(직거래 예약·주문), `member`(회원·인증), `campus`(학교·카탈로그·일정), `board`(커뮤니티), `shop`(주변 가게), `review`(매너온도·거래 후기), `engagement`(좋아요·북마크), `notification`(예약 알림), `portal`(사장·관리자 포털)
- `school_id` 기준의 캠퍼스 범위 격리(`CampusScope`) 개념과 MySQL 8.4 호환 운영 스키마 초안 작성

### 3. 서비스 기획 및 팀 역할 분담
- 4인 팀 프로젝트로 서비스 컨셉("같은 캠퍼스 학생들의 신뢰 기반 직거래 · 캠퍼스 생활 통합 플랫폼") 확정
- 백엔드 핵심 도메인, 프론트엔드 화면, 시연·문서화 역할 분담

---

## 🐛 주요 이슈 및 해결

### 이슈 1: 다중 역할(학생·사장·매니저·관리자) 계정 식별 구조
**문제**:
- 학생은 `학교 + 학번`으로, 사장·매니저·관리자는 `아이디`로 로그인해야 하여 단일 로그인 ID만으로 충돌 없이 관리하기 어려움

**해결 과정**:
- `member` 테이블에 `account_key` 유니크 컬럼을 도입해 역할별 네임스페이스로 계정을 고유 식별하도록 설계

---

## 📝 코드 구조

```text
Campus-Remarket/
├── build.gradle
├── src/main/java/com/campus/remarket/
│   ├── board/          # 커뮤니티 게시판
│   ├── campus/         # 학교 카탈로그·일정
│   ├── market/         # 중고거래 판매글
│   ├── member/         # 회원·인증·프로필
│   ├── shop/           # 주변 가게
│   └── trade/          # 직거래 주문·예약
└── src/main/resources/
    ├── schema.sql
    └── mappers/        # MyBatis XML Mapper
```

---

## 💡 배운 점

1. **도메인 중심 패키지 분리**: 중고거래·가게·커뮤니티·포털을 도메인 단위로 나누어 4인 팀 협업 시 충돌을 최소화할 수 있음을 확인
2. **MyBatis XML 통일 전략**: 복잡한 조인·뷰(`sale_listing`) 조회와 트랜잭션 제어를 명확하게 관리하기 위한 DAO-Mapper 쌍 구조 확립

---

## 📊 작업 통계

- **관련 커밋**: `4a5fd2f` (`Frist commit`)
- **변경된 파일 수**: 525개
- **코드 변경량**: +33,763줄

---

## 🎯 내일 계획

1. 캠퍼스 UI 전면 개편 및 학생·사장·관리자 화면 정비
2. 직거래 예약·취소·완료 흐름 및 게시판·일정 기능 보강
