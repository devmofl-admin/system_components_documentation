# 20. Loki - 로그 수집 및 검색

## 목적
Loki는 로그 집계 시스템으로, 각 서비스의 로그를 중앙에서 수집하고 검색합니다. Grafana와 통합되어 메트릭과 로그를 함께 분석할 수 있습니다.

## 우리 시스템에서의 역할
- **로그 수집**: Promtail을 통해 모든 서버의 로그 수집
- **IaC 관리**: monitoring 레포에 Loki + Promtail 설정
- **로그 보관**: 정책에 따라 30일 또는 그 이상 보관
- **Grafana 연동**: Grafana에서 메트릭과 로그를 함께 조회

## 개발 서버에서 띄워보기

### Docker Compose 설정

**docker-compose.yml**:

```yaml
version: '3.8'

services:
  loki:
    image: grafana/loki:latest
    container_name: loki
    restart: unless-stopped

    ports:
      - "3100:3100"

    volumes:
      - ./loki-config.yml:/etc/loki/local-config.yaml
      - loki_data:/loki

    command: -config.file=/etc/loki/local-config.yaml

    networks:
      - monitoring

  # Promtail: 로그 수집 에이전트
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    restart: unless-stopped

    volumes:
      - ./promtail-config.yml:/etc/promtail/config.yml
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock

    command: -config.file=/etc/promtail/config.yml

    depends_on:
      - loki

    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped

    ports:
      - "3000:3000"

    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin123

    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
      - grafana_data:/var/lib/grafana

    depends_on:
      - loki

    networks:
      - monitoring

volumes:
  loki_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

### Loki 설정

**loki-config.yml**:

```yaml
auth_enabled: false

ingester:
  chunk_idle_period: 3m
  chunk_retain_period: 1m
  max_chunk_age: 1h
  chunk_encoding: snappy
  chunk_size_limit_bytes: 1048576

limits_config:
  enforce_metric_name: false
  reject_old_samples: true
  reject_old_samples_max_age: 168h
  max_cache_freshness_per_query: 10m

schema_config:
  configs:
    - from: 2021-08-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  filesystem:
    directory: /loki/chunks
  boltdb_shipper:
    active_index_directory: /loki/boltdb-shipper-active
    shared_store: filesystem
    cache_location: /loki/boltdb-shipper-cache

server:
  http_listen_port: 3100
  log_level: info

query_scheduler:
  max_outstanding_requests_per_tenant: 2048

querier:
  engine:
    timeout: 3m
  max_concurrent: 20
```

### Promtail 설정

**promtail-config.yml**:

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  # 1. 시스템 로그 수집
  - job_name: syslog
    static_configs:
      - targets:
          - localhost
        labels:
          job: syslog
          __path__: /var/log/syslog

  # 2. Docker 로그 수집
  - job_name: docker
    docker: {}
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        target_label: container_name
      - source_labels: ['__meta_docker_container_log_stream']
        target_label: stream

  # 3. 애플리케이션 로그 수집
  - job_name: application
    static_configs:
      - targets:
          - localhost
        labels:
          job: web-dashboard
          __path__: /var/log/app/*.log

  # 4. Jenkins 로그 수집
  - job_name: jenkins
    static_configs:
      - targets:
          - localhost
        labels:
          job: jenkins
          __path__: /var/log/jenkins/*.log

  # 5. PostgreSQL 로그 수집
  - job_name: postgres
    static_configs:
      - targets:
          - localhost
        labels:
          job: postgres
          __path__: /var/log/postgresql/*.log
```

### 실행

```bash
docker-compose up -d

# 로그 확인
docker-compose logs -f loki
docker-compose logs -f promtail
```

## 기본 동작 확인

### 1단계: Loki 상태 확인

```bash
# Loki API 확인
curl http://localhost:3100/ready

# 메트릭 확인
curl http://localhost:3100/metrics | head -20
```

### 2단계: Grafana에서 Loki 데이터소스 추가

**Configuration** → **Data Sources** → **Add data source**:
- **Type**: Loki
- **URL**: http://loki:3100
- **Save & test**

### 3단계: Grafana에서 로그 검색

**Explore** → **Data Source: Loki**:

#### 간단한 쿼리

```logql
# 1. 모든 로그 (label 없음)
{job="web-dashboard"}

# 2. 에러 로그만 필터링
{job="web-dashboard"} |= "ERROR"

# 3. 특정 메시지 제외
{job="web-dashboard"} != "health check"

# 4. 정규식 필터
{job="web-dashboard"} |~ "ERROR.*database"

# 5. JSON 파싱
{job="web-dashboard"} | json | status="500"

# 6. 로그 통계
{job="web-dashboard"} | json | status_code | stats count() by status_code
```

### 4단계: 로그 분석

```logql
# API 응답 시간 분포
{job="web-dashboard"} | json | line_duration > 1000 | stats count() as slow_requests

# 에러 발생 시간별 추이
{job="web-dashboard"} |= "ERROR" | stats count() by bin(5m)

# 특정 사용자의 활동 로그
{job="web-dashboard"} | json | user_id="12345"
```

## 우리 시스템과 연결해보기

### 모든 서비스 로그 수집

**promtail-config.yml**을 다음과 같이 확장:

```yaml
scrape_configs:
  # web-dashboard
  - job_name: web-dashboard
    static_configs:
      - targets: [localhost]
        labels:
          job: web-dashboard
          app: web-dashboard
          __path__: /var/log/mofl/web-dashboard/*.log

  # worker 서비스
  - job_name: worker
    static_configs:
      - targets: [localhost]
        labels:
          job: worker
          app: worker
          __path__: /var/log/mofl/worker/*.log

  # exsight_dash_daemon
  - job_name: exsight-daemon
    static_configs:
      - targets: [localhost]
        labels:
          job: exsight-daemon
          __path__: /var/log/mofl/exsight/*.log

  # predbox
  - job_name: predbox
    static_configs:
      - targets: [localhost]
        labels:
          job: predbox
          __path__: /var/log/mofl/predbox/*.log

  # Nginx access 로그
  - job_name: nginx-access
    static_configs:
      - targets: [localhost]
        labels:
          job: nginx
          stream: access
          __path__: /var/log/nginx/access.log

  # Nginx error 로그
  - job_name: nginx-error
    static_configs:
      - targets: [localhost]
        labels:
          job: nginx
          stream: error
          __path__: /var/log/nginx/error.log
```

### LogQL 고급 쿼리 (MOFL용)

```logql
# 1. 웹 대시보드 에러율
rate({job="web-dashboard"} |= "ERROR" [5m]) / rate({job="web-dashboard"} [5m])

# 2. API 응답 시간이 느린 요청 (>1초)
{job="web-dashboard"} | json | duration_ms > 1000 | logfmt

# 3. 데이터베이스 연결 오류
{job="web-dashboard"} | json | error_type="ConnectionError"

# 4. Worker 작업 처리 시간
{job="worker"} | json | task_type | avg(duration_ms) by task_type

# 5. exsight_dash_daemon 동기화 오류
{job="exsight-daemon"} | json | sync_status!="success" | stats count() by sync_type

# 6. PredBox 로그 분석
{job="predbox"} | json | log_level | stats count() by log_level

# 7. 모든 에러를 한눈에
{job=~"web-dashboard|worker|exsight-daemon|predbox"} |= "ERROR" | stats count() by job
```

## 자주 쓰는 명령어

```bash
# Loki 상태 확인
curl http://localhost:3100/api/prom/label

# 모든 job 목록
curl http://localhost:3100/api/prom/label/job/values

# Promtail 상태 확인
curl http://localhost:9080/ready

# 로그 API로 직접 쿼리
curl 'http://localhost:3100/api/prom/query?query={job="web-dashboard"}&limit=100'

# 로그 범위 쿼리
curl 'http://localhost:3100/api/prom/query_range?query={job="web-dashboard"}&start=<unix_time>&end=<unix_time>&limit=100'

# Loki 로그 확인
docker logs -f loki

# Promtail 로그 확인
docker logs -f promtail

# Promtail이 수집 중인 파일 확인
docker exec promtail cat /tmp/positions.yaml
```

## 장애 대응

### 1. Promtail이 로그를 수집하지 않음
```
No logs showing in Grafana Explore
```

**확인**:
```bash
# Promtail 상태
docker ps | grep promtail

# 설정 검증
docker exec promtail promtail -verify-config=true -config.file=/etc/promtail/config.yml

# 로그 확인
docker logs promtail | grep -i error

# 파일 권한 확인
ls -la /var/log/app/
```

### 2. Loki 디스크 용량 부족
```bash
# 데이터 크기 확인
du -sh /loki/

# 데이터 정리 (오래된 로그 삭제)
# loki-config.yml에서 retention 시간 단축
```

### 3. Grafana에서 로그 조회 시간 초과
```
Request timeout
```

**해결**:
```promql
# 시간 범위 축소
# Grafana Explore에서 시간 범위 줄이기

# 로그 필터 추가
{job="web-dashboard"} |= "ERROR"

# limit 추가
{job="web-dashboard"} | limit 1000
```

### 4. LogQL 쿼리 오류
```
Query error: parse error
```

**확인**:
```bash
# Loki API로 쿼리 검증
curl 'http://localhost:3100/api/prom/query?query={job="web-dashboard"}'

# 표준 LogQL 문법 확인
# https://grafana.com/docs/loki/latest/logql/
```

### 5. 메모리 부족으로 Loki 종료
```bash
# 메모리 제한 설정
docker-compose.yml에 추가:
# mem_limit: 2g

docker-compose up -d loki
```

[TODO: 엔지니어 확인 필요]
- monitoring 레포의 실제 Loki/Promtail IaC
- 모든 서비스의 로그 경로
- 로그 보관 정책 (retention)
- Loki 고가용성 설정
- S3 객체 스토리지 연동 (선택)
