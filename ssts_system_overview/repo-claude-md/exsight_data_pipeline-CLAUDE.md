# exsight_data_pipeline CLAUDE.md

## Purpose
Airflow DAGs for data ingestion, transformation, and serving. **두 Airflow 모두 프로덕션으로 운영 중** (역할 분리):
- **(1) OLD Airflow** (master) — **MongoDB 적재 담당**, Jenkins 배포, Airflow 2.3.2
- **(2) NEW Airflow** (mf-seongbin-hong/issue859-new-airflow) — **Citus 적재 담당**, Docker Compose, **Airflow 3.1.5**

## Tech Stack (NEW Airflow)
- **Orchestration**: Apache Airflow 3.1.5 (SDK-based DAGs)
- **Python**: 3.12.12 (Dockerfile: python:3.12.12-bookworm)
- **Database**: Citus HA (PostgreSQL distributed, wan02.mofl.ai:44433)
- **Transform**: dbt-postgres 1.9.0 (data_warehouse repo auto-pull)
- **Ingestion**: Meltano (tap-postgres, tap-mysql, tap-mongodb → target-citus)
- **Executor**: CeleryExecutor (Redis Sentinel HA broker, PostgreSQL result backend)
- **Data Frames**: Polars + Pandas + ConnectorX + PyArrow
- **Deployment**: Docker Compose with profiles (worker/non-worker/init/edge-worker)
- **Notifications**: Microsoft Teams (Power Automate webhook) + OpsGenie
- **Monitoring**: Flower (Celery UI, port 5555)
- **Auth**: FAB Auth Manager (role-based access)

## Branch Strategy

### Master Branch (OLD) ← 프로덕션 (MongoDB 적재)
- **Status**: **Active production** — MongoDB 데이터 적재 파이프라인 담당
- **Airflow**: 2.3.2, Python 3.8.8
- **DAGs**: 99개 파일, 87개 활성 (ssts/61, ssts_man/27, weather/4, stock_kr/2 등)
  - `unused/` 5개 DAG: **완전 폐기됨** (삭제 가능)
  - `test/` DAG: 개발 서버 트리거/로깅용, **현재 미사용**
  - Weather DAG: 공공데이터포털 API 기반 기상 수집 (mid_weather, short_weather)
  - Stock Korea/OpenDart DAG: **서비스에 영향 없음, 과거 프로젝트 중단분** (삭제 가능)
  - 인프라 모니터링 DAG (5분 주기): **2024년 3월 이후 중지됨** (삭제 가능)
- **Oracle Provider**: 코드에 존재하나 **현재 Oracle 연결 사용하지 않음** (제거 가능)
- **Deployment**: Jenkins pipelines
- **Consumer**: 기존 exsight_dash_daemon
- **src/main.py** (127KB, 2,927줄): CLI 기반 진입점(Entry Point). sys.argv 기반으로 60여 개 파이프라인 작업을 분기 실행하는 디스패처(Dispatcher). 리팩토링 계획 없음.

### mf-seongbin-hong/issue859-new-airflow (NEW) ← 프로덕션 (Citus 적재)
- **Status**: **Active production** on ds8 — Citus 데이터 적재 파이프라인 담당
- **Airflow**: 3.1.5, Python 3.12.12
- **DAGs**: 10개 활성
- **Deployment**: Docker Compose (git pull → docker compose up)
- **data_collection_py**: Docker 볼륨으로 마운트되어 있으나 **NEW Airflow에서는 사용되지 않음**

## NEW Airflow Architecture

### Docker Compose Services

| Service | Role | Profile | Port | Notes |
|---------|------|---------|------|-------|
| airflow-init | DB migration | init | - | `airflow db migrate` |
| airflow-apiserver | REST API + Web UI | non-worker | 8080 (내부) | Healthcheck: `/api/v2/version` |
| airflow-dag-processor | DAG 파싱 | non-worker | - | DAG 파일 처리 전담 |
| airflow-scheduler | Task 스케줄링 | non-worker | - | Healthcheck: port 8974 |
| airflow-triggerer | Async trigger | non-worker | - | Deferred/async tasks |
| airflow-worker | Celery 태스크 실행 | worker | - | shm_size: 100GB |
| airflow-edge-worker | Edge executor | edge-worker | - | mem_limit: 50GB (대안) |
| flower | Celery 모니터링 | non-worker | 5555 | FLOWER_USERNAME/PASSWORD |

**Network**: External overlay `data-net` (Swarm-based, Spark 접근용)

### Deployment Procedure
```bash
# 1. SSH to ds8
ssh ds8
cd /root/exsight_data_pipeline

# 2. 최신 코드 pull
git pull origin mf-seongbin-hong/issue859-new-airflow

# 3-A. Non-worker 서비스 (scheduler, webserver, triggerer)
docker compose --profile non-worker up -d --build

# 3-B. Worker 서비스 (Celery workers)
docker compose --profile worker up -d --build

# 4. 초기화 (최초 또는 DB 변경 시)
docker compose --profile init up

# 5. 전체 재시작
docker compose --profile '*' down --remove-orphans
docker compose --profile non-worker up -d
docker compose --profile worker up -d
```

## DAGs Overview (NEW Airflow — 10개)

### Ingestion DAGs (dags/ssts/ingestion/)

| DAG ID | Schedule (KST) | Source → Target | 데이터 |
|--------|----------------|-----------------|--------|
| `sync_dynamic_data_citus` | 06:00 | SSTS/Postgres → Citus HA | mf_shop_move, v_delv_indc, v_sale_new, v_wh_stock 등 8개 테이블 |
| `sync_static_data_citus` | 00:30 | Reference data → Citus HA | 정적 마스터 데이터 |
| `sync_mariadb_data_citus` | 00:00 | MariaDB → Citus | tbl_ssts_filter_hist, tbl_ssts_transfer |
| `sync_mariadb_incremental_data_citus` | */30 09-23시 | MariaDB → Citus | tbl_company, tbl_ssts_req_distribution, mf_shop_move 등 incremental |
| `sync_dashboard_data` | 08:41 | PKL → Citus → dbt → MongoDB | 대시보드용 데이터 |

### Transform DAGs (dags/ssts/transform/)

| DAG ID | Schedule (KST) | Purpose | dbt Selector |
|--------|----------------|---------|-------------|
| `dbt_transform_without_ai` | 06:30 | AI 불필요 모델 | `daily_without_ai` |
| `dbt_transform` (with ai) | 08:00 | AI 예측 포함 모델 + predbox export | `daily_with_ai`, `predbox_export` |
| `sync_active_shops_man` | 12:50 | 남성복 active shops 동기화 (계정 56→67, 66→68, 49→69, 61→70) | - |
| `predbox_distribution` | 12:55 | Logistics distribution 계산 | predbox_export asset 대기 후 실행 |

### Serving DAGs (dags/ssts/serving/)

| DAG ID | Schedule (KST) | Purpose |
|--------|----------------|---------|
| `performance` | 월요일 07:00 | 주간 성과 지표 계산 |
| `serve_performance` | 월요일 09:00 | 주간 성과 리포트 배포 |
| `performance_daily` | 매일 22:00 | 일일 성과 집계 |

### Pricing/Prediction (dags/ssts/pricing_prediction/) — 비활성
- `ssts_pricing_prediction_optimized_final.py` + 지원 함수 파일 6개
- 현재 사용 여부 미확인

## Meltano 설정

### Extractors (Data Sources)

| Tap | Source | Host | Database/Schema |
|-----|--------|------|----------------|
| tap-postgres (ODW) | PostgreSQL (AWS RDS) | com-rds-odw...ap-northeast-2.rds.amazonaws.com:5432 | odw / mofl |
| tap-postgres-citus | Citus Standard | wan02.mofl.ai:44445 | citus / raw |
| tap-postgres-citus-ha | Citus HA | wan02.mofl.ai:44433 | citus / raw |
| tap-mongodb | MongoDB (SSTS) | RS0 클러스터 | feature |
| tap-mysql-ssts | MariaDB (SSTS) | mysql.mofl.ai:3306 | mofl |
| tap-mysql-ssts_man | MariaDB (남성복) | mysql.mofl.ai:33061 | ssts_man |

### Loaders (Destinations)

| Target | Method | Host | Schema |
|--------|--------|------|--------|
| target-citus | Overwrite + Upsert (on_conflict) | wan02.mofl.ai:44433 | raw |
| target-citus-append_only | Append-only | wan02.mofl.ai:44433 | raw |
| target-patroni-postgres | Overwrite (COPY) | Patroni HA RW endpoint | raw |
| target-postgres | Overwrite | Standard Citus | raw |
| target-jsonl | JSON Lines export | File system | - |

### Meltano State Backend
- **Type**: File-based (`/app/python_env/meltano/state`)
- **Config Dir**: `python_env/meltano/ssts/extract/` (citus, odw, mofl_mariadb, mongo_ssts, mongo_ssts_man)

## dbt Integration

### dbt_tasks.py (dags/data_engineer/dbt_tasks.py)

```python
# 1. setup_repository() — GitHub에서 data_warehouse repo clone/pull
#    Repo: github.com/devmofl/data_warehouse.git
#    Auth: mofl_devops_flow_github_token (Airflow connection)
#    Target: /app/data_warehouse (force overwrite with remote main)

# 2. setup_dbt_credential() — profiles.yml 생성
#    Source: mofl_citus_ha_rw_conn (Airflow connection)
#    Target: citus-ha profile → wan02.mofl.ai:44433/citus

# 3. dbt 실행
dbt deps --target citus-ha
dbt run --selector <selector> --target citus-ha
dbt test --select tag:oos_monitoring --target citus-ha
```

## Airflow Assets (Data Lineage)

### Citus HA Assets (14개) — dags/data_engineer/assets/citus_ha.py
`mf_shop_move`, `mf_delv_indc`, `v_delv_indc`, `v_delv_reqst`, `v_delv_reqst_hist`, `v_sale_new`, `v_shop_move`, `v_shop_rnds_base`, `v_tran_spec`, `v_wh_rnds_base`, `v_inv_b2b_invnlist`, `v_shop_stock`, `v_wh_stock`

### dbt Assets (5개) — dags/data_engineer/assets/dbt.py
`mf_perf_idx_prdt`, `mf_perf_idx_prdt_color`, `mf_perf_idx_prdt_daily` (public schema), `run` (metadata), `predbox_export` (predbox schema)

### Asset Flow
- Ingestion DAGs → emit outlet assets (Meltano 완료 후)
- Transform DAGs → wait for inlet assets (upstream 데이터 확인)
- predbox_distribution → predbox_export asset 대기

## Airflow Connections (Required)

| Conn ID | Type | Purpose |
|---------|------|---------|
| mofl_citus_rw_conn | Postgres | Citus standard RW (wan01.mofl.ai:54444) |
| mofl_citus_ha_rw_conn | Postgres | Citus HA RW (wan02.mofl.ai:44433) |
| mofl_mariadb_ssts_r_conn | MySQL | MariaDB SSTS read (mysql.mofl.ai:3306/mofl) |
| mofl_mariadb_ssts_man_r_conn | MySQL | MariaDB 남성복 read (mysql.mofl.ai:33061/ssts_man) |
| mofl_mongo_ssts_r_conn | MongoDB | MongoDB SSTS read (RS0) |
| mofl_devops_flow_github_token | HTTP | GitHub token (dbt repo pull) |
| mofl_opsgenie_conn | OpsGenie | 알림 API key |

## Notifications

### Microsoft Teams (Primary)
- **Plugin**: `plugins/notifiers.py` → `MsTeamsNotifier(BaseNotifier)`
- **Webhook**: Power Automate workflow
- **Triggers**: on_failure_callback (모든 DAG), DeadlineAlert (AsyncCallback)
- **Format**: Adaptive Card (title + body with dag_id, task_id, run_id, error)

### OpsGenie (Secondary)
- **Hook**: `OpsgenieAlertHook` (via provider)
- **Function**: `ops_genine_create_alert()` in de_utils.py
- **Tags**: ["new_airflow", "data", "mofl"]

## Celery Configuration

- **Broker**: Redis Sentinel HA (`master_name: "mymaster"`)
- **Result Backend**: PostgreSQL (`DB_CELERY_URL`)
- **Visibility Timeout**: 21600초 (6시간)
- **Worker shm_size**: 100GB (대규모 데이터 처리)
- **Edge Worker mem_limit**: 50GB (경량 대안)
- **Event Streaming**: worker_send_task_events + task_send_sent_event (Flower 실시간 모니터링)

## Environment Variables (.env)

```
UID, DB_HOST, DB_USERNAME, DB_PASSWORD, DB_DATABASE
DB_URL, DB_CELERY_URL
REDIS_URL, REDIS_PASSWORD
FLOWER_USERNAME, FLOWER_PASSWORD
HOSTNAME (서버 식별)
AIRFLOW_WEBSERVER_INTERNAL_PORT (41001)
AIRFLOW_WEBSERVER_PORT (41002)
AIRFLOW_WEBSERVER_SECRET_KEY, AIRFLOW_WEBSERVER_JWT_SECRET
AIRFLOW_WEBSERVER_SSL_DIR
AIRFLOW_WORKER_QUEUES (default: "default")
AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION (ap-northeast-2)
S3_BUCKET_NAME
MELTANO_PROJECT_ROOT (/app/python_env/meltano/ssts)
MELTANO_STATE_BACKEND_URI (file:///app/python_env/meltano/state)
```

## Python Environments (python_env/)

| Directory | Python | Purpose |
|-----------|--------|---------|
| meltano/ssts/ | Rye-managed | Meltano extractors/loaders |
| python3.8/ | 3.8 | Legacy compatibility |
| citus_to_mongo/ | Rye-managed | Citus → MongoDB sync (dashboard data) |
| pkl_to_citus/ | - | PKL → Citus AI prediction loader |
| distribution_framework/ | - | Distribution algorithm (ARCHITECTURE.md 포함) |

## Key Files Reference
- **DAGs**: `dags/ssts/` (ingestion/, transform/, serving/, pricing_prediction/)
- **Data Engineering**: `dags/data_engineer/` (dbt_tasks.py, de_utils.py, assets/, shuttle/, uri.py)
- **Plugins**: `plugins/notifiers.py` (MsTeamsNotifier)
- **Meltano**: `python_env/meltano/ssts/meltano.yml`
- **Docker**: `docker-compose.yml` (7.2KB), `Dockerfile`, `entrypoint.sh`
- **Celery**: `celery_config.py` (root + dags/ 중복)
- **Airflow Config**: `_airflow.cfg` (93KB)
- **SSL**: `ssl/` (fullchain.pem, privkey.pem)
- **Env**: `.env`, `.env.example`, `.env.dev.example`

## OLD Airflow (master branch) 상세

> 운영 브랜치(master) 직접 분석 결과:
> - **99개 DAG 파일**, 87개 활성 DAG 정의
> - **DAG 분류**: ssts/ (61), ssts_man/ (27), weather/ (4), stock_kr/ (2), stock_index/ (1), data_engineer/ (1), finance/ (1), unused/ (5)
> - **src/main.py**: 127KB, 2,927줄 (대규모 파이프라인 오케스트레이션)
> - **Git Submodules**: `data_collection_py`, `exsight_data_reader` (둘 다 uninitialized 상태)
> - **Oracle provider**: cx-Oracle 8.3.0 + apache-airflow-providers-oracle 3.6.0
> - **Airflow 버전**: Apache Airflow 2.3.2
> - **Python 베이스**: Python 3.8.8 (Dockerfile)
> - **Technology**: PySpark 3.2.1, Pandas 1.1.5, Celery 5.2.7
> - **인프라 모니터링 DAG** (`mofl_service_infra_monitoring`): 5분 주기 (`*/5 * * * *`)
> - **주요 스케줄**: SSTS DAGs `31 5 * * *` (05:31 UTC ≈ 14:31 KST)
> - **Dockerfiles**: `template/dev/Dockerfile`, `template/dev_airflow/Dockerfile` (Oracle client 포함)
> - **delivery 브랜치와 차이**: DAG 수/구조 동일, 내용만 sanitized. delivery에서는 Dockerfile 삭제됨.

## Notes
- NEW Airflow (mf-seongbin-hong/issue859-new-airflow)가 현재 프로덕션, **Airflow 3.1.5**
- OLD Airflow (master)에 99개 DAG 여전히 존재 — 폐기 여부 확인 필요
- Meltano + target-citus upsert가 NEW의 핵심 ingestion 방식
- Citus 2개 클러스터: Standard (wan01:54444) + HA (wan02:44433)
- DAG 스케줄 순서 엄수: 00:30 (static) → 06:00 (dynamic) → 06:30 (dbt) → 08:00 (dbt+ai) → 08:41 (dashboard) → 12:50 (shops) → 12:55 (predbox) → 22:00 (daily perf)
- Teams webhook (Power Automate) + OpsGenie 알림
- Celery workers shm_size 100GB — 대규모 데이터 처리 최적화
- dbt repo는 GitHub에서 자동 clone (mofl_devops_flow_github_token 필수)
- entrypoint.sh가 meltano install 자동 실행
