# Meltano 데이터 통합 튜토리얼

## 목적
Meltano는 고객사의 데이터를 자동으로 추출(Extract)하여 우리의 데이터베이스에 적재(Load)하는 도구입니다. MOFL에서는 고객사의 변하는 데이터와 변하지 않는 기준정보를 자동으로 수집합니다.

## 우리 시스템에서의 역할

### 데이터 흐름
```
고객사 API/데이터베이스
        ↓
    Meltano
   (Extract)
        ↓
데이터 정제 & 검증
        ↓
    Citus DB
   (raw 스키마)
        ↓
  dbt로 변환
```

### Meltano가 관리하는 파이프라인

#### 동적 데이터 (자주 변함)
```yaml
sync_dynamic_data_citus
  - 대상: Citus raw 스키마
  - 시간: 매일 06:00 (Airflow에서 트리거)
  - 예시:
    - 주문 데이터
    - 재고 현황
    - 고객 방문 기록
```

#### 정적 데이터 (거의 안 변함)
```yaml
sync_static_data_citus
  - 대상: Citus raw 스키마
  - 시간: 매일 00:00 (자정, Airflow에서 트리거)
  - 예시:
    - 상품 마스터
    - 매장 정보
    - 카테고리 정보
```

### Meltano 프로젝트 구조

```
meltano_project/
├── meltano.yml          (설정 파일)
├── extract/
│   ├── tap_api_source   (고객사 API 설정)
│   ├── tap_mariadb      (MariaDB 설정)
│   └── ...
├── load/
│   └── target_citus     (Citus 로더 설정)
└── plugins/
    └── mappers/         (데이터 변환 규칙)
```

### 핵심 개념: Extractor (추출기)

```yaml
# Extractor: 데이터 출처 정의
# 예: API에서 데이터 가져오기

tap_api_source:
  variant: meltano
  pip_url: git+https://github.com/[company]/tap-api-source
  config:
    api_key: ${API_KEY}
    base_url: https://api.customer.com
    streams:
      - orders
      - products
      - customers
```

### 핵심 개념: Loader (적재기)

```yaml
# Loader: 데이터 목적지 정의
# 예: Citus 데이터베이스에 저장

target_citus:
  variant: postgres
  pip_url: pipelinewise-target-postgres
  config:
    host: [CITUS_HOST]
    port: 5432
    database: ssts
    username: postgres
    password: ${CITUS_PASSWORD}
    schema: raw
```

## 개발 서버에서 띄워보기

### 사전 준비물
```bash
# 필수
- Python 3.9+
- Citus/PostgreSQL 접근
- (선택) 고객사 API 테스트 계정

# 확인
python --version
pip --version
```

### Meltano 설치

```bash
# 1. 가상환경 생성
python -m venv meltano_env
source meltano_env/bin/activate

# 2. Meltano 설치
pip install meltano

# 3. 버전 확인
meltano --version
# Expected: meltano, version X.Y.Z
```

### Meltano 프로젝트 초기화

```bash
# 방법 1: 새 프로젝트 생성
meltano create my_project
cd my_project

# 또는 방법 2: 기존 저장소 클론
git clone <meltano-project-repo>
cd meltano_project
```

### 기본 설정

```bash
# meltano.yml 확인
cat meltano.yml

# Extractor 추가 (API 예시)
meltano add extractor tap-api-source \
  --variant meltano \
  --pip-url git+https://github.com/[company]/tap-api-source

# Loader 추가 (Citus)
meltano add loader target-postgres \
  --variant meltano \
  --pip-url pipelinewise-target-postgres
```

## 기본 동작 확인

### 1단계: Extractor 설정 검증

```bash
# 1. Extractor 목록 확인
meltano extractor list

# 2. 특정 Extractor 테스트
meltano invoke tap-api-source --help

# 3. 고객사 API 연결 테스트
meltano invoke tap-api-source \
  --stream=orders \
  | head -10
```

### 2단계: Loader 설정 검증

```bash
# 1. Loader 목록 확인
meltano loader list

# 2. Citus 연결 테스트
meltano invoke target-postgres --help

# 3. 시험 데이터 적재
echo '{"user_id":1,"name":"Test"}' | \
  meltano invoke target-postgres \
  --schema=public \
  --table=test_table
```

### 3단계: 간단한 파이프라인 실행

```bash
# 파이프라인 구조
# Extractor | Loader

# 1. API에서 데이터 추출해서 Citus에 저장
meltano run \
  tap-api-source \
  target-postgres

# 2. 결과 확인
meltano state list

# 3. 더 자세한 로그
meltano run \
  tap-api-source target-postgres \
  --verbose
```

### 4단계: Citus에서 데이터 확인

```bash
# Citus 접속
psql -h [CITUS_HOST] -U postgres -d ssts

# 로드된 테이블 확인
\dt raw.*

# 데이터 조회
SELECT COUNT(*) FROM raw.orders;
SELECT * FROM raw.products LIMIT 5;
```

## 우리 시스템과 연결해보기

### Airflow에서 Meltano 파이프라인 실행

신 Airflow에서 자동으로 트리거:

```python
# Airflow DAG 내부 (참고용)
from airflow.operators.bash import BashOperator

sync_dynamic_task = BashOperator(
    task_id='sync_dynamic_data',
    bash_command="""
        cd /path/to/meltano_project
        meltano run \
          tap-api-source target-postgres \
          --state-id=dynamic_sync
    """,
)

sync_static_task = BashOperator(
    task_id='sync_static_data',
    bash_command="""
        cd /path/to/meltano_project
        meltano run \
          tap-api-source target-postgres \
          --state-id=static_sync
    """,
)
```

### State 관리 (증분 동기화)

Meltano는 마지막 실행을 기억하여 변경된 데이터만 로드:

```bash
# 1. State 초기화
meltano state set tap-api-source \
  last_sync "2024-01-01T00:00:00Z"

# 2. 증분 동기화 (변경된 것만)
meltano run \
  tap-api-source target-postgres

# 3. State 확인
meltano state get tap-api-source

# 4. Full refresh (전체 재로드)
meltano run \
  tap-api-source target-postgres \
  --state-id=full_refresh
```

### 데이터 매핑 및 변환

Meltano의 Mapper를 사용한 간단한 변환:

```yaml
# meltano.yml
mappers:
  - name: clean-data
    variant: default
    config:
      stream_maps:
        orders:
          key_properties: ["order_id"]
          replication_key: "updated_at"
          transformations:
            - type: rename
              from: OrderID
              to: order_id
            - type: mask
              field: customer_email
```

실행:
```bash
meltano run \
  tap-api-source \
  clean-data \
  target-postgres
```

## 자주 쓰는 명령어

### Extractor 명령
```bash
# 설치된 Extractor 목록
meltano extractor list

# Extractor 추가
meltano add extractor tap-mariadb

# Extractor 설정 확인
meltano config tap-mariadb list

# Extractor 설정 변경
meltano config tap-mariadb set host localhost
meltano config tap-mariadb set port 3306

# Extractor 제거
meltano remove extractor tap-mariadb
```

### Loader 명령
```bash
# 설치된 Loader 목록
meltano loader list

# Loader 추가
meltano add loader target-citus

# Loader 설정 확인
meltano config target-citus list

# Loader 설정 변경
meltano config target-citus set host citus.company.com

# Loader 제거
meltano remove loader target-citus
```

### 파이프라인 실행
```bash
# 기본 실행
meltano run tap-source target-dest

# 더 자세한 로그
meltano run tap-source target-dest --verbose

# 특정 stream만 실행
meltano run tap-source target-dest --select='stream_name'

# 파이프라인 드라이 런 (실제 로드 안 함)
meltano run tap-source target-dest --dry-run

# State ID 지정 (다른 설정으로 실행)
meltano run tap-source target-dest --state-id=dynamic_sync
```

### State 관리
```bash
# State 목록
meltano state list

# 특정 State 확인
meltano state get tap-source

# State 설정
meltano state set tap-source last_sync "2024-03-11T06:00:00Z"

# State 초기화 (전체 재로드)
meltano state delete tap-source
```

### 데이터 확인
```bash
# 추출된 데이터 미리보기 (stdout으로)
meltano invoke tap-source --stream=orders | head -50

# 파이프라인 실행 로그
tail -f logs/meltano.log

# 데이터베이스에서 직접 조회
psql -h [CITUS_HOST] -c "SELECT * FROM raw.orders LIMIT 10;"
```

### 프로젝트 관리
```bash
# 프로젝트 초기화
meltano init my_project

# 의존성 설치
meltano install

# 프로젝트 정보
meltano describe

# 프로젝트 재초기화 (주의!)
meltano update
```

## 장애 대응

### 문제 1: "Could not find extractor 'tap-source'"

```
오류:
Error: Could not find extractor 'tap-source'
```

**해결**
```bash
# 1. Extractor 설치되었는지 확인
meltano extractor list

# 2. 설치되지 않았으면 추가
meltano add extractor tap-source

# 3. 의존성 재설치
meltano install extractor tap-source
```

### 문제 2: "Connection refused (고객사 API)"

```
오류:
Error: Connection refused
requests.exceptions.ConnectionError: ...
```

**해결**
```bash
# 1. API 호스트 확인
meltano config tap-api-source get host

# 2. 네트워크 연결 확인
ping [API_HOST]

# 3. API 인증정보 확인
meltano config tap-api-source get api_key

# 4. API 상태 확인 (고객사 문의)
curl https://[API_HOST]/health

# 5. 타임아웃 증가 (느린 API)
meltano config tap-api-source set request_timeout 60
```

### 문제 3: "Loader: Connection refused (Citus)"

```
오류:
psycopg2.OperationalError: could not connect to server
```

**해결**
```bash
# 1. Citus 서버 상태 확인
ping [CITUS_HOST]

# 2. 포트 확인
nc -zv [CITUS_HOST] 5432

# 3. 로더 설정 확인
meltano config target-postgres list

# 4. 개별 연결 테스트
psql -h [CITUS_HOST] -U postgres -d ssts

# 5. 비밀번호 환경변수 확인
echo $CITUS_PASSWORD
# 또는 ~/.pgpass 파일 확인
```

### 문제 4: "Stream not found"

```
오류:
Error: stream 'orders' not found in tap
```

**해결**
```bash
# 1. 사용 가능한 stream 목록 확인
meltano invoke tap-source --discover | jq '.streams[].name'

# 2. meltano.yml에 stream 설정 추가
meltano config tap-source set streams '["orders", "products"]'

# 3. 설정 확인
meltano config tap-source list

# 4. 재실행
meltano run tap-source target-postgres
```

### 문제 5: 데이터가 적재되지 않음

```
실행은 성공했는데 Citus에 데이터가 없음
```

**진단**
```bash
# 1. 파이프라인 상세 로그 확인
meltano run tap-source target-postgres --verbose

# 2. 로그 파일 확인
tail -100 logs/meltano.log

# 3. 추출된 레코드 수 확인
meltano invoke tap-source --stream=orders | wc -l

# 4. Citus에서 테이블 생성 확인
psql -c "\dt raw.orders;"

# 5. 테이블 내용 확인
psql -c "SELECT COUNT(*) FROM raw.orders;"

# 6. 스키마 확인
psql -c "\d raw.orders;"
```

### 문제 6: State 문제 (중복 데이터 또는 누락)

```
증분 동기화가 제대로 작동하지 않음
```

**해결**
```bash
# 1. 현재 state 확인
meltano state get tap-source

# 2. state 초기화 (모든 데이터 재로드)
meltano state delete tap-source

# 3. 수동 state 설정
meltano state set tap-source \
  last_sync "2024-03-11T00:00:00Z"

# 4. 다시 실행
meltano run tap-source target-postgres

# 5. 중복 데이터 정리 (필요시)
psql << 'EOF'
DELETE FROM raw.orders
WHERE updated_at < '2024-03-10T00:00:00Z';
EOF
```

### 문제 7: 느린 동기화

```
파이프라인이 매우 오래 걸림
```

**최적화**
```bash
# 1. 병렬 처리 설정
meltano config target-postgres set batch_size 10000

# 2. 선택적 동기화 (특정 stream만)
meltano run \
  tap-source \
  target-postgres \
  --select='critical_stream'

# 3. 시간 범위 제한
meltano config tap-source set \
  replication_key updated_at \
  start_date "2024-03-01T00:00:00Z"

# 4. 네트워크 압축
meltano config tap-source set \
  compression gzip

# 5. 로그 레벨 낮춤 (오버헤드 감소)
meltano run tap-source target-postgres \
  --log-level=warning
```

### 문제 8: 데이터 타입 오류

```
오류:
ERROR: column "price" is of type integer but expression is of type text
```

**해결**
```bash
# 1. meltano.yml에서 mapper 설정
mappers:
  - name: fix-types
    config:
      stream_maps:
        products:
          transformations:
            - type: cast
              field: price
              to: numeric

# 2. 또는 Citus에서 type casting
psql << 'EOF'
ALTER TABLE raw.products
ALTER COLUMN price TYPE numeric USING price::numeric;
EOF

# 3. 재실행
meltano run tap-source target-postgres
```

### 모니터링

```bash
# 실시간 파이프라인 모니터링
watch -n 5 'meltano state list'

# 최근 실행 이력
tail -50 logs/meltano.log

# Citus의 raw 스키마 데이터량
psql << 'EOF'
SELECT table_name, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename))
FROM pg_tables
WHERE schemaname='raw'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
EOF
```

---

**[TODO: 엔지니어 확인 필요]**
- Meltano 프로젝트 저장소 위치 및 URL
- 각 Extractor 설정 (API 엔드포인트, 인증 방식)
- Citus Loader 설정 상세 (호스트, 포트, 스키마)
- sync_dynamic_data vs sync_static_data의 정확한 stream 목록
- State ID 사용 규칙 및 관리 방식
- 증분 동기화 시 replication_key 필드명
