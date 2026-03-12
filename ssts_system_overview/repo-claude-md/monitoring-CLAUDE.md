# monitoring CLAUDE.md

## Purpose
Prometheus, Grafana, Loki stack for comprehensive monitoring and observability. Infrastructure metrics, application logs, and alerting rules 정의 및 관리.

## Tech Stack (코드 확인)
- **Metrics**: Prometheus v2.48.0 (custom build, retention 30d, scrape 10s, eval 10s)
- **Visualization**: Grafana v11.1.3-ubuntu (dashboards + Grafana-managed alerting)
- **Logs**: Loki v2.9.1 (HTTPS + basic auth, Nginx proxy)
- **Alerting**: Grafana Alerting (NOT AlertManager — alert rules in grafana/provisioning/alerting/)
- **Exporters (13 types)**: node_exporter, mysqld, mongodb, mktxp (MikroTik), cadvisor, dcgm (GPU), postgre, statsd (Airflow), celery, hadoop_and_spark, wireguard, blackbox, pushgateway
- **Custom**: disk_life_span_exporter, PatEtcdHealth, aipickle
- **Auth**: htpasswd basic auth + TLS for all scrape targets
- **Config Templating**: confd (prometheus.yml.tmpl → prometheus.yml)
- **IaC**: Docker Compose, YAML configuration

## Architecture

### Components
1. **Prometheus**: Metrics scraping & storage
2. **Grafana**: Visualization & dashboarding
3. **Loki**: Log aggregation & querying
4. **AlertManager**: Alert handling & notifications
5. **Exporters**: Metrics collectors (Node, Docker, PostgreSQL, etc.)

### Data Flow
```
Exporters (metrics/logs)
    ↓
Prometheus / Loki (collection & storage)
    ↓
Grafana (visualization)
    ↓
AlertManager (alert triggering)
    ↓
Notifications (Teams, Slack, PagerDuty, etc.)
```

## Directory Structure
```
monitoring/
├── docker-compose.yml           # All services
├── prometheus/
│   ├── prometheus.yml           # Main config
│   ├── rules/
│   │   ├── cpu-alerts.yml
│   │   ├── disk-alerts.yml
│   │   ├── memory-alerts.yml
│   │   ├── app-alerts.yml       # Application-specific
│   │   └── docker-alerts.yml
│   ├── sd_configs/              # Service discovery configs
│   │   ├── file-sd.yml
│   │   └── static-targets.yml
│   └── ./data                   # .gitignored (Prometheus DB)
├── grafana/
│   ├── provisioning/
│   │   ├── dashboards/          # Dashboard definitions
│   │   │   ├── system-dashboard.json
│   │   │   ├── app-dashboard.json
│   │   │   ├── docker-dashboard.json
│   │   │   └── ...
│   │   ├── datasources/         # Data source configs
│   │   │   ├── prometheus-ds.yml
│   │   │   └── loki-ds.yml
│   │   └── notifiers/           # Notification channels
│   ├── ./data                   # .gitignored (Grafana DB)
│   └── ./plugins                # .gitignored (installed plugins)
├── loki/
│   ├── loki-config.yml          # Loki configuration
│   ├── ./data                   # .gitignored (logs storage)
│   └── promtail-config.yml      # Log agent config
├── alertmanager/
│   ├── alertmanager.yml         # Alert routing & grouping
│   └── ./data                   # .gitignored
├── exporters/
│   ├── node-exporter/           # System metrics
│   ├── cadvvisor/               # Container metrics
│   ├── postgresql-exporter/     # Database metrics
│   ├── redis-exporter/          # Redis metrics
│   ├── mongodb-exporter/        # MongoDB metrics
│   └── custom-exporter/         # Application metrics
├── env/                         # .gitignored (environment variables)
├── certs/                       # .gitignored (TLS certificates)
└── scripts/
    ├── setup.sh
    ├── backup.sh
    └── restore.sh
```

## Prometheus Configuration

### prometheus.yml
```yaml
global:
  scrape_interval: 15s          # Default scrape interval
  evaluation_interval: 15s      # Alert rule evaluation
  external_labels:
    environment: 'production'
    cluster: 'mofl'

# Alert rules
rule_files:
  - "rules/*.yml"

# Alert notification
alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

# Scrape configs
scrape_configs:
  # Prometheus self-scraping
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter (시스템 메트릭)
  - job_name: 'node'
    static_configs:
      - targets:
        - 'ds0:9100'
        - 'ds8:9100'
        - 'djds0:9100'
        - 'djds1:9100'

  # Docker containers
  - job_name: 'docker'
    static_configs:
      - targets: ['localhost:9323']

  # PostgreSQL
  - job_name: 'postgresql'
    static_configs:
      - targets: ['djds1:9187']

  # Redis
  - job_name: 'redis'
    static_configs:
      - targets: ['redis:9121']

  # Custom application metrics
  - job_name: 'custom-app'
    static_configs:
      - targets:
        - 'web-dashboard:9000'
        - 'predbox:42340'
        - 'exsight-daemon:3000'
```

## Alert Rules

### Example: cpu-alerts.yml
```yaml
groups:
  - name: cpu_alerts
    interval: 1m
    rules:
      - alert: HighCPUUsage
        expr: |
          (100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value }}% for 5 minutes"

      - alert: CriticalCPUUsage
        expr: |
          (100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)) > 95
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Critical CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value }}% (CRITICAL)"
```

### Example: app-alerts.yml (Application-specific)
```yaml
groups:
  - name: app_alerts
    interval: 1m
    rules:
      - alert: AppHighErrorRate
        expr: |
          rate(app_errors_total[5m]) > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error rate in {{ $labels.app }}"
          description: "Error rate is {{ $value | humanizePercentage }}"

      - alert: APIResponseTimeHigh
        expr: |
          histogram_quantile(0.95, rate(api_request_duration_seconds_bucket[5m])) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API response time high for {{ $labels.endpoint }}"
          description: "p95 latency is {{ $value }}s"
```

## Grafana Dashboards

### Dashboard Provisioning
```yaml
# grafana/provisioning/dashboards/system-dashboard.json
{
  "dashboard": {
    "title": "System Overview",
    "panels": [
      {
        "title": "CPU Usage",
        "targets": [
          {
            "expr": "100 - (avg(irate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "CPU %"
          }
        ]
      },
      {
        "title": "Memory Usage",
        "targets": [
          {
            "expr": "node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100",
            "legendFormat": "Memory %"
          }
        ]
      },
      {
        "title": "Disk I/O",
        "targets": [
          {
            "expr": "rate(node_disk_read_bytes_total[1m])",
            "legendFormat": "Read"
          },
          {
            "expr": "rate(node_disk_written_bytes_total[1m])",
            "legendFormat": "Write"
          }
        ]
      }
    ]
  }
}
```

### Dashboard Types
- **System Dashboard**: CPU, Memory, Disk, Network
- **Application Dashboard**: Request rates, latency, errors
- **Docker Dashboard**: Container CPU, Memory, Network
- **Database Dashboard**: Query performance, connections, replication

## Loki Configuration

### loki-config.yml
```yaml
auth_enabled: false

ingester:
  chunk_idle_period: 3m
  max_chunk_age: 1h
  max_streams_per_user: 10000
  chunk_retain_period: 1m

limits_config:
  retention_period: 30d

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema:
        version: v11
        index:
          prefix: index_
          period: 24h

server:
  http_listen_port: 3100
```

### Promtail (Log Agent)
```yaml
# promtail-config.yml
clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  # Docker logs
  - job_name: docker
    docker: {}

  # File logs
  - job_name: syslog
    static_configs:
      - targets:
          - localhost
        labels:
          job: syslog
          __path__: /var/log/syslog
```

## AlertManager Configuration

### alertmanager.yml
```yaml
global:
  resolve_timeout: 5m

# Alert routing
route:
  receiver: 'default'
  group_by: ['alertname', 'severity']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

  # Sub-routes
  routes:
    - match:
        severity: critical
      receiver: 'critical'
      continue: true

    - match:
        severity: warning
      receiver: 'warning'

# Receivers (notification channels)
receivers:
  - name: 'default'
    slack_configs:
      - api_url: $SLACK_WEBHOOK
        channel: '#alerts'

  - name: 'critical'
    slack_configs:
      - api_url: $SLACK_WEBHOOK
        channel: '#critical-alerts'
    pagerduty_configs:
      - service_key: $PAGERDUTY_KEY

  - name: 'warning'
    email_configs:
      - to: ops@mofl.ai
        smarthost: smtp.gmail.com:587
```

## Build & Deploy

### Docker Compose
```bash
# Start all monitoring services
docker compose up -d

# Check status
docker compose ps
docker compose logs prometheus
```

### Individual Components
```bash
# Start only Prometheus
docker compose up -d prometheus

# Start only Grafana
docker compose up -d grafana

# Restart with updates
docker compose pull
docker compose up -d --force-recreate
```

## Common Operations

### Access Grafana
```
URL: http://djds1:3000
Default Credentials: admin/admin
```

### Access Prometheus
```
URL: http://djds1:9090
Metrics: http://djds1:9090/metrics
Alert Rules: http://djds1:9090/rules
```

### Query Metrics
```promql
# CPU usage
100 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

# Disk usage
(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes * 100

# Request rate
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])
```

### Check Alerts
```bash
# View firing alerts (Prometheus UI)
# http://djds1:9090/alerts

# Query AlertManager
curl http://djds1:9093/api/v1/alerts
```

### View Logs (Loki)
```bash
# Grafana Explore → Select Loki data source
# Query: {job="docker"}
```

## Configuration Management

### Environment Variables (.env - .gitignored)
```
SLACK_WEBHOOK=https://hooks.slack.com/...
PAGERDUTY_KEY=...
SMTP_PASSWORD=...
ALERTMANAGER_CONFIG=...
```

### TLS Certificates (certs/ - .gitignored)
```bash
# Generate self-signed certs
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

## Monitoring Best Practices

### Metrics to Monitor
1. **System**: CPU, Memory, Disk, Network, Load
2. **Services**: Uptime, Response time, Error rate
3. **Database**: Query performance, connections, replication lag
4. **Application**: Business metrics, feature usage

### Alert Levels
- **Critical**: Requires immediate action (page on-call)
- **Warning**: Should be addressed soon (email notification)
- **Info**: For tracking (no notification)

### Dashboard Organization
- Overview: 주요 metric 요약
- System: 시스템 리소스
- Applications: 각 서비스별 상세
- Database: DB 성능
- Logs: Error logs, slow queries

## Troubleshooting

### Prometheus Not Scraping
```bash
# Check configuration syntax
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml

# View targets status
# http://djds1:9090/targets

# Check logs
docker compose logs prometheus
```

### Grafana Dashboard Missing Data
```
1. Data source 연결 확인: Configuration → Data Sources
2. Query 재확인: Grafana Explore에서 테스트
3. Retention period 확인: data가 저장되어 있는지
```

### Alerting Not Working
```bash
# AlertManager targets 확인
curl http://djds1:9093/api/v1/status

# Alert routes 확인
curl http://djds1:9093/api/v1/alerts

# Logs 확인
docker compose logs alertmanager
```

### High Disk Usage
```bash
# Prometheus retention 조정
# prometheus.yml에 추가:
--storage.tsdb.retention.time=30d

# Loki retention 조정
# loki-config.yml의 retention_period 확인

# 기존 데이터 정리
docker compose exec prometheus rm -rf /prometheus/*
```

## Backup & Restore

### Backup
```bash
bash scripts/backup.sh

# Manual backup
tar -czf grafana-backup.tar.gz grafana/data
tar -czf prometheus-backup.tar.gz prometheus/data
```

### Restore
```bash
bash scripts/restore.sh <backup-file>
```

## Key Files Reference
- **Prometheus Config**: `prometheus/prometheus.yml`
- **Alert Rules**: `prometheus/rules/`
- **Grafana Dashboards**: `grafana/provisioning/dashboards/`
- **Loki Config**: `loki/loki-config.yml`
- **AlertManager Config**: `alertmanager/alertmanager.yml`
- **Main Compose**: `docker-compose.yml`

## Alert Rules (코드 확인: grafana/provisioning/alerting/)
- **alert_rules.yaml**: CPU alerts (threshold >95%)
- **service_queue_alerts.yaml**: Queue/messaging alerts
- **web_alerts.yaml**: Web service health checks
- **moflai_alerts.yaml**: AI service alerts
- **spark_job_alerts.yaml**: Spark job completion
- **mongodb_alerts.yaml**: MongoDB metrics
- **postgre_alerts.yaml**: PostgreSQL metrics
- Python 스크립트로 alert 자동 생성: `monitor/grafana/scripts/`

## Collectors (코드 확인: collector/ 디렉토리)
각 수집 대상별 독립 Docker Compose 구성:
- **log_and_metric**: per-host rsyslog + node_exporter
- **mongodb**: 중앙 MongoDB collector
- **mysql**: 중앙 MySQL collector
- **postgre**: PostgreSQL collector
- **airflow_worker**: Celery + StatsD
- **hadoop_and_spark**: Hadoop Namenode + Spark Master
- **wireguard**: WireGuard VPN endpoints
- **mktxp**: MikroTik RouterOS
- **dcgm_exporter**: GPU metrics
- **blackbox_exporter**: HTTP health checks
- **pushgateway**: Push-based metrics

## Notes
- .gitignore: env/, certs/, data/ directories (never commit)
- Retention: Prometheus 30d (`--storage.tsdb.retention.time=30d`), Loki configurable
- Exporters는 gateway 패턴으로 collector/ 디렉토리에서 관리
- Grafana Alerting 사용 (AlertManager 별도 아님)
- Prometheus admin API 활성화 (관리용)
- Prometheus config는 confd 템플릿 (`prometheus.yml.tmpl`)으로 동적 생성
- 모든 scrape target은 HTTPS + basic auth 필수
