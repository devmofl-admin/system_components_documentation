# MOFL 시스템 컴포넌트 튜토리얼 가이드

비즈니스 리더(Shawn CEO)를 위한 MOFL 시스템 개발 환경 학습 자료입니다.

## 📚 총 8개 튜토리얼 파일

### CI/CD & 배포 시스템 (3개)

**15. Jenkins - CI/CD 파이프라인 자동화** (`15-jenkins.md`)
- 코드 변경 → 자동 빌드 → 배포 자동화
- Docker 실행, Pipeline 작성, Build With Parameters 실습
- Teams 알림, 배포 Flow 이해

**16. Harbor - Private Container Registry** (`16-harbor.md`)
- Docker 이미지 저장소 (Jenkins → Harbor → 배포 서버)
- Docker Compose 실행, docker login/push/pull 실습
- API로 이미지 관리

**17. Traefik - Reverse Proxy & Load Balancer** (`17-traefik.md`)
- 도메인 기반 라우팅 (jenkins.mofl.ai → Jenkins)
- 고장 시 대응: 직접 IP:포트 접속
- Docker labels로 라우팅 규칙 설정

### 모니터링 & 로깅 시스템 (4개)

**18. Prometheus - 메트릭 수집** (`18-prometheus.md`)
- CPU, 메모리, 디스크, API 응답 시간 등 수집
- 10개 이상의 exporter (Node, Docker, Jenkins, PostgreSQL, MongoDB, Redis 등)
- PromQL 쿼리로 데이터 분석

**19. Grafana - 대시보드 시각화** (`19-grafana.md`)
- Prometheus 메트릭을 그래프, 게이지, 테이블로 표시
- 대시보드 생성, Panel 추가, Teams 알림 연동

**20. Loki - 로그 수집 및 검색** (`20-loki.md`)
- 모든 서비스 로그 중앙 수집 (Promtail)
- Grafana에서 로그 검색 (LogQL)
- 메트릭과 로그 함께 분석

### 핵심 서비스 (2개)

**21. web-dashboard - MOFL 핵심 서비스** (`21-web-dashboard.md`)
- TypeScript 모노레포 (Next.js + Koa.js + Express Worker)
- Frontend: Next.js, MobX, ssts UI 컴포넌트
- Backend: Koa.js, TypeORM (81 entities), Socket.io
- Worker: Express, cron job, pm2
- DB: MongoDB, Citus, Redis, S3
- 로컬 개발: npm install → npm run dev

**22. PredBox - 물류 배분 서비스** (`22-predbox.md`)
- TypeScript, Docker, ds8 서버
- Citus 데이터 읽기 (predbox 스키마만)
- 매일 12:50, 12:55 자동 실행
- 최적 배분 계획 생성

---

## 🎯 각 튜토리얼의 구조

모든 파일은 다음 7개 섹션으로 일관되게 구성:

1. **목적** - 이 시스템이 왜 필요한지
2. **우리 시스템에서의 역할** - MOFL에서 어떻게 사용되는지
3. **개발 서버에서 띄워보기** - Docker/Docker Compose로 로컬 실행
4. **기본 동작 확인** - 정상 작동하는지 테스트
5. **우리 시스템과 연결해보기** - 실제 MOFL 환경 설정
6. **자주 쓰는 명령어** - 운영 시 필요한 CLI 명령어
7. **장애 대응** - 문제 발생 시 진단 및 해결

---

## 🚀 학습 경로 추천

### Phase 1: 기초 이해 (Week 1)
1. **17. Traefik** - 도메인 라우팅의 개념 이해
2. **15. Jenkins** - CI/CD 자동화 흐름 이해
3. **16. Harbor** - 이미지 레지스트리의 역할 이해

### Phase 2: 모니터링 시스템 (Week 2)
1. **18. Prometheus** - 메트릭 수집 방식 이해
2. **19. Grafana** - 시각화 대시보드 작성
3. **20. Loki** - 로그 검색으로 문제 진단

### Phase 3: 서비스 이해 (Week 3-4)
1. **21. web-dashboard** - 핵심 서비스 아키텍처 이해
2. **22. PredBox** - 배분 시스템 이해

---

## 📋 [TODO: 엔지니어 확인 필요]

각 튜토리얼 끝에 다음 항목들이 엔지니어 확인 필요로 표시:

**Jenkins (15)**
- djds0의 실제 Jenkins credentials 위치
- Teams webhook URL
- Harbor private registry 연결 상태

**Harbor (16)**
- djds1 mofl_infra의 Harbor IaC 파일 경로
- 실제 Harbor 크레덴셜
- 백업 및 복구 절차
- 이미지 retention policy

**Traefik (17)**
- djds1 infra 레포의 실제 traefik 설정
- Let's Encrypt 인증서 갱신 프로세스
- Standby Traefik 구축 상태
- 모든 서비스의 라우팅 규칙

**Prometheus (18)**
- monitoring 레포의 실제 Prometheus IaC
- 모든 exporter 목록 및 포트
- 실제 alertmanager 연결 설정
- OpsGenie/Teams webhook 설정
- 데이터 retention 정책

**Grafana (19)**
- monitoring 레포의 Grafana provisioning 파일
- 모든 프로덕션 대시보드 목록
- Teams webhook URL
- LDAP/OIDC 인증 설정
- 대시보드 템플릿 라이브러리 링크

**Loki (20)**
- monitoring 레포의 실제 Loki/Promtail IaC
- 모든 서비스의 로그 경로
- 로그 보관 정책 (retention)
- Loki 고가용성 설정
- S3 객체 스토리지 연동 (선택)

**web-dashboard (21)**
- web-dashboard GitHub 저장소 URL
- 데이터베이스 스키마 초기화 스크립트
- 초기 시드 데이터
- 실제 S3 bucket 정보
- Passport OAuth 설정
- 프로덕션 환경 변수

**PredBox (22)**
- predbox GitHub 저장소 URL
- Citus (ds-citus 또는 다른 서버) 접속 정보
- 실제 predbox 스키마 테이블 목록
- dbt 적재 스케줄
- 배분 알고리즘 파라미터 튜닝 값
- ds8에 배포된 PredBox 현재 상태

---

## 💡 사용 방법

### 1단계: 모든 파일 읽기
- 각 파일을 차례대로 읽으며 전체 시스템 이해

### 2단계: 로컬 개발 환경 구축
- "개발 서버에서 띄워보기" 섹션 따라하기
- Docker 또는 Docker Compose로 각 서비스 실행

### 3단계: 기본 동작 확인
- "기본 동작 확인" 섹션의 테스트 명령어 실행
- 웹 대시보드 또는 API 접근해보기

### 4단계: MOFL 연결
- "우리 시스템과 연결해보기" 섹션으로 실제 설정 학습
- 프로덕션 환경의 아키텍처 이해

### 5단계: 운영 능력 갖추기
- "자주 쓰는 명령어" 숙지
- "장애 대응" 섹션으로 문제 해결 능력 기르기

---

## 🔧 기술 스택 요약

| 레이어 | 기술 | 역할 |
|--------|------|------|
| **CI/CD** | Jenkins, Harbor, Traefik | 자동 배포 파이프라인 |
| **모니터링** | Prometheus, Grafana, Loki | 메트릭, 대시보드, 로그 |
| **Backend** | Node.js, Koa.js, Express | API 서버, Worker |
| **Frontend** | Next.js, MobX | 웹 인터페이스 |
| **Database** | MongoDB, Citus, Redis, S3 | 데이터 저장소 |
| **Infrastructure** | Docker, docker-compose | 컨테이너 운영 |

---

## ✅ 체크리스트

학습 완료 시 확인할 항목:

- [ ] 모든 8개 튜토리얼 파일 읽음
- [ ] 로컬에서 최소 3개 서비스 (Jenkins, Prometheus, Grafana) 실행함
- [ ] 각 서비스의 기본 웹 UI 접근함
- [ ] Docker 명령어 10개 이상 실습함
- [ ] docker-compose 파일 이해함
- [ ] 에러 로그 읽고 해석함
- [ ] 간단한 모니터링 쿼리 작성함 (PromQL, LogQL)
- [ ] "자주 쓰는 명령어" 10개 이상 실습함

---

**Created**: 2026-03-11
**For**: Shawn (CEO)
**Purpose**: MOFL 시스템 컴포넌트 이해 및 개발 환경 학습
