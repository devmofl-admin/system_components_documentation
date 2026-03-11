# Apache Airflow 튜토리얼

## 목적
Apache Airflow는 복잡한 데이터 파이프라인을 자동으로 실행하고 관리하는 업무 자동화 시스템입니다. MOFL에서는 매일 정해진 시간에 데이터를 수집하고 변환하는 모든 작업을 Airflow가 조정합니다.

## 우리 시스템에서의 역할

### 두 가지 Airflow 인스턴스
1. **구 Airflow** (Legacy)
   - master branch 기반
   - MongoDB 파이프라인 관리
   - Jenkins로 배포

2. **신 Airflow** (New - 현재 사용 중)
   - ds8 서버에서 운영
   - Citus 데이터베이스 + Meltano + dbt 연동
   - Docker Compose로 관리
   - 자동 배포: git pull로 DAG 자동 마운트

### 신 Airflow의 주요 DAG들

#### 📥 데이터 수집 (Ingestion)
- **sync_dynamic_data_citus** (매일 06:00)
  - 고객사의 변하는 데이터 동기화
- **sync_static_data_citus** (매일 00:00)
  - 고객사의 변하지 않는 기준정보 동기화
- **sync_mariadb_incremental** (30분마다)
  - MariaDB에서 증분 데이터 수집
- **sync_mariadb_data** (매일 09:00)
  - MariaDB 전체 데이터 재수집
- **sync_dashboard_data**
  - 대시보드용 데이터 동기화

#### 🔄 데이터 변환 (Transform)
- **dbt_without_ai** (매일 06:30)
  - AI 예측이 필요 없는 모델 실행
- **dbt_with_ai** (매일 08:00)
  - AI 예측을 포함한 모델 실행
- **sync_active_shops_man** (매일 12:50)
  - 활성 매장 정보 동기화
- **predbox_distribution** (매일 12:55)
  - 예측 결과 배포

#### 📤 데이터 제공 (Serving)
- **serve_performance** (월요일 09:00)
  - 성능 지표 제공
- **performance_daily** (매일 22:00)
  - 일일 성능 리포트 생성

### 작업 흐름도
```
06:00 sync_dynamic_data_citus 완료
  ↓ (Asset dependency)
06:30 dbt_without_ai 시작
08:00 dbt_with_ai 시작
12:50 sync_active_shops_man
12:55 predbox_distribution
22:00 performance_daily
```

## 개발 서버에서 띄워보기

### 사전 준비물
```bash
# 필수 설치
- Docker & Docker Compose
- Git
- Python 3.9+
```

### 신 Airflow Docker Compose 실행

```bash
# 1. 신 Airflow 저장소 클론
cd /workspace
git clone <신-airflow-repo-url> airflow-new

# 2. 디렉토리 이동
cd airflow-new

# 3. Docker Compose로 실행
docker-compose up -d

# 4. 서비스 확인
docker-compose ps
```

### 예상 출력
```
NAME                    STATUS
airflow-webserver       Up (port 8080)
airflow-scheduler       Up
airflow-worker          Up
postgres                Up (포트 5432)
redis                   Up (포트 6379)
```

### 웹 UI 접속
- URL: http://localhost:8080
- 기본 사용자: admin / airflow

## 기본 동작 확인

### 1단계: 웹 UI에서 DAG 목록 확인
```
DAGs 섹션에서 다음을 찾을 수 있어야 합니다:
✓ sync_dynamic_data_citus
✓ dbt_without_ai
✓ dbt_with_ai
✓ sync_active_shops_man
✓ performance_daily
```

### 2단계: 간단한 테스트 DAG 만들기
```bash
# 신 Airflow dags 폴더에 새 파일 생성
cat > dags/ssts/test_dag.py << 'EOF'
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator

def hello_world():
    print("Hello from MOFL!")

default_args = {
    'owner': 'airflow',
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

with DAG(
    'test_hello_world',
    default_args=default_args,
    description='첫 번째 테스트 DAG',
    schedule_interval='0 * * * *',  # 매 시간
    start_date=datetime(2024, 1, 1),
    catchup=False,
) as dag:
    task_hello = PythonOperator(
        task_id='print_hello',
        python_callable=hello_world,
    )
EOF

# 파일이 인식되려면 약 30초 대기
sleep 30

# 웹 UI에서 'test_hello_world' DAG 검색
```

### 3단계: DAG 트리거
```
웹 UI에서:
1. test_hello_world 클릭
2. 우측 상단 "Trigger DAG" 클릭
3. "Trigger" 버튼 클릭

또는 CLI에서:
docker-compose exec webserver airflow dags trigger test_hello_world
```

### 4단계: 실행 결과 확인
```
웹 UI - Graph 탭에서:
- 초록색: 성공
- 빨간색: 실패
- 파란색: 실행 중

로그 보기: task 클릭 → Logs 탭
```

## 우리 시스템과 연결해보기

### Citus 데이터베이스 연결 설정
```bash
# 신 Airflow의 connection 확인
# 웹 UI: Admin → Connections

필수 connections:
✓ citus_db: Postgres 연결 (Citus)
✓ mariadb: MariaDB 연결
✓ api_connection: 고객사 API (Meltano용)
```

### dbt 실행 확인
```bash
# 신 Airflow에서 dbt_without_ai DAG 실행
# 웹 UI: dbt_without_ai → Trigger DAG

실행 단계:
1. dbt_run_without_ai task 실행
   ↓
2. Citus에 모델 생성
   ↓
3. dbt_test_without_ai 테스트 실행
```

### Celery Worker 상태 확인
```bash
# Worker가 얼마나 바쁜지 확인
docker-compose exec scheduler airflow celery worker list

# Worker 로그 보기
docker-compose logs -f worker
```

## 자주 쓰는 명령어

### Docker Compose 기본 명령
```bash
# 전체 서비스 시작
docker-compose up -d

# 전체 서비스 중지
docker-compose down

# 특정 서비스 재시작
docker-compose restart scheduler

# 로그 확인
docker-compose logs -f webserver
docker-compose logs -f scheduler

# 새 코드 반영 (DAG 변경 후)
docker-compose exec scheduler airflow dags reparse
```

### Airflow CLI 명령
```bash
# DAG 목록 조회
docker-compose exec scheduler airflow dags list

# DAG 정보 확인
docker-compose exec scheduler airflow dags show sync_dynamic_data_citus

# DAG 수동 실행
docker-compose exec scheduler airflow dags trigger sync_dynamic_data_citus --exec-date 2024-03-11

# Task 실행
docker-compose exec scheduler airflow tasks run <dag_id> <task_id> <date>

# 변수 설정
docker-compose exec webserver airflow variables set my_var "my_value"

# 변수 조회
docker-compose exec webserver airflow variables get my_var
```

### DAG 배포 (신 Airflow)
```bash
# ds8 서버에 접속
ssh user@ds8

# 저장소 업데이트
cd /path/to/airflow-new
git pull origin main

# Docker Compose는 자동으로 DAGs 볼륨 재인식
# (보통 30초 이내)
```

### 로그 확인
```bash
# 웹 UI에서 task 클릭 → Logs 탭

또는 CLI에서:
docker-compose exec scheduler airflow tasks logs \
  sync_dynamic_data_citus \
  sync_data \
  2024-03-11
```

## 장애 대응

### 문제 1: DAG가 웹 UI에 나타나지 않음

**원인**: DAG 파일 구문 오류 또는 인식 지연

**해결**
```bash
# DAG 구문 검사
python dags/ssts/test_dag.py

# DAG parser 재시작
docker-compose exec scheduler airflow dags reparse

# 30초 대기 후 웹 UI 새로고침
```

### 문제 2: Task 실행 중 오류 발생

**로그 확인**
```bash
# 웹 UI: DAG → Graph → 빨간 Task 클릭 → Logs

또는
docker-compose logs -f worker
```

**자주 나는 오류**
- `Connection '<conn_id>' does not exist`
  → Admin → Connections에서 확인
- `ModuleNotFoundError`
  → Dockerfile에 패키지 추가 후 이미지 재빌드
- `Task timeout`
  → DAG의 execution_timeout 증가

### 문제 3: Worker가 task를 실행하지 않음

```bash
# Worker 상태 확인
docker-compose exec scheduler airflow celery worker list

# Worker 재시작
docker-compose restart worker

# Redis 상태 확인 (task queue)
docker-compose exec redis redis-cli ping
# 응답: PONG
```

### 문제 4: 데이터베이스 연결 실패

```bash
# Citus 연결 테스트
docker-compose exec scheduler \
  python -c "
import psycopg2
conn = psycopg2.connect(
    host='citus_server',
    port=5432,
    database='ssts',
    user='postgres',
    password='password'
)
print('연결 성공')
"

# 또는 web UI에서:
# Admin → Connections → citus_db → Test 버튼
```

### 문제 5: DAG이 예정된 시간에 실행되지 않음

```bash
# Scheduler 상태 확인
docker-compose logs -f scheduler | grep "DAG processing"

# Schedule 다시 확인
docker-compose exec scheduler airflow dags list-runs -d sync_dynamic_data_citus

# Scheduler 재시작
docker-compose restart scheduler
```

### 모니터링 팁
```bash
# 실시간 모니터링 대시보드
docker-compose logs -f scheduler worker webserver

# 과거 실행 이력 조회
docker-compose exec scheduler airflow dags list-runs \
  -d sync_dynamic_data_citus \
  --state success
```

---

**[TODO: 엔지니어 확인 필요]**
- 신 Airflow 저장소 정확한 URL
- ds8 서버 접근 권한 설정
- Citus 연결 정보 (호스트, 포트, 인증)
- 각 DAG의 정확한 schedule interval 및 시간대 (UTC vs 로컬)
