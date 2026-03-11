# 19. Grafana - 대시보드 및 시각화

## 목적
Grafana는 Prometheus에서 수집한 메트릭 데이터를 시각화하여 대시보드로 표시합니다. 비즈니스 KPI, 시스템 상태, 서비스 성능을 한눈에 모니터링할 수 있습니다.

## 우리 시스템에서의 역할
- **데이터 시각화**: Prometheus의 메트릭을 그래프, 게이지, 테이블로 표시
- **IaC 관리**: monitoring 레포에 대시보드, 알람 규칙, 데이터소스 정의
- **실시간 모니터링**: 시스템 상태, 서비스 성능, 비즈니스 메트릭 확인
- **Alerting**: Prometheus 알람과 연동하여 Teams/OpsGenie로 알림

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
      - prometheus_data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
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
      GF_SERVER_ROOT_URL: http://grafana.mofl.ai
      GF_INSTALL_PLUGINS: grafana-clock-panel,grafana-simple-json-datasource

    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
      - grafana_data:/var/lib/grafana

    depends_on:
      - prometheus

    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    networks:
      - monitoring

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
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

### 디렉토리 구조

```
grafana/
├── provisioning/
│   ├── datasources/
│   │   └── prometheus.yml
│   ├── dashboards/
│   │   ├── dashboard.yml
│   │   └── system-metrics.json
│   └── notifiers/
│       └── teams.yml
```

**grafana/provisioning/datasources/prometheus.yml**:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```

### 실행

```bash
# 디렉토리 생성
mkdir -p grafana/provisioning/{datasources,dashboards,notifiers}

docker-compose up -d

# 로그 확인
docker-compose logs -f grafana
```

## 기본 동작 확인

### 1단계: Grafana 접속

- `http://localhost:3000` 접속
- 기본 로그인: admin / admin123
- 첫 로그인 시 비밀번호 변경 요청

### 2단계: Prometheus 데이터소스 확인

**Configuration** → **Data Sources** → **Prometheus**:
- URL: http://prometheus:9090
- **Save & test** 클릭 (초록색 확인 메시지 표시)

### 3단계: 간단한 대시보드 생성

**+** → **Dashboard** → **Add an empty panel**:

#### Panel 1: CPU 사용률

- **Data Source**: Prometheus
- **Query**: `node_cpu_usage_percent`
- **Panel Title**: "System CPU Usage"
- **Visualization**: Graph (또는 Gauge)
- **Y-axis Label**: "%"

#### Panel 2: 메모리 사용률

- **Query**: `node_memory_usage_percent`
- **Panel Title**: "System Memory Usage"
- **Visualization**: Gauge

#### Panel 3: 디스크 사용률

- **Query**: `node_disk_used_percent{device="/dev/sda1"}`
- **Panel Title**: "Disk Usage"
- **Visualization**: Pie chart

**Dashboard 저장**:
- 오른쪽 상단 **Save** 클릭
- 이름: "System Dashboard"

## 우리 시스템과 연결해보기

### 프로덕션 대시보드 구성

**grafana/provisioning/dashboards/mofl-main.json**:

```json
{
  "dashboard": {
    "title": "MOFL Main Dashboard",
    "panels": [
      {
        "title": "web-dashboard Status",
        "targets": [
          {
            "expr": "up{job=\"web-dashboard\"}"
          }
        ],
        "type": "stat"
      },
      {
        "title": "API Response Time (p95)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, http_request_duration_milliseconds)"
          }
        ],
        "type": "timeseries"
      },
      {
        "title": "Database Connections",
        "targets": [
          {
            "expr": "db_connections_active"
          }
        ],
        "type": "graph"
      },
      {
        "title": "Jenkins Build Success Rate",
        "targets": [
          {
            "expr": "rate(jenkins_builds_success_total[5m]) / rate(jenkins_builds_total[5m])"
          }
        ],
        "type": "gauge"
      }
    ]
  }
}
```

### 자동으로 대시보드 로드하기

**grafana/provisioning/dashboards/dashboard.yml**:

```yaml
apiVersion: 1

providers:
  - name: 'MOFL Dashboards'
    orgId: 1
    folder: 'Production'
    type: file
    disableDeletion: false
    editable: true
    options:
      path: /etc/grafana/provisioning/dashboards
```

### Teams 알림 설정

**grafana/provisioning/notifiers/teams.yml**:

```yaml
notifiers:
  - name: Teams
    type: teams
    uid: teams-notifier
    isDefault: false
    settings:
      url: https://outlook.webhook.office.com/webhookb2/...
    disableResolveMessage: false
```

**Grafana UI에서 수동 설정** (권장):
1. **Alerting** → **Notification channels** → **New channel**
2. **Type**: Microsoft Teams
3. **Webhook URL**: Teams 채널의 webhook URL 입력
4. **Send test**: 테스트 메시지 발송

### 주요 모니터링 메트릭 Panel 예시

```promql
# 1. 서비스 가용성
up{job="web-dashboard"}

# 2. API 응답 시간 (p50, p95, p99)
histogram_quantile(0.5, rate(http_request_duration_seconds_bucket[5m]))
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# 3. 에러율
rate(http_requests_failed_total[5m]) / rate(http_requests_total[5m])

# 4. 데이터베이스 쿼리 시간
histogram_quantile(0.95, rate(db_query_duration_seconds_bucket[5m]))

# 5. 캐시 hit 비율
rate(cache_hits_total[5m]) / (rate(cache_hits_total[5m]) + rate(cache_misses_total[5m]))

# 6. 메모리 누수 감지
rate(memory_bytes[1h])

# 7. 서버 간 네트워크 지연
histogram_quantile(0.95, rate(network_latency_seconds_bucket[5m]))
```

## 자주 쓰는 명령어

```bash
# Grafana 관리자 비밀번호 변경
docker exec grafana grafana-cli admin reset-admin-password newpassword

# 대시보드 내보내기 (API)
curl -H "Authorization: Bearer <TOKEN>" \
  http://localhost:3000/api/dashboards/uid/system-metrics | jq . > dashboard.json

# 대시보드 가져오기 (API)
curl -X POST \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d @dashboard.json \
  http://localhost:3000/api/dashboards/db

# 사용자 목록
curl -H "Authorization: Bearer <TOKEN>" http://localhost:3000/api/users | jq .

# 데이터소스 목록
curl -H "Authorization: Bearer <TOKEN>" http://localhost:3000/api/datasources | jq .

# 알람 규칙 확인
curl -H "Authorization: Bearer <TOKEN>" http://localhost:3000/api/v1/alerts | jq .

# Grafana 로그
docker logs -f grafana

# 플러그인 설치
docker exec grafana grafana-cli plugins install grafana-piechart-panel
```

## 장애 대응

### 1. Grafana가 Prometheus 연결 불가
```
Data source: Prometheus - Bad Gateway
```

**확인**:
```bash
# Prometheus 실행 상태
docker ps | grep prometheus

# 네트워크 연결
docker exec grafana ping prometheus

# URL 확인
curl http://prometheus:9090/-/healthy
```

### 2. 대시보드에 데이터 안 보임
```
Graph: No data
```

**확인**:
```bash
# 1. 메트릭이 존재하는지 확인
curl http://prometheus:9090/api/v1/query?query=node_cpu_usage_percent

# 2. 시간 범위 확인
# Grafana 오른쪽 상단에서 시간 범위 조정

# 3. 쿼리 문법 확인
docker exec prometheus promtool query instant 'node_cpu_usage_percent'
```

### 3. 알림이 Teams로 안 전달됨
```bash
# Notification log 확인
docker logs grafana | grep -i "notification"

# Webhook 테스트
curl -X POST <TEAMS_WEBHOOK_URL> \
  -H "Content-Type: application/json" \
  -d '{"text":"Test message"}'
```

### 4. 성능 저하 (Grafana 느림)
```bash
# 리소스 확인
docker stats grafana

# 패널 수 줄이기
# 대시보드에서 불필요한 패널 삭제

# Prometheus 쿼리 최적화
# 긴 시간 범위의 쿼리는 단축
```

### 5. 대시보드 공유 실패
```bash
# 대시보드 권한 확인
# 설정 → Permissions → Public

# 링크 생성
# Share → Link → Published Link
```

[TODO: 엔지니어 확인 필요]
- monitoring 레포의 Grafana provisioning 파일
- 모든 프로덕션 대시보드 목록
- Teams webhook URL
- LDAP/OIDC 인증 설정
- 대시보드 템플릿 라이브러리 링크
