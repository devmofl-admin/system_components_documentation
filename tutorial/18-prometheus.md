# 18. Prometheus - 메트릭 수집 및 모니터링

## 목적
Prometheus는 시계열 데이터베이스로, 각 서비스의 CPU, 메모리, 요청 수 등의 메트릭을 주기적으로 수집하고 저장합니다. Grafana의 데이터 소스로 사용되며, 알람 기능으로 장애 감지합니다.

## 우리 시스템에서의 역할
- **메트릭 수집**: 10개 이상의 exporter에서 메트릭 수집
- **IaC 관리**: monitoring 레포에 구성 파일 (env, certs, data는 .gitignored)
- **데이터 수집 포인트**: exsight_dash_daemon의 `/metrics` 엔드포인트에서 메트릭 수집
- **알람**: OpsGenie + Teams로 자동 알림
- **데이터 보관**: 기본 15일 retention

## 개발 서버에서 띄워보기

### Docker Compose 설정

**docker-compose.yml**:

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped

    ports:
      - "9090:9090"

    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus_data:/prometheus

    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=15d"
      - "--web.console.libraries=/usr/share/prometheus/console_libraries"
      - "--web.console.templates=/usr/share/prometheus/consoles"

    networks:
      - monitoring

  # Node Exporter: 서버 메트릭
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped

    ports:
      - "9100:9100"

    command:
      - "--path.procfs=/host/proc"
      - "--path.sysfs=/host/sys"

    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro

    networks:
      - monitoring

  # cAdvisor: Docker 컨테이너 메트릭
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    restart: unless-stopped

    ports:
      - "8080:8080"

    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

    networks:
      - monitoring

volumes:
  prometheus_data:

networks:
  monitoring:
    driver: bridge
```

### Prometheus 설정 파일

**prometheus.yml**:

```yaml
global:
  scrape_interval: 15s      # 15초마다 메트릭 수집
  evaluation_interval: 15s   # 15초마다 알람 규칙 평가
  external_labels:
    monitor: 'mofl-monitoring'

# 알람 관리자 설정 (선택)
alertmanager_configs:
  - static_configs:
      - targets:
          - alertmanager:9093

# 알람 규칙
rule_files:
  - '/etc/prometheus/alerts.yml'

scrape_configs:
  # Prometheus 자신의 메트릭
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter (서버 메트릭)
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance

  # cAdvisor (Docker 메트릭)
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  # 커스텀 애플리케이션 메트릭
  - job_name: 'web-dashboard'
    static_configs:
      - targets: ['web-dashboard:9090']  # web-dashboard의 /metrics 엔드포인트

  # Jenkins 메트릭 (Jenkins Metrics Plugin 설치 필요)
  - job_name: 'jenkins'
    static_configs:
      - targets: ['jenkins:8080']
    metrics_path: '/prometheus'
```

### 알람 규칙 파일

**alerts.yml**:

```yaml
groups:
  - name: mofl_alerts
    interval: 15s
    rules:
      # CPU 사용률이 80% 이상
      - alert: HighCPUUsage
        expr: node_cpu_usage_percent > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value }}%"

      # 메모리 사용률이 85% 이상
      - alert: HighMemoryUsage
        expr: node_memory_usage_percent > 85
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
          description: "Memory usage is {{ $value }}%"

      # 디스크 용량이 90% 이상
      - alert: DiskAlmostFull
        expr: node_disk_used_percent > 90
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Disk almost full on {{ $labels.instance }}"
          description: "Disk usage is {{ $value }}%"

      # 웹 대시보드 다운
      - alert: WebDashboardDown
        expr: up{job="web-dashboard"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "web-dashboard is down"
```

### 실행

```bash
docker-compose up -d

# 로그 확인
docker-compose logs prometheus
```

## 기본 동작 확인

### 1단계: Prometheus Web UI 접속

- `http://localhost:9090` 접속
- **Status** → **Targets**: 모든 exporter가 "UP" 상태인지 확인
- **Status** → **Rules**: 알람 규칙 확인

### 2단계: PromQL 기본 쿼리

**Graph** 탭에서 다음 쿼리 실행:

```promql
# 1. 현재 CPU 사용률
node_cpu_usage_percent

# 2. 메모리 사용률
node_memory_usage_percent

# 3. 디스크 사용률
node_disk_used_percent{device="/dev/sda1"}

# 4. 컨테이너 메모리 사용량
container_memory_usage_bytes{name="web-dashboard"}

# 5. HTTP 요청 수 (1분간 증가량)
rate(http_requests_total[1m])

# 6. API 평균 응답 시간 (millisecond)
histogram_quantile(0.95, http_request_duration_milliseconds)

# 7. 실패한 요청 비율
rate(http_requests_failed_total[5m]) / rate(http_requests_total[5m])

# 8. 데이터베이스 연결 수
db_connections_active

# 9. 지난 5분간 에러 로그 수
increase(errors_total[5m])
```

### 3단계: 데이터 저장 및 보관

```bash
# Prometheus 데이터 디렉토리 확인
docker exec prometheus ls -lah /prometheus/

# WAL (Write-Ahead Log) 파일 확인
docker exec prometheus ls -lah /prometheus/wal/

# 데이터 크기 확인
docker exec prometheus du -sh /prometheus/
```

## 우리 시스템과 연결해보기

### exsight_dash_daemon 메트릭 수집

**prometheus.yml에 추가**:

```yaml
scrape_configs:
  - job_name: 'exsight-daemon'
    static_configs:
      - targets: ['exsight-daemon:9090']  # exsight_dash_daemon 포트
    scrape_interval: 30s  # 30초마다 수집
    scrape_timeout: 10s
```

**메트릭 예시** (exsight_dash_daemon에서 제공):
```
# exsight_sync_duration_seconds: 동기화 소요 시간
exsight_sync_duration_seconds{service="inventory"} 2.5

# exsight_sync_errors_total: 동기화 실패 수
exsight_sync_errors_total{service="inventory"} 3

# exsight_processed_records_total: 처리한 레코드 수
exsight_processed_records_total{service="pricing"} 15000
```

### 모든 Exporter 목록 (MOFL에서 사용 중)

```yaml
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'  # 1. Node Exporter
    static_configs:
      - targets: ['ds0:9100', 'ds1:9100', 'ds8:9100', 'ds9:9100']

  - job_name: 'docker'  # 2. cAdvisor
    static_configs:
      - targets: ['ds0:8080', 'ds1:8080']

  - job_name: 'jenkins'  # 3. Jenkins Metrics
    static_configs:
      - targets: ['jenkins.mofl.ai:8080']
    metrics_path: '/prometheus'

  - job_name: 'postgres'  # 4. postgres_exporter
    static_configs:
      - targets: ['postgres-exporter:9187']

  - job_name: 'mongodb'  # 5. mongodb_exporter
    static_configs:
      - targets: ['mongodb-exporter:9216']

  - job_name: 'redis'  # 6. redis_exporter
    static_configs:
      - targets: ['redis-exporter:9121']

  - job_name: 'nginx'  # 7. nginx_exporter
    static_configs:
      - targets: ['nginx-exporter:9113']

  - job_name: 'traefik'  # 8. Traefik
    static_configs:
      - targets: ['traefik:8080']
    metrics_path: '/metrics'

  - job_name: 'exsight-daemon'  # 9. exsight_dash_daemon
    static_configs:
      - targets: ['exsight-daemon:9090']

  - job_name: 'predbox'  # 10. PredBox
    static_configs:
      - targets: ['ds8:42340']
    metrics_path: '/metrics'
```

## 자주 쓰는 명령어

```bash
# Prometheus 재시작 (설정 리로드)
docker restart prometheus

# 메트릭 조회 (API)
curl http://localhost:9090/api/v1/query?query=up | jq .

# 시간 범위 메트릭 조회
curl 'http://localhost:9090/api/v1/query_range?query=node_cpu_usage_percent&start=1646985600&end=1646989200&step=300' | jq .

# Target 목록 확인
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, instance: .labels.instance, state: .health}'

# 알람 상태 확인
curl http://localhost:9090/api/v1/alerts | jq '.data[] | {alertname: .labels.alertname, state: .state, severity: .labels.severity}'

# Prometheus 설정 검증
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml

# 로그 확인
docker logs -f prometheus
```

## 장애 대응

### 1. Target이 DOWN (메트릭 수집 실패)
```
Status → Targets에서 "DOWN" 상태
```

**확인**:
```bash
# 1. 대상 서비스 실행 확인
docker ps | grep node-exporter

# 2. 네트워크 연결 확인
docker exec prometheus ping node-exporter

# 3. 포트 확인
docker exec prometheus curl http://node-exporter:9100/metrics
```

### 2. 데이터 누락 (갑자기 메트릭 수집 멈춤)
```bash
# Prometheus 리소스 확인
docker stats prometheus

# 디스크 용량 확인
docker exec prometheus df -h /prometheus

# WAL 파일 확인
docker exec prometheus ls -lah /prometheus/wal/
```

**해결**:
```bash
# 데이터베이스 정리 (선택적)
docker exec prometheus promtool query instant 'up'

# 재시작
docker restart prometheus
```

### 3. 메모리 사용량 급증
```bash
# Prometheus retention 시간 단축
# docker-compose.yml 수정:
# command: "--storage.tsdb.retention.time=7d"

docker-compose up -d prometheus
```

### 4. 알람이 발생하지 않음
```bash
# 알람 규칙 검증
docker exec prometheus promtool check rules /etc/prometheus/alerts.yml

# 로그에서 오류 확인
docker logs prometheus | grep -i "alert"
```

[TODO: 엔지니어 확인 필요]
- monitoring 레포의 실제 Prometheus IaC
- 모든 exporter 목록 및 포트
- 실제 alertmanager 연결 설정
- OpsGenie/Teams webhook 설정
- 데이터 retention 정책
