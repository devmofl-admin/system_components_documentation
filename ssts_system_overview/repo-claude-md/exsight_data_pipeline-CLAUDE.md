# exsight_data_pipeline CLAUDE.md

## Purpose
Airflow DAGs for data ingestion, transformation, and serving. 두 가지 활성 branch: (1) OLD Airflow (MongoDB 파이프라인, Jenkins 배포), (2) NEW Airflow (Citus + meltano + dbt, 직접 배포).

## Tech Stack
- **Orchestration**: Apache Airflow
- **Database**: Citus (PostgreSQL distributed)
- **Transform**: dbt (data_warehouse repo)
- **Ingestion**: meltano + custom Python scripts
- **Scheduler**: Celery workers
- **Deployment**: Docker Compose
- **Notifications**: Teams, OpsGenie

## Branch Strategy

### Master Branch (OLD)
- **Status**: Legacy (MongoDB 기반 파이프라인)
- **Deployment**: Jenkins pipelines
- **Consumer**: 기존 exsight_dash_daemon
- **State**: Deprecated, 유지보수 모드

### mf-seongbin-hong/issue859-new-airflow (NEW)
- **Status**: Active (현재 프로덕션)
- **Database**: Citus로 마이그레이션
- **Deployment**: Docker Compose on ds8
- **Features**:
  - Data asset tracking (Airflow Assets)
  - Data quality checks
  - dbt integration
  - Celery distributed execution

## NEW Airflow Architecture

### Deployment
- **Host**: ds8
- **Runtime**: Docker Compose
- **Services**:
  - Airflow webserver (API, UI)
  - Airflow scheduler (DAG 스케줄링)
  - Celery workers (분산 태스크 실행)
  - PostgreSQL (Airflow metadata DB)
  - Redis (Celery broker)

## DAGs Overview

### Ingestion DAGs (dags/ssts/ingestion/)

#### `sync_dynamic_data_citus.py` - 06:00
- **Purpose**: 동적 데이터 (MariaDB → Citus)
- **Sources**: MariaDB (transactional)
- **Targets**: Citus staging tables
- **Type**: Full or incremental (설정 기반)

#### `sync_static_data_citus.py` - 00:00
- **Purpose**: 정적 마스터 데이터 (MariaDB → Citus)
- **Sources**: Shop, Warehouse, Product categories
- **Targets**: Citus dimension tables
- **Frequency**: 매일 자정

#### `sync_mariadb_incremental_data_citus.py` - 매 30분
- **Purpose**: 자주 변경되는 데이터의 incremental sync
- **Sources**: MariaDB (order, sale, transaction)
- **Targets**: Citus (incremental tables)
- **Watermark**: Last sync timestamp 기반

#### `sync_mariadb_data_citus.py` - 09:00
- **Purpose**: 종일 누적 데이터 최종 동기화
- **Sources**: MariaDB
- **Targets**: Citus (full refresh)

#### `sync_dashboard_data.py` - [TODO: 시간 확인]
- **Purpose**: 대시보드용 특화 데이터 준비
- **Targets**: Redis (caching), MongoDB (aggregations)

### Transform DAGs (dags/ssts/transform/)

#### `dbt_without_ai.py` - 06:30
- **Purpose**: AI 예측 불필요한 모델 실행
- **Selector**: `daily_without_ai` (data_warehouse)
- **Dependencies**: `sync_dynamic_data_citus` (06:00) 완료 필요
- **Output**: Citus marts tables

#### `dbt_with_ai.py` - 08:00
- **Purpose**: AI 예측 결과를 포함한 모델 실행
- **Selector**: `daily_with_ai` (data_warehouse)
- **Dependencies**: `dbt_without_ai` + AI prediction service
- **Output**: Citus marts tables (with predictions)

#### `sync_active_shops_man.py` - 12:50
- **Purpose**: 남성복 브랜드 active shops 동기화
- **Source**: MariaDB (shop status)
- **Target**: Citus + predbox schema
- **Note**: predbox_distribution (12:55) 이전에 완료 필수

#### `predbox_distribution.py` - 12:50 (또는 12:55)
- **Purpose**: Logistics distribution 계산
- **Service**: predbox 마이크로서비스 호출
- **Dependencies**: active_shops_sync (12:50) 완료
- **Output**: Citus predbox schema

### Serving DAGs (dags/ssts/serving/)

#### `serve_performance.py` - Monday 09:00
- **Purpose**: 주간 성과 리포트 생성 및 배포
- **Source**: Citus marts
- **Target**: 대시보드, 이메일, S3

#### `performance_daily.py` - 22:00
- **Purpose**: 일일 성과 집계
- **Frequency**: 매일
- **Output**: Redis cache + 알림

## Key Components

### dbt Integration (dbt_tasks.py)

```python
# exsight_data_pipeline/dags/ssts/transform/dbt_tasks.py
def run_dbt(selector, full_refresh=False):
    # 1. data_warehouse repo pull (main branch)
    # 2. dbt profile 설정 (~/.dbt/profiles.yml)
    # 3. dbt run --selector {selector}
    # 4. 결과 로깅 및 에러 처리
```

### Data Assets (citus_ha.py)

Airflow Assets로 upstream data readiness 확인:
```python
# citus_ha.py
citus_dynamic_data = AssetMaterialization(
    name='citus_dynamic_data',
    source='MariaDB',
    description='동적 데이터 (매 30분 sync)'
)

# DAG에서 asset 사용
@task
def run_dbt():
    # citus_dynamic_data asset 로드 확인 후 실행
```

### Error Notifications (de_utils.py)

```python
# exsight_data_pipeline/dags/utils/de_utils.py
def notify_teams(message, severity='error'):
    # Teams Webhook으로 알림 전송
    # Severity: info, warning, error, critical

def notify_opsgenie(alert_name, details):
    # OpsGenie incident 생성 또는 자동 해결
```

## Build & Deploy

### Local Development
```bash
# Airflow 초기화
airflow db init

# DAGs 경로 확인
export AIRFLOW_HOME=/path/to/exsight_data_pipeline

# 로컬 Airflow 실행 (단일 프로세스)
airflow webserver -p 8080
airflow scheduler

# DAG 파일 체크
airflow dags list
airflow tasks list sync_dynamic_data_citus
```

### Docker Compose Deployment (ds8)

```bash
# 1. SSH to ds8
ssh ds8

# 2. 프로젝트 디렉토리
cd /root/exsight_data_pipeline

# 3. 최신 코드 pull
git checkout mf-seongbin-hong/issue859-new-airflow
git pull

# 4. Docker Compose 시작 (환경 설정 변경 시)
docker compose --profile worker down
docker compose --profile worker up --build -d

# 5. DAGs 자동 마운트 (볼륨으로 바인딩)
# → docker-compose.yml의 volumes 참고

# 6. 스케줄러 재시작 (DAG 변경 후)
docker compose restart airflow-scheduler
```

### DAG Deployment Flow
1. Feature branch에서 개발
2. Pull Request → Code Review
3. mf-seongbin-hong/issue859-new-airflow에 merge
4. Docker volume으로 자동 마운트
5. Scheduler가 자동으로 DAG 감지
6. 다음 스케줄 시간에 자동 실행

## Common Operations

### Run DAG Manually
```bash
# UI: Airflow web UI (http://ds8:8080)
# → DAG 선택 → 삼각형(▶) 클릭

# CLI
airflow dags trigger sync_dynamic_data_citus
airflow dags trigger predbox_distribution
```

### Check DAG Status
```bash
# Web UI
# → DAG Graph/Calendar view

# CLI
airflow dag-detail sync_dynamic_data_citus
airflow task-instance-list sync_dynamic_data_citus
```

### View Logs
```bash
# Docker logs
docker compose logs -f airflow-scheduler

# DAG run logs
airflow logs sync_dynamic_data_citus --dag-id sync_dynamic_data_citus

# Web UI
# → DAG → Run → Task → Log
```

### Debug Data Issues

```sql
-- Citus에서 데이터 확인
psql -h <citus-host> -U <user> -d ssts

SELECT COUNT(*) FROM staging.stg_order;
SELECT MAX(created_at) FROM staging.stg_order;
```

### Clear Task State (Retry)
```bash
# Failed task 재실행
airflow tasks clear \
  sync_dynamic_data_citus \
  -t sync_task \
  -s 2026-03-11

# DAG run 재실행
airflow dags clear sync_dynamic_data_citus \
  -s 2026-03-11 \
  -e 2026-03-11
```

## Configuration

### Environment Variables
Docker Compose의 `.env` 파일:
```
AIRFLOW__CORE__EXECUTOR=CeleryExecutor
AIRFLOW__CELERY__BROKER_URL=redis://redis:6379/0
AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql://user:password@postgres:5432/airflow

CITUS_HOST=<citus-host>
CITUS_PORT=5432
CITUS_USER=<user>
CITUS_PASSWORD=<password>
CITUS_DATABASE=ssts

MARIADB_HOST=<mariadb-host>
MARIADB_USER=<user>
MARIADB_PASSWORD=<password>

TEAMS_WEBHOOK_URL=<webhook>
OPSGENIE_API_KEY=<key>
```

### Airflow Configuration
`airflow.cfg` (또는 환경변수 AIRFLOW__* 로 override):
```ini
[core]
parallelism = 32
max_active_runs_per_dag = 2

[celery]
worker_concurrency = 8
```

## Monitoring & Alerting

### Airflow UI
- **URL**: http://ds8:8080
- **Features**: DAG 상태, Task log, SLA monitoring

### Alert Triggers
DAG failure 시 자동 트리거 (on_failure_callback):
```python
def alert_on_failure(context):
    notify_teams(
        f"DAG {context['dag'].dag_id} failed",
        severity='error'
    )

dag = DAG(
    ...,
    on_failure_callback=alert_on_failure
)
```

### Celery Monitoring
```bash
# Worker 상태 확인
docker compose exec celery-worker celery -A airflow.executors.celery_executor inspect active

# Queue 상태
docker compose exec celery-worker celery -A airflow.executors.celery_executor inspect queues
```

## Troubleshooting

### DAG Not Showing in UI
```bash
# DAG 파일 syntax 오류 확인
airflow dags list

# 상세 에러 메시지
python dags/ssts/ingestion/sync_dynamic_data_citus.py
```

### Task Stuck in Running State
```bash
# Task 강제 실패 처리
airflow tasks failed-dependencies <dag_id> <task_id>

# 또는 clear + retry
airflow tasks clear <dag_id> -t <task_id>
```

### Citus Connection Issues
- dbt_tasks.py에서 profile 설정 확인
- ~/.dbt/profiles.yml 존재 여부 확인
- Citus host/port/credentials 재확인

### dbt Run Failure
```bash
# dbt 직접 실행 테스트
cd data_warehouse
dbt run --selector daily_without_ai --debug

# 또는 Docker container에서
docker compose exec airflow-scheduler \
  bash -c "cd /data_warehouse && dbt run"
```

### Celery Worker Not Processing Tasks
```bash
# Redis 연결 확인
docker compose exec redis redis-cli ping

# Worker 로그 확인
docker compose logs -f celery-worker

# Worker 재시작
docker compose restart celery-worker
```

### Memory/Performance Issues
```bash
# Celery task pool 조정 (docker-compose.yml)
CELERY_POOL=prefork  # default
CELERY_POOL=solo     # single threaded (테스트용)

# Max task timeout 설정
CELERY_TASK_TIME_LIMIT=3600
```

## Testing

### DAG Validation
```bash
# DAG import 테스트
python -m py_compile dags/ssts/transform/dbt_without_ai.py

# Airflow syntax 체크
airflow dags test sync_dynamic_data_citus 2026-03-11
```

### Local DAG Run
```bash
# Development mode (pm2 또는 로컬)
airflow webserver -p 8080 &
airflow scheduler &

# DAG 트리거
airflow dags trigger sync_dynamic_data_citus
```

## Key Files Reference
- **DAGs**: `dags/ssts/` (ingestion, transform, serving)
- **dbt Integration**: `dags/utils/dbt_tasks.py`
- **Assets**: `dags/utils/citus_ha.py`
- **Utilities**: `dags/utils/de_utils.py` (alerts, logging)
- **Docker**: `docker-compose.yml`
- **Config**: `.env` (environment variables)

## Notes
- NEW Airflow (mf-seongbin-hong/issue859-new-airflow)가 현재 프로덕션
- 모든 데이터는 Citus로 통합 (MongoDB legacy 제거 중)
- DAG 스케줄 순서 엄수: 06:00 (ingestion) → 06:30 (dbt) → 08:00 (dbt with ai) → 12:50 (predbox)
- Teams + OpsGenie 통합으로 24/7 모니터링
- Celery workers는 대량 병렬 처리 가능 (설정 기반)
- dbt profile 반드시 존재해야 함 (dbt_tasks.py에서 생성 또는 사전 설정)
