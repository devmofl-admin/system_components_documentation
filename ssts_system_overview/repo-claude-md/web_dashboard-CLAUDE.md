# web_dashboard CLAUDE.md

## Purpose
TypeScript 모노레포 for SSTS (재고 관리) 웹 대시보드 및 API. 프론트엔드(Next.js), 백엔드(Koa.js), 백그라운드 워커(Express)를 포함하는 통합 시스템.

## Tech Stack
- **Frontend**: Next.js, TypeScript, MobX (state management), React components
- **Backend**: Koa.js, TypeORM, Koa middleware (koa-mongo, koa-typeorm, koa-knex, koa-redis, koa-s3)
- **Authentication**: Passport.js
- **Real-time**: Socket.io
- **Worker**: Express, cron-based background jobs, pm2 managed
- **Database**: MongoDB, PostgreSQL/Citus, Redis, S3
- **Testing**: Cucumber BDD + Playwright E2E
- **Build**: npm/yarn
- **Docker**: Dockerfile.app (frontend+api combined), Dockerfile.worker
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
├── test/                          # Test suite
│   └── acceptance/                # Cucumber + Playwright E2E tests
├── docker-compose.yml
├── Dockerfile.app
├── Dockerfile.worker
└── package.json
```

## Database Connections
- **MongoDB**: via koa-mongo (real-time inventory sync)
- **PostgreSQL/Citus**: via koa-typeorm (entities), koa-knex (raw queries)
- **Redis**: via koa-redis (caching)
- **S3**: via koa-s3 (file uploads)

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
