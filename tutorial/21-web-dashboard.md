# 21. web-dashboard - MOFL 핵심 서비스

## 목적
web-dashboard는 MOFL의 중심 서비스로, 매장, 상품, 창고, 결품 등의 데이터를 관리하고 시각화합니다. Next.js 프론트엔드, Koa.js 백엔드, Express Worker로 구성된 TypeScript 모노레포입니다.

## 우리 시스템에서의 역할
- **핵심 비즈니스 로직**: SSTS(매장-상품-창고-결품) 시스템 관리
- **아키텍처**:
  - **Frontend**: Next.js, MobX, TypeScript
    - UI 컴포넌트: `src/components/ssts/`
    - 매장, 상품, 창고, 결품해소, 결품 예측 페이지
  - **Backend**: Koa.js 기반
    - ORM: TypeORM (81개 엔티티)
    - 라우트: `routes/ssts/` (data, shop, product, warehouse, restriction, pricing, rt, suggest)
    - DB: MongoDB, Citus, Redis, S3
  - **Worker**: Express 기반, cron job, pm2, Redis pub/sub
- **배포**: Jenkins pipeline (web-folder), branch/env 파라미터 선택
- **DB 연결**:
  - MongoDB: koa-mongo (세션, 캐시)
  - Citus (PostgreSQL): koa-typeorm, koa-knex (비즈니스 데이터)
  - Redis: koa-redis (실시간 데이터)
  - S3: koa-s3 (이미지, 파일)
- **인증**: Passport.js
- **실시간**: Socket.io

## 개발 서버에서 띄워보기

### 1단계: 저장소 Clone

```bash
git clone https://github.com/mofl/web-dashboard.git
cd web-dashboard

# 폴더 구조 확인
ls -la
# web/          - Next.js 프론트엔드
# api/          - Koa.js 백엔드
# worker/       - Express worker
# lib/          - 공유 라이브러리
# package.json  - 모노레포 설정
```

### 2단계: 의존성 설치

```bash
# 전체 패키지 설치
npm install

# 또는 yarn 사용
yarn install
```

### 3단계: 환경 설정

**개발 환경 파일 생성** (`.env.local` 또는 `.env.development`):

```bash
# .env.local

# 공통 설정
NODE_ENV=development
LOG_LEVEL=debug

# MongoDB
MONGODB_URI=mongodb://localhost:27017/mofl-dev

# Citus (PostgreSQL)
DATABASE_URL=postgresql://user:password@localhost:5432/mofl-dev

# Redis
REDIS_URL=redis://localhost:6379/0

# S3
AWS_S3_BUCKET=mofl-dev
AWS_S3_REGION=ap-northeast-2
AWS_S3_ACCESS_KEY_ID=your-access-key
AWS_S3_SECRET_ACCESS_KEY=your-secret-key

# API Server
API_URL=http://localhost:3001
NEXT_PUBLIC_API_URL=http://localhost:3001

# Socket.io
SOCKET_IO_URL=http://localhost:3001

# Passport
OAUTH_GITHUB_CLIENT_ID=xxx
OAUTH_GITHUB_CLIENT_SECRET=xxx

# Worker
WORKER_PORT=3002
WORKER_REDIS_URL=redis://localhost:6379/1
```

### 4단계: 개발 서버 실행

#### 옵션 A: 각각 터미널에서 실행

```bash
# 터미널 1: Next.js 프론트엔드 (포트 3000)
cd web
npm run dev

# 터미널 2: Koa.js 백엔드 API (포트 3001)
cd api
npm run dev

# 터미널 3: Express Worker (포트 3002)
cd worker
npm run dev
```

#### 옵션 B: 모노레포 전체 실행

```bash
# 모든 서비스를 병렬로 실행 (package.json에 설정되어 있다면)
npm run dev
```

### 5단계: 페이지 확인

- **프론트엔드**: http://localhost:3000
- **API 서버**: http://localhost:3001
- **Worker**: http://localhost:3002
- **API 문서**: http://localhost:3001/api-docs (Swagger)

## 기본 동작 확인

### 1. 프론트엔드 페이지 확인

```bash
# 다음 페이지들 확인
# - http://localhost:3000/           (대시보드)
# - http://localhost:3000/ssts/shop  (매장)
# - http://localhost:3000/ssts/product  (상품)
# - http://localhost:3000/ssts/warehouse  (창고)
# - http://localhost:3000/ssts/restriction  (제약)
# - http://localhost:3000/ssts/pricing  (가격)
# - http://localhost:3000/ssts/rt  (실시간)
# - http://localhost:3000/ssts/suggest  (제안)
```

### 2. API 서버 상태 확인

```bash
# 헬스 체크
curl http://localhost:3001/health

# API 문서 확인
curl http://localhost:3001/api-docs

# 샘플 API 호출
curl http://localhost:3001/api/ssts/shop/list

# 현재 상태 확인
curl http://localhost:3001/status | jq .
```

### 3. Worker 상태 확인

```bash
# Worker 헬스 체크
curl http://localhost:3002/health

# 실행 중인 작업 확인
curl http://localhost:3002/jobs | jq .

# 작업 로그 확인
curl http://localhost:3002/logs?job=sync-inventory | jq .
```

### 4. 데이터베이스 연결 확인

```bash
# MongoDB 연결 테스트
cd api && npm run db:test-mongo

# Citus 연결 테스트
npm run db:test-citus

# Redis 연결 테스트
npm run db:test-redis

# S3 연결 테스트
npm run db:test-s3
```

## 우리 시스템과 연결해보기

### 로컬에서 Docker로 실행

**Dockerfile** (web-dashboard):

```dockerfile
# 빌드 단계
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# 실행 단계
FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app/package*.json ./
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/api/dist ./api/dist
COPY --from=builder /app/worker/dist ./worker/dist
COPY --from=builder /app/node_modules ./node_modules

EXPOSE 3000 3001 3002

CMD ["npm", "run", "start"]
```

**docker-compose.yml** (로컬 개발):

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:5
    container_name: mofl-mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_DATABASE: mofl-dev
    volumes:
      - mongodb_data:/data/db
    networks:
      - mofl-network

  postgres:
    image: postgres:14-alpine
    container_name: mofl-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: mofl-dev
      POSTGRES_USER: mofl
      POSTGRES_PASSWORD: mofl123
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - mofl-network

  redis:
    image: redis:7-alpine
    container_name: mofl-redis
    ports:
      - "6379:6379"
    networks:
      - mofl-network

  web-dashboard:
    build: .
    container_name: web-dashboard
    ports:
      - "3000:3000"
      - "3001:3001"
      - "3002:3002"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://mongodb:27017/mofl-dev
      DATABASE_URL: postgresql://mofl:mofl123@postgres:5432/mofl-dev
      REDIS_URL: redis://redis:6379/0
    depends_on:
      - mongodb
      - postgres
      - redis
    volumes:
      - .:/app
      - /app/node_modules
    networks:
      - mofl-network

volumes:
  mongodb_data:
  postgres_data:

networks:
  mofl-network:
    driver: bridge
```

```bash
docker-compose up -d

# 로그 확인
docker-compose logs -f web-dashboard
```

### 프로덕션 배포 (Jenkins)

**Jenkins Pipeline (web-folder)**:

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'BRANCH', choices: ['main', 'develop'], description: 'Branch')
        choice(name: 'ENV', choices: ['test', 'prod'], description: 'Environment')
    }

    environment {
        DOCKER_REGISTRY = 'harbor.mofl.ai'
        IMAGE = '${DOCKER_REGISTRY}/mofl/web-dashboard'
        DEPLOY_SERVER = "${ENV == 'prod' ? 'ds9' : 'ds10'}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '${BRANCH}']],
                    userRemoteConfigs: [[url: 'https://github.com/mofl/web-dashboard.git']]
                ])
            }
        }

        stage('Build') {
            steps {
                sh '''
                    npm ci
                    npm run build
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE}:${BUILD_NUMBER} \
                      -t ${IMAGE}:latest \
                      .
                '''
            }
        }

        stage('Push to Harbor') {
            steps {
                sh '''
                    docker login -u $HARBOR_USER -p $HARBOR_PASS ${DOCKER_REGISTRY}
                    docker push ${IMAGE}:${BUILD_NUMBER}
                    docker push ${IMAGE}:latest
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    ssh deploy@${DEPLOY_SERVER} "cd /app/web-dashboard && docker pull ${IMAGE}:latest"
                    scp /home/monitoring/jenkins/web-dashboard/env_${ENV} deploy@${DEPLOY_SERVER}:/app/web-dashboard/.env
                    ssh deploy@${DEPLOY_SERVER} '''
                        docker rm -f web-dashboard || true
                        docker run -d \
                          --name web-dashboard \
                          -p 3000:3000 \
                          -p 3001:3001 \
                          -p 3002:3002 \
                          --env-file /app/web-dashboard/.env \
                          ${IMAGE}:latest
                    '''
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    sleep 10
                    curl -f http://${DEPLOY_SERVER}:3000/health || exit 1
                    curl -f http://${DEPLOY_SERVER}:3001/health || exit 1
                '''
            }
        }
    }

    post {
        success {
            sh 'curl -X POST <TEAMS_WEBHOOK> -d "web-dashboard deployed to ${ENV}"'
        }
    }
}
```

## 자주 쓰는 명령어

```bash
# 프론트엔드 빌드
cd web && npm run build

# 백엔드 빌드
cd api && npm run build

# Worker 빌드
cd worker && npm run build

# 전체 빌드
npm run build

# 린트 확인
npm run lint

# 타입 체크
npm run type-check

# 테스트 실행
npm run test

# 데이터베이스 마이그레이션
cd api && npm run typeorm migration:run

# 시드 데이터 삽입
cd api && npm run seed

# 빌드 최적화 분석
cd web && npm run analyze
```

## 장애 대응

### 1. 프론트엔드가 API 연결 불가
```
API Error: Failed to fetch
```

**확인**:
```bash
# API 서버 상태
curl http://localhost:3001/health

# CORS 설정 확인
# api/src/middleware/cors.ts 확인

# 방화벽 확인
netstat -tlnp | grep 3001
```

### 2. 데이터베이스 연결 오류
```
Error: ECONNREFUSED ... MongoDB/PostgreSQL
```

**확인**:
```bash
# MongoDB 상태
docker ps | grep mongodb
mongodb mongodump --authenticationDatabase admin --uri="mongodb://localhost:27017"

# PostgreSQL 상태
docker ps | grep postgres
psql -h localhost -U mofl -d mofl-dev

# Redis 상태
redis-cli ping
```

### 3. 빌드 실패
```
npm ERR! Build failed
```

**해결**:
```bash
# 캐시 정리
npm cache clean --force

# node_modules 삭제 및 재설치
rm -rf node_modules package-lock.json
npm install

# TypeScript 오류 확인
npm run type-check
```

### 4. Next.js 핫 리로드 안 됨
```bash
# 개발 서버 재시작
Ctrl+C
npm run dev
```

### 5. Worker 작업이 처리되지 않음
```bash
# Worker 로그 확인
curl http://localhost:3002/logs

# Redis 연결 확인
redis-cli

# PM2 상태 확인 (프로덕션)
pm2 status
```

[TODO: 엔지니어 확인 필요]
- web-dashboard GitHub 저장소 URL
- 데이터베이스 스키마 초기화 스크립트
- 초기 시드 데이터
- 실제 S3 bucket 정보
- Passport OAuth 설정
- 프로덕션 환경 변수
