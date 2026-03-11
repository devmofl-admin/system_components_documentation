# predbox CLAUDE.md

## Purpose
TypeScript 마이크로서비스 for logistics distribution. Citus DB에서 dbt로 생성된 데이터를 읽어 배송 분배 알고리즘 실행.

## Tech Stack
- **Language**: TypeScript/JavaScript
- **Runtime**: Node.js
- **Database**: Citus (PostgreSQL distributed)
- **Container**: Docker
- **Scheduling**: Airflow DAG (external trigger)
- **Port**: 42340

## Architecture

### Deployment
- **Host**: ds8 (주 배포 위치)
- **Container**: Docker container (standalone)
- **Database**: Citus DB (predbox schema에서 dbt 테이블 읽음)

### Scheduling
- **Distribution Job**: 매일 12:55에 Airflow DAG `transform/predbox_distribution.py`에서 트리거
- **Active Shop Sync**: 12:50 (MariaDB → Citus)
- **Data Ready**: 12:50까지 모든 데이터 준비 완료되어야 함

## Directory Structure
```
predbox/
├── src/
│   ├── index.ts              # Application entry point
│   ├── api/                  # Express API routes
│   ├── services/             # Business logic (distribution algorithm)
│   ├── models/               # TypeScript interfaces
│   └── db/                   # Citus connection & queries
├── docker/
│   └── Dockerfile
├── .env.example
├── package.json
└── tsconfig.json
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

## Key Files
- **Entry**: `src/index.ts`
- **API Routes**: `src/api/routes.ts`
- **Distribution Logic**: `src/services/distributionService.ts`
- **DB Queries**: `src/db/citusCounts.ts`

## Notes
- Citus는 distributed PostgreSQL이므로 distribution keys 주의 필요
- 12:55 이전에 모든 upstream data 준비 필수
- 배포 전 local에서 Citus connection 테스트 권장
- Dockerfile은 multi-stage build 권장 (TypeScript 컴파일 시간 단축)
