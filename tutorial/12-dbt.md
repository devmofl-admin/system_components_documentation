# dbt (데이터 빌드 도구) 튜토리얼

## 목적
dbt는 데이터를 정제하고 변환하는 SQL 기반 도구입니다. 원본 데이터를 정리하고, 비즈니스 로직을 적용하여 의사결정에 필요한 분석 테이블을 만듭니다.

## 우리 시스템에서의 역할

### dbt 코드 위치
```
data_warehouse 저장소
└── dbt_project/
    └── ssts/ (프로젝트명)
        ├── models/
        │   ├── staging/       (원본 정제)
        │   ├── intermediate/  (비즈니스 로직)
        │   └── marts/         (최종 테이블)
        ├── macros/
        ├── seeds/
        └── dbt_project.yml
```

### 세 가지 레이어 (Layer)

#### 1️⃣ Staging (원본 정제)
```
역할: 원본 데이터를 정리
예시:
- stg_orders: 주문 데이터 정제
- stg_products: 상품 데이터 정제
- stg_customers: 고객 데이터 정제

특징:
- 컬럼 이름 표준화
- 데이터 타입 변환
- 기본 검증
```

#### 2️⃣ Intermediate (비즈니스 로직)
```
역할: 비즈니스 요구사항 구현
예시:
- int_order_details: 주문 상세 계산
- int_customer_lifetime: 고객 평생가치 계산

특징:
- 조인 및 집계
- 파생 컬럼 생성
- 복잡한 계산
```

#### 3️⃣ Marts (최종 테이블)
```
역할: 대시보드 및 분석용 테이블
예시:
- fct_daily_sales: 일일 매출
- dim_product: 상품 차원표
- mart_shop_performance: 매장 성과

특징:
- 비즈니스 사용자 친화적
- 최종 검증 완료
- 대시보드에서 직접 사용
```

### 주요 Selector (선택자)

#### daily_without_ai (매일 06:30)
```sql
-- AI 예측이 필요 없는 모델만 실행
dbt run --select daily_without_ai
-- 포함: staging, 기본 계산, 기존 dimension
```

#### daily_with_ai (매일 08:00)
```sql
-- AI 예측을 포함한 모델 실행
dbt run --select daily_with_ai
-- 포함: 모든 모델 + 예측 결과 통합
```

#### predbox_export
```sql
-- 예측 서비스용 모델 내보내기
dbt run --select predbox_export
```

#### order_stats
```sql
-- 주문 통계 모델
dbt run --select order_stats
```

### 커스텀 Materialization: incremental_direct

Citus는 분산 데이터베이스이므로 특별한 설정 필요:

```yaml
# dbt_project.yml
materializations:
  incremental_direct:
    description: Citus용 증분 로드
    # 분산 테이블에 행 추가
```

### 핵심 Macro (재사용 함수)

#### 📅 utils.sql - 날짜 헬퍼
```sql
-- 사용 예
{{ get_date_dimension(date_col) }}
{{ get_previous_month_start() }}
```

#### 🛍️ product_filter.sql - 상품 필터
```sql
-- 사용 예
WHERE {{ apply_product_filter() }}
```

#### 🔗 generate_post_hooks.sql - Citus 분산 설정
```sql
-- 테이블을 Citus 분산 테이블로 변환
-- 자동 실행: post-hook
```

### Seeds (고정 데이터)

```
seeds/ 폴더의 CSV 파일들:
- shop_location.csv: 매장 위치 정보
- warehouse_seed.csv: 창고 정보
```

```bash
# Seeds 로드
dbt seed

# 결과: dbt_seeds 스키마에 테이블 생성
```

## 개발 서버에서 띄워보기

### 사전 준비물
```bash
# 1. Python 3.9+ 설치
python --version

# 2. Citus/PostgreSQL 접근 가능
# (별도 서버 또는 Docker)
```

### dbt 설치

```bash
# 1. 가상환경 생성
python -m venv dbt_env
source dbt_env/bin/activate

# 2. dbt 설치 (Postgres 어댑터)
pip install dbt-postgres

# 3. 설치 확인
dbt --version
# Expected: dbt-core==1.x.x, dbt-postgres==1.x.x
```

### profiles.yml 설정

```bash
# 1. 설정 파일 위치 확인
# MacOS/Linux: ~/.dbt/profiles.yml
# Windows: %USERPROFILE%\.dbt\profiles.yml

# 2. 파일 생성 (없으면)
mkdir -p ~/.dbt

# 3. 내용 작성
cat > ~/.dbt/profiles.yml << 'EOF'
ssts:
  target: dev
  outputs:
    dev:
      type: postgres
      host: [CITUS_HOST]  # 예: localhost 또는 ds8.company.com
      user: postgres
      password: [PASSWORD]
      port: 5432
      dbname: ssts
      schema: analytics
      threads: 4
      keepalives_idle: 0

    prod:
      type: postgres
      host: [CITUS_PROD_HOST]
      user: postgres
      password: [PASSWORD]
      port: 5432
      dbname: ssts
      schema: analytics
      threads: 8
      keepalives_idle: 0
EOF

chmod 600 ~/.dbt/profiles.yml
```

### 저장소 클론 및 실행

```bash
# 1. data_warehouse 저장소 클론
git clone <data-warehouse-repo-url>
cd data_warehouse

# 2. dbt_project 폴더로 이동
cd dbt_project/ssts

# 3. dbt 종속성 설치
dbt deps

# 4. Citus 연결 테스트
dbt debug

# 예상 결과:
# All checks passed!
```

## 기본 동작 확인

### 1단계: 데이터베이스 연결 확인

```bash
dbt debug

# 출력 예시
Connection test: [OK]
All checks passed!
```

### 2단계: 간단한 모델 실행

```bash
# staging 모델만 실행
dbt run --select tag:staging

# 한 개 모델만 실행
dbt run --select stg_orders

# 실행 결과 확인
dbt docs generate
# 생성된 target/index.html을 브라우저로 열기
```

### 3단계: 모델 테스트

```bash
# 모든 테스트 실행
dbt test

# 특정 모델 테스트
dbt test --select stg_orders

# 테스트 결과 보기
# 출력: X passed, Y failed

# 자주 나는 테스트 오류 확인
```

### 4단계: 파이프라인 전체 실행

```bash
# 1. daily_without_ai selector로 실행
dbt run --select daily_without_ai

# 2. 각 단계별 시간 확인
# dbt는 자동으로 의존성 해결

# 3. 생성된 테이블 확인
dbt docs serve
# http://localhost:8000 접속
# (모델 구조, 의존성, 문서 확인)
```

## 우리 시스템과 연결해보기

### Airflow에서 dbt 실행

Airflow의 신 인스턴스에서 자동으로 실행:

```python
# Airflow DAG 내부 (참고용)
from cosmos import DbtTaskGroup

dbt_task = DbtTaskGroup(
    group_id='dbt_group',
    project_dir='/path/to/ssts',
    profile_name='ssts',
    dbt_args=['--select', 'daily_without_ai'],
)
```

### Citus 테이블 확인

```bash
# 1. Citus에 접속
psql -h [CITUS_HOST] -U postgres -d ssts

# 2. 생성된 테이블 확인
\dt analytics.*

# 3. 모델 데이터 조회
SELECT * FROM analytics.fct_daily_sales LIMIT 10;

# 4. 분산 테이블 확인
SELECT * FROM citus_tables;
```

### 증분 로드 (Incremental Models)

일부 모델은 매일 새 데이터만 추가:

```sql
-- models/marts/fct_daily_sales.sql
{{
  config(
    materialized='incremental',
    unique_key='order_id',
    on_schema_change='fail',
  )
}}

SELECT ...
WHERE 1=1
{% if execute and execute %}
  AND order_date >= (SELECT max(order_date) FROM {{ this }})
{% endif %}
```

실행:
```bash
# 증분 로드
dbt run --select fct_daily_sales

# 전체 새로고침
dbt run --select fct_daily_sales --full-refresh
```

## 자주 쓰는 명령어

### 실행 관련
```bash
# 모든 모델 실행
dbt run

# 특정 경로의 모델 실행
dbt run --select path:models/staging

# 특정 selector 실행
dbt run --select daily_without_ai

# 특정 모델 및 후속 모델 실행
dbt run --select fct_daily_sales+

# 특정 모델의 선행 모델 실행
dbt run --select +fct_daily_sales

# 변경된 모델만 실행 (CI/CD용)
dbt run --select state:modified+ --state target/ --models state:modified+
```

### 테스트 관련
```bash
# 모든 테스트 실행
dbt test

# 특정 모델 테스트
dbt test --select stg_orders

# 실패한 테스트만 확인
dbt test --select config.severity:error

# 테스트 결과 포맷: JSON (CI/CD용)
dbt test --select stg_orders --output-format json
```

### 데이터 확인
```bash
# 모델 문서 생성 및 제공
dbt docs generate
dbt docs serve
# → http://localhost:8000

# 의존성 그래프 시각화
dbt docs serve

# 특정 모델 쿼리 미리보기
dbt compile --select stg_orders
cat target/compiled/ssts/models/staging/stg_orders.sql
```

### 배포 관련
```bash
# 전체 파이프라인 실행 (프로덕션)
dbt run --select daily_without_ai
dbt test --select daily_without_ai

# 새로운 마크로/메타 적용
dbt run --full-refresh

# Seeds 로드/재로드
dbt seed
dbt seed --select shop_location  # 특정 seed만
dbt seed --drop-existing  # 기존 테이블 삭제 후 재생성
```

### 변수 (Variable) 사용
```bash
# 변수와 함께 실행
dbt run --vars '{"key_date": "2024-03-11"}'

# dbt_project.yml에서 기본값 설정
# 모델 내에서: {{ var('key_date') }}
```

### 프로파일 관리
```bash
# 다른 프로필로 실행 (prod 설정)
dbt run --profiles-dir ~/.dbt --target prod

# 프로파일 검증
dbt debug --profiles-dir ~/.dbt
```

## 장애 대응

### 문제 1: "Profile 'ssts' not found"

```
오류 메시지:
dbt could not find a profile named 'ssts'
```

**해결**
```bash
# 1. profiles.yml 위치 확인
ls -la ~/.dbt/profiles.yml

# 2. 파일이 없으면 위의 "profiles.yml 설정" 참조

# 3. 문법 확인 (YAML)
cat ~/.dbt/profiles.yml

# 4. dbt 재초기화
dbt debug
```

### 문제 2: "Connection refused"

```
오류 메시지:
could not connect to server: Connection refused
```

**해결**
```bash
# 1. Citus 서버 상태 확인
ping [CITUS_HOST]

# 2. 포트 확인
nc -zv [CITUS_HOST] 5432

# 3. 인증 정보 확인
psql -h [CITUS_HOST] -U postgres -d ssts

# 4. profiles.yml의 host, port, user, password 재확인
```

### 문제 3: 모델 실행 오류 - "Column does not exist"

```
오류:
column "column_name" does not exist
```

**진단**
```bash
# 1. 해당 모델이 의존하는 상위 모델 확인
dbt compile --select [model_name]
cat target/compiled/ssts/models/[path]/[model_name].sql

# 2. 상위 모델 데이터 확인
dbt run --select +[model_name]

# 3. 컬럼명 확인 (Citus에서)
psql -c "SELECT * FROM [upstream_model] LIMIT 0;"
```

### 문제 4: "Table already exists"

```
오류:
Error creating table analytics.my_table: Table already exists
```

**해결**
```bash
# 1. 기존 테이블 삭제 (주의!)
dbt run --full-refresh --select [model_name]

# 2. Citus에서 직접 삭제 (주의!)
psql -c "DROP TABLE IF EXISTS analytics.my_table;"

# 3. 재실행
dbt run --select [model_name]
```

### 문제 5: 증분 모델이 매번 전체 로드됨

```sql
-- models/marts/fct_daily_sales.sql
{{
  config(
    materialized='incremental',
    unique_key=['order_id', 'date'],  # 중요!
  )
}}
```

**진단**
```bash
# 1. unique_key 설정 확인
# dbt_project.yml 또는 model 설정

# 2. 테이블 상태 확인
dbt compile --select fct_daily_sales
cat target/compiled/ssts/models/marts/fct_daily_sales.sql

# 3. is_incremental() 함수 사용 확인
# {% if is_incremental() %} ... {% endif %}

# 4. 재실행
dbt run --select fct_daily_sales
```

### 문제 6: Citus 분산 설정 오류

```
오류:
ERROR: cannot create table on a non-distributed node
```

**해결**
```bash
# 1. generate_post_hooks.sql 확인
# Citus SELECT ... DISTRIBUTE BY

# 2. 테이블 복제 방법 확인
dbt run --select [model_name]

# 3. Citus에서 직접 분산 설정
psql << 'EOF'
SELECT * from create_distributed_table('analytics.my_table', 'shop_id');
EOF

# 4. dbt 실행 시 --defer로 기존 테이블 사용
dbt run --defer --select [model_name]
```

### 문제 7: Seeds 로드 실패

```
오류:
error loading csv seed: shop_location.csv
```

**해결**
```bash
# 1. CSV 파일 위치 확인
find . -name "shop_location.csv"
# 예상: seeds/shop_location.csv

# 2. CSV 형식 확인
head -5 seeds/shop_location.csv

# 3. 기존 테이블 삭제 후 재로드
dbt seed --drop-existing

# 4. 특정 seed만 로드
dbt seed --select shop_location
```

### 모니터링 및 최적화

```bash
# 1. 실행 시간 프로파일링
dbt run --debug
# target/dbt.log에서 각 모델 실행 시간 확인

# 2. 느린 모델 찾기
dbt run --select [slow_model] --debug

# 3. SQL 최적화
dbt compile --select [model_name]
cat target/compiled/ssts/models/[path]/[model_name].sql
# EXPLAIN 분석으로 인덱스 추천 확인
```

---

**[TODO: 엔지니어 확인 필요]**
- Citus 호스트명, 포트, 데이터베이스 정보
- 각 selector (daily_without_ai, daily_with_ai)의 정확한 정의
- Citus incremental_direct materialization 구현 방식
- Seeds 파일의 업데이트 빈도 및 검증 방법
