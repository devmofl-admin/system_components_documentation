# exsight_dash_daemon CLAUDE.md

## Purpose
Node.js/JavaScript 배치 데몬 for SSTS 데이터 동기화 및 집계. MongoDB로부터 데이터를 읽어 aggregation pipeline으로 처리, 여러 대상(Citus, HDFS, MongoDB)으로 쓰기.

## Tech Stack
- **Runtime**: Node.js/JavaScript
- **Web Server**: Express API server
- **Scheduling**: Node cron + pm2 (프로세스 관리)
- **Databases**: MongoDB, Citus, HDFS
- **Python Scripts**: Child process로 spawn (insert_*.py, update_*.py)
- **Monitoring**: Prometheus metrics (/metrics endpoint)
- **Alerting**: OpsGenie + Teams
- **Deployment**: pm2 process manager
- **Port**: [TODO: 확인 필요]

## Deployment
- **Host**: ds0 (Docker container, pm2 managed)
- **Git Account**: mf-devops-flow
- **SSH Key**: ~/.jenkins/

## Directory Structure
```
exsight_dash_daemon/
├── app.js                        # Express entry point
├── cli.js                        # CLI tool for manual batch runs
├── global.js                     # MongoDB aggregation schemas
├── ssts_common.js                # Core batch logic (OpsGenie, Teams alerts)
├── init_daily.js                 # Daily reset job (02:30)
├── batch_ssts.js
├── batch_ssts_man.js
├── batch_ssts_dev.js
├── batch_ssts_man_dev.js
├── batch_sold_out.js
├── third_party/
│   └── python/                   # Python scripts for data operations
│       ├── insert_*.py
│       └── update_*.py
├── metrics/
│   └── prom.js                   # Prometheus metric exports
├── package.json
└── docker-compose.yml
```

## Batch Processes (6 총)

### Schedule Overview
| Time  | Process | Description |
|-------|---------|-------------|
| 02:30 | `init_daily` | Daily reset (MongoDB collections 초기화) |
| 02:30 | `batch_sold_out` | HDFS에 품절 데이터 쓰기 |
| 06:12 | `batch_ssts_man` | syncSstsMan: 남성복 재고 집계 |
| 06:16 | `batch_ssts` | syncSsts: 탑텐 재고 집계 |
| 06:30 | `preAggForPricing` | Citus에 가격 관련 데이터 준비 |
| 06:40 | `preAggForPricing` (cont) | - |
| 08:30 | `sparkForPricing` | [LEGACY - 상태 미확인] Spark 기반 가격 처리 |
| 08:45 | `sparkForPricing` (cont) | - |
| 12:00 | `syncSstsAtAfter` | Noon sync: 탑텐 재고 업데이트 |
| 12:00 | `syncSstsManAtAfter` | Noon sync: 남성복 재고 업데이트 |
| 18:00 | `updateV3aidev` | Update AI dev environment |

### Process Details

#### `batch_ssts` & `batch_ssts_man`
- MongoDB aggregation으로 재고 데이터 집계
- 결과를 MongoDB 및 Citus에 쓰기
- Used by: web_dashboard, 예측 모델

#### `batch_ssts_dev` & `batch_ssts_man_dev`
- Development 환경 동등 배치
- 같은 로직, 다른 데이터 소스

#### `batch_sold_out`
- 품절 상품 데이터를 HDFS로 내보내기
- Daily reset (02:30) 이후 실행

#### `init_daily`
- **Time**: 02:30 매일
- **Task**: MongoDB collections 초기화
- 새로운 날의 배치 프로세스를 위한 준비

## Build & Deploy

### Local Development
```bash
npm install
npm start        # Run app.js (Express API only, cron jobs X)
```

### Run Single Batch (Manual)
```bash
# CLI tool 사용
node cli.js run batch_ssts         # batch_ssts 실행
node cli.js run batch_ssts_man     # batch_ssts_man 실행

# 특정 step만 실행
node cli.js run-step batch_ssts <step-name>
```

### Docker Container Deploy (ds0)
```bash
# SSH to ds0
ssh ds0

# Navigate to repo
cd /root/exsight_dash_daemon

# Pull latest
git pull

# Restart via pm2
pm2 restart batch_ssts
pm2 restart batch_ssts_man
pm2 restart batch_sold_out
pm2 restart init_daily

# Or restart all
pm2 restart all
```

## Process Management (pm2)

### Check Status
```bash
pm2 list
pm2 status
```

### View Logs
```bash
pm2 logs batch_ssts          # Real-time log streaming
pm2 logs batch_ssts --lines 100  # Last 100 lines
pm2 show batch_ssts          # Detailed process info
```

### Restart Services
```bash
pm2 restart batch_ssts
pm2 kill                     # 모든 pm2 프로세스 종료
pm2 start app.js --name exsight_dash_daemon
```

## Database Connections

### MongoDB
- Connection: `global.js`에서 aggregation pipeline 정의
- Collections:
  - `ssts` / `ssts_man`: 재고 데이터
  - Aggregated outputs (배치별로 다름)

### Citus (PostgreSQL Distributed)
- Writing aggregated data
- Tables: predbox schema, marts_* tables
- Used by: predbox service

### HDFS
- Writing: batch_sold_out
- Path: [TODO: 확인 필요]

## Monitoring & Alerting

### Prometheus Metrics
```bash
curl http://ds0:<port>/metrics
```

Exported metrics:
- `batch_duration_seconds`: 배치 실행 시간
- `batch_errors_total`: 배치 실패 count
- `data_rows_processed`: 처리된 행 수

### Alerting
- **OpsGenie**: ssts_common.js에 통합, 배치 실패 시 트리거
- **Teams**: OpsGenie과 연동, Teams 채널로 알림

### Configure Alerts
`ssts_common.js`의 alert 함수 참조:
```javascript
// Example
sendAlert('batch_ssts failed', 'error', {
  timestamp: new Date(),
  error: err.message
})
```

## Configuration

### Environment Variables
`.env` 파일 (git ignored):
```
MONGODB_URI=mongodb://host:port/db
CITUS_HOST=<citus-host>
CITUS_USER=<user>
CITUS_PASSWORD=<password>
HDFS_NAMENODE=<hdfs-host>:8020
OPSGENIE_API_KEY=<key>
TEAMS_WEBHOOK_URL=<webhook>
NODE_ENV=production
```

## Common Operations

### Run Batch Manually
```bash
node cli.js run batch_ssts
```

### Debug Aggregation Pipeline
`global.js`에서 aggregation schema 확인. MongoDB Compass에서 test:
```javascript
db.ssts.aggregate([...schema])
```

### Check Data Flow
1. MongoDB에서 소스 데이터 확인
2. Aggregation 결과 확인
3. Citus/HDFS 쓰기 확인

### Scale Batches
- pm2 cluster mode 설정 (여러 프로세스 병렬 실행)
- [TODO: 현재 설정 확인 필요]

## Troubleshooting

### Batch Not Running
- pm2 status 확인: `pm2 list`
- Logs 확인: `pm2 logs batch_name`
- Cron schedule 설정 재확인 (app.js)
- System time 확인

### Database Connection Failures
- MongoDB connection string 확인
- Citus host/port/credentials 확인
- Network connectivity: `ping <host>`

### Data Inconsistency
- MongoDB aggregation logic 확인
- Null/undefined 처리 검증
- Batch 순서 확인 (ssts_man은 ssts 이후 실행?)

### Python Script Errors
```bash
# third_party/python/ 스크립트 직접 실행
python third_party/python/insert_*.py
```
- 환경변수 확인 (Node process에서 상속)
- Python 라이브러리 설치 확인

### OpsGenie/Teams Alerts Not Sending
- Webhook URL 유효성 확인
- API key 권한 확인
- Network proxy 설정 확인

## Testing

### Unit Tests
```bash
npm test
```

### Integration Tests
```bash
npm run test:integration  # Real DB 연결 필요
```

### Manual Data Verification
```bash
# CLI로 배치 실행 후 결과 검증
node cli.js run batch_ssts
# → MongoDB, Citus 데이터 확인
```

## Key Files Reference
- **Entry**: `app.js`
- **CLI**: `cli.js`
- **Aggregation Schemas**: `global.js`
- **Core Logic**: `ssts_common.js`
- **Daily Reset**: `init_daily.js`
- **Alerts**: `ssts_common.js` → `sendAlert()`
- **Metrics**: `metrics/prom.js`

## Notes
- 모든 배치는 시간 순서대로 실행 (02:30 → 06:12 → ...)
- Python scripts는 Node process의 환경변수 상속
- Citus write는 distributed table keys 고려 필수
- pm2 프로세스 수와 시스템 리소스 모니터링 중요
- 배포 전 staging 환경(batch_ssts_dev)에서 테스트 권장
- sparkForPricing은 현재 legacy status [TODO: 사용 여부 확인]
