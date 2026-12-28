# DAY 6 개발일지 - 공강 시간 매칭·사진 업로드/정리·삭제 정책 고도화

**날짜**: 2026년 12월 03일  
**목표**: 핵심 차별화 기능인 공강 시간 매칭 & 원클릭 예약, 상품 사진 업로드 및 `afterCommit` 고아 정리, 가게 리뷰 동시성 패치, 예약 취소 판매글 삭제 허용, 인하대·인천대 발표용 1회성 시드 구현

---

## 📋 오늘의 목표

1. 개인 공강 시간표(`월~금`, `09~17시`) 설정 및 **공강 겹치는 상품만** 필터·원클릭 예약 구현
2. 상품 사진 멀티파트 업로드(10MB 미만) 및 DB 커밋 후 미참조 파일 삭제·24시간 고아 파일 정리 배치 구현
3. `ShopReviewService` 외부 LLM 호출의 DB 트랜잭션 분리 및 동시 Upsert 충돌 방어
4. 예약 취소(`CANCELED`) 이력만 남은 판매글의 안전 삭제 정책 및 FK 역순 정리 구현
5. 클라우드 발표용 1회성 시연 데이터 자동 시드(`CAMPUS_PRESENTATION_SEED`) — 인하대·인천대 구축

---

## ✅ 완료 작업

### 1. 공강 시간 매칭 & 원클릭 직거래 예약 (`3cb0f57`)
- `student_free_slots` 테이블(`(day_of_week, hour_slot)` 복합 인덱스) 및 `sales.freetime_booking_enabled` 컬럼(기본 `TRUE`) 추가 (`SchemaIntegrityMigration` 멱등 보강 포함)
- `FreeTimeController` / `FreeTimeService` / `FreeTimeMapper.xml` 구현: 연속 슬롯 병합(`화 13:00~15:00`) 및 다음 직거래 약속 시간(`nextMeetingTime`) 자동 계산
- 프론트엔드 `MyPage.jsx`(공강 시간표 설정), `ProductList.jsx`(공강 겹치는 상품만 필터·배지), `ProductDetail.jsx`(겹치는 공강 클릭 시 약속 시간 자동 입력), `ProductForm.jsx`(원클릭 공강 예약 ON/OFF) 연동
- `FreeTimeMatchingTests` 통합 테스트 추가

### 2. 상품 사진 업로드 & 영구 정리 (`3adc968`, `2f0ae45`)
- `ProductPhotoController` (`POST /api/products/photos`, `GET /api/products/photo/{name}`), `ProductPhotos` 구현 (장당 10MB 미만, 실제 이미지 바이트 검증, 최대 3장 미리보기)
- `SalesService.schedulePhotoCleanup()`에 `TransactionSynchronization.afterCommit()` 적용: DB 커밋 확정 후 참조 0건인 파일만 삭제
- `ProductPhotoCleanupJob`으로 24시간 주기 고아 파일 자동 정리 구현 (`ProductPhotoUploadTests`로 검증)

### 3. 가게 리뷰 동시성 패치 & 예약 취소 판매글 삭제 허용 (`3adc968`, `b1fedc1`)
- `ShopReviewService`에서 `@Transactional`을 제거하고 `TransactionTemplate`으로 DB 구간만 최소화해 외부 LLM 호출 중 커넥션 점유 차단, `upsertSummary`에서 `DuplicateKeyException` 동시 경합 방어
- `SalesService.delete()`가 `countReservedOrders`와 `countCompletedOrReviewedOrders`를 분리 검사해, 취소 이력만 남은 `판매중` 글은 연관 FK(`notification_deliveries` → `seller_notifications` → `reservation_requests` → `trade_orders`) 역순 정리 후 삭제 가능하도록 개선 (`SaleDeletionPolicyTests` 추가)

### 4. 시연 시드 및 UI 개선 (`f7beadb`, `7049197`, `c908553`, `32ea21e`, `522838a`)
- `CAMPUS_PRESENTATION_SEED` 기반 인하대·인천대(송도캠퍼스) 1회성 시연 데이터 자동 시드 추가 (`catalog_meta` 마커로 중복 방지)
- 히어로 배너 캐러셀 좌우 화살표 및 하단 인디케이터 위치 고정 개선

---

## 🐛 주요 이슈 및 해결

### 이슈 1: 예약 취소 이력이 남은 판매글 삭제 불가 (`b1fedc1`)
**문제**:
- 예약이 취소되어 `판매중`으로 복구된 글도 기존 `orderCount > 0` 검사에 걸려 삭제할 수 없었음

**해결 과정**:
- 진행 중 예약(`RESERVED`)과 완료/후기 존재 거래만 보호하고, `CANCELED` 주문만 남은 경우 행 잠금(`FOR UPDATE`) 상태에서 FK 역순 정리 후 삭제하도록 개선 (상세 내용은 [트러블슈팅.md](./트러블슈팅.md) 참고)

### 이슈 2: DB 롤백 시 물리 사진 유실 위험 (`2f0ae45`)
**문제**:
- 트랜잭션 내부에서 파일을 바로 삭제하면 DB 롤백 시 파일만 사라지는 불일치 발생

**해결 과정**:
- `TransactionSynchronization.afterCommit()`으로 커밋 확정 후에만 미참조 파일을 삭제하고, `ProductPhotoCleanupJob`으로 24시간 주기 고아 파일 정리 추가

---

## 📝 코드 구조

```text
src/main/java/com/campus/remarket/
├── freetime/           # FreeTimeController, FreeTimeService, FreeTimeDao, FreeTimeSeed
├── market/
│   ├── controller/ProductPhotoController.java
│   └── service/ProductPhotos.java, ProductPhotoCleanupJob.java, SalesService.java
└── shop/service/ShopReviewService.java
```

---

## 💡 배운 점

1. **트랜잭션 경계 설계**: 외부 API(LLM) 호출과 파일 I/O(사진 삭제)는 DB 트랜잭션 밖(`TransactionTemplate`, `afterCommit`)에서 다뤄야 커넥션 풀 안정성과 데이터 정합성을 동시에 지킬 수 있음
2. **도메인 정책과 FK 무결성**: 단순 `COUNT(*)` 검사가 실제 사용자 흐름(예약 취소 후 재정리)을 막을 수 있으므로 상태별 정책과 FK 삭제 순서를 정밀하게 설계해야 함

---

## 📊 작업 통계

- **관련 커밋**: `f7beadb`, `3adc968`, `2f0ae45`, `3cb0f57`, `522838a`, `c908553`, `32ea21e`, `b1fedc1`, `7049197` (9건)
- **변경된 파일 수**: 76개 (커밋 합산)
- **코드 변경량**: +5,916줄 / -642줄

---

## 🎯 내일 계획

1. 전체 25개 테이블 · 2개 뷰 Crow's-Foot DB ERD 및 DDL/DML SQL 문서화
2. 최종 발표 자료·시연 시나리오 정리 및 관리자 대시보드 회원 집계 보완
