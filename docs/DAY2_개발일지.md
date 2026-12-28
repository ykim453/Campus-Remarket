# DAY 2 개발일지 - 캠퍼스 UI 개편 및 멀티 도메인 기능 고도화

**날짜**: 2026년 11월 13일  
**목표**: 캠퍼스 리마켓 UI 개편, 역할별 화면 통합 및 직거래·커뮤니티·포털 기능 고도화

---

## 📋 오늘의 목표

1. 중복된 HTML 화면을 역할별(학생·사장·관리자) 단일 진입점으로 통합
2. 직거래 예약·약속 변경·거래 완료·후기 흐름 정비 (불필요한 앱 내 결제/에스크로 제거)
3. 사장·매니저 포털 및 관리자 심사 포털 낙관적 락(`version`) 및 변경 이력 관리
4. 학교별 커뮤니티·일정·좋아요/북마크 기능 정교화

---

## ✅ 완료 작업

### 1. 캠퍼스 UI 개편 및 역할별 화면 정리
- 학생 화면(`student.html`), 사장·매니저 센터(`owner.html`), 관리자 센터(`admin.html`)로 중복 화면을 정리하고 역할별 REST 컨트롤러(`OwnerPortalController`, `AdminPortalController`) 분리
- 직거래 흐름을 **상품 등록 → 예약 → 대면 거래 완료 → 매너온도·후기**로 단순화·명확화

### 2. 동시성 제어 및 이력 관리
- 직거래 예약 중복 요청 방지를 위한 `Idempotency-Key` 기반 `reservation_requests` 테이블 적용
- 사장·매니저의 가게 운영 정보 수정 및 관리자의 가게 승인·배정 시 `version` 기반 낙관적 락(충돌 시 `409 Conflict`) 및 `shop_change_logs` / `admin_action_logs` 감사 이력 기록

### 3. 팀원용 코드·API 문서화 시작
- `docs/코드와-API.md`, `docs/패키지-구조.md`, `docs/파일별-역할.md` 등 팀 협업용 가이드 정리

---

## 🐛 주요 이슈 및 해결

### 이슈 1: 사장·매니저 동시 수정 충돌
**문제**:
- 사장과 매니저가 동시에 같은 가게의 영업 상태나 운영 정보를 수정할 때 나중 요청이 이전 변경을 덮어쓰는 문제

**해결 과정**:
- 가게 레코드에 `version` 컬럼을 두고 수정 요청 시 현재 버전을 검증하여 불일치 시 `409 Conflict`를 반환하도록 개선

---

## 📝 코드 구조

```text
src/main/java/com/campus/remarket/
├── engagement/         # 통합 좋아요·북마크 (SALE/POST/SHOP/COMMENT)
├── notification/       # 예약 알림 Outbox 및 채널 발송
├── portal/             # OwnerPortalController, AdminPortalController
└── review/             # MannerRating, TradeReview
```

---

## 💡 배운 점

1. **멱등성 키(`Idempotency-Key`)의 필요성**: 네트워크 재시도나 더블 클릭으로 인한 중복 예약을 서버 계층에서 안전하게 차단하는 패턴 학습
2. **낙관적 락과 감사 로그**: 다중 권한(사장·매니저·관리자)이 공유 자원을 다룰 때 충돌 감지와 이력 추적이 필수적임을 체감

---

## 📊 작업 통계

- **관련 커밋**: `7d93def` (`Update Campus Remarket project and campus UI`)
- **변경된 파일 수**: 753개
- **코드 변경량**: +31,249줄 / -32,646줄

---

## 🎯 내일 계획

1. 팀원 및 시연 환경에서 바로 실행 가능한 경량 공유본 구성 정리
2. Windows 원클릭 시연 실행 스크립트 추가 및 검증
