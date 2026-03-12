# data_warehouse CLAUDE.md

## Purpose
dbt project for Citus (distributed PostgreSQL). SSTS 비즈니스 로직을 SQL로 정의하고 모듈화된 데이터 변환 파이프라인 제공. 새로운 Airflow에서 자동으로 main branch를 pull하여 실행.

## Tech Stack
- **Tool**: dbt (data build tool)
- **Database**: Citus (PostgreSQL distributed)
- **Project Name**: ssts (dbt_project.yml 내 name: 'ssts') ※ delivery 브랜치에서는 'client'로 sanitize됨
- **Language**: SQL + Python macros
- **Package Manager**: Rye (pyproject.toml)
- **Testing**: dbt test
- **Documentation**: dbt docs
- **Deployment**: Git-based (Airflow auto-pulls main)

## Deployment Model
- **단일 배포 방식**: main branch에 push = 배포 완료
- **Consumer**: 새로운 Airflow (자동으로 main branch pull)
- **배포 파이프라인**: Airflow DAGs에서 매일 자동 실행

## Directory Structure
```
.
├── dbt_project.yml              # dbt 프로젝트 설정
├── profiles.yml                 # 데이터베이스 연결 설정 (로컬에만)
├── models/
│   ├── staging/                 # Raw data 정제
│   │   ├── stg_order.sql
│   │   ├── stg_sale.sql
│   │   ├── stg_shop.sql
│   │   ├── stg_warehouse.sql
│   │   ├── stg_prediction.sql
│   │   └── stg_predbox_*.sql
│   ├── intermediate/            # 비즈니스 로직
│   │   ├── int_out_of_stock.sql
│   │   ├── int_overstock.sql
│   │   ├── int_sale_analysis.sql
│   │   ├── int_prediction_processing.sql
│   │   └── ...
│   └── marts/                   # 최종 테이블 (대시보드용)
│       ├── fct_daily_sales.sql
│       ├── fct_performance_kpis.sql
│       ├── dim_products.sql
│       ├── dim_warehouses.sql
│       └── predbox_export.sql
├── macros/
│   ├── utils.sql                # Date helpers, common functions
│   ├── product_filter.sql        # Product filtering logic
│   ├── generate_post_hooks.sql   # Citus distribution setup
│   └── ...
├── delivery/                        # 외부 SI/SM 전달용 복사본
│   └── (sanitized delivery version)
├── tests/                       # dbt tests (YAML)
│   ├── staging/
│   ├── intermediate/
│   └── marts/
├── selectors.yml                # Model selection groups
├── debug/                       # Streamlit visualization tools
│   └── app.py
├── pyproject.toml               # Rye configuration
└── README.md
```

## Models Layer Architecture

### staging/
**목적**: Raw data 정제 및 표준화
- Order, Sale, Shop, Warehouse, Prediction, Predbox dimensions
- Nullable 처리, 타입 변환, 기본값 설정
- 1:1 매핑 (raw table당 1개 stg_* model)

### intermediate/
**목적**: 비즈니스 로직 구현
- `int_out_of_stock`: OOS (품절) 분석
- `int_overstock`: 과다 재고 분석
- `int_sale_analysis`: 판매 분석 (aggregation)
- `int_prediction_processing`: AI 예측 데이터 처리

### marts/
**목적**: 최종 사용 테이블 (대시보드, 리포팅)
- Facts (fct_*): 시계열 데이터
  - `fct_daily_sales`, `fct_performance_kpis`
  - `fct_warehouse_inventory` (미문서화 - 창고 재고)
  - `fct_target_shop_product` (미문서화 - 매장별 제품 목표)
  - `fct_loss` (미문서화 - 손실 분석)
- Dimensions (dim_*): 마스터 데이터
- `predbox_export`: predbox 서비스용 데이터
- **simulation 모델**: dbt_project.yml에서 `+enabled: false` (비활성화 상태)

## Model Selection (selectors.yml)

모든 모델을 실행하는 대신 선택적으로 실행:

```yaml
selectors:
  - name: daily_without_ai
    description: 모델들 (AI 예측 불필요)
    definition: ...

  - name: daily_with_ai
    description: 모델들 (AI 예측 포함)
    definition: ...

  - name: predbox_export
    description: predbox 서비스용 테이블
    definition: ...

  - name: order_stats
    description: Order 통계 테이블
    definition: ...
```

### Airflow Scheduling (exsight_data_pipeline)
| Time | DAG | Selector | Notes |
|------|-----|----------|-------|
| 06:30 | `dbt_without_ai.py` | `daily_without_ai` | AI 예측 전 실행 |
| 08:00 | `dbt_with_ai.py` | `daily_with_ai` | 예측 모델 결과 사용 |

## Custom Macros

### utils.sql
Date helpers, generic utility functions:
```sql
-- Example
SELECT date_add_days(current_date(), 1)
SELECT format_korean_date(created_at)
```

### product_filter.sql
Product filtering by brand (탑텐, 남성복), category:
```sql
-- Applied in models
WHERE {{ product_filter() }}
```

### generate_post_hooks.sql
**Critical for Citus**: Distributed table setup
- Distribution keys 설정
- Replication factor 설정
- Foreign key 관계

```sql
-- 예시 (dbt post-hook)
{{ config(post_hook=generate_post_hooks()) }}
```

## Custom Materialization: incremental_direct

**Purpose**: Citus distributed tables을 위해 temp table 스킵
- Standard `incremental` materialization은 temp table 사용 → Citus와 호환 안됨
- `incremental_direct`: temp table 스킵, direct update/insert

```yaml
# In model config
{{ config(
  materialized='incremental_direct',
  unique_key='id'
) }}
```

## Build & Deploy

### Prerequisites
1. **Citus DB 접근** 필요
2. **dbt 설치**:
   ```bash
   pip install dbt-postgres  # Citus는 PostgreSQL dialect 사용
   ```

3. **Rye 설치** (패키지 관리):
   ```bash
   curl -sSf https://rye.astral.sh/install | bash
   rye sync  # 의존성 설치
   ```

### Local Setup
```bash
# 1. profiles.yml 생성 (홈 디렉토리 ~/.dbt/profiles.yml)
cat > ~/.dbt/profiles.yml << EOF
ssts:
  target: dev
  outputs:
    dev:
      type: postgres
      host: <citus-host>
      user: <user>
      password: <password>
      port: 5432
      dbname: ssts
      schema: <schema>
      threads: 4
EOF
# NOTE: profile name은 dbt_project.yml의 'profile' 값과 일치해야 함 (ssts).
# .env.example 파일 참고: DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD
```

### Development
```bash
# 모든 모델 실행
dbt run

# 특정 모델만
dbt run -s staging.stg_order

# 테스트 실행
dbt test

# 문서 생성 및 서빙
dbt docs generate
dbt docs serve  # http://localhost:8000
```

### Selection Syntax Examples
```bash
# Selector 사용
dbt run --selector daily_without_ai
dbt run --selector daily_with_ai

# 특정 경로
dbt run -s models/marts/

# Tag 기반
dbt run -s tag:daily

# 의존성
dbt run -s +fct_daily_sales   # upstream 포함
dbt run -s fct_daily_sales+   # downstream 포함
```

### Production Deployment (Airflow)

**Airflow DAGs**는 자동으로:
1. data_warehouse repo main branch pull
2. dbt profile 설정 (`dbt_tasks.py`에서)
3. dbt run 실행 (selector 지정)

```python
# exsight_data_pipeline/dags/ssts/transform/dbt_without_ai.py
dbt_run_task = BashOperator(
    task_id='dbt_run',
    bash_command=f'dbt run --selector daily_without_ai'
)
```

## Testing

### dbt Tests
```bash
# 모든 테스트 실행
dbt test

# 특정 모델 테스트만
dbt test -s stg_order

# 실패한 테스트만 재실행
dbt retry
```

### Test Types
- **Generic tests** (YAML): not_null, unique, relationships, accepted_values
- **Singular tests** (SQL files in tests/): 커스텀 SQL 테스트

### Example Test
```yaml
# models/staging/stg_order.yml
version: 2

models:
  - name: stg_order
    columns:
      - name: order_id
        tests:
          - not_null
          - unique
      - name: status
        tests:
          - accepted_values:
              values: ['pending', 'shipped', 'delivered']
```

## Seeds (Static Data)

seeds/ 디렉토리 존재 확인됨 (main 브랜치, 10개 CSV 파일):
- `mofl_product_color.csv` - 제품 컬러 매핑
- `shop_location.csv`, `shop_location_ca.csv` - 매장 위치 정보
- `shop_name_en.csv`, `shop_name_en_ca.csv` - 매장 영문명
- `user_name.csv` - 사용자명 매핑
- `warehouse_name_en.csv`, `warehouse_name_en_ca.csv` - 창고 영문명
- `warehouse_seed.csv`, `warehouse_seed_ca.csv` - 창고 기본 데이터

> **NOTE**: delivery 브랜치에서는 seeds/ 디렉토리가 삭제되어 있음 (외부 전달 시 제거). `_ca` suffix 파일은 Canada 관련 데이터로 추정.

## Monitoring & Debugging

### Streamlit Dashboard (debug/)
```bash
streamlit run debug/app.py
```
- Data quality checks
- Model statistics
- Lineage visualization

### dbt Artifacts
- `target/manifest.json`: 모든 모델/테스트/매크로 메타데이터
- `target/run_results.json`: 실행 결과 (성공/실패/스킵)

### Data Validation Queries
```sql
-- Check model record counts
SELECT table_name, COUNT(*) FROM information_schema.tables
WHERE table_schema = 'ssts'
GROUP BY table_name;
```

## Troubleshooting

### dbt Profile Not Found
```
Error: dbt could not find profiles.yml
```
- ~/.dbt/profiles.yml 파일 존재 확인
- 경로: `/home/<user>/.dbt/profiles.yml`

### Citus Distribution Issues
```
ERROR: relation "table_name" does not have "distributed by" clause
```
- Macro `generate_post_hooks.sql` 확인
- Citus table creation 재실행

### Connection Timeouts
```
could not connect to server
```
- Citus host/port 유효성 확인
- 자격증명 확인
- Firewall: port 5432 열려있는지 확인

### Incremental Model Not Updating
```bash
# Full refresh (전체 재생성)
dbt run --full-refresh -s incremental_model_name
```

### Test Failures
```bash
# 실패한 테스트의 상세 정보
dbt test --debug
dbt test --select stg_order  # 특정 모델만
```

## Performance Tuning

### Citus-specific Optimizations
- Distribution key 최적화 (같은 키로 자주 join하는 테이블)
- Replication factor 설정 (fct_* 테이블 3-5)
- Colocated join 설정

### dbt Configuration
- `threads`: 병렬 실행 수 (cores와 일치)
- `models/` 내 `config` block에서 materialization 선택

## Key Files Reference
- **Project Config**: `dbt_project.yml`
- **Profile (로컬)**: `~/.dbt/profiles.yml`
- **Models**: `models/` (staging → intermediate → marts)
- **Macros**: `macros/` (custom SQL functions)
- **Tests**: `tests/` (data quality)
- **Selectors**: `selectors.yml` (predbox_export, order_stats, daily 등)
- **Delivery**: `delivery/` (외부 전달용 sanitized 복사본)
- **Pipeline Script**: `daily_prediction_pipeline.sh`
- **Debug**: `debug/app.py` (Streamlit)

## Notes
- main branch만 production deploy 대상
- Citus distributed tables이므로 distribution keys 매우 중요
- 매일 06:30 (without_ai) → 08:00 (with_ai) 순서 엄수
- dbt lineage 정기적으로 검토 (docs 사용)
- 대규모 full-refresh는 off-peak hours에 실행 권장
- predbox_export 테이블은 predbox 서비스의 성능 직접 영향
