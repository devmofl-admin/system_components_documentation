# MOFL 시스템 컴포넌트 튜토리얼 인덱스

## 📂 폴더 구조

```
/sessions/epic-friendly-noether/mnt/workspace/system_components_documentation/tutorial/
├── 15-jenkins.md               # Jenkins - CI/CD 파이프라인
├── 16-harbor.md                # Harbor - Private Container Registry
├── 17-traefik.md               # Traefik - Reverse Proxy
├── 18-prometheus.md            # Prometheus - 메트릭 수집
├── 19-grafana.md               # Grafana - 대시보드 시각화
├── 20-loki.md                  # Loki - 로그 수집
├── 21-web-dashboard.md         # web-dashboard - 핵심 서비스
├── 22-predbox.md               # PredBox - 물류 배분
├── README.md                   # (기존) 전체 시스템 개요
├── TUTORIAL_SUMMARY.md         # (신규) 튜토리얼 가이드
└── INDEX.md                    # (신규) 이 파일
```

## 🎓 8개 튜토리얼 한눈에 보기

### Group 1: CI/CD & 배포 (Jenkins → Harbor → Traefik)

| # | 파일명 | 주제 | 주요 학습 |
|---|--------|------|----------|
| **15** | `15-jenkins.md` | Jenkins CI/CD | Pipeline, Build Params, Teams 알림 |
| **16** | `16-harbor.md` | Harbor Registry | docker login/push/pull, API |
| **17** | `17-traefik.md` | Traefik Proxy | 도메인 라우팅, DNS, SSL |

### Group 2: 모니터링 & 로깅 (Prometheus → Grafana ← Loki)

| # | 파일명 | 주제 | 주요 학습 |
|---|--------|------|----------|
| **18** | `18-prometheus.md` | Prometheus 메트릭 | Scrape, PromQL, Exporters |
| **19** | `19-grafana.md` | Grafana 대시보드 | 패널, 쿼리, Teams 연동 |
| **20** | `20-loki.md` | Loki 로그 | Promtail, LogQL, 검색 |

### Group 3: 핵심 서비스 (비즈니스 로직)

| # | 파일명 | 주제 | 주요 학습 |
|---|--------|------|----------|
| **21** | `21-web-dashboard.md` | web-dashboard | 모노레포, Next.js, Koa.js |
| **22** | `22-predbox.md` | PredBox | TypeScript, Docker, 자동화 |

---

## 🚀 빠른 시작

### 1분 개요
```bash
# 각 파일의 목적만 빠르게 확인
for f in {15..22}-*.md; do
  echo "=== $f ===" 
  head -10 "$f" | grep "^## 목적" -A 3
done
```

### 5분 핵심 이해
1. **17-traefik.md** 의 "목적" 섹션 읽기
2. **21-web-dashboard.md** 의 "목적" 섹션 읽기
3. **18-prometheus.md** 의 "목적" 섹션 읽기

### 30분 실습
```bash
# 가장 간단한 서비스부터 실행
cd /tmp && docker-compose up -d prometheus

# 브라우저에서 확인
# http://localhost:9090
```

---

## 📖 각 튜토리얼 특징

### 15. Jenkins ⚡
- **난도**: ⭐⭐
- **실습**: 30분
- **핵심**: 자동 배포 파이프라인 이해
- **산출물**: Pipeline 스크립트 작성

### 16. Harbor 📦
- **난도**: ⭐⭐
- **실습**: 25분
- **핵심**: 이미지 저장소 개념
- **산출물**: 이미지 push/pull 성공

### 17. Traefik 🌐
- **난도**: ⭐⭐
- **실습**: 25분
- **핵심**: 도메인 라우팅
- **산출물**: 도메인으로 서비스 접근

### 18. Prometheus 📊
- **난도**: ⭐⭐⭐
- **실습**: 40분
- **핵심**: 메트릭 수집 및 쿼리
- **산출물**: 기본 PromQL 쿼리

### 19. Grafana 📈
- **난도**: ⭐⭐⭐
- **실습**: 45분
- **핵심**: 대시보드 구성
- **산출물**: 첫 대시보드 생성

### 20. Loki 🔍
- **난도**: ⭐⭐⭐
- **실습**: 40분
- **핵심**: 로그 검색
- **산출물**: LogQL 쿼리 작성

### 21. web-dashboard 🎯
- **난도**: ⭐⭐⭐⭐
- **실습**: 60분
- **핵심**: 모노레포 이해
- **산출물**: 로컬 개발 환경 구축

### 22. PredBox 🚚
- **난도**: ⭐⭐⭐
- **실습**: 45분
- **핵심**: 자동화된 서비스 배포
- **산출물**: Docker 기반 서비스 실행

---

## 🎯 학습 목표별 추천 경로

### "전체 시스템을 빠르게 이해하고 싶어요"
```
17-traefik.md (5분)
  ↓
21-web-dashboard.md (20분)
  ↓
15-jenkins.md (20분)
  ↓
18-prometheus.md (20분)
```
**총 시간**: 1시간 5분

### "운영 능력을 갖추고 싶어요"
```
18-prometheus.md (40분)
  ↓
19-grafana.md (45분)
  ↓
20-loki.md (40분)
  ↓
각 파일의 "자주 쓰는 명령어" 숙지 (30분)
```
**총 시간**: 2시간 35분

### "서비스 개발에 관심이 있어요"
```
21-web-dashboard.md (60분)
  ↓
15-jenkins.md (30분)
  ↓
16-harbor.md (25분)
  ↓
22-predbox.md (45분)
```
**총 시간**: 2시간 40분

### "완벽하게 마스터하고 싶어요"
```
모든 8개 파일 정독 + 각 서비스 로컬 실행
```
**총 시간**: 5-6시간

---

## 📋 각 튜토리얼의 공통 구조

모든 파일은 다음 구조를 따릅니다:

```
## 목적                              ← 왜 필요한가?
## 우리 시스템에서의 역할            ← MOFL에서 어디에?
## 개발 서버에서 띄워보기            ← 로컬에서 실행하기
## 기본 동작 확인                     ← 정상 작동 테스트
## 우리 시스템과 연결해보기          ← 실제 MOFL 설정
## 자주 쓰는 명령어                   ← 운영 명령어
## 장애 대응                          ← 문제 해결
[TODO: 엔지니어 확인 필요]            ← 추가 정보 필요
```

---

## 💾 파일 크기 및 라인 수

| # | 파일명 | 라인 수 | 크기 |
|---|--------|--------|------|
| 15 | jenkins.md | 234 | 6.5 KB |
| 16 | harbor.md | 293 | 6.9 KB |
| 17 | traefik.md | 340 | 7.8 KB |
| 18 | prometheus.md | 424 | 11 KB |
| 19 | grafana.md | 403 | 9.2 KB |
| 20 | loki.md | 461 | 9.7 KB |
| 21 | web-dashboard.md | 513 | 11 KB |
| 22 | predbox.md | 458 | 10 KB |
| **합계** | **8개 파일** | **3,126** | **72 KB** |

---

## 🔗 연관성 맵

```
┌─────────────────────────────────────────┐
│      개발자 코드 변경 (git push)        │
└──────────────────┬──────────────────────┘
                   ↓
         ┌─────────────────┐
         │  15. Jenkins    │ ← CI/CD 파이프라인
         └────────┬────────┘
                  ↓
      ┌───────────────────────┐
      │    16. Harbor         │ ← 이미지 저장소
      └───────────┬───────────┘
                  ↓
      ┌───────────────────────┐
      │   17. Traefik         │ ← 도메인 라우팅
      └───────────┬───────────┘
                  ↓
      ┌───────────────────────────────────┐
      │      21. web-dashboard            │ ← 실제 서비스
      │          (+ 22. PredBox)          │
      └───────────┬───────────────────────┘
                  ↓
      ┌───────────────────────────────────┐
      │   18. Prometheus (수집)           │
      │   19. Grafana (시각화)            │
      │   20. Loki (로그)                 │
      └───────────────────────────────────┘
              모니터링 대시보드
```

---

## 🛠️ 문제 해결

### "어디서부터 시작해야 할까요?"
→ **TUTORIAL_SUMMARY.md** 의 "학습 경로 추천" 섹션 참조

### "특정 기술에 대해 알고 싶어요"
→ 이 INDEX.md 의 "파일명 검색" 기능으로 원하는 파일 찾기

### "실습 중에 에러가 나요"
→ 해당 파일의 "**장애 대응**" 섹션 참조
→ 또는 "**자주 쓰는 명령어**" 섹션에서 디버깅 명령어 찾기

### "[TODO: 엔지니어 확인 필요] 항목이 있어요"
→ 해당 파일 끝의 TODO 섹션 참조
→ 엔지니어와 함께 확인 필요

---

## ✨ 튜토리얼의 특징

✅ **실무 중심** - 실제 MOFL 환경 기반
✅ **단계별 학습** - "목적" → "로컬 실행" → "실제 환경"
✅ **명령어 제시** - 복사해서 바로 실행 가능
✅ **문제 해결** - 각 장애별 진단 및 해결법
✅ **한글 + 기술용어** - 이해하기 쉬운 설명
✅ **Docker 기반** - 로컬 개발 환경 쉽게 구축
✅ **실행 가능한 예제** - docker-compose.yml 제공

---

**Version**: 1.0
**Created**: 2026-03-11
**Target**: Shawn (CEO)
**Language**: Korean (한국어)
**Format**: Markdown
