# Citus PostgreSQL 튜토리얼

## 목적
Citus는 PostgreSQL의 분산 확장판으로, MOFL 시스템의 **핵심 데이터베이스**입니다. 이 튜토리얼에서는 Citus를 직접 띄워보고, 분산 테이블(distributed table) 개념을 이해하며, 기본 SQL 작업을 경험하게 됩니다.

---

## 우리 시스템에서의 역할

### 주요 역할
- **신규 시스템의 메인 데이터 저장소**: MongoDB에서 점진적으로 이전 중
- **분산 데이터 처리**: 대규모 데이터를 여러 노드(shard)에 분산 저장
- **고성능 조회**: 수십억 건의 데이터도 빠르게 쿼리 가능

### 주요 사용처
- **Web Dashboard**: `koa-typeorm`과 `koa-knex`로 결품해소모드, 출고통계 조회
- **Data Warehouse**: `dbt`로 데이터 변환/적재
- **Predbox**: 머신러닝 모델이 Citus 데이터만 읽음
- **Exsight Dashboard**: 실시간 대시보드 데이터 소스

### 데이터 흐름
```
고객사(신성통상) MariaDB → Citus 동기화 → dbt 변환/적재
                    ↓
            Web Dashboard 조회 & 분석
                    ↓
           Predbox 머신러닝 모델 학습
```

### HA(High Availability) 구성
- **Patroni**: PostgreSQL 클러스터 관리 및 자동 장애조치(auto-failover)
- **etcd**: 분산 설정 저장소
- **Replica Set**: 마스터-레플리카 구성으로 높은 가용성 보장

---

## 개발 서버에서 띄워보기

### 1. Docker Compose로 Citus 띄우기

`docker-compose.yml` 예제:

```yaml
version: '3.8'

services:
  citus_master:
    image: citusdata/citus:12.0
    container_name: mofl-citus-master
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
      POSTGRES_DB: mofl_data
    ports:
      - "5432:5432"
    volumes:
      - citus_master_data:/var/lib/postgresql/data
      - ./init-citus.sql:/docker-entrypoint-initdb.d/init-citus.sql
    networks:
      - mofl-network

  # [TODO: 엔지니어 확인 필요] Worker node 추가 설정
  # citus_worker_1:
  #   image: citusdata/citus:12.0
  #   container_name: mofl-citus-worker-1
  #   environment:
  #     POSTGRES_USER: postgres
  #     POSTGRES_PASSWORD: postgres123
  #     POSTGRES_DB: mofl_data
  #   ports:
  #     - "5433:5432"
  #   volumes:
  #     - citus_worker_1_data:/var/lib/postgresql/data

volumes:
  citus_master_data:

networks:
  mofl-network:
    driver: bridge
```

### 2. 초기화 스크립트 (init-citus.sql)

```sql
-- Citus 확장 설치
CREATE EXTENSION IF NOT EXISTS citus;

-- [TODO: 개발 환경] Worker node 추가 (실제 다중 노드 테스트 시)
-- SELECT * from citus_add_node('citus_worker_1', 5432);
```

### 3. Citus 시작하기

```bash
# Docker Compose로 시작
docker-compose up -d

# 상태 확인
docker-compose ps

# Citus 노드 상태 확인
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT * FROM citus_nodes;"
```

---

## 기본 동작 확인

### 1. psql로 접속

```bash
# psql(PostgreSQL 클라이언트)로 접속
docker exec -it mofl-citus-master psql -U postgres -d mofl_data
```

### 2. 기본 테이블 생성 및 데이터 삽입

```sql
-- 일반 테이블 생성 (Reference Table)
CREATE TABLE stores (
  store_id SERIAL PRIMARY KEY,
  store_name VARCHAR(100),
  region VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);

-- 참조 데이터 삽입
INSERT INTO stores (store_name, region) VALUES
  ('강남점', '서울'),
  ('명동점', '서울'),
  ('부산점', '부산'),
  ('대구점', '대구');

-- 조회
SELECT * FROM stores;
```

### 3. 분산 테이블(Distributed Table) 생성

```sql
-- 분산 테이블 생성: store_id를 배분 키(distribution key)로 사용
CREATE TABLE sales (
  sale_id BIGSERIAL,
  store_id INT,
  amount NUMERIC,
  sale_date DATE,
  created_at TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (sale_id, store_id)
);

-- Citus 분산 테이블로 설정
-- store_id 기준으로 여러 노드에 분산 저장
SELECT create_distributed_table('sales', 'store_id');

-- 데이터 삽입 (실제로는 여러 노드에 분산됨)
INSERT INTO sales (store_id, amount, sale_date) VALUES
  (1, 1500000, '2026-03-01'),
  (2, 2000000, '2026-03-01'),
  (1, 1200000, '2026-03-02'),
  (3, 800000, '2026-03-02'),
  (2, 1800000, '2026-03-03');

-- 분산 테이블 조회
SELECT * FROM sales;
```

### 4. Reference Table(참조 테이블) vs Distributed Table 이해

```sql
-- Reference Table: 모든 노드에 복제됨 (작은 데이터)
CREATE TABLE categories (
  category_id INT PRIMARY KEY,
  category_name VARCHAR(100)
);

SELECT create_reference_table('categories');

INSERT INTO categories VALUES
  (1, '식품'),
  (2, '의류'),
  (3, '전자제품');

-- Distributed Table: store_id 기준으로 분산 저장 (큰 데이터)
-- Reference Table과 조인 시 빠른 성능 제공
SELECT s.store_id, s.amount, c.category_name
FROM sales s
JOIN categories c ON s.store_id = c.category_id
ORDER BY s.sale_date;
```

### 5. 기본 CRUD 작업

```sql
-- CREATE: 데이터 삽입
INSERT INTO sales (store_id, amount, sale_date) VALUES (1, 2500000, '2026-03-04');

-- READ: 조회
SELECT * FROM sales WHERE store_id = 1;

-- READ: 집계 쿼리
SELECT store_id, COUNT(*) as sales_count, SUM(amount) as total_amount
FROM sales
GROUP BY store_id
ORDER BY total_amount DESC;

-- UPDATE: 데이터 수정
UPDATE sales SET amount = 1600000 WHERE sale_id = 1 AND store_id = 1;

-- DELETE: 데이터 삭제
DELETE FROM sales WHERE store_id = 3;
```

### 6. 쿼리 성능 분석

```sql
-- 쿼리 실행 계획 확인
EXPLAIN SELECT * FROM sales WHERE store_id = 1;

-- 자세한 실행 분석 (Verbose)
EXPLAIN ANALYZE SELECT COUNT(*) FROM sales WHERE amount > 1000000;

-- 분산 쿼리의 병렬 실행 확인
EXPLAIN ANALYZE SELECT store_id, SUM(amount) as total
FROM sales
GROUP BY store_id;
```

---

## 우리 시스템과 연결해보기

### Data Warehouse의 dbt와 Citus

MOFL의 `data_warehouse` 프로젝트에서 `dbt`는 Citus 데이터 변환을 담당합니다.

### generate_distributed_table() 매크로

```sql
-- [TODO: 엔지니어 확인 필요] 실제 dbt 매크로 위치
-- dbt에서 분산 테이블 자동 생성 예제:

-- dbt 매크로 (macros/generate_distributed_table.sql)
{% macro create_distributed_table(table_name, distribution_key) %}
  SELECT create_distributed_table('{{ table_name }}', '{{ distribution_key }}');
{% endmacro %}

-- dbt 모델에서 사용
{{ config(materialized='table', distribution_key='store_id') }}
SELECT * FROM {{ ref('raw_sales') }}
```

### incremental_direct 커스텀 Materialization

```sql
-- [TODO: 엔지니어 확인 필요] incremental_direct 구현 확인
-- 목적: 임시 테이블 생성을 우회하여 대용량 데이터 처리 속도 향상

-- 일반 incremental materialization (느림)
-- 임시 테이블 → merge → 최종 테이블

-- incremental_direct (빠름)
-- 데이터 직접 삽입 (임시 테이블 생략)
```

### Web Dashboard와 TypeORM/Knex 연결

```javascript
// [TODO: 엔지니어 확인 필요] 실제 코드 위치 확인

// koa-typeorm 예제
const salesData = await repository
  .createQueryBuilder('sales')
  .select('sales.store_id, SUM(sales.amount)', 'total_amount')
  .where('sales.sale_date = :date', { date: '2026-03-01' })
  .groupBy('sales.store_id')
  .getRawMany();

// koa-knex 예제
const stockData = await knex('stocks')
  .where('status', '=', 'available')
  .sum('quantity as total_quantity')
  .groupBy('store_id');
```

### Predbox와 Citus 읽기

```python
# [TODO: 엔지니어 확인 필요] predbox 코드 위치

import psycopg2

# Citus에서 훈련 데이터 읽기
conn = psycopg2.connect(
    "dbname=mofl_data user=postgres password=postgres123 host=localhost"
)
cursor = conn.cursor()

# 대규모 데이터 조회 (분산 처리됨)
cursor.execute("""
  SELECT store_id, amount, sale_date
  FROM sales
  WHERE sale_date >= %s
  ORDER BY store_id
""", ('2026-01-01',))

training_data = cursor.fetchall()
```

---

## 자주 쓰는 명령어

### psql 접속 및 기본 명령어

```bash
# PostgreSQL 셸 접속
docker exec -it mofl-citus-master psql -U postgres -d mofl_data

# 현재 데이터베이스 확인
\c

# 테이블 목록 확인
\dt

# 분산 테이블 확인
SELECT tablename FROM pg_tables WHERE schemaname = 'public';

# 테이블 스키마 확인
\d sales

# 종료
\q
```

### 분산 테이블 관리

```bash
# Citus 노드 상태 확인
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT * FROM citus_nodes;"

# 분산 테이블 조회
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT * FROM citus_tables;"

# 샤드 상태 확인
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT * FROM citus_shards;"
```

### 데이터 조회 및 통계

```bash
# 특정 테이블 행 수
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT COUNT(*) FROM sales;"

# 디스크 사용량
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT pg_size_pretty(pg_total_relation_size('sales'));"

# 인덱스 생성
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "CREATE INDEX idx_sales_store ON sales (store_id);"

# 통계 갱신 (쿼리 성능 최적화)
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "ANALYZE;"
```

### 데이터 관리

```bash
# 데이터 백업
docker exec mofl-citus-master pg_dump -U postgres mofl_data > backup.sql

# 데이터 복원
docker exec -i mofl-citus-master psql -U postgres mofl_data < backup.sql

# 데이터 내보내기 (CSV)
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "\COPY sales TO 'sales.csv' CSV HEADER;"

# 데이터 가져오기 (CSV)
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "\COPY sales FROM 'sales.csv' CSV HEADER;"
```

---

## 장애 대응

### 1. Citus 컨테이너가 시작되지 않을 때

```bash
# 로그 확인
docker logs mofl-citus-master

# 데이터 디렉토리 권한 확인
docker exec mofl-citus-master ls -la /var/lib/postgresql/

# 컨테이너 재시작
docker-compose restart citus_master

# 강제 재시작
docker-compose down
docker-compose up -d
```

### 2. 접속 불가 (Connection Refused)

```bash
# PostgreSQL 서비스 상태 확인
docker exec mofl-citus-master pg_isready -U postgres

# 포트 확인
docker port mofl-citus-master

# [TODO: 엔지니어 확인 필요] pg_hba.conf 확인 및 수정
# docker exec -it mofl-citus-master cat /var/lib/postgresql/data/pg_hba.conf
```

### 3. 쿼리 성능이 느릴 때

```bash
# 인덱스 생성
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "CREATE INDEX idx_sales_date ON sales (sale_date);"

# 통계 갱신
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "ANALYZE;"

# 느린 쿼리 로그 확인
# [TODO: 엔지니어 확인 필요] log_min_duration_statement 설정

# 쿼리 실행 계획 분석
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "EXPLAIN ANALYZE SELECT COUNT(*) FROM sales;"
```

### 4. 분산 테이블 생성 실패

```bash
# 분산 테이블 조건 확인 (반드시 PRIMARY KEY 필요)
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT * FROM sales LIMIT 0;"

# 올바른 분산 키 설정
-- 실패: PRIMARY KEY가 distribution key를 포함하지 않음
-- CREATE TABLE sales (id SERIAL PRIMARY KEY, store_id INT);
-- SELECT create_distributed_table('sales', 'store_id'); -- 실패!

-- 성공: PRIMARY KEY에 distribution key 포함
CREATE TABLE sales (
  id SERIAL,
  store_id INT,
  amount NUMERIC,
  PRIMARY KEY (id, store_id)
);
SELECT create_distributed_table('sales', 'store_id');
```

### 5. 디스크 공간 부족

```bash
# 테이블 크기 확인
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname='public' ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;"

# 오래된 데이터 삭제
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "DELETE FROM sales WHERE sale_date < '2025-01-01';"

# Vacuum (디스크 공간 회수)
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "VACUUM FULL;"
```

### 6. Worker Node 장애 (다중 노드 환경)

```bash
# [TODO: 엔지니어 확인 필요] 실제 다중 노드 구성 시

# 노드 상태 확인
docker exec -it mofl-citus-master psql -U postgres -d mofl_data -c "SELECT * FROM citus_nodes;"

# 실패한 노드 재연결
-- psql> SELECT citus_set_node_property('worker_ip', 5432, 'isactive', true);

# 데이터 리발란싱
-- psql> SELECT rebalance_table_shards('sales');
```

---

## 참고 자료

- **PostgreSQL & Patroni & ETCD 메뉴얼**: [Notion 링크]
- **Citus 공식 문서**: https://docs.citusdata.com/
- **dbt 공식 문서**: https://docs.getdbt.com/
- **TypeORM 공식 문서**: https://typeorm.io/
- **Knex.js 공식 문서**: http://knexjs.org/

---

## 다음 단계

1. **MariaDB** 학습 → 고객사 원본 데이터 저장소 이해
2. **dbt 데이터 변환** 학습 → MongoDB → Citus 마이그레이션
3. **HDFS + Spark** 학습 → 대규모 데이터 처리 파이프라인 이해
