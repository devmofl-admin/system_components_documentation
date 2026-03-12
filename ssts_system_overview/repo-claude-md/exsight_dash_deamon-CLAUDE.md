# exsight_dash_daemon CLAUDE.md

## Purpose
Node.js/JavaScript 배치 데몬 for SSTS 데이터 동기화 및 집계. MongoDB로부터 데이터를 읽어 aggregation pipeline으로 처리, 여러 대상(Citus, HDFS, MongoDB)으로 쓰기.

## Tech Stack
- **Runtime**: Node.js 16 LTS (Dockerfile base: python:3.9 + NodeSource 16)
- **Web Server**: Express 4.18.1 API server
- **Scheduling**: node-cron 3.0.2 + pm2 (프로세스 관리)
- **Databases**: MongoDB 4.2.2, MySQL2 3.14.1, PostgreSQL (pg 8.12.0), Redis 4.0.1
- **Python Scripts**: Child process로 spawn (insert_*.py, update_*.py) — pymongo, pandas, numpy
- **Spark**: PySpark (hf-master:7077, 3 cores, 20GB executor, 800GB driver)
- **Monitoring**: prom-client 15.1.3 (/metrics endpoint)
- **Alerting**: opsgenie-sdk 0.5.1 + Teams
- **Logging**: pino 9.6.0
- **Deployment**: Docker container (python:3.9 base + Node.js 16) managed by pm2
- **Timezone**: Asia/Seoul (UTC+9)
- **Ports**: ds0: 58401/58402 (prod), ds8: 42203/42204 (test)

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

## Batch Processes (7 총, 코드 확인됨)

### Schedule Overview (코드 기반 정확한 스케줄)

#### batch_ssts.js (Production SSTS - 5 jobs)
| Time  | Function | Description |
|-------|---------|-------------|
| 06:16 | `syncSsts()` | 탑텐 재고/판매 데이터 동기화 |
| 06:40 | `preAggForPricing()` | Pricing용 사전 집계 |
| 08:45 | `sparkForPricing()` | Spark 기반 가격 처리 |
| 12:00 | `syncSstsAtAfter()` | 오후 추가 동기화 |
| 18:00 | `updateV3aidev()` | AI dev 버전 업데이트 |

#### batch_ssts_man.js (Production SSTS_MAN - 5 jobs)
| Time  | Function | Description |
|-------|---------|-------------|
| 06:12 | `syncSstsMan()` | 남성복 재고/판매 데이터 동기화 |
| 06:30 | `preAggForPricing()` | Pricing용 사전 집계 (ssts_man) |
| 08:30 | `sparkForPricing()` | Spark 가격 처리 (ssts_man) |
| 12:00 | `syncSstsManAtAfter()` | 오후 추가 동기화 |
| 18:00 | `updateV3aidev()` | AI dev 버전 업데이트 |

#### batch_prediction.js (1 job)
| Time  | Function | Description |
|-------|---------|-------------|
| 08:30 | `insertPredictionToCitus()` | ensemble.pkl → Citus AI prediction 테이블 (insert_operation_to_citus.py) |

#### init_daily.js (02:30 - 4 parallel jobs)
| Target | Description |
|--------|-------------|
| ssts/live | prediction, suggest_in, warehouse 등 9개 collection drop + 119개 aggregation 필드 reset |
| ssts_man/live | 동일 |
| ssts/dev | 동일 |
| ssts_man/dev | 동일 |

#### batch_sold_out.js (02:30)
| Function | Description |
|---------|-------------|
| `updateSoldOut()` | update_hdfs_for_dist_in_out.py (ssts & ssts_man) → HDFS |

#### batch_ssts_dev.js (Dev - 3 jobs: 12:00, 12:00, 20:10)
#### batch_ssts_man_dev.js (Dev - 3 jobs: 08:00, 10:00, 00:20)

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
- Databases: `ssts`, `ssts_dev`, `ssts_man`, `ssts_man_dev` + aggregation DB: `aggr`, `aggr_dev`
- Collections: forecast_mix_ta_mix, warehouse, standing_stock, shop, prdt_setting, suggest_in, prediction, shop_rank, size_rank, shop_discount, end_of_sales
- Connection: `global.js`에서 aggregation pipeline 정의

### MySQL
- 별도 인스턴스: ssts, ssts_dev, ssts_man, ssts_man_dev
- 용도: level metadata, restrictions, SKU configurations, user data

### Citus (PostgreSQL Distributed)
- ai_prediction 테이블 (ensemble forecast 삽입)
- predbox schema, marts_* tables
- Used by: predbox service

### Redis
- 용도: 실시간 suggestion 업데이트용 cache & message queue

### Spark
- Master: hf-master:7077
- 설정: 3 cores, 20GB executor, 800GB driver memory, 1000 shuffle partitions
- 용도: sparkForPricing, HDFS distribution 추적

### HDFS
- Writing: batch_sold_out → update_hdfs_for_dist_in_out.py
- 추가: update_hdfs_for_stock.py, update_hdfs_for_latest_stock.py, update_hdfs_for_static.py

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

## Core Files (코드 분석 결과)
- **app.js**: 772KB — Express entry + 모든 cron 스케줄 정의
- **ssts_common.js**: 220KB — 핵심 비즈니스 로직 (OpsGenie, Teams alert 포함)
- **ssts_pricing.js**: 120KB — 가격 처리 로직
- **ssts_pricing_dev.js**: 121KB — 가격 처리 dev 버전
- **global.js**: MongoDB aggregation schema 전체 정의
- **src/oos/**: suggestion.js (품절 추천), restore.js (복원), utils.js

## Python Scripts (third_party/python/, 36개+)
**데이터 삽입**: insert_operation_to_citus.py, insert_sku.py, insert_wh_sku.py, insert_shop_rank.py, insert_size_rank.py, insert_shop_discount.py, insert_end_of_sales.py, insert_ssts_suggest.py, insert_expand_index_of_prediction.py
**HDFS 동기화**: update_hdfs_for_dist_in_out.py, update_hdfs_for_stock.py, update_hdfs_for_latest_stock.py, update_hdfs_for_static.py, update_hdfs_for_ssts_active.py
**집계/가격**: update_pricing_aggr.py, update_pricing_sesn_sale_rate.py, update_discount.py, update_level_data.py (+ 7개 변형)
**공통**: common.py (DB 연결, 테이블 매핑, 도메인 유틸리티)

## Notes
- 모든 배치는 시간 순서대로 실행 (02:30 → 06:12 → ...)
- Python scripts는 Node process의 환경변수 상속
- Citus write는 distributed table keys 고려 필수
- pm2 프로세스 수와 시스템 리소스 모니터링 중요
- 배포 전 staging 환경(batch_ssts_dev)에서 테스트 권장
- sparkForPricing: 코드에 여전히 존재 (08:30/08:45 스케줄), Spark master hf-master:7077 사용
- 데이터 계층 구조: Shop → Product → Color → Size
