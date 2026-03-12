# web_dashboard CLAUDE.md

## Purpose
TypeScript 모노레포 for SSTS (재고 관리) 웹 대시보드 및 API. 프론트엔드(Next.js), 백엔드(Koa.js), 백그라운드 워커(Express)를 포함하는 통합 시스템.

## Tech Stack
- **Frontend**: Next.js 12.3.7, React 17.0.2, TypeScript, MobX 5.15.4 (state management)
- **Charting**: Chart.js, Plotly.js, Nivo
- **Styling**: styled-components
- **Backend**: Koa.js, TypeORM (~79 entities), Koa middleware (koa-mongo, koa-typeorm, koa-knex, koa-redis, koa-s3)
- **Authentication**: Passport.js
- **Real-time**: Socket.io (진행중 작업의 실시간 현황 — 프론트엔드에서 Redis 구독, 백엔드/워커에서 발행)
- **Worker**: Express, cron-based background jobs, pm2 managed
- **Database**: MongoDB (primary), PostgreSQL/Citus (DualQueryClient — 아래 참고), Redis (pub-sub + 캐시), S3
- **Testing**: Cucumber BDD + Playwright E2E
- **Build**: npm (npm workspaces monorepo)
- **Runtime**: Node.js 22+
- **Docker**: Dockerfile.app (node:22-slim, frontend+api combined), Dockerfile.worker (python:3.9)
- **Deployment**: Jenkins pipelines

## Directory Structure
```
.
├── web/                           # Next.js frontend
│   └── src/components/ssts/       # React components
├── api/                           # Koa.js backend
│   ├── src/routes/ssts/           # Route definitions (81 TypeORM entities)
│   └── src/services/              # Business logic
├── worker/                        # Express background jobs
│   ├── cron/                      # Scheduled jobs
│   └── tasks/
├── lib/                           # Shared utilities & types
│   └── query-client/              # DualQueryClient (아래 상세 참고)
├── ai/                            # AI integration (prj22_ssts_interface — worker에서 직접 실행)
├── docs/                          # 개발 과정 AI 툴 컨텍스트 관리용 (제거 가능)
├── test/                          # Test suite
│   └── acceptance/                # Cucumber + Playwright E2E tests
├── .env.example                   # 64개 환경변수 정의
├── docker-compose.yml
├── Dockerfile.app                 # node:22-slim 기반
├── Dockerfile.worker              # python:3.9 기반
├── CLAUDE.md                      # Claude Code 컨텍스트 (기존 존재)
└── package.json
```

## Database Connections
- **MongoDB**: via koa-mongo (real-time inventory sync) — primary data source
- **PostgreSQL/Citus**: via koa-typeorm (entities), koa-knex (raw queries)
- **Redis**: via koa-redis (캐시 + pub-sub for Socket.io 실시간 갱신)
- **S3**: via koa-s3 (file uploads)

## DualQueryClient 상세
`lib/query-client/`의 DualQueryClient는 MongoDB→SQL 마이그레이션이 아닌 **MongoDB 데이터 소스 이원화**:
- **primary-client**: 기존 MongoDB collection 참조
- **secondary-client**: PostgreSQL→MongoDB 연동 프로세스(Citus에서 동기화된 데이터)의 결과물인 새 MongoDB collection 참조
- **현재 상태**: SQL로 전환된 엔티티 없음. 양쪽 모두 MongoDB를 참조하되, secondary는 Citus 데이터의 MongoDB 복제본을 사용

## AI Integration (ai/ 디렉토리)
- Worker 컨테이너(Dockerfile.worker, python:3.9) 안에서 `prj22_ssts_interface` Python 스크립트를 **직접 실행**
- 실행된 AI Python 스크립트에서 필요시 **워커로 HTTP 요청**을 통해 통신 (양방향: worker→AI script 실행, AI script→worker HTTP)

## MobX Store 구조
- **sstsStore.ts** (126KB): SSTS(수요예측/재고관리) 대시보드의 거의 모든 클라이언트 상태를 관리하는 중앙 store
- **exsightStore.ts** (76KB): **deprecated, 미사용** — 제거 가능
- 리팩토링 계획 없음

## Socket.io 실시간 기능
현재 진행 중인 작업(배치, 동기화 등)의 **실시간 현황 파악**에 사용:
- 프론트엔드에서 Redis를 구독 (pub-sub)
- 백엔드 및 워커에서 작업 상태를 Redis로 발행
- 프론트엔드가 발행된 정보를 받아 UI 자동 갱신

## Core Features (Business Logic)
- **SSTS Inventory Management**: 탑텐, 남성복 두 브랜드의 재고 관리
- **OOS (Out-of-Stock) Priority**: 품절 우선순위 관리
- **Warehouse Management**: 창고 관리 및 배송
- **RT (Real-time) Distribution**: 실시간 배송 분배
- **Pricing** [상태 미확인]: Legacy feature, 현재 사용 여부 [TODO: 확인 필요]
- **Stats Dashboard**: 통계 대시보드

## Build & Deploy

### Build
```bash
npm install
npm run build  # or yarn build
```

### Development
```bash
npm run dev
```

### Docker Build
```bash
# Frontend + API combined
docker build -f Dockerfile.app -t web_dashboard:latest .

# Worker
docker build -f Dockerfile.worker -t web_dashboard-worker:latest .
```

### Jenkins Deployment Pipelines
모든 파이프라인은 Branch strategy: `main = production`, feature branches = development 사용.

**Dev Environment (탑텐)**
- Pipeline: `web_dev_harbor_ssts_deploy.groovy`
- Trigger: 자동 또는 수동

**Dev Environment (남성복)**
- Pipeline: `web_dev_harbor_ssts_man_deploy.groovy`

**Production (탑텐)**
- Pipeline: `web_main_harbor_ssts_deploy`
- Branch: **반드시 main** (fixed)

**Production (남성복)**
- Pipeline: `web_main_harbor_ssts_man_deploy`
- Branch: **반드시 main** (fixed)

### Deploy Steps
1. Feature branch에서 작업 → Pull Request → Code Review
2. Merge to `main` branch
3. Jenkins pipeline 자동 트리거 (또는 수동 실행)
4. Docker image build & push to Harbor
5. Target server로 SSH 접근
6. Docker container pull, restart

## Common Operations

### Testing
```bash
# E2E tests with Playwright + Cucumber
npm run test:e2e

# Unit tests
npm run test
```

### Database Migrations (TypeORM)
```bash
npm run migration:generate
npm run migration:run
```

### Worker Management (pm2)
```bash
pm2 list
pm2 logs <job-name>
pm2 restart <job-name>
```

### MongoDB Aggregation Pipeline
Core aggregation schemas are defined in shared `lib/` files. Used for real-time inventory statistics.

## Troubleshooting

### Docker Build Failures
- Check Node.js version compatibility
- Verify `npm install` dependencies: `npm ci` for locked versions
- Check Dockerfile base image availability

### Real-time Updates Not Working
- Verify Socket.io connection: browser DevTools → Network → WS
- Check Redis connection in koa-redis middleware
- Verify MongoDB replica set for change streams

### TypeORM Entity Issues
- Run `npm run migration:generate` after entity changes
- Check database schema consistency
- Verify connection pool settings for Citus

### Worker/Cron Job Not Running
- Check pm2 logs: `pm2 logs`
- Verify system time for cron scheduling
- Check MongoDB/Redis connections for job persistence

## Key Files Reference
- Entry point (API): `api/src/index.ts`
- Entry point (Frontend): `web/pages/`
- Entry point (Worker): `worker/app.js`
- Routes: `api/src/routes/ssts/`
- Components: `web/src/components/ssts/`
- Tests: `test/acceptance/features/`

## Notes
- Socket.io를 통한 실시간 데이터 반영 중요
- Citus distributed tables 사용 시 distribution keys 확인 필수
- 배포 전 충분한 E2E 테스트 권장
- 프로덕션은 main branch only, feature branch는 dev 환경에만
