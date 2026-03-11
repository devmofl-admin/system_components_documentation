# 22. PredBox - 물류 배분 서비스

## 목적
PredBox는 MOFL의 물류 배분(distribution) 서비스로, Citus 데이터베이스의 inventory 데이터를 읽어 최적의 배분 알고리즘을 적용하고, 하루에 두 번 자동으로 실행됩니다.

## 우리 시스템에서의 역할
- **기능**: 활성 매장의 재고 정보를 기반으로 최적 배분 계획 생성
- **개발 언어**: TypeScript
- **배포 위치**: ds8 서버
- **포트**: 42340
- **실행 환경**: Docker 컨테이너
- **DB 접근**: Citus (PostgreSQL) - predbox 스키마의 테이블만 읽음 (dbt로 적재)
- **일일 스케줄**:
  - 12:50 - 활성 매장 동기화 (sync active stores)
  - 12:55 - 배분 작업 실행 (distribution calculation)

## 개발 서버에서 띄워보기

### 1단계: 저장소 Clone

```bash
git clone https://github.com/mofl/predbox.git
cd predbox

# 폴더 구조 확인
ls -la
# src/
#   ├── index.ts          - 메인 진입점
#   ├── config/           - 설정 파일
#   ├── models/           - 데이터 모델
#   ├── services/         - 비즈니스 로직
#   └── utils/            - 유틸리티
# Dockerfile
# package.json
```

### 2단계: 의존성 설치

```bash
npm install
```

### 3단계: 환경 설정

**.env** 파일 생성:

```bash
# .env

# 실행 환경
NODE_ENV=development
PORT=42340
LOG_LEVEL=debug

# Citus (PostgreSQL)
DATABASE_URL=postgresql://user:password@localhost:5432/mofl

# 스케줄 설정 (cron 형식: minute hour * * *)
SYNC_SCHEDULE="50 12 * * *"        # 매일 12:50에 실행
DISTRIBUTION_SCHEDULE="55 12 * * *" # 매일 12:55에 실행

# 배분 알고리즘 파라미터
MAX_DISTANCE=100                    # km
MIN_STOCK_THRESHOLD=10
DISTRIBUTION_BATCH_SIZE=100

# 모니터링
METRICS_PORT=9090
```

### 4단계: TypeScript 컴파일

```bash
npm run build

# 또는 감시 모드
npm run dev
```

### 5단계: 서버 실행

```bash
# 프로덕션 모드
npm start

# 또는 개발 모드 (ts-node)
npm run dev

# 출력 예:
# [12:50:00] Starting sync active stores...
# [12:50:15] Synced 250 stores
# [12:55:00] Starting distribution calculation...
# [12:55:45] Calculated distribution for 250 stores
# Server running on port 42340
```

## 기본 동작 확인

### 1단계: 서버 상태 확인

```bash
# 헬스 체크
curl http://localhost:42340/health

# 응답 예:
# {"status":"ok","version":"1.0.0","uptime":1234}
```

### 2단계: 현재 배분 데이터 조회

```bash
# 최근 배분 결과 조회
curl http://localhost:42340/api/distribution/latest

# 응답 예:
# {
#   "id": "dist-2024-03-11-001",
#   "timestamp": "2024-03-11T12:55:00Z",
#   "storesAffected": 250,
#   "distributionPoints": 1500,
#   "status": "completed"
# }
```

### 3단계: 메트릭 확인

```bash
# Prometheus 메트릭
curl http://localhost:42340/metrics

# 응답 예:
# predbox_sync_duration_seconds 15.2
# predbox_distribution_duration_seconds 45.8
# predbox_active_stores_total 250
# predbox_distribution_points_total 1500
```

### 4단계: 스케줄 작업 수동 실행 (테스트)

```bash
# 활성 매장 동기화 (수동)
curl -X POST http://localhost:42340/api/sync/stores

# 배분 계산 (수동)
curl -X POST http://localhost:42340/api/distribution/calculate

# 전체 작업 실행 (수동)
curl -X POST http://localhost:42340/api/jobs/run-all
```

## 우리 시스템과 연결해보기

### 로컬 개발: Docker Compose

**docker-compose.yml**:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:14-alpine
    container_name: predbox-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: mofl
      POSTGRES_USER: mofl
      POSTGRES_PASSWORD: mofl123
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - predbox-network

  predbox:
    build: .
    container_name: predbox
    ports:
      - "42340:42340"
      - "9090:9090"
    environment:
      NODE_ENV: development
      PORT: 42340
      DATABASE_URL: postgresql://mofl:mofl123@postgres:5432/mofl
      SYNC_SCHEDULE: "0 * * * *"        # 매 시간마다 테스트용
      DISTRIBUTION_SCHEDULE: "5 * * * *"
      METRICS_PORT: 9090
    depends_on:
      - postgres
    volumes:
      - .:/app
      - /app/node_modules
    networks:
      - predbox-network

volumes:
  postgres_data:

networks:
  predbox-network:
    driver: bridge
```

**init.sql** (테스트 데이터):

```sql
-- predbox 스키마 생성
CREATE SCHEMA IF NOT EXISTS predbox;

-- 샘플 테이블들 (dbt로 실제 적재됨)
CREATE TABLE IF NOT EXISTS predbox.stores (
  store_id BIGINT PRIMARY KEY,
  store_name VARCHAR(255),
  latitude FLOAT,
  longitude FLOAT,
  is_active BOOLEAN,
  created_at TIMESTAMP
);

CREATE TABLE IF NOT EXISTS predbox.inventory (
  id SERIAL PRIMARY KEY,
  store_id BIGINT REFERENCES predbox.stores(store_id),
  product_id BIGINT,
  quantity INT,
  updated_at TIMESTAMP
);

CREATE TABLE IF NOT EXISTS predbox.distribution_results (
  id SERIAL PRIMARY KEY,
  store_id BIGINT REFERENCES predbox.stores(store_id),
  distribution_points INT,
  created_at TIMESTAMP
);

-- 샘플 데이터
INSERT INTO predbox.stores VALUES
(1, 'Seoul Store 1', 37.5665, 126.9780, true, NOW()),
(2, 'Seoul Store 2', 37.4979, 127.0276, true, NOW()),
(3, 'Busan Store 1', 35.1796, 129.0756, true, NOW());

INSERT INTO predbox.inventory VALUES
(1, 1, 100001, 50, NOW()),
(2, 1, 100002, 30, NOW()),
(3, 2, 100001, 20, NOW()),
(4, 3, 100002, 45, NOW());
```

```bash
docker-compose up -d

# 로그 확인
docker-compose logs -f predbox
```

### 프로덕션 배포 (ds8)

**배포 절차**:

```bash
# 1. ds8에 SSH 접속
ssh deploy@ds8

# 2. predbox 디렉토리로 이동
cd /app/predbox

# 3. 최신 코드 가져오기
git pull origin main

# 4. Docker 이미지 빌드
docker build -t predbox:latest .

# 5. 기존 컨테이너 중지 및 제거
docker rm -f predbox || true

# 6. 새 컨테이너 실행
docker run -d \
  --name predbox \
  -p 42340:42340 \
  -p 9090:9090 \
  --env-file /app/predbox/.env_prod \
  --restart unless-stopped \
  predbox:latest

# 7. 상태 확인
docker logs -f predbox
curl http://localhost:42340/health
```

**Jenkins Pipeline** (선택사항):

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM',
                    branches: [[name: 'main']],
                    userRemoteConfigs: [[url: 'https://github.com/mofl/predbox.git']]
                ])
            }
        }

        stage('Build') {
            steps {
                sh 'npm ci && npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t predbox:latest .'
            }
        }

        stage('Deploy to ds8') {
            steps {
                sh '''
                    ssh deploy@ds8 "cd /app/predbox && git pull"
                    scp Dockerfile deploy@ds8:/app/predbox/
                    ssh deploy@ds8 '''
                        cd /app/predbox && docker build -t predbox:latest .
                        docker rm -f predbox || true
                        docker run -d --name predbox -p 42340:42340 \\
                          --env-file .env_prod predbox:latest
                    '''
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh 'curl -f http://ds8:42340/health'
            }
        }
    }
}
```

## 자주 쓰는 명령어

```bash
# TypeScript 컴파일
npm run build

# 개발 모드 실행 (핫 리로드)
npm run dev

# 린트 확인
npm run lint

# 타입 체크
npm run type-check

# 테스트 실행
npm run test

# 프로덕션 빌드
npm run build:prod

# 로그 확인 (Docker)
docker logs -f predbox

# 컨테이너 상태 확인
docker ps | grep predbox

# 컨테이너 재시작
docker restart predbox

# 메트릭 확인
curl http://ds8:42340/metrics | grep predbox

# 수동 작업 실행
curl -X POST http://ds8:42340/api/jobs/run-all
```

## 장애 대응

### 1. Citus 데이터베이스 연결 실패
```
Error: connect ECONNREFUSED 192.168.x.x:5432
```

**확인**:
```bash
# 1. Citus 서버 접속 확인
psql -h citus-server -U mofl -d mofl -c "SELECT version();"

# 2. predbox 스키마 존재 확인
psql -h citus-server -U mofl -d mofl -c "SELECT * FROM information_schema.tables WHERE table_schema = 'predbox';"

# 3. 네트워크 연결 확인
docker exec predbox ping citus-server
```

**해결**:
- .env 파일의 DATABASE_URL 확인
- 방화벽에서 5432 포트 열려있는지 확인

### 2. 스케줄 작업이 실행되지 않음
```bash
# 1. 로그에서 오류 확인
docker logs predbox | grep -i "schedule\|cron\|error"

# 2. 현재 시간 확인
date

# 3. 스케줄 설정 확인
docker exec predbox cat /app/.env | grep SCHEDULE

# 4. 수동으로 작업 실행
curl -X POST http://localhost:42340/api/jobs/run-all
```

### 3. 배분 계산이 느림
```bash
# 1. 서버 리소스 확인
docker stats predbox

# 2. 데이터베이스 쿼리 최적화
# Citus에서 predbox 테이블 인덱스 확인
psql -h citus-server -U mofl -d mofl -c "SELECT * FROM pg_stat_user_indexes WHERE schemaname = 'predbox';"

# 3. 배분 배치 크기 조정
# .env에서 DISTRIBUTION_BATCH_SIZE 감소
```

### 4. 메트릭 수집 실패
```bash
# 1. 메트릭 엔드포인트 확인
curl http://localhost:42340/metrics

# 2. Prometheus 설정에서 predbox 타겟 확인
curl http://prometheus:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.job == "predbox")'
```

### 5. 메모리 누수 (점진적으로 메모리 증가)
```bash
# 1. Node.js 힙 스냅샷 생성
docker exec predbox kill -USR2 <PID>

# 2. 컨테이너 재시작
docker restart predbox

# 3. 메모리 제한 설정
# docker-compose.yml 또는 docker run에 추가:
# mem_limit: 2g
```

[TODO: 엔지니어 확인 필요]
- predbox GitHub 저장소 URL
- Citus (ds-citus 또는 다른 서버) 접속 정보
- 실제 predbox 스키마 테이블 목록
- dbt 적재 스케줄
- 배분 알고리즘 파라미터 튜닝 값
- ds8에 배포된 PredBox 현재 상태
