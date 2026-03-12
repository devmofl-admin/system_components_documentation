# predbox CLAUDE.md

## Purpose
TypeScript 마이크로서비스 for logistics distribution. Citus DB에서 dbt로 생성된 데이터를 읽어 배송 분배 알고리즘 실행.

## Tech Stack
- **Backend**: NestJS (TypeScript), Passport.js (JWT auth), TypeORM
- **Frontend**: React 19 + Vite, Zustand (state), React Query, Tailwind CSS
- **Visualization**: deck.gl (mapbox), maplibre-gl, plotly.js
- **Runtime**: Node.js 20+ (>=18 required)
- **Database**: PostgreSQL 15 (Citus distributed), schema: `predbox`
- **Python**: Distribution CLI framework (subprocess 호출, timeout 120s)
- **Container**: Docker multi-stage (Node 20-alpine + Nginx + Supervisord + Python 3)
- **Scheduling**: Airflow DAG (external trigger)
- **Ports**: Production: 42333 (frontend), 42334 (backend) / Test: 42335, 42336
- **Auth**: JWT + Cookie, RBAC (Admin, User, Viewer)
- **API Docs**: Swagger at `/api-docs`

## Architecture

### Deployment
- **Host**: ds8 (주 배포 위치)
- **Container**: Docker container (standalone)
- **Database**: Citus DB (predbox schema에서 dbt 테이블 읽음)

### Scheduling
- **Distribution Job**: 매일 12:55에 Airflow DAG `transform/predbox_distribution.py`에서 트리거
- **Active Shop Sync**: 12:50 (MariaDB → Citus)
- **Data Ready**: 12:50까지 모든 데이터 준비 완료되어야 함

## Directory Structure (코드 확인)
```
predbox/
├── backend/                     # NestJS API
│   ├── src/
│   │   ├── app.module.ts        # Main module (TypeORM config: pool 5-30, timeout 15s)
│   │   ├── auth/                # JWT auth (cookie + JWT strategy, RBAC)
│   │   ├── locations/           # Shop/warehouse location 관리
│   │   ├── transfers/           # 매장 간 이동 + adequacy 분석
│   │   ├── product-table/       # 제품 재고/가용성
│   │   ├── pending-transfer/    # 보류 이동 추적
│   │   ├── active-shops/        # 활성 매장/창고 관리
│   │   ├── reviewer/            # 리뷰/승인 워크플로우
│   │   ├── shop-metrics/        # 매장 적정성/영향 분석
│   │   ├── filter-set/          # 저장된 필터 설정
│   │   ├── final-qty-change-log/ # 재고 변경 감사 로그
│   │   └── distribution/        # Python CLI 통합 (재고 최적화)
│   └── .env.example
├── frontend/                    # React 19 + Vite
│   ├── src/
│   │   ├── pages/               # 라우트 페이지
│   │   ├── features/            # 기능 모듈
│   │   ├── shared/              # 공통 유틸리티/위젯
│   │   └── entities/            # 타입 정의
│   └── .env.example
├── packages/shared-types/       # 공유 TypeScript 타입
├── distribution/                # Python CLI 배포 프레임워크
├── docker-compose.yml           # Dev (postgres:15 + backend + frontend)
├── Dockerfile                   # Production multi-stage
└── package.json                 # npm workspaces monorepo
```

## Build & Deploy

### Local Development
```bash
npm install
npm run dev          # TypeScript watch + dev server
```

### Build for Production
```bash
npm run build        # Compile TypeScript to JS
npm start            # Run compiled JS
```

### Docker Build & Deploy
1. **SSH to ds8**
   ```bash
   ssh ds8
   cd predbox
   ```

2. **Pull Latest Changes**
   ```bash
   git pull
   ```

3. **Build & Run**
   ```bash
   docker rm -f predbox
   docker build -t predbox:latest .
   docker run -d \
     --name predbox \
     -p 42340:42340 \
     -e CITUS_HOST=<citus-host> \
     -e CITUS_USER=<user> \
     -e CITUS_PASSWORD=<password> \
     predbox:latest
   ```

## Common Operations

### Check Running Container
```bash
docker ps | grep predbox
docker logs predbox       # View logs
docker logs -f predbox    # Follow logs
```

### Restart Service
```bash
docker restart predbox
```

### Health Check
```bash
curl http://ds8:42340/health  # Expected: 200 OK
```

### Run Distribution Job Manually
```bash
# Via Airflow UI or CLI
airflow dags trigger transform_predbox_distribution
```

## Database Access

### Citus Connection
- **Host**: [TODO: 확인 필요]
- **Database**: predbox
- **Schema**: predbox
- **Key Tables**: (dbt로 생성됨 - 예상)
  - `staging_*`: Raw data from MariaDB
  - `marts_distribution_*`: Final distribution data

### Query Example
```sql
SELECT * FROM predbox.marts_distribution_current;
```

## Configuration

### Environment Variables
`.env` 파일에서 설정 (git ignored):
```
CITUS_HOST=<database-host>
CITUS_PORT=5432
CITUS_USER=<user>
CITUS_PASSWORD=<password>
CITUS_DATABASE=predbox
NODE_ENV=production
PORT=42340
```

### Secrets Management
- 모든 credentials는 `.env`에 저장 (절대 git에 commit 금지)
- Jenkins/Airflow에서 환경변수 주입

## Troubleshooting

### Container Won't Start
```bash
docker logs predbox  # 에러 메시지 확인
docker inspect predbox  # 상세 정보
```

### Database Connection Failures
- Citus DB가 실행 중인지 확인
- 네트워크 연결 확인: `ping <citus-host>`
- 자격증명 재확인
- Firewall rules: port 5432 열려있는지 확인

### Distribution Job Not Running
- Airflow DAG 상태 확인: 12:55 트리거 설정 확인
- Active shop sync (12:50) 완료 여부 확인
- Predbox 서비스 logs 확인: `docker logs -f predbox`

### Performance Issues
- Citus query slow log 확인
- Distributed table join strategy 확인
- dbt model refresh 상태 확인 (data_warehouse repo)

## Testing

### Unit Tests
```bash
npm run test
```

### Integration Tests (Against Citus)
```bash
npm run test:integration
```

### API Endpoint Testing
```bash
curl http://ds8:42340/api/distribution/status
```

## API Endpoints (주요)
- `POST /auth/login`, `POST /auth/logout`, `GET /auth/check` — 인증
- `GET/POST /transfers` — 이동 주문 목록/생성
- `GET /transfers/adequacy-detail` — 적정성 분석
- `POST /reviewer/target-items`, `/review-data`, `/chart-data` — 리뷰 워크플로우
- `GET/POST/PUT/DELETE /active-shops` — 활성 매장 CRUD
- `POST /shop-metrics/shop-metrics` — 매장 메트릭 계산

## Key Files
- **Backend Entry**: `backend/src/main.ts`
- **App Module**: `backend/src/app.module.ts` (TypeORM + DB 설정)
- **Distribution**: `backend/src/distribution/` (Python subprocess 호출)
- **Frontend Entry**: `frontend/src/main.tsx`
- **Shared Types**: `packages/shared-types/`

## Notes
- Citus는 distributed PostgreSQL이므로 distribution keys 주의 필요
- 12:55 이전에 모든 upstream data 준비 필수
- Production은 Nginx + Node.js + Python을 supervisord로 관리
- Distribution CLI: Python subprocess (DISTRIBUTION_PYTHON_PATH 환경변수 필요)
- DB pool: 5-30 connections, connection timeout 15s, idle timeout 30s
- Jenkins pipeline: predbox_deploy.groovy (main push → ds8 자동 배포)
