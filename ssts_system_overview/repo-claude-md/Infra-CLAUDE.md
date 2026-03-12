# Infra CLAUDE.md

## Purpose
Core infrastructure 관리를 위한 Shell scripts 및 IaC (Infrastructure as Code) 파일. Harbor, Jenkins, Traefik, Redis, etcd 등 기반 서비스 배포 및 관리.

## Tech Stack (코드 확인)
- **IaC**: Docker Compose, Shell scripts
- **Version Control**: Git (+ .claude/ 디렉토리 포함)
- **Services Managed**:
  - Traefik v2.10 (HTTP→HTTPS, Let's Encrypt, rate-limit 100req/s)
  - Harbor v2.12.0 (8 components, Trivy scanning, harbor.mofl.ai:49543)
  - Jenkins (DinD, port 49330)
  - Redis 7.2.5 (ACL auth, port 6379)
  - etcd 3.5 (3-node: djds3/ds12/ec2-web, mTLS, ports 52379/52380)
  - Citus/PostgreSQL (Primary coordinator + workers, Patroni HA)
  - PostgREST (API layer)
  - MongoDB 5.0.9 (multi-shard, port 44011)
  - VPN (IPsec + Keepalived failover)
  - Old/New Airflow directories

## Deployment Location
- **Primary Host**: djds1
- **Configuration**: Docker Compose files, shell scripts
- **Data**: Persistent volumes (.gitignored)

## Directory Structure
```
infra/
├── harbor/
│   ├── docker-compose.yml
│   ├── config.yml
│   ├── ./env                    # .gitignored
│   ├── ./data                   # .gitignored (persistent)
│   └── scripts/
│       ├── setup.sh
│       └── backup.sh
├── jenkins/
│   ├── docker-compose.yml
│   ├── jenkins.yml
│   ├── ./env                    # .gitignored
│   ├── ./plugins                # Jenkins plugins
│   └── scripts/
│       └── setup.sh
├── traefik/
│   ├── docker-compose.yml
│   ├── traefik.yml
│   ├── rules/                   # Route definitions
│   ├── ./certs                  # TLS certificates (.gitignored)
│   └── scripts/
│       └── setup.sh
├── redis/
│   ├── docker-compose.yml
│   ├── redis.conf
│   ├── ./data                   # .gitignored (persistence)
│   └── scripts/
├── etcd/
│   ├── docker-compose.yml
│   ├── ./data                   # .gitignored
│   └── scripts/
│       └── setup.sh
├── postgres/
│   ├── docker-compose.yml
│   ├── init.sql
│   ├── ./data                   # .gitignored
│   └── scripts/
├── prometheus/
│   ├── docker-compose.yml
│   ├── prometheus.yml
│   └── scripts/
├── all-services-docker-compose.yml  # Master compose (모든 서비스)
└── Makefile
```

## Service Management

### Harbor (Docker Image Registry)

**Purpose**: Private Docker image registry for CI/CD

**Deployment**:
```bash
cd infra/harbor
docker compose up -d

# Initial setup
./scripts/setup.sh
```

**Configuration** (harbor/docker-compose.yml):
- **Port**: 80 (HTTP), 443 (HTTPS)
- **Storage**: Object storage (S3 또는 filesystem)
- **Database**: PostgreSQL (metadata)

**Common Operations**:
```bash
# Status check
docker compose ps
docker compose logs harbor-core

# Backup registry
./scripts/backup.sh

# Clean up unused images
docker compose exec harbor-core harbor-cli gc
```

### Jenkins (CI/CD Orchestration)

**Purpose**: Pipeline orchestration, job scheduling

**Deployment**:
```bash
cd infra/jenkins
docker compose up -d
./scripts/setup.sh
```

**Configuration**:
- **Port**: 8080 (web), 50000 (agent)
- **Home**: /var/lib/jenkins (volume)
- **Plugins**: Jenkins plugin manager로 설치

**Common Operations**:
```bash
# Web UI
# http://djds1:8080

# Reload configuration
docker compose exec jenkins jenkins-cli reload-configuration

# View logs
docker compose logs -f jenkins
```

### Traefik (Reverse Proxy)

**Purpose**: Request routing, SSL/TLS termination, load balancing

**Deployment**:
```bash
cd infra/traefik
docker compose up -d
./scripts/setup.sh
```

**Configuration**:
- **Port**: 80 (HTTP), 443 (HTTPS)
- **Admin Console**: http://djds1:8081
- **Routes**: traefik/rules/ 에 정의

**Route Definition Example** (traefik/rules/):
```yaml
# harbor-service.yml
http:
  routers:
    harbor:
      rule: "Host(`harbor.mofl.ai`)"
      service: harbor-service
      entryPoints:
        - websecure
      tls:
        certResolver: letsencrypt

  services:
    harbor-service:
      loadBalancer:
        servers:
          - url: "http://harbor:80"
```

**Common Operations**:
```bash
# Status check
curl http://djds1:8081

# Reload routes
docker compose exec traefik traefik-cli reload
```

### Redis (In-memory Data Store)

**Purpose**: Caching, session store, message broker

**Deployment**:
```bash
cd infra/redis
docker compose up -d
```

**Configuration** (redis/redis.conf):
```
port 6379
maxmemory 4gb
maxmemory-policy allkeys-lru
appendonly yes              # Persistence
appendfsync everysec        # AOF sync
```

**Common Operations**:
```bash
# Redis CLI
docker compose exec redis redis-cli

# Monitor real-time commands
redis-cli MONITOR

# Check memory usage
redis-cli INFO memory

# Persistence check
redis-cli BGSAVE            # Background snapshot
redis-cli BGREWRITEAOF      # Rewrite AOF
```

### etcd (Distributed Configuration)

**Purpose**: Distributed configuration, service discovery

**Deployment**:
```bash
cd infra/etcd
docker compose up -d
./scripts/setup.sh
```

**Configuration**:
- **Port**: 2379 (client), 2380 (peer)
- **Data**: /etcd-data (persistent)

**Common Operations**:
```bash
# etcdctl CLI
docker compose exec etcd etcdctl \
    --endpoints=http://localhost:2379 \
    get --prefix /config

# Set value
etcdctl put /config/app/debug true

# Watch for changes
etcdctl watch --prefix /config
```

### PostgreSQL (Metadata Database)

**Purpose**: Database for Jenkins, Harbor, Airflow metadata

**Deployment**:
```bash
cd infra/postgres
docker compose up -d
```

**Common Operations**:
```bash
# Connect to DB
docker compose exec postgres psql -U postgres

# Backup
pg_dump -h localhost -U postgres -d ssts > backup.sql

# Restore
psql -h localhost -U postgres < backup.sql
```

## Build & Deploy

### Deploy All Services (Master Compose)
```bash
# Single command to start all
docker compose -f all-services-docker-compose.yml up -d

# Status
docker compose -f all-services-docker-compose.yml ps
```

### Individual Service Deployment
```bash
# Harbor only
cd harbor && docker compose up -d

# Jenkins only
cd jenkins && docker compose up -d

# Traefik only
cd traefik && docker compose up -d
```

### Update Service
```bash
# Pull latest image
docker compose pull

# Restart with new image
docker compose up -d

# Or rebuild locally
docker compose up -d --build
```

## Configuration & Secrets

### Environment Variables
각 서비스 디렉토리의 `.env` 파일 (git ignored):

**infra/harbor/.env**:
```
HARBOR_ADMIN_PASSWORD=secure_password
REGISTRY_STORAGE_S3_ENDPOINT=s3.amazonaws.com
REGISTRY_STORAGE_S3_BUCKET=mofl-harbor
REGISTRY_STORAGE_S3_ACCESSKEY=<aws-key>
REGISTRY_STORAGE_S3_SECRETKEY=<aws-secret>
```

**infra/jenkins/.env**:
```
JENKINS_ADMIN_PASSWORD=secure_password
JAVA_OPTS=-Xmx2g -Xms2g
```

**infra/traefik/.env**:
```
ACME_EMAIL=admin@mofl.ai
LETSENCRYPT_API_KEY=<certbot-key>
```

### TLS Certificates
- **Location**: traefik/certs/ (.gitignored)
- **Management**: Let's Encrypt + Certbot
- **Renewal**: Automatic (traefik 내장)

## Monitoring & Maintenance

### Health Checks
```bash
# All services
docker compose ps

# Individual service logs
docker compose logs <service-name>

# Resource usage
docker stats

# Network connectivity
docker compose exec <service> ping <other-service>
```

### Backup Strategy
```bash
# Harbor backup
cd harbor && ./scripts/backup.sh

# PostgreSQL backup
cd postgres && pg_dump -U postgres > backup.sql

# Redis backup
redis-cli --rdb /backup/dump.rdb

# etcd backup
etcdctl snapshot save /backup/etcd-snapshot.db
```

### Updates & Upgrades
```bash
# Check for updates
docker compose pull

# Planned downtime upgrade
docker compose down
docker compose pull
docker compose up -d

# Rolling upgrade (if needed)
# Edit docker-compose.yml → change image version
# docker compose up -d   # Auto-redeploy changed services
```

## Troubleshooting

### Service Won't Start
```bash
# Check logs
docker compose logs <service>

# Check port conflicts
netstat -tlnp | grep :80

# Validate configuration
docker compose config
```

### Persistent Volume Issues
```bash
# Check volume status
docker volume ls
docker volume inspect <volume-name>

# Cleanup unused volumes
docker volume prune
```

### Network Issues Between Services
```bash
# Verify service connectivity
docker compose exec <service> ping <other-service>
docker compose exec <service> curl http://<other-service>:port

# Check Docker network
docker network ls
docker network inspect <network-name>
```

### Harbor Image Pull Failures
```bash
# Check Harbor availability
curl -I https://harbor.mofl.ai

# Verify Harbor logs
docker compose logs harbor-core

# Check storage backend
docker compose exec harbor-storage df -h
```

### Traefik Routing Issues
```bash
# Check active routes
curl -X GET http://localhost:8081/api/routes

# Verify certificate
echo | openssl s_client -servername example.com -connect localhost:443

# Check access logs
docker compose logs traefik
```

## Security Best Practices

### Access Control
- Harbor: RBAC (Role-Based Access Control) 설정
- Jenkins: API token 사용 (비밀번호 대신)
- etcd: mTLS 인증서 설정

### Network Security
- Traefik: 내부망에서만 8081 admin console 접근
- Redis: requirepass 설정 (암호 필수)
- PostgreSQL: 특정 IP only 접근 허용

### Data Protection
- 모든 서비스: persistent volume 정기 백업
- Harbor: image scanning 활성화
- PostgreSQL: SSL 연결 설정

## Key Files Reference
- **All Services**: `all-services-docker-compose.yml`
- **Harbor Config**: `harbor/docker-compose.yml`
- **Jenkins Config**: `jenkins/docker-compose.yml`
- **Traefik Config**: `traefik/docker-compose.yml`, `traefik/rules/`
- **Makefile**: Root `Makefile` (간단한 커맨드)

## Server IPs (코드 확인)
- **djds3**: 1.209.16.18 (etcd node)
- **ds12**: 183.107.238.29 (etcd node)
- **ec2-web**: 54.180.74.46 (etcd node, AWS ap-northeast-2)

## Service URLs (코드 확인: README)
- jenkins.mofl.ai, harbor.mofl.ai:49543, grafana.mofl.ai, prometheus.mofl.ai, airflow.mofl.ai

## Network (코드 확인)
- Docker "proxy" network bridges all services
- VPN: IPsec AES256-SHA256-MODP2048, DPD keepalive 10s/30s
- Traefik middleware: HSTS 1년, rate-limit 100/50 burst, Frame Deny, XSS filter

## Notes
- 모든 데이터 디렉토리는 .gitignored (중요!)
- Docker volume 정기 백업 필수
- TLS certificate 자동 갱신 (Let's Encrypt via Traefik)
- Harbor SSL 인증서: `/home/monitoring/harbor/cert/`
- etcd mTLS 인증서: `/home/monitoring/etcd/cert/`
- 환경파일 (.env)은 절대 git에 commit 금지
