# data_collection_py CLAUDE.md

## Purpose
Python data collection scripts for SSTS system. 다양한 데이터 소스(MariaDB, MongoDB, API)로부터 데이터를 수집하여 central data warehouse(Citus)로 로드.

## Tech Stack
- **Language**: Python 3.8+
- **Package Manager**: pip / poetry / Rye
- **Databases**: MariaDB, MongoDB, Citus (PostgreSQL)
- **ETL**: Custom scripts + scheduled via Airflow/Jenkins
- **Logging**: Python logging + structured logs
- **Testing**: pytest, unittest
- **CI/CD**: GitHub Actions / GitLab CI

## Repository Status
- **Active Maintenance**: 19 issues, 5 PRs
- **Contributors**: [TODO: 확인 필요]

## Directory Structure
```
data_collection_py/
├── scripts/                     # Collection scripts
│   ├── sync_mariadb.py          # MariaDB → Citus
│   ├── sync_mongodb.py          # MongoDB → Citus (legacy)
│   ├── sync_api.py              # API data collection
│   ├── sync_shop_data.py        # Shop master data
│   ├── sync_order_data.py       # Order transactions
│   ├── sync_inventory.py        # Inventory status
│   ├── incremental_sync.py      # Incremental updates
│   └── utils/
│       ├── db_connection.py     # DB connection handling
│       ├── logging_config.py    # Logging setup
│       ├── error_handling.py    # Retry logic + error handling
│       ├── data_validation.py   # Data quality checks
│       └── notifications.py     # Alert sending
├── config/
│   ├── config.yml               # Configuration file
│   ├── schema/                  # Data schema definitions
│   │   ├── mariadb_schema.json
│   │   ├── mongodb_schema.json
│   │   └── citus_schema.json
│   └── env.example
├── tests/
│   ├── unit/
│   │   ├── test_db_connection.py
│   │   ├── test_data_validation.py
│   │   └── test_utils.py
│   ├── integration/
│   │   ├── test_mariadb_sync.py
│   │   └── test_mongodb_sync.py
│   └── fixtures/
│       └── sample_data.json
├── logs/                        # .gitignored
│   ├── collection.log
│   └── errors.log
├── requirements.txt             # Python dependencies
├── .env                         # .gitignored
├── .env.example
├── setup.py
├── pytest.ini
├── README.md
└── Makefile
```

## Python Dependencies

### requirements.txt
```
# Database drivers
PyMySQL==1.1.0
pymongo==4.6.0
psycopg2-binary==2.9.9
SQLAlchemy==2.0.23

# Data processing
pandas==2.1.3
numpy==1.24.3

# Configuration
python-dotenv==1.0.0
PyYAML==6.0.1

# Logging & monitoring
python-json-logger==2.0.7

# Testing
pytest==7.4.3
pytest-cov==4.1.0
pytest-mock==3.12.0

# Utilities
requests==2.31.0
tenacity==8.2.3  # Retry logic
tqdm==4.66.1     # Progress bar
```

## Collection Scripts

### 1. sync_mariadb.py - MariaDB → Citus
```python
# Usage
python scripts/sync_mariadb.py \
    --source mariadb \
    --target citus \
    --table orders \
    --mode full  # or incremental

# What it does:
# 1. MariaDB에서 데이터 읽음
# 2. Data validation (schema 확인)
# 3. Transform (타입 변환, null 처리)
# 4. Citus에 bulk insert
# 5. Logging + error notifications
```

**Key features**:
- Batch loading (성능 최적화)
- Incremental sync (마지막 sync 시간 기반)
- Transaction rollback (실패 시)
- Row count validation

### 2. sync_mongodb.py - MongoDB → Citus (Legacy)
```python
# Usage
python scripts/sync_mongodb.py \
    --collection inventory \
    --target citus \
    --mode incremental

# Reads from MongoDB aggregation pipeline
# Transforms to Citus schema
# Legacy: 점진적으로 MariaDB로 마이그레이션 중
```

### 3. sync_api.py - External API Data
```python
# Usage
python scripts/sync_api.py \
    --endpoint https://api.supplier.com/products \
    --target citus \
    --auth-key $API_KEY

# Features:
# - Pagination handling
# - Rate limiting (respect API quotas)
# - Error retry (exponential backoff)
```

### 4. sync_shop_data.py - Shop Master Data
```python
python scripts/sync_shop_data.py --target citus

# One-time or periodic sync
# MariaDB shop_master → Citus
# 느린 변화 차원(SCD) 처리
```

### 5. sync_order_data.py - Order Transactions
```python
python scripts/sync_order_data.py --mode incremental

# High-volume transactional data
# 매 30분마다 incremental sync
# Citus sharding key: order_id
```

### 6. sync_inventory.py - Inventory Status
```python
python scripts/sync_inventory.py --full-refresh

# Daily full refresh
# MongoDB aggregation → Citus
# Real-time inventory levels
```

### 7. incremental_sync.py - Generic Incremental Sync
```python
python scripts/incremental_sync.py \
    --source mariadb \
    --target citus \
    --table sales \
    --watermark-column updated_at \
    --state-file .sync_state.json
```

## Core Utilities

### db_connection.py
```python
from scripts.utils.db_connection import (
    get_mariadb_connection,
    get_mongodb_connection,
    get_citus_connection
)

# Usage
with get_mariadb_connection() as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM orders LIMIT 100")
```

### logging_config.py
```python
# Setup structured logging
from scripts.utils.logging_config import setup_logging

logger = setup_logging(__name__)
logger.info("Sync started", extra={"table": "orders"})
```

### error_handling.py
```python
from scripts.utils.error_handling import retry, exponential_backoff

@retry(max_attempts=3, backoff=exponential_backoff)
def fetch_from_api(url):
    # Auto-retry on failure (exponential backoff)
    pass
```

### data_validation.py
```python
from scripts.utils.data_validation import validate_schema

# Validate against schema before loading
validate_schema(data, schema_file="config/schema/citus_schema.json")
```

### notifications.py
```python
from scripts.utils.notifications import notify_slack, notify_opsgenie

# On error
try:
    sync_mariadb_to_citus()
except Exception as e:
    notify_slack(f"Sync failed: {e}")
    notify_opsgenie("sync_failure")
```

## Configuration

### config.yml
```yaml
databases:
  mariadb:
    host: ${MARIADB_HOST}
    port: 3306
    user: ${MARIADB_USER}
    password: ${MARIADB_PASSWORD}
    database: ssts

  mongodb:
    uri: ${MONGODB_URI}
    database: ssts

  citus:
    host: ${CITUS_HOST}
    port: 5432
    user: ${CITUS_USER}
    password: ${CITUS_PASSWORD}
    database: ssts

sync:
  batch_size: 5000
  timeout_seconds: 300
  retry_attempts: 3
  log_level: INFO

notifications:
  slack_webhook: ${SLACK_WEBHOOK}
  opsgenie_key: ${OPSGENIE_KEY}
```

### .env (환경변수)
```
# Database connections
MARIADB_HOST=prod-db.mofl.ai
MARIADB_USER=sync_user
MARIADB_PASSWORD=<secret>

MONGODB_URI=mongodb://user:password@mongo.mofl.ai:27017/ssts

CITUS_HOST=citus-master.mofl.ai
CITUS_USER=sync_user
CITUS_PASSWORD=<secret>

# Notifications
SLACK_WEBHOOK=https://hooks.slack.com/...
OPSGENIE_KEY=<api-key>

# Logging
LOG_LEVEL=INFO
LOG_FILE=/var/log/data_collection.log
```

## Build & Deploy

### Local Development
```bash
# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env
# Edit .env with real credentials

# Run script
python scripts/sync_mariadb.py --table orders --mode full
```

### Testing
```bash
# Run all tests
pytest

# With coverage
pytest --cov=scripts tests/

# Specific test file
pytest tests/unit/test_db_connection.py -v

# Integration tests only
pytest tests/integration/ -v
```

### Deployment via Airflow
```python
# exsight_data_pipeline/dags/ssts/ingestion/
from airflow.operators.bash import BashOperator

sync_mariadb_task = BashOperator(
    task_id='sync_mariadb',
    bash_command='python /data_collection_py/scripts/sync_mariadb.py --table orders --mode incremental'
)
```

### Scheduled Execution
```bash
# Via cron (legacy)
0 6,12,18 * * * python /path/to/data_collection_py/scripts/sync_mariadb.py

# Via Airflow (preferred)
# See exsight_data_pipeline DAGs
```

## Common Operations

### Manual Data Sync
```bash
# Full refresh (all data)
python scripts/sync_mariadb.py --table orders --mode full

# Incremental (since last sync)
python scripts/sync_mariadb.py --table orders --mode incremental

# Verbose logging
python scripts/sync_mariadb.py --table orders --log-level DEBUG
```

### Check Sync Status
```bash
# View last sync timestamp
cat .sync_state.json

# Count rows in target
python -c "from scripts.utils.db_connection import get_citus_connection; \
    with get_citus_connection() as conn: \
        print(conn.execute('SELECT COUNT(*) FROM orders').fetchone())"
```

### Monitor Logs
```bash
# Real-time monitoring
tail -f logs/collection.log

# Search for errors
grep ERROR logs/collection.log

# Count sync attempts
grep 'Sync completed' logs/collection.log | wc -l
```

### Data Quality Checks
```bash
# Run validation
python scripts/utils/data_validation.py \
    --source citus \
    --table orders \
    --schema config/schema/citus_schema.json

# Sample data for inspection
python -c "from scripts.utils.db_connection import get_citus_connection; \
    with get_citus_connection() as conn: \
        result = conn.execute('SELECT * FROM orders LIMIT 10').fetchall(); \
        for row in result: print(row)"
```

## Troubleshooting

### Connection Failures
```
Error: Could not connect to MariaDB
```
- .env 자격증명 확인
- Host 접근성: `ping <host>`
- Firewall rules: port 3306 (MariaDB), 5432 (Citus) 열려있는지 확인

### Sync Timeout
```
Error: Query timeout after 300 seconds
```
- `batch_size` 감소 (config.yml)
- Network 지연 확인
- 대용량 테이블은 incremental mode 사용

### Data Validation Errors
```
Schema mismatch: expected integer, got string
```
- Source data type 확인
- Transform logic 검증 (data_validation.py)
- Sample data로 테스트

### Memory Issues
```
MemoryError: Unable to allocate XXX MB
```
- `batch_size` 감소
- Large table은 여러 번에 나누어 sync
- Citus에서 불필요한 데이터 정리

### Duplicate Data
```
Constraint violation: duplicate key value
```
- Incremental sync에서 watermark 재확인
- 이전 실패한 sync 상태 초기화
- Citus primary key 확인

## Testing Strategy

### Unit Tests
```python
# tests/unit/test_data_validation.py
import pytest
from scripts.utils.data_validation import validate_schema

def test_validate_schema_valid_data():
    data = [{'id': 1, 'name': 'test', 'price': 100.0}]
    schema = {'id': 'int', 'name': 'str', 'price': 'float'}
    assert validate_schema(data, schema) == True

def test_validate_schema_invalid_data():
    data = [{'id': 'invalid', 'name': 'test'}]
    schema = {'id': 'int', 'name': 'str'}
    with pytest.raises(ValueError):
        validate_schema(data, schema)
```

### Integration Tests
```python
# tests/integration/test_mariadb_sync.py
def test_mariadb_to_citus_sync():
    # Setup: insert test data to MariaDB
    # Execute: run sync script
    # Assert: verify data in Citus
    pass
```

## Key Files Reference
- **Main Scripts**: `scripts/sync_*.py`
- **Utilities**: `scripts/utils/`
- **Configuration**: `config/config.yml`
- **Tests**: `tests/`
- **Requirements**: `requirements.txt`

## Notes
- 모든 DB credentials는 .env에 저장 (절대 git에 commit 금지)
- Incremental sync는 watermark column 필수 (updated_at, modified_date 등)
- Citus는 distributed database이므로 sharding key 신경써야 함
- 대량 데이터는 batch mode로 성능 최적화
- 실패 시 자동 retry는 exponential backoff 사용
- 모든 sync는 로깅 + alerting 포함
- 테스트는 pytest로 관리, CI/CD 자동화 권장
