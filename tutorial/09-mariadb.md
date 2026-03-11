# MariaDB 튜토리얼

## 목적
MariaDB는 MOFL 시스템에서 **고객사(신성통상) 원본 데이터 저장소**로 사용되는 관계형 데이터베이스입니다. 이 튜토리얼에서는 MariaDB를 직접 띄워보고, 기본 SQL 작업을 경험하며, 데이터가 어떻게 Citus로 동기화되는지 이해하게 됩니다.

---

## 우리 시스템에서의 역할

### 주요 역할
- **고객사(신성통상) 원본 데이터 저장소**: 신성통상에서 제공하는 데이터의 최초 저장 위치
- **활성매장 정보 관리**: 고객이 업로드 → MariaDB 저장 → Citus로 동기화
- **거래 기록 관리**: 출고 기록, 최종전송 테이블 등 중요 거래 데이터

### 데이터 흐름
```
신성통상 고객사 업로드
    ↓
MariaDB (원본 저장)
    ↓
Citus PostgreSQL (신규 시스템 중심 저장소)
    ↓
Web Dashboard 조회 & 분석
```

### 주요 테이블
- `stores`: 활성매장 정보 (매장명, 지역, 담당자 등)
- `shipments`: 출고 기록
- `final_transmissions`: 최종전송 테이블
- `inventory`: 재고 정보

### Standby 구성
- **Active-Passive**: 마스터-슬레이브 구성
- **자동 장애조치(auto-failover) 없음**: 수동 전환 필요 ([TODO: 엔지니어 확인 필요])
- **동기식 복제**: 높은 데이터 일관성 보장

---

## 개발 서버에서 띄워보기

### 1. Docker Compose로 MariaDB 띄우기

`docker-compose.yml` 예제:

```yaml
version: '3.8'

services:
  mariadb_master:
    image: mariadb:10.11
    container_name: mofl-mariadb
    environment:
      MYSQL_ROOT_PASSWORD: rootpass123
      MYSQL_DATABASE: mofl_customer
      MYSQL_USER: mofl_user
      MYSQL_PASSWORD: moflpass123
      MARIADB_AUTO_UPGRADE: 1
    ports:
      - "3306:3306"
    volumes:
      - mariadb_data:/var/lib/mysql
      - ./init-mariadb.sql:/docker-entrypoint-initdb.d/init-mariadb.sql
    networks:
      - mofl-network
    command: --log-bin=mysql-bin --binlog-format=ROW

  # [TODO: 엔지니어 확인 필요] Slave node 추가 설정
  # mariadb_slave:
  #   image: mariadb:10.11
  #   container_name: mofl-mariadb-slave
  #   environment:
  #     MYSQL_ROOT_PASSWORD: rootpass123
  #   ports:
  #     - "3307:3306"
  #   depends_on:
  #     - mariadb_master

volumes:
  mariadb_data:

networks:
  mofl-network:
    driver: bridge
```

### 2. 초기화 스크립트 (init-mariadb.sql)

```sql
-- 데이터베이스 생성 (생성되지 않은 경우)
CREATE DATABASE IF NOT EXISTS mofl_customer;
USE mofl_customer;

-- 기본 테이블 구조
CREATE TABLE IF NOT EXISTS stores (
  store_id INT PRIMARY KEY AUTO_INCREMENT,
  store_name VARCHAR(100) NOT NULL,
  region VARCHAR(50),
  manager_name VARCHAR(50),
  contact_phone VARCHAR(20),
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS shipments (
  shipment_id INT PRIMARY KEY AUTO_INCREMENT,
  store_id INT,
  shipment_date DATE,
  quantity INT,
  amount DECIMAL(15,2),
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (store_id) REFERENCES stores(store_id)
);
```

### 3. MariaDB 시작하기

```bash
# Docker Compose로 시작
docker-compose up -d

# 상태 확인
docker-compose ps

# 로그 확인
docker-compose logs mariadb_master
```

---

## 기본 동작 확인

### 1. mysql 클라이언트로 접속

```bash
# MySQL 클라이언트로 접속
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer

# 또는 root로 접속
docker exec -it mofl-mariadb mysql -u root -p rootpass123
```

### 2. 기본 테이블 확인

```sql
-- 데이터베이스 선택
USE mofl_customer;

-- 테이블 목록 확인
SHOW TABLES;

-- 테이블 스키마 확인
DESCRIBE stores;

-- 데이터 조회
SELECT * FROM stores;
```

### 3. 샘플 데이터 삽입

```sql
-- 매장 정보 삽입
INSERT INTO stores (store_name, region, manager_name, contact_phone, status) VALUES
  ('강남점', '서울', '김동훈', '010-1234-5678', 'active'),
  ('명동점', '서울', '이미영', '010-2345-6789', 'active'),
  ('부산점', '부산', '박정수', '010-3456-7890', 'active'),
  ('대구점', '대구', '최영미', '010-4567-8901', 'inactive');

-- 조회 확인
SELECT * FROM stores;

-- 출고 기록 삽입
INSERT INTO shipments (store_id, shipment_date, quantity, amount, status) VALUES
  (1, '2026-03-01', 100, 1500000, 'completed'),
  (2, '2026-03-01', 150, 2000000, 'completed'),
  (1, '2026-03-02', 120, 1800000, 'pending'),
  (3, '2026-03-02', 80, 1200000, 'completed');

-- 조회 확인
SELECT * FROM shipments;
```

### 4. 기본 CRUD 작업

```sql
-- CREATE: 데이터 삽입
INSERT INTO stores (store_name, region, manager_name)
VALUES ('인천점', '인천', '정문수');

-- READ: 조회
SELECT * FROM stores WHERE region = '서울';

-- READ: 조인 조회
SELECT s.store_name, sp.shipment_date, sp.quantity, sp.amount
FROM stores s
LEFT JOIN shipments sp ON s.store_id = sp.store_id
ORDER BY s.store_name, sp.shipment_date;

-- READ: 집계
SELECT region, COUNT(*) as store_count, COUNT(DISTINCT status) as status_types
FROM stores
GROUP BY region;

-- UPDATE: 데이터 수정
UPDATE stores SET manager_name = '정한솔' WHERE store_id = 1;

-- DELETE: 데이터 삭제
DELETE FROM stores WHERE store_id = 5;

-- DELETE 취소 (트랜잭션)
BEGIN;
DELETE FROM stores WHERE region = '인천';
ROLLBACK;  -- 삭제 취소
```

### 5. 유용한 조회 명령어

```sql
-- 통계 조회
SELECT
  COUNT(*) as total_stores,
  COUNT(CASE WHEN status = 'active' THEN 1 END) as active_stores,
  COUNT(CASE WHEN status = 'inactive' THEN 1 END) as inactive_stores
FROM stores;

-- 출고액 통계
SELECT
  s.store_name,
  SUM(sp.amount) as total_shipment_amount,
  AVG(sp.amount) as avg_shipment_amount,
  COUNT(sp.shipment_id) as total_shipments
FROM stores s
LEFT JOIN shipments sp ON s.store_id = sp.store_id
GROUP BY s.store_id, s.store_name
ORDER BY total_shipment_amount DESC;

-- 최근 출고 기록
SELECT sp.*, s.store_name
FROM shipments sp
JOIN stores s ON sp.store_id = s.store_id
WHERE sp.shipment_date >= DATE_SUB(NOW(), INTERVAL 7 DAY)
ORDER BY sp.shipment_date DESC
LIMIT 20;
```

---

## 우리 시스템과 연결해보기

### MariaDB에서 Citus로의 데이터 동기화

MOFL의 데이터 동기화 프로세스는 다음과 같습니다:

```
MariaDB (원본)
    ↓
[Sync Process] (파이썬 또는 dbt)
    ↓
Citus PostgreSQL (신규 저장소)
```

### Web Dashboard와의 연결 (TypeORM)

```javascript
// [TODO: 엔지니어 확인 필요] 실제 코드 위치 확인

// koa-typeorm 예제
const storeRepository = getRepository('stores');

// 모든 활성 매장 조회
const activeStores = await storeRepository
  .createQueryBuilder('store')
  .where('store.status = :status', { status: 'active' })
  .orderBy('store.store_name', 'ASC')
  .getMany();

// 최근 출고 기록 조회
const recentShipments = await getRepository('shipments')
  .createQueryBuilder('shipment')
  .leftJoinAndSelect('shipment.store', 'store')
  .where('shipment.shipment_date >= :date', { date: '2026-03-01' })
  .orderBy('shipment.shipment_date', 'DESC')
  .getMany();
```

### 데이터 동기화 프로세스 이해

```python
# [TODO: 엔지니어 확인 필요] 실제 동기화 스크립트 위치

import pymysql
import psycopg2

# MariaDB에서 데이터 읽기
mariadb_conn = pymysql.connect(
    host='localhost',
    user='mofl_user',
    password='moflpass123',
    database='mofl_customer'
)

# Citus에 데이터 쓰기
citus_conn = psycopg2.connect(
    "dbname=mofl_data user=postgres password=postgres123 host=localhost"
)

# 데이터 동기화 로직
# MariaDB stores → Citus stores
# MariaDB shipments → Citus sales
```

---

## 자주 쓰는 명령어

### MySQL 클라이언트 접속 및 기본 명령어

```bash
# MySQL 셸 접속
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer

# Root로 접속
docker exec -it mofl-mariadb mysql -u root -p rootpass123

# 데이터베이스 선택
USE mofl_customer;

# 데이터베이스 목록 확인
SHOW DATABASES;

# 테이블 목록 확인
SHOW TABLES;

# 테이블 스키마 확인
DESCRIBE shipments;
SHOW CREATE TABLE shipments;

# 종료
EXIT;
```

### 데이터 조회 및 통계

```bash
# 모든 매장 조회
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "SELECT * FROM stores;"

# 조건부 조회
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "SELECT * FROM shipments WHERE status='completed';"

# 통계 조회
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "SELECT COUNT(*) as count FROM stores WHERE status='active';"

# 정렬 및 제한
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "SELECT * FROM shipments ORDER BY shipment_date DESC LIMIT 10;"
```

### 데이터 관리

```bash
# 데이터 백업 (전체)
docker exec mofl-mariadb mysqldump -u root -prootpass123 --all-databases > backup_full.sql

# 데이터 백업 (특정 데이터베이스)
docker exec mofl-mariadb mysqldump -u root -prootpass123 mofl_customer > backup_mofl.sql

# 데이터 백업 (특정 테이블)
docker exec mofl-mariadb mysqldump -u root -prootpass123 mofl_customer stores shipments > backup_tables.sql

# 데이터 복원
docker exec -i mofl-mariadb mysql -u root -prootpass123 < backup_mofl.sql

# 데이터 내보내기 (CSV)
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "SELECT * INTO OUTFILE '/tmp/stores.csv' FIELDS TERMINATED BY ',' FROM stores;"

# CSV 다운로드 (호스트로)
docker cp mofl-mariadb:/tmp/stores.csv ./stores.csv

# 데이터 가져오기 (CSV)
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "LOAD DATA LOCAL INFILE '/tmp/stores.csv' INTO TABLE stores FIELDS TERMINATED BY ',';"
```

### 성능 분석

```bash
# 테이블 크기 확인
docker exec -it mofl-mariadb mysql -u root -prootpass123 -e "SELECT
    TABLE_NAME,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS size_mb
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA='mofl_customer'
ORDER BY (data_length + index_length) DESC;"

# 인덱스 확인
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "SHOW INDEXES FROM stores;"

# 인덱스 생성 (검색 성능 향상)
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "CREATE INDEX idx_store_status ON stores(status);"

# 쿼리 실행 계획 분석
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "EXPLAIN SELECT * FROM stores WHERE status='active';"
```

---

## 장애 대응

### 1. MariaDB 컨테이너가 시작되지 않을 때

```bash
# 로그 확인
docker logs mofl-mariadb

# 컨테이너 재시작
docker-compose restart mariadb_master

# 강제 재시작
docker-compose down
docker-compose up -d
```

### 2. 접속 불가 (Access Denied)

```bash
# 포트 확인
docker port mofl-mariadb

# 권한 확인
docker exec -it mofl-mariadb mysql -u root -p rootpass123 -e "SELECT user, host FROM mysql.user;"

# 사용자 생성 또는 권한 부여
docker exec -it mofl-mariadb mysql -u root -p rootpass123 -e "
  GRANT ALL PRIVILEGES ON mofl_customer.* TO 'mofl_user'@'%';
  FLUSH PRIVILEGES;
"
```

### 3. 디스크 공간 부족

```bash
# 테이블 크기 확인
docker exec -it mofl-mariadb mysql -u root -prootpass123 -e "
  SELECT TABLE_NAME,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS size_mb
  FROM INFORMATION_SCHEMA.TABLES
  WHERE TABLE_SCHEMA='mofl_customer'
  ORDER BY size DESC;"

# 불필요한 데이터 삭제
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "
  DELETE FROM shipments
  WHERE shipment_date < DATE_SUB(NOW(), INTERVAL 1 YEAR);"

# 임시 파일 정리
docker exec mofl-mariadb rm -rf /var/lib/mysql/tmp/*
```

### 4. 성능이 느릴 때

```bash
# 인덱스 생성
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "
  CREATE INDEX idx_shipment_store ON shipments(store_id);
  CREATE INDEX idx_shipment_date ON shipments(shipment_date);"

# 테이블 최적화 (재구성, 공간 회수)
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "
  OPTIMIZE TABLE stores;
  OPTIMIZE TABLE shipments;"

# 통계 갱신 (MySQL 8.0+)
docker exec -it mofl-mariadb mysql -u root -prootpass123 -D mofl_customer -e "
  ANALYZE TABLE stores;
  ANALYZE TABLE shipments;"
```

### 5. 복제(Replication) 문제 (Slave 환경)

```bash
# [TODO: 엔지니어 확인 필요] Slave 복제 상태 확인

# Master 상태 확인
docker exec -it mofl-mariadb mysql -u root -prootpass123 -e "SHOW MASTER STATUS;"

# Slave 상태 확인 (Slave 컨테이너에서)
docker exec -it mofl-mariadb-slave mysql -u root -prootpass123 -e "SHOW SLAVE STATUS\G"

# Slave 복제 재시작 (문제 발생 시)
-- docker exec -it mofl-mariadb-slave mysql -u root -prootpass123 -e "
  -- STOP SLAVE;
  -- START SLAVE;
-- "
```

### 6. 데이터 불일치 (MariaDB ↔ Citus)

```bash
# 동기화 상태 확인
docker exec -it mofl-mariadb mysql -u mofl_user -p moflpass123 -D mofl_customer -e "
  SELECT
    'stores' as table_name,
    COUNT(*) as record_count
  FROM stores
  UNION ALL
  SELECT
    'shipments' as table_name,
    COUNT(*) as record_count
  FROM shipments;"

# [TODO: 엔지니어 확인 필요] 동기화 스크립트 실행
# 수동 동기화 트리거:
# docker exec mofl-sync-daemon python /scripts/sync_mariadb_to_citus.py
```

---

## 참고 자료

- **MariaDB 공식 문서**: https://mariadb.com/docs/
- **MySQL 튜토리얼**: https://dev.mysql.com/doc/
- **데이터 동기화 문서**: [Notion 링크 - TODO: 엔지니어 확인 필요]
- **Web Dashboard 연결 코드**: [GitHub 링크]

---

## 다음 단계

1. **Citus PostgreSQL** 학습 → 신규 시스템 메인 저장소 이해
2. **데이터 동기화 프로세스** 학습 → MariaDB → Citus 마이그레이션 흐름
3. **HDFS + Spark** 학습 → 대규모 데이터 분석 파이프라인
