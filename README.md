# Backend System Portfolio - 오승학

## 👋 소개

Kotlin / Spring Boot 기반 백엔드 개발자로,
**대량 데이터 처리 + 비동기 이벤트 기반 아키텍처 환경에서 발생하는 성능, 정합성, 장애 전파 문제를 해결하는 데 강점**이 있습니다.

특히 다음과 같은 문제를 실제 서비스 환경에서 해결해왔습니다:

* 1.5M+ row 대량 데이터 처리 시 발생하는 timeout / OOM 문제 해결
* SQS + Lambda 기반 비동기 처리로 요청 latency 제거
* gRPC 콜백 기반 분산 환경에서 데이터 정합성 문제 해결
* Redis 기반 throttling으로 외부 시스템 장애 전파(cascade failure) 차단

---

## 🏗 대표 아키텍처

```text
Client
 → API Server (Spring Boot)
 → SQS (비동기 큐)
 → Lambda (대량 데이터 처리 / OCR / 변환)
 → S3 (데이터 저장)
 → PostgreSQL (메타데이터)
 → Redis (Throttle / Lock / 상태 관리)
 → gRPC (AI / OCR 외부 시스템)
```

### 핵심 설계 포인트

* 요청 처리와 데이터 처리를 분리한 비동기 아키텍처
* 멱등성 기반 데이터 정합성 보장
* 외부 시스템 호출에 대한 back-pressure 및 throttling
* 장애 발생 시 재처리 가능한 구조

---

## 🚀 주요 프로젝트

---

### 1. AI 기반 재무 감사 시스템

> 대량 데이터 처리 + AI 연동 비동기 처리 시스템

**문제**

* 1.5M+ row 처리 시 MongoDB aggregation timeout/OOM
* gRPC 콜백 기반 처리에서 순서 역전 및 중복 발생
* 외부 시스템 호출 집중 시 장애 전파 발생

**해결**

* MongoDB → Parquet + DuckDB 구조 전환
* SQS + Lambda 기반 비동기 처리
* idempotency + afterCommit + polling fallback 구조 적용
* Redis throttling + Semaphore 기반 동시성 제어

**결과**

* 대량 데이터 처리 가능 구조 확보
* 요청 latency 제거 (동기 → 비동기)
* 데이터 정합성 확보
* 장애 전파 방지

---

### 2. OCR 비동기 처리 파이프라인

> 고비용 작업을 요청 흐름에서 분리한 비동기 처리 구조

**문제**

* 요청 스레드에서 OCR 처리 → OOM 및 latency 증가

**해결**

* Lambda 기반 비동기 처리로 분리
* Queue 기반 처리 구조 적용

**결과**

* 서버 부하 제거
* 확장 가능한 구조 확보

---

### 3. gRPC 기반 AI 연동 처리

> 분산 환경에서의 데이터 정합성 문제 해결

**문제**

* 콜백 순서 역전 및 중복 처리 발생

**해결**

* idempotency key 기반 중복 방지
* afterCommit 기반 후속 처리
* polling fallback 적용

**결과**

* 분산 환경에서도 데이터 정합성 확보

---

### 4. 이메일 이벤트 처리 시스템

> 이벤트 기반 상태 관리 시스템

**문제**

* 이메일 이벤트 순서 불일치로 상태 관리 어려움

**해결**

* 상태 기반 처리 구조 설계

**결과**

* 이벤트 순서에 의존하지 않는 안정적인 처리 구조 확보

---

## 🧪 시스템 설계 프로젝트 (대규모 트래픽 대응)

---

### 🔔 Notification System

👉 https://github.com/osh302412-hash/notification-system

다채널 알림 시스템 (EMAIL / SMS / PUSH / IN_APP)

* 비동기 처리 (API ↔ Worker 분리)
* Idempotency 기반 중복 요청 방지
* Retry + DLQ 기반 장애 복구
* Deduplication 기반 중복 발송 억제

👉 분산 시스템에서의 핵심 문제 (정합성, 부분 실패, 재처리) 해결 구조 설계

---

### 🚦 Rate Limiter System

👉 https://github.com/osh302412-hash/rate-limiter-system-design

분산 환경에서의 트래픽 제어 시스템

* Token Bucket / Sliding Window 구현
* Redis 기반 분산 Rate Limiting
* Lua Script 기반 atomic 연산
* fail-open / fail-close 정책 설계

👉 대규모 트래픽 상황에서 서비스 보호 구조 설계

---

### 💬 Chat System

👉 https://github.com/osh302412-hash/chat-system

실시간 메시징 시스템

* WebSocket + Redis Pub/Sub 기반 실시간 처리
* 멱등성 기반 중복 메시지 방지
* Redis TTL 기반 사용자 상태 관리
* 커서 기반 페이지네이션

👉 실시간 트래픽 환경에서 데이터 일관성 유지 구조 설계

---

### 📦 File Upload System

👉 https://github.com/osh302412-hash/file-upload-system

대용량 파일 업로드 시스템

* Presigned URL 기반 direct upload
* Multipart upload 기반 병렬 처리
* Queue 기반 후처리 분리

👉 대용량 파일 처리 시 서버 부하 제거 및 확장성 확보

---

### 🔗 URL Shortener

👉 https://github.com/osh302412-hash/url-shortener-system

URL 단축 서비스

* Base62 기반 키 생성
* Redis 캐싱 + DB fallback 구조
* Cache-Aside 패턴 적용

---

### 🕷 Web Crawler

👉 https://github.com/osh302412-hash/web-crawler

웹 크롤링 시스템

* BFS 기반 URL 탐색
* robots.txt 준수 및 rate limiting
* retry + backoff 전략
* deduplication

---

## 🧠 핵심 트러블슈팅

---

### ✔ gRPC 콜백 순서 역전 문제

* idempotency + 상태 기반 처리 구조로 해결
* afterCommit + polling fallback 적용

👉 결과: 순서에 의존하지 않는 안정적인 처리 구조 확보

---

### ✔ 외부 시스템 장애 전파 문제

* Redis throttling + Semaphore 적용

👉 결과: cascade failure 방지

---

### ✔ 대량 데이터 처리 성능 문제

* Parquet + DuckDB + Lambda 기반 구조로 전환

👉 결과: 대량 데이터 처리 가능 구조 확보

---

## 🛠 기술 스택

### Backend

* Kotlin, Java
* Spring Boot, JPA

### Data

* PostgreSQL, MongoDB
* Redis
* DuckDB, Parquet

### Infra

* AWS (S3, SQS, Lambda, SES, SNS)
* Docker, Kubernetes

---

## 📌 한 줄 요약

👉 **“대규모 트래픽과 분산 시스템 환경에서 발생하는 복잡한 문제를 구조적으로 해결하는 백엔드 엔지니어”**
