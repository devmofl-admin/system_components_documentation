# MOFL (모플) - CLAUDE.md

**Last Updated:** 2026-03-12
**Scope:** SSTS (신성통상) service infrastructure only
**Organization:** devmofl (GitHub)

---

## Table of Contents
1. [System Overview](#system-overview)
2. [Repository Structure](#repository-structure)
3. [Architecture & Services](#architecture--services)
4. [Deployment Guide](#deployment-guide)
5. [Daily Operation Timeline](#daily-operation-timeline)
6. [Failure Cascade & Dependencies](#failure-cascade--dependencies)
7. [Configuration & Environment](#configuration--environment)
8. [Monitoring & Alerting](#monitoring--alerting)
9. [Infrastructure](#infrastructure)
10. [Troubleshooting](#troubleshooting)

---

## System Overview

**MOFL** is a SaaS platform for demand forecasting and inventory management (수요 예측 및 재고관리). The primary customer is **Shinsung Tongsang (신성통상, SSTS)**, a fashion retail company with two brands:
- **SSTS** (탑텐 - Topten brand overall)
- **SSTS_MAN** (탑텐 남성복 - men's fashion line)

The system combines:
- **Real-time data pipeline**: MongoD → Citus (PostgreSQL distributed)
- **AI predictions**: Independent cronjob runs on ds0/ds8 servers
- **dbt models**: Transform raw data into analytical marts
- **Web dashboard**: Next.js frontend + Koa.js API + Express workers for real-time updates
- **Logistics service**: predbox distributes forecasts to external systems

### Customer Architecture
- **On-premise infrastructure**: Daejeon, South Korea (IDC + Server Room + Office)
- **Hybrid deployment**: Primarily on-premise with some AWS services
- **Database strategy**: MongoDB (OLD Airflow 적재) + Citus (NEW Airflow 적재) — 두 시스템 병행 운영

---

## Repository Structure

All repositories are in the **devmofl** GitHub organization.

### Core Service Repositories

#### 1. **web_dashboard** (TypeScript/Node.js)
**Purpose:** Web frontend + API + background workers
**Tech Stack:** Next.js 12.3.7, React 17.0.2, Koa.js, Express, MobX 5.15.4, TypeORM (~79 entities), Socket.io
**Runtime:** Node.js 22+ (Dockerfile.app: node:22-slim), Python 3.9 (Dockerfile.worker)
**Structure:**
```
web_dashboard/
├── web/              # Next.js frontend
├── api/              # Koa.js API server
├── worker/           # Express background workers
├── ai/               # AI integration (prj22_ssts_interface)
├── lib/              # Shared TypeORM models + utilities
│   └── query-client/ # DualQueryClient (MongoDB 이원화 — primary: 기존, secondary: Citus→MongoDB 동기화분)
├── docs/             # 개발 과정 AI 툴 컨텍스트 관리용 (제거 가능)
└── .env.example      # 64개 환경변수 정의
```
**Deployment:** Jenkins pipeline → Harbor → SSH deploy
**Environment:** Separate pipelines for ssts and ssts_man
**Config Location:** `/home/monitoring/jenkins/web_dashboard_config/`

#### 2. **predbox** (NestJS + React 19)
**Purpose:** Logistics intelligence platform — 재고 분배, 매장 간 이동, 적정성 분석
**Deployment:** Docker multi-stage (Node 20 + Nginx + Python 3, supervisord) on ds8
**Ports:** Production 42333(frontend)/42334(backend), Test 42335/42336
**Database:** PostgreSQL/Citus (schema: predbox, TypeORM, connection pool 5-30)
**Auth:** JWT + Cookie, RBAC (Admin/User/Viewer), Swagger at /api-docs
**Features:** deck.gl 맵, Plotly 차트, Python distribution CLI (subprocess, 120s timeout)
**Role:** Receives forecast output, manages inter-shop transfers, adequacy analysis
**Jenkins:** predbox_deploy.groovy → main push 시 자동 배포

#### 3. **exsight_dash_deamon** (Node.js 16 + Python 3.9)
**Purpose:** Batch daemon - core data synchronization (app.js 772KB, ssts_common.js 220KB)
**Deployment:** Docker (python:3.9 + Node 16) + pm2 on ds0 (prod: 58401/58402), ds8 (test: 42203/42204)
**DB Connections:** MongoDB, MySQL, PostgreSQL/Citus, Redis, Spark (hf-master:7077), HDFS
**Batches (7 total):**
- `batch_ssts`: Sync 탑텐 sales/inventory (06:16 sync → 06:40 preAgg → 08:45 spark → 12:00 re-sync → 18:00 AI dev update)
- `batch_ssts_man`: Sync 남성복 (06:12 → 06:30 → 08:30 → 12:00 → 18:00)
- `batch_ssts_dev`: Dev version of ssts batch
- `batch_ssts_man_dev`: Dev version of ssts_man batch
- `batch_sold_out`: Stock/distribution data from HDFS
- `init_daily`: Reset aggregation data (runs at 02:30 KST daily)

**Structure:**
```
exsight_dash_deamon/
├── src/              # Node.js batch jobs
├── third_party/python/  # Python scripts for MongoDB/Citus/HDFS ops
└── pm2/              # pm2 config files
```

**Update Procedure:**
```bash
ssh ds0
cd /path/to/exsight_dash_deamon
git pull origin main
pm2 restart <batch_name>
# or restart all: pm2 restart all
```

**Config Location:** `/home/monitoring/jenkins/exsight_daemon_worker_config/`

#### 4. **exsight_data_pipeline** (Python/Airflow)
**Purpose:** Orchestrates data transformation pipeline via Airflow DAGs
**Critical:** TWO separate implementations exist:

**Branch 1: `master` — 프로덕션 (MongoDB 적재 담당)**
- Old Airflow 2.3.2, Python 3.8.8 (Dockerfile)
- 99 DAG 파일, 87 활성 정의: ssts/(61), ssts_man/(27), weather/(4), stock_kr/(2), stock_index/(1), data_engineer/(1), finance/(1), unused/(5)
- src/main.py: 127KB, 2,927줄 — CLI 기반 Entry Point, sys.argv로 60여 개 파이프라인 작업을 분기 실행하는 디스패처
- Git submodules: `data_collection_py`, `exsight_data_reader` (둘 다 uninitialized)
- unused/ DAG 5개: **완전 폐기** (삭제 가능), test/ DAG: **미사용** (개발서버 로깅용)
- Weather DAG: 공공데이터포털 API 기상 수집, Stock/OpenDart DAG: **과거 프로젝트 중단분, 영향 없음**
- Oracle: cx-Oracle 존재하나 **현재 미사용** (제거 가능)
- 인프라 모니터링 DAG: **2024년 3월 이후 중지됨**
- delivery 브랜치: master와 DAG 수/구조 동일, 회사명/URL만 sanitized
- **Status:** **Active production** — MongoDB 데이터 적재 파이프라인

**Branch 2: `mf-seongbin-hong/issue859-new-airflow` — 프로덕션 (Citus 적재 담당)**
- **Airflow 3.1.5**, Python 3.12.12, Docker Compose on ds8
- **Executor**: CeleryExecutor (Redis Sentinel HA broker, PostgreSQL result backend)
- **Ingestion**: Meltano (tap-postgres/mysql/mongodb → target-citus upsert)
- **Transform**: dbt-postgres 1.9.0 (data_warehouse repo 자동 clone from GitHub)
- **Services**: apiserver, dag-processor, scheduler, triggerer, worker (shm 100GB), flower (5555)
- **10 Active DAGs** (vs master의 99개):
  - Ingestion: sync_dynamic_data (06:00), sync_static_data (00:30), sync_mariadb (00:00), sync_mariadb_incremental (*/30 09-23시), sync_dashboard_data (08:41)
  - Transform: dbt_without_ai (06:30), dbt_with_ai (08:00), sync_active_shops_man (12:50), predbox_distribution (12:55)
  - Serving: performance (Mon 07:00), serve_performance (Mon 09:00), performance_daily (22:00)
- **Citus 2 clusters**: Standard (wan01.mofl.ai:54444) + HA (wan02.mofl.ai:44433)
- **Airflow Assets**: 14 Citus HA raw table assets + 5 dbt assets (data lineage tracking)
- **Notifications**: Teams (Power Automate) + OpsGenie, MsTeamsNotifier plugin

**Update Procedure:**
```bash
ssh ds8
cd /root/exsight_data_pipeline
git pull origin mf-seongbin-hong/issue859-new-airflow
# Profile 기반 배포:
docker compose --profile non-worker up -d --build  # scheduler/webserver
docker compose --profile worker up -d --build      # Celery workers
# 전체 재시작:
docker compose --profile '*' down --remove-orphans
docker compose --profile non-worker up -d && docker compose --profile worker up -d
```

**Airflow Connections (필수):** mofl_citus_ha_rw_conn, mofl_citus_rw_conn, mofl_mariadb_ssts_r_conn, mofl_mariadb_ssts_man_r_conn, mofl_mongo_ssts_r_conn, mofl_devops_flow_github_token, mofl_opsgenie_conn
**Config Location:** `/home/monitoring/jenkins/airflow/exsight_data_config/`

#### 5. **data_warehouse** (Python/dbt)
**Purpose:** dbt models for data transformation in Citus
**Project Name:** `ssts` (dbt_project.yml 내 name: 'ssts') ※ delivery 브랜치에서는 'client'로 sanitize됨
**Database:** Citus (PostgreSQL distributed), distribution key: product_id
**Package Manager:** Rye (pyproject.toml), Python 3.12.9
**Layers:**
- `staging/`: Raw data pulled from MariaDB
- `intermediate/`: Cleansed, joined, intermediate models (indexes, out-of-stock, overstock)
- `marts/`: Final analytical tables consumed by web dashboard + predbox
  - 추가 확인된 모델: `fct_warehouse_inventory`, `fct_target_shop_product`, `fct_loss`
  - simulation 모델: 비활성화 상태 (`+enabled: false`)
- `seeds/`: 10개 CSV 파일 (shop_location, warehouse_seed, product_color 등) ※ delivery 브랜치에서는 삭제됨
- `delivery/`: 외부 SI/SM 전달용 복사본 (sanitized)
- `.env.example`: DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD

**Branch Strategy:** Only `main` branch matters (new Airflow auto-pulls)
**Update Procedure:** Simply push to main; new Airflow will auto-pull and run models
**Model Dependencies:**
- `dbt_without_ai`: Runs at 06:30, produces non-AI-dependent models
- `dbt_with_ai`: Runs at 08:00, produces models using AI predictions from NFS

---

### Infrastructure Repositories

#### 6. **Infra** (Docker Compose/IaC)
**Purpose:** Infrastructure as Code for on-premise setup
**Location:** djds1 server
**Manages:** Traefik v2.10, Harbor v2.12.0 (harbor.mofl.ai:49543), Jenkins (port 49330), Redis 7.2.5, etcd 3.5 (3-node: djds3/ds12/ec2-web mTLS), Citus (Patroni HA), MongoDB 5.0.9, VPN (IPsec+Keepalived), PostgREST
**Key URLs:** jenkins.mofl.ai, harbor.mofl.ai:49543, grafana.mofl.ai, prometheus.mofl.ai, airflow.mofl.ai

#### 7. **infra-ansible** (Ansible/YAML)
**Purpose:** 26 Ansible playbooks + 35 shell scripts for infrastructure operations
**Key Features:** Citus 클러스터 관리 (6 playbooks), S3 Glacier 백업, 모니터링 exporter 배포, Fail2Ban, SSH 키 관리
**Remote User:** monitoring
**Backup:** S3 Glacier IR (mofl.backupdata, ap-northeast-2)

#### 8. **monitoring** (Docker Compose/Python)
**Purpose:** Prometheus v2.48.0, Grafana v11.1.3, Loki v2.9.1 observability stack
**Manages:** Grafana-managed alert rules (7종: CPU, queue, web, AI, spark, mongodb, postgresql), 13 exporter types
**Collectors:** per-host log_and_metric, mongodb, mysql, postgre, airflow_worker, hadoop_and_spark, wireguard, mktxp, GPU 등
**Config:** confd 템플릿 기반 Prometheus 동적 설정, 모든 target HTTPS + basic auth

#### 9. **CI-CD-pipeline** (Groovy)
**Purpose:** 26 Jenkins Groovy 파이프라인 (jenkins.mofl.ai)
**Registry:** harbor.mofl.ai:49543 (web/predbox/ai projects)
**Key Pipelines:**
- Web Dashboard: 6 pipelines (prod/test/dev/feature × ssts/ssts_man) → ec2, ai4, ds0
- Daemon Worker: 5 pipelines → ds0(58401/58402), ds8(42203/42204), memory 10g
- Predbox: 2 pipelines (main/test GitHub trigger) → ds8(42333-42336)
- AI: 1 pipeline (ts_engine) → ai7(22022-22024)
- Airflow: 1 pipeline (config → 7 MongoDB cluster nodes)
**Notification:** Teams Adaptive Card (Power Automate)

#### 10. **data_collection_py** (Python)
**Purpose:** Data collection scripts (lower priority)
**Usage:** As needed for data ingestion tasks
**Note:** exsight_data_pipeline의 git submodule로도 포함됨. 독립 repo 여부 확인 필요

---

### AI Repositories (Low Priority)
- **prj22_ssts**: AI prediction code for 탑텐 brand (ts_engine submodule 사용, postprocess.py 57KB, pricing.py 62KB)
- **prj23_ssts_man**: AI prediction code for men's brand (postprocess.py 94KB, pricing.py 63KB)
- **prj22_ssts_interface / prj23_ssts_man_interface**: AI 모델과 대시보드 간 인터페이스 (배포/분배 로직)
- **Deployment:** Cronjob on AI server (independent, runs at 06:25 KST daily)
- **Manager:** Shawn (Shawn Sihyeon Seong)
- **Data Dependency:** Reads own data sources (NOT Citus), outputs to NFS
- **Output:** Files copied to NFS at ~07:30, picked up by dbt_with_ai DAG

---

## Architecture & Services

### Data Pipeline Architecture

```
MariaDB (Customers, Orders, Shops)
    ↓
[Citus via Airflow: sync_dynamic_data] (06:00)
    ↓
Citus (Distributed PostgreSQL)
    ├─→ [dbt_without_ai] (06:30) → Analytical models
    │       ↓
    │   Citus marts
    │
    ├─→ [AI Operation] (06:25) → Predictions
    │       ↓
    │   NFS Share
    │       ↓
    │   [dbt_with_ai] (08:00) → Final models w/ AI
    │       ↓
    │   Citus marts
    │
    └─→ [predbox] (reads from Citus)
            ↓
        External Logistics Systems

Web Dashboard ← Citus/Citus models
               MongoDB (legacy fallback)
```

### Service Communication

- **web_dashboard API ↔ Citus**: Primary (new), via TypeORM models
- **web_dashboard API ↔ MongoDB**: Fallback (legacy, being phased out)
- **predbox ↔ Citus**: Reads dbt-transformed data
- **exsight_dash_deamon ↔ MariaDB**: Reads operational data
- **exsight_dash_deamon ↔ MongoDB**: Writes aggregated data
- **Airflow ↔ MariaDB/Citus/HDFS**: Reads/writes via meltano + Python scripts
- **AI Operations ↔ NFS**: Writes predictions, dbt reads them
- **Redis**: Cache layer for web dashboard + API

### Database Overview

| Database | Purpose | HA Setup | Primary Use |
|----------|---------|----------|-------------|
| **Citus** | Distributed PostgreSQL, dbt models, new primary | Patroni + etcd | dbt analytics, predbox |
| **MongoDB** | Aggregated dashboard data (legacy) | HA setup | web_dashboard fallback |
| **MariaDB** | Customer data, orders, shops | Standby available | Operational data source |
| **Redis** | Cache layer | Stateless | Session/response caching |
| **ClickHouse** | Analytics (optional) | - | Time-series analytics |
| **HDFS** | Historical stock/distribution data | Distributed | batch_sold_out, historical queries |

---

## Deployment Guide

### Deployment Overview

**CI/CD Stack:** Jenkins (djds0) → Harbor (private registry) → SSH deploy to target servers

**General Deployment Flow:**
1. Push code to GitHub (devmofl org)
2. Jenkins detects webhook → builds Docker image
3. Image pushed to Harbor
4. SSH deploy to target server
5. Monitor via Grafana/Loki

---

### Deploying web_dashboard

**Environments:**
- `env_prod`: Production (ssts + ssts_man)
- `env_test`: Development/Testing (ssts + ssts_man)

**Deployment Procedure:**

1. **Push code to web_dashboard repo**
   ```bash
   git push origin feature-branch
   git checkout main && git pull
   ```

2. **Trigger Jenkins pipeline** (two options):
   - **Option A - Web UI:** Visit Jenkins → Select `web_dashboard_ssts` or `web_dashboard_ssts_man`
   - **Option B - Programmatic:** Webhook auto-triggers on push to main

3. **Pipeline Steps:**
   - Builds Next.js frontend + Koa.js API + Express workers
   - Creates Docker image
   - Pushes to Harbor
   - SSH deploys to target server
   - Restarts services via systemd/supervisor

4. **Verify Deployment:**
   - Check Grafana dashboards for service health
   - Query API endpoint: `https://dashboard.ssts.mofl.local/api/health`
   - Monitor Loki logs for errors

**Environment Configuration:**
- Location: `/home/monitoring/jenkins/web_dashboard_config/`
- Structure per environment:
  - `.env` (stage-specific variables)
  - `ssl/` (SSL certificates)
  - API keys, database credentials

---

### Deploying exsight_dash_deamon

**Deployment Procedure:**

1. **Push code to exsight_dash_deamon repo**
   ```bash
   git push origin main
   ```

2. **SSH into ds0 container**
   ```bash
   ssh ds0
   cd /path/to/exsight_dash_deamon
   git pull origin main
   ```

3. **Restart specific batch**
   ```bash
   # Single batch:
   pm2 restart batch_ssts

   # All batches:
   pm2 restart all

   # View logs:
   pm2 logs batch_ssts
   ```

4. **Verify Restart:**
   ```bash
   pm2 status
   # Check for 'online' status for all batches
   ```

**Config Location:** `/home/monitoring/jenkins/exsight_daemon_worker_config/`

**Note:** No Docker rebuild needed; pm2 restarts running Node.js processes

---

### Deploying exsight_data_pipeline (New Airflow)

**Branch:** `mf-seongbin-hong/issue859-new-airflow` (primary)

**Deployment Procedure:**

1. **Push DAG changes to feature branch**
   ```bash
   git push origin feature-branch
   git pull origin mf-seongbin-hong/issue859-new-airflow
   ```

2. **SSH into ds8**
   ```bash
   ssh ds8
   cd /path/to/exsight_data_pipeline
   git pull origin mf-seongbin-hong/issue859-new-airflow
   ```

3. **For code/Python changes:**
   ```bash
   # Just restart Airflow (auto-reloads Python)
   docker compose restart airflow-scheduler
   docker compose restart airflow-webserver
   ```

4. **For environment/compose file changes:**
   ```bash
   docker compose down
   docker compose up --build -d
   docker compose logs -f airflow-scheduler
   ```

5. **Verify DAG updates:**
   - Visit Airflow Web UI: `http://ds8:8080`
   - Confirm DAGs appear in list
   - Check recent runs in "Grid" view

**Config Location:** `/home/monitoring/jenkins/airflow/exsight_data_config/`

**Celery Workers:**
- Distributed task execution across workers
- Monitor via Airflow UI (Workers tab)
- Logs in container: `/opt/airflow/logs/`

---

### Deploying data_warehouse (dbt)

**Branch Strategy:** Only `main` branch; new Airflow auto-pulls

**Deployment Procedure:**

1. **Create feature branch locally**
   ```bash
   git checkout -b feature/new-model
   dbt run --select path:models/staging  # Test locally
   dbt test
   ```

2. **Push and create pull request**
   ```bash
   git push origin feature/new-model
   # Create PR on GitHub for review
   ```

3. **Merge to main**
   ```bash
   # After approval, merge via GitHub UI
   # (or: git checkout main && git pull && git merge feature/new-model && git push)
   ```

4. **New Airflow auto-deploys:**
   - Airflow watches `data_warehouse` repo's main branch
   - Next scheduled dbt_without_ai or dbt_with_ai DAG will pick up changes
   - Or manually trigger DAG: `dbt_without_ai` or `dbt_with_ai` in Airflow UI

**Model Testing:**
- dbt tests run automatically during DAG execution
- View results in Airflow logs
- For manual testing: `dbt test --select models/marts/...`

---

### Deploying predbox

**Deployment Procedure:**

1. **Push code to predbox repo**
   ```bash
   git push origin main
   ```

2. **SSH into ds8**
   ```bash
   ssh ds8
   cd /path/to/predbox
   git pull origin main
   docker rm -f predbox
   docker build -t predbox:latest .
   docker run -d \
     --name predbox \
     -p 42340:42340 \
     --network mofl-network \
     -e DB_HOST=citus.internal \
     -e DB_USER=predbox \
     -e DB_PASSWORD=<password> \
     predbox:latest
   ```

3. **Verify Service:**
   ```bash
   curl http://localhost:42340/health
   docker logs predbox
   ```

---

## Daily Operation Timeline

**All times in KST (Korea Standard Time)**

### Critical Path Dependencies

```
02:30 ─ init_daily ──┐
06:00 ─ sync_dynamic_data ──┬─→ 06:12 ─ batch_ssts_man ──┐
                             ├─→ 06:16 ─ batch_ssts     ├─→ MongoDB aggregation
                             └─→ 06:25 ─ AI operation ──┘

06:30 ─ dbt_without_ai ───┐
08:00 ─ dbt_with_ai ──────→ Citus marts (predbox reads)
08:30 ─ sparkForPricing [TODO: 확인 필요] ──→ Pricing service

12:50 ─ predbox: sync active shops
12:55 ─ predbox: distribution job
```

### Detailed Timeline

| Time | Service | Task | Purpose | Dependencies | Impact if Fails |
|------|---------|------|---------|--------------|-----------------|
| **02:30** | `init_daily` batch | Reset aggregation data | Daily reset | None | No new data visible until fixed |
| **02:30** | `batch_sold_out` | Fetch stock/distribution from HDFS | Historical stock data | HDFS available | Missing sold-out inventory data |
| **06:00** | Airflow: `sync_dynamic_data` | Sync customer raw data MariaDB → Citus | Populate Citus staging tables | MariaDB + network | dbt models get stale data; AI not affected |
| **06:12** | `batch_ssts_man` | Sync men's brand data MariaDB → MongoDB | Populate MongoDB aggregations | MariaDB + MongoDB | **CRITICAL:** No men's brand data on dashboard |
| **06:16** | `batch_ssts` | Sync 탑텐 brand data MariaDB → MongoDB | Populate MongoDB aggregations | MariaDB + MongoDB | **CRITICAL:** No 탑텐 brand data on dashboard |
| **06:25** | AI operation (cronjob) | Run ML predictions | Generate forecast predictions | Reads own data sources (not Citus) | Must re-run manually before dbt_with_ai |
| **06:30** | Airflow: `dbt_without_ai` | Run dbt models (no AI dependency) | Transform staging → marts | `sync_dynamic_data` complete | Missing analytical models |
| **06:40** | `preAggForPricing` | Pre-aggregate data for pricing service | Pricing calculation prep | `batch_ssts` + `batch_ssts_man` + dbt | Pricing service delays |
| **07:30** | AI dev server | Copy predictions from NFS | Stage AI results for consumption | AI operation complete | dbt_with_ai will fail if missing |
| **08:00** | Airflow: `dbt_with_ai` | Run dbt models using AI predictions | Final models with forecasts | NFS copy + `dbt_without_ai` + AI results | **CRITICAL:** No forecast data on dashboard |
| **08:30-08:45** | `sparkForPricing` | [TODO: 확인 필요] Legacy pricing job | [TODO: 확인 필요] Confirm if still in use | [TODO: 확인 필요] | [TODO: 확인 필요] |
| **09:00** | Airflow: `sync_mariadb_to_citus` | Sync MariaDB data to Citus | Populate Citus with latest customer data | MariaDB + Citus network | Stale data in Citus |
| **12:00** | `syncSstsAtAfter` + `syncSstsManAtAfter` | Mid-day data resync | Capture intra-day changes | MariaDB + MongoDB | Delayed inventory updates |
| **12:50** | predbox | Sync active shops | Update distribution logic with active retailers | Citus (via dbt) | Missing distribution targets |
| **12:55** | predbox | Distribution job | Distribute forecasts to external systems | Active shops sync | Forecasts not delivered |
| **18:00** | `updateV3aidev` | [TODO: 확인 필요] | [TODO: 확인 필요] | [TODO: 확인 필요] | [TODO: 확인 필요] |
| **22:00** | Performance reporter | Send daily metrics to SSTS DB | Executive reporting | All upstream jobs | Missing daily KPI data |
| **Every 30min** | Airflow: Incremental sync | Sync order records, AI suggestions, transfers | Real-time order capture | MariaDB + Citus | Delayed order processing |
| **Monday 09:00** | OOS performance metrics | Weekly out-of-stock analysis | Inventory health KPI | All dbt models | Missing weekly reports |

---

## Failure Cascade & Dependencies

### Critical Failure Paths

#### **Scenario 1: batch_ssts or batch_ssts_man fails**
**Severity:** 🔴 CRITICAL - STOP EVERYTHING

- ❌ Dashboard has no new sales/inventory data
- ❌ All downstream services are blind
- ❌ AI operation runs but predictions based on stale data
- ❌ dbt models produce incorrect results
- ❌ predbox distributes outdated forecasts

**Recovery:**
1. Check MariaDB connectivity: `ssh ds0 && mysql -h <mariadb-host> -u user -p`
2. Check MongoDB connectivity: `mongo <mongodb-host>`
3. Review batch logs: `pm2 logs batch_ssts | tail -200`
4. Restart batch: `pm2 restart batch_ssts`
5. Monitor next run: `pm2 monit`

---

#### **Scenario 2: AI operation fails**
**Severity:** 🟡 HIGH - Delayed forecasts

- ❌ No AI predictions available at 07:30
- ❌ dbt_with_ai (08:00) will fail if NFS files missing
- ❌ Dashboard shows stale forecast data until fixed

**Recovery:**
1. SSH to AI server: `ssh <ai-server>`
2. Check cronjob logs: `tail -f /var/log/cron` or check pm2 logs
3. Manually re-run AI operation: `python /path/to/prj22_ssts/run.py`
4. Verify output in NFS: `ls -lh /nfs/ai_predictions/`
5. Manually trigger dbt_with_ai in Airflow UI once files exist

---

#### **Scenario 3: Airflow sync_dynamic_data fails**
**Severity:** 🟡 HIGH - Stale dbt data (but AI continues)

- ✅ AI operation NOT affected (reads own sources)
- ❌ dbt models work but have stale MariaDB data
- ❌ predbox gets outdated customer/shop information

**Recovery:**
1. Check Airflow scheduler: `docker compose logs airflow-scheduler | grep ERROR`
2. Review DAG in Airflow UI: `http://ds8:8080`
3. Check MariaDB connectivity from ds8
4. Retry DAG: Click "Clear" in Airflow UI on failed DAG run
5. Monitor next Citus sync

---

#### **Scenario 4: dbt_with_ai fails**
**Severity:** 🔴 CRITICAL - No forecast data

- ❌ Dashboard has no AI-powered forecasts
- ❌ predbox can't distribute forecasts
- ❌ Pricing service can't calculate recommendations

**Common Causes:**
- NFS copy incomplete (AI operation late/failed)
- dbt model syntax error in new code
- Citus connectivity issue
- Missing data from sync_dynamic_data

**Recovery:**
1. Check dbt logs in Airflow: `http://ds8:8080 → Grid → dbt_with_ai → task logs`
2. Verify NFS files: `ls -lh /nfs/ai_predictions/` (must have recent files)
3. If AI files missing: Re-run AI operation, then manually trigger dbt_with_ai
4. If dbt error: Check for recent commits to data_warehouse
5. Test dbt locally: SSH to ds8, `dbt test --models models/marts/...`

---

#### **Scenario 5: predbox fails to sync**
**Severity:** 🟡 MEDIUM - Distribution delays

- ❌ External logistics systems don't get forecast updates
- ✅ Dashboard still shows data (Citus models intact)

**Recovery:**
1. SSH to ds8: `ssh ds8`
2. Check predbox logs: `docker logs predbox | tail -100`
3. Verify Citus connectivity: `psql -h citus.internal -U predbox -d mofl -c "SELECT 1"`
4. Restart predbox: `docker restart predbox`
5. Manually trigger distribution job

---

### Dependency Map (What Breaks If X Fails)

```
MariaDB ─────┬─→ batch_ssts ──────┐
             ├─→ batch_ssts_man ──┼─→ MongoDB ──→ Dashboard
             ├─→ sync_dynamic_data┴─→ Citus ────┬─→ dbt_without_ai ──┐
             └─→ AI (reads own sources)          │                    ├─→ dbt_with_ai ──→ predbox
                                                  └─────────────────┘

init_daily ──→ Reset aggregation (impact: old data visible)
sparkForPricing [TODO: confirm impact]
```

---

## Configuration & Environment

### Environment Variables Location

**Jenkins Configuration Directory:** `/home/monitoring/jenkins/`

```
/home/monitoring/jenkins/
├── web_dashboard_config/
│   ├── env_prod/          # Production config
│   │   ├── .env
│   │   ├── .env.ssts
│   │   ├── .env.ssts_man
│   │   └── ssl/           # SSL certificates
│   └── env_test/          # Development config
│       ├── .env
│       ├── .env.ssts
│       ├── .env.ssts_man
│       └── ssl/
├── exsight_daemon_worker_config/
│   ├── prod/              # Production
│   │   ├── config/        # pm2 config
│   │   ├── .env
│   │   └── .env.batch     # Batch-specific vars
│   └── dev/               # Development
│       ├── config/
│       ├── .env
│       └── .env.batch
└── airflow/
    └── exsight_data_config/
        ├── prod/
        │   ├── .env
        │   ├── .env.airflow
        │   └── connections/  # Airflow conn strings
        └── dev/
            ├── .env
            ├── .env.airflow
            └── connections/
```

### Key Configuration Variables

**Database Connections:**
- `DB_HOST_MARIADB`: MariaDB host (staging/production)
- `DB_USER_MARIADB`: MariaDB username
- `DB_PASS_MARIADB`: MariaDB password
- `DB_HOST_MONGODB`: MongoDB host (legacy)
- `DB_HOST_CITUS`: Citus distributed PostgreSQL host
- `REDIS_HOST`: Redis cache host

**Web Dashboard API:**
- `API_PORT`: Koa.js API server port
- `NEXT_PUBLIC_API_URL`: Frontend-visible API URL
- `SESSION_SECRET`: JWT/session signing key
- `CORS_ORIGIN`: Allowed origins for CORS

**Airflow:**
- `AIRFLOW_HOME`: Airflow working directory
- `AIRFLOW__CORE__DAGS_FOLDER`: DAGs location
- `AIRFLOW__CORE__EXECUTOR`: Celery (distributed) or Sequential
- `AIRFLOW__CELERY__BROKER_URL`: Celery broker (Redis/RabbitMQ)
- `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN`: Airflow metastore (Citus)

**AI Operations:**
- `AI_DATA_SOURCE`: Input data path (MariaDB credentials)
- `AI_OUTPUT_PATH`: NFS path for predictions
- `CRONJOB_SCHEDULE`: Cron expression (06:25 daily)

**Logging & Monitoring:**
- `LOG_LEVEL`: DEBUG, INFO, WARN, ERROR
- `PROMETHEUS_ENDPOINT`: Metrics export URL
- `LOKI_ENDPOINT`: Log aggregation URL

### Server Access

**On-Premise Locations:**
- **Daejeon IDC**: Primary data center
- **Daejeon Server Room**: Secondary infrastructure
- **Daejeon Office**: Development/admin servers

**Key Servers:**
- **ds0**: exsight_dash_deamon (batches), pm2 orchestration
- **ds8**: New Airflow, predbox, Docker containers
- **djds0**: Jenkins CI/CD server
- **djds1**: Infrastructure code repo, Traefik, etcd
- **AI servers**: prj22_ssts, prj23_ssts_man (independent operation)

**Server Access Details:** See [Notion: Server List (Infra DB)](https://www.notion.so/7d89adfa90508330a2c4016f56c2e847)

**SSH Keys & VPN:**
- SSH keys stored locally: `~/.ssh/mofl_key`
- VPN access: SSTS VPN + AWS VPN (required for on-premise access)

---

## Monitoring & Alerting

### Monitoring Stack

**Observability Tools:**
- **Prometheus**: Metrics collection (port 9090)
- **Grafana**: Dashboards & visualization
- **Loki**: Log aggregation
- **AlertManager**: Alert routing
- **OpsGenie**: Incident management
- **Microsoft Teams**: Alert notifications

### Alert Rules

**Location:** `monitoring` repo (Prometheus alerting rules)

**Critical Alerts:**
1. **Batch Job Failures** (`batch_ssts`, `batch_ssts_man`)
   - Triggered if: Job exits with error or misses schedule
   - Severity: CRITICAL
   - Action: Immediate restart + investigate MariaDB/MongoDB

2. **Airflow DAG Failures** (`sync_dynamic_data`, `dbt_with_ai`)
   - Triggered if: DAG fails or exceeds SLA
   - Severity: CRITICAL
   - Action: Check Airflow logs, check upstream dependencies

3. **Citus Database Availability**
   - Triggered if: Connection timeout or replication lag > 5s
   - Severity: CRITICAL
   - Action: Check Patroni status, verify etcd quorum

4. **NFS Availability** (for AI predictions)
   - Triggered if: Mount unavailable or stale
   - Severity: HIGH
   - Action: Remount NFS, check AI server

5. **predbox Service**
   - Triggered if: Container down or unresponsive
   - Severity: HIGH
   - Action: Restart Docker container, check Citus connectivity

6. **Web Dashboard API**
   - Triggered if: Latency > 1s or error rate > 5%
   - Severity: MEDIUM
   - Action: Check database queries, check cache hit rates

### Dashboards

**Key Grafana Dashboards:**
- **System Overview**: CPU, memory, disk usage across all servers
- **Database Health**: Citus replication, MongoDB replication, MariaDB status
- **Pipeline Status**: Batch job durations, Airflow DAG timings, data freshness
- **Application Metrics**: API latency, error rates, Socket.io connections
- **Logistics (predbox)**: Distribution job success, sync status

**Dashboard Access:** `http://grafana.internal:3000`

### Logging

**Log Aggregation with Loki:**
```
Promtail (agent on each server)
    ↓ scrapes
Application logs + system logs
    ↓
Loki (centralized)
    ↓
Grafana (visualization)
```

**Log Query Examples:**
```
# Failed batch jobs
{job="batch_ssts"} | "error" | "ERROR"

# Airflow DAG failures
{service="airflow"} | "FAILED" | "Exception"

# API errors
{service="web_dashboard_api"} | "500" | "error"
```

---

## Infrastructure

### Network Architecture

**On-Premise Network:**
- Private VLAN for all services
- Traefik reverse proxy at entry point
- Load balancing across web_dashboard instances
- Service discovery via etcd

**Database Network:**
```
MariaDB (primary) ← [network: mofl-db]
Citus (cluster)   ← [network: mofl-db]
MongoDB (HA)      ← [network: mofl-db]
Redis (cache)     ← [network: mofl-cache]
```

**Container Networks:**
```
Jenkins → Harbor (Docker build/push)
    ↓
Docker Swarm (some services)
    ↓
web_dashboard (containers), Airflow (containers), predbox (container)
```

### Storage

**NFS (Network File System):**
- Shared storage for AI predictions
- Mounted on: AI servers, ds8 (Airflow)
- Path: `/nfs/ai_predictions/` (AI output)
- Mount point retention: 30 days

**Local Storage:**
- ds0: exsight_dash_deamon code + Node.js modules
- ds8: Airflow DAGs, data_warehouse repo, predbox code
- djds0: Jenkins workspace
- djds1: Infra code, configs

### High Availability Setup

**Citus (Distributed PostgreSQL):**
- HA setup with Patroni + etcd
- Multiple nodes across servers
- Automatic failover on node failure
- Read replicas for load balancing

**MongoDB:**
- HA replica set configuration
- 3-node cluster minimum
- Automatic leader election

**MariaDB:**
- Primary-standby configuration
- Standby available for failover

**Redis:**
- Stateless (can be restarted anytime)
- Cache rebuilds on next request

### Disaster Recovery

**Backup Strategy:**
- Daily database backups (MariaDB, Citus, MongoDB)
- Backup location: On-premise NAS (Daejeon IDC)
- Retention: 30 days
- Test restores: Monthly

**Recovery Time Objectives (RTO):**
- Web dashboard: < 5 minutes (container restart)
- Batch jobs: < 10 minutes (pm2 restart)
- Airflow: < 15 minutes (docker compose restart)
- Database: < 30 minutes (failover from standby)

---

## Troubleshooting

### Common Issues & Solutions

#### **Issue 1: Dashboard shows no data after 06:30**

**Check batch_ssts/batch_ssts_man first:**
```bash
# SSH to ds0
ssh ds0

# Check batch status
pm2 status

# View recent logs
pm2 logs batch_ssts | tail -100
pm2 logs batch_ssts_man | tail -100

# Check MongoDB connectivity
mongo <mongodb-host> --eval "db.adminCommand('ping')"

# Check MariaDB connectivity
mysql -h <mariadb-host> -u user -p -e "SELECT 1"
```

**If batches failed:**
1. Restart: `pm2 restart batch_ssts && pm2 restart batch_ssts_man`
2. Monitor: `pm2 monit`
3. Wait for next scheduled run (next hour)

**If batches succeeded, check dbt_without_ai:**
```bash
# SSH to ds8
ssh ds8

# View Airflow logs
docker compose logs airflow-scheduler | grep dbt_without_ai | tail -50

# Or check Airflow Web UI: http://ds8:8080 → Grid view
```

---

#### **Issue 2: Forecasts missing (dbt_with_ai failed)**

**Check prerequisites in order:**

1. **Did NFS copy complete?**
   ```bash
   ssh ds8
   ls -lh /nfs/ai_predictions/
   # Must have recent files (timestamps close to 07:30)
   ```

2. **Did AI operation run?**
   ```bash
   ssh <ai-server>
   pm2 logs | grep prj22_ssts | tail -50
   # Or check cron: grep CRON /var/log/syslog | tail -20
   ```

3. **Did dbt_without_ai complete?**
   ```bash
   # Check Airflow UI: http://ds8:8080
   # Look for dbt_without_ai → all tasks green
   ```

4. **Check dbt_with_ai error logs:**
   ```bash
   # Airflow UI → Grid view → dbt_with_ai → click failed task
   # Or view logs:
   docker compose logs airflow-scheduler | grep dbt_with_ai | tail -100
   ```

**If NFS files missing:**
- Manually run AI operation
- Then manually trigger dbt_with_ai in Airflow UI (click "Clear" on failed run)

**If dbt syntax error:**
- Check recent commits to data_warehouse
- Revert bad commit: `git revert <commit-hash>`
- Retry dbt_with_ai

---

#### **Issue 3: Predbox not distributing forecasts**

```bash
# SSH to ds8
ssh ds8

# Check predbox status
docker ps | grep predbox
# Should show: "Up X hours"

# View logs
docker logs predbox | tail -100

# Check Citus connectivity from inside container
docker exec predbox psql -h citus.internal -U predbox -d mofl -c "SELECT COUNT(*) FROM marts.forecast"
```

**If predbox is down:**
```bash
docker restart predbox
# Wait 30s for startup
docker logs predbox
```

**If Citus unreachable:**
- Check Citus status: `docker ps | grep citus`
- Check networking: `docker network ls`
- Verify firewall: Check between ds8 and Citus servers

---

#### **Issue 4: Web dashboard API slow or errors**

**Check in order:**

1. **Database latency:**
   ```bash
   # From web_dashboard container
   docker exec web_dashboard psql -h citus.internal -U api_user -d mofl -c "SELECT 1"
   # Should respond in < 100ms
   ```

2. **Redis cache:**
   ```bash
   docker exec web_dashboard redis-cli -h redis.internal PING
   # Should return "PONG"
   ```

3. **Check logs:**
   ```bash
   docker logs web_dashboard | grep -i error | tail -50
   ```

4. **Monitor metrics:**
   - Grafana: API Latency dashboard
   - Look for: p99 latency, error rate, slow queries

**If database slow:**
- Check for long-running queries in Citus: `SELECT * FROM pg_stat_statements`
- Restart API: `docker restart web_dashboard`

---

#### **Issue 5: Airflow scheduler stuck or DAGs not updating**

```bash
# SSH to ds8
ssh ds8

# Check scheduler status
docker compose ps | grep scheduler

# View scheduler logs
docker compose logs airflow-scheduler | tail -100

# Check for stuck tasks
docker compose logs airflow-scheduler | grep STUCK

# Restart scheduler
docker compose restart airflow-scheduler
docker compose logs -f airflow-scheduler
```

**If DAGs not appearing:**
- Verify data_warehouse repo is being pulled
- Check DAG parse errors: Airflow UI → Admin → DAG Imports
- Restart: `docker compose down && docker compose up --build -d`

**If Celery workers offline:**
```bash
# Airflow UI → Admin → Celery Workers
# Shows connected workers

# Or view logs:
docker compose logs airflow-worker | tail -50
```

---

#### **Issue 6: Citus replication lag high**

**Check replication status:**
```bash
# SSH to Citus node
ssh <citus-node>

# Check Patroni status
patronictl list

# Check replication lag
psql -c "SELECT NOW() - pg_last_xact_replay_timestamp() AS replication_lag"
```

**If lag > 5 seconds:**
- Check network: `ping <replica-node>`
- Check disk space: `df -h`
- Check CPU: `top` (Citus may be backlogged)
- Restart replica: `systemctl restart postgresql` (on affected node)

---

#### **Issue 7: MongoDB lagging behind MariaDB**

**Check replication:**
```bash
# SSH to MongoDB cluster node
ssh <mongodb-node>

# Check replica set status
mongo admin --eval "rs.status()"

# Check oplog lag
mongo --eval "rs.printSecondaryReplicationInfo()"
```

**If secondary is lagging:**
- Check network between primary and secondary
- Check disk I/O: `iostat -x 1`
- Restart secondary: `systemctl restart mongod`
- If lag > 1 hour, may need to resync secondary

---

### Emergency Procedures

#### **Emergency: Dashboard completely down (all services)**

```bash
# 1. Check all critical services on ds0
ssh ds0
pm2 status

# If batches down, restart:
pm2 restart batch_ssts batch_ssts_man init_daily

# 2. Check ds8 services
ssh ds8
docker compose ps

# If Airflow/predbox down:
docker compose restart

# 3. Check web_dashboard availability
docker ps | grep web_dashboard
# If down:
docker restart web_dashboard

# 4. Alert team
# Post to #incidents on Slack or Teams
```

#### **Emergency: Data corruption detected**

```bash
# 1. STOP all writes
# Pause batches: pm2 stop batch_ssts batch_ssts_man
# Pause Airflow: Pause all DAGs in UI

# 2. Investigate damage
# Query recent data: SELECT * FROM affected_table ORDER BY updated_at DESC

# 3. Plan recovery
# Restore from backup point (see Backup Strategy)
# Or selective rollback of bad data

# 4. Alert DBA + Engineering Lead
```

---

## Reference: Notion Pages

For detailed information, consult the MOFL engineering wiki:

| Topic | Notion Link |
|-------|------------|
| System Architecture | https://www.notion.so/3219adfa905083cb8cc6815075eae19c |
| Code Repo Overview | https://www.notion.so/9739adfa90508215b52601a6ab44c06e |
| Deployment Guide | https://www.notion.so/a1c9adfa905082308d68818fb1771b02 |
| Server List (Infra DB) | https://www.notion.so/7d89adfa90508330a2c4016f56c2e847 |
| Service Module Structure | https://www.notion.so/dc89adfa90508342ab78018504eea97b |
| Jenkins + Harbor Deploy Flow | https://www.notion.so/6df9adfa9050837f826601a1e809af74 |
| Server Operations | https://www.notion.so/c4f9adfa90508323b94481289432def5 |
| Networks | https://www.notion.so/d449adfa90508226ab4f817c2eecf376 |
| AI Operations | https://www.notion.so/3949adfa90508280b7ad819e238d820e |

---

## Document Status

| Item | Status | Notes |
|------|--------|-------|
| System Overview | ✅ Complete | MOFL architecture documented |
| Service Repositories | ✅ Complete | All 10 core repos with configs |
| Deployment Procedures | ✅ Complete | Step-by-step for all services |
| Daily Timeline | ⚠️ Needs Confirmation | Items marked [TODO: 확인 필요] |
| Failure Scenarios | ✅ Complete | Recovery procedures documented |
| Monitoring | ✅ Complete | Alert rules and dashboards listed |
| Infrastructure | ✅ Complete | Network, HA, DR procedures |

---

## Items Requiring Confirmation

The following items are marked **[TODO: 확인 필요]** and need verification:

1. **sparkForPricing job (08:30-08:45)** - Is this still in use? What's its actual impact?
2. **updateV3aidev (18:00)** - Purpose and dependencies unclear
3. **init_daily failure impact** - Confirm exact consequences
4. **Legacy Airflow (master branch)** - Still running? Can it be deprecated?
5. **ClickHouse usage** - Is this actively used or dormant?

**Action:** Engineering lead should review and update these sections.

---

## Document Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-03-11 | Claude Code | Initial creation from MOFL context |
| 1.1 | 2026-03-12 | Claude Code | 운영 branch 기준 재분석: data_warehouse project name ssts 확정, seeds/ 존재 확인, exsight_data_pipeline master 상세 분석 |
| 1.2 | 2026-03-12 | Claude Code | NEW Airflow (mf-seongbin-hong/issue859-new-airflow) 직접 분석: Airflow 3.1.5, 10 DAGs, Meltano, Celery, Citus HA, 7 Airflow connections, Teams/OpsGenie 알림 |
| 1.3 | 2026-03-12 | Claude Code | 엔지니어 답변 반영: OLD/NEW Airflow 역할 분리 확정 (OLD=MongoDB적재, NEW=Citus적재), DualQueryClient=MongoDB이원화(SQL전환 아님), unused/test DAG 폐기 확인, Oracle/모니터링DAG 미사용 확인, Socket.io=Redis pub-sub 실시간 작업 현황, AI worker 직접실행+HTTP통신 |

---

**Last Updated:** 2026-03-12
**Maintained by:** devmofl Engineering Team
**For questions:** Contact engineering lead or @channel on Slack
