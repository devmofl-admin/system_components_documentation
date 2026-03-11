# CLAUDE.md Files - 10 Core Repositories

This directory contains comprehensive CLAUDE.md documentation files for all 10 core repositories in the MOFL system.

## Files Created

1. **web_dashboard-CLAUDE.md** (5.0 KB)
   - TypeScript monorepo for SSTS web dashboard
   - Components: Next.js frontend, Koa.js API, Express worker
   - Key features: SSTS inventory, OOS priority, real-time distribution

2. **predbox-CLAUDE.md** (4.4 KB)
   - TypeScript microservice for logistics distribution
   - Reads from Citus, runs distribution algorithm
   - Deployed on ds8, triggered by Airflow at 12:55

3. **exsight_dash_deamon-CLAUDE.md** (7.5 KB)
   - Node.js batch daemon for data sync and aggregation
   - 6 batch processes with detailed scheduling
   - MongoDB aggregation to Citus/HDFS output

4. **data_warehouse-CLAUDE.md** (9.6 KB)
   - dbt project for Citus (PostgreSQL distributed)
   - Layer architecture: staging → intermediate → marts
   - Main branch auto-deployed by new Airflow

5. **exsight_data_pipeline-CLAUDE.md** (11 KB)
   - Airflow DAGs for ingestion, transformation, serving
   - Two active branches: master (OLD), mf-seongbin-hong/issue859-new-airflow (NEW)
   - NEW Airflow uses Citus + dbt + Celery workers

6. **CI-CD-pipeline-CLAUDE.md** (7.9 KB)
   - Jenkins Groovy scripts for build/test/deploy
   - Flow: Git checkout → Docker build → Harbor push → SSH deploy
   - Config management via central djds0:/home/monitoring/jenkins/

7. **Infra-CLAUDE.md** (9.8 KB)
   - Core infrastructure IaC on djds1
   - Services: Harbor, Jenkins, Traefik, Redis, etcd, PostgreSQL
   - Docker Compose based deployment

8. **infra-ansible-CLAUDE.md** (11 KB)
   - Ansible playbooks for infrastructure automation
   - Roles: docker, docker-compose, monitoring, postgresql, etc.
   - Supports provision, deploy, backup, security patching

9. **monitoring-CLAUDE.md** (13 KB)
   - Prometheus, Grafana, Loki stack
   - Alert rules, dashboards, log aggregation
   - 10+ types of exporters for comprehensive observability

10. **data_collection_py-CLAUDE.md** (12 KB)
    - Python data collection scripts (19 issues, 5 PRs)
    - MariaDB → Citus, MongoDB → Citus, API data collection
    - Incremental sync with validation and alerting

## Usage

Each file is designed to be placed in the root directory of its respective repository:
```
web_dashboard/
├── web/
├── api/
├── worker/
└── CLAUDE.md  ← Place web_dashboard-CLAUDE.md here as CLAUDE.md
```

### What These Files Contain

Each CLAUDE.md includes:
- **Purpose**: Repository's role in the system
- **Tech Stack**: Languages, frameworks, databases
- **Architecture**: Directory structure, components
- **Build & Deploy**: How to build, test, and deploy
- **Common Operations**: Regular maintenance tasks
- **Troubleshooting**: Known issues and solutions
- **Configuration**: Environment setup, secrets management
- **Key Files**: Important file references

### Writing Style

Files are written in a mix of:
- **English**: For technical terms, code, technical concepts
- **Korean (한글)**: For domain terms (e.g., 탑텐, 남성복, 재고)

This facilitates understanding for both international and Korean-speaking developers.

### Special Markings

- **[TODO: 확인 필요]**: Items requiring verification
- **[LEGACY]** or **[상태 미확인]**: Deprecated or status-unknown features
- **[Critical]**: Important considerations

## Directory Structure

```
/sessions/epic-friendly-noether/mnt/outputs/repo-claude-md/
├── web_dashboard-CLAUDE.md
├── predbox-CLAUDE.md
├── exsight_dash_deamon-CLAUDE.md
├── data_warehouse-CLAUDE.md
├── exsight_data_pipeline-CLAUDE.md
├── CI-CD-pipeline-CLAUDE.md
├── Infra-CLAUDE.md
├── infra-ansible-CLAUDE.md
├── monitoring-CLAUDE.md
├── data_collection_py-CLAUDE.md
└── README.md (this file)
```

## Total Size: ~108 KB

All files combined provide comprehensive documentation for Claude Code to understand and work with these 10 core repositories.

## Notes for Claude Code Users

These CLAUDE.md files are meant to provide Claude Code with:
1. Quick system architecture understanding
2. Build/deployment procedures
3. Common troubleshooting steps
4. Configuration requirements
5. Key file locations and references

Use these files as your primary reference when making changes or deploying to any of these repositories.
