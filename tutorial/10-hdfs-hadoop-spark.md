# HDFS + Hadoop + Spark 튜토리얼

## 목적
HDFS(Hadoop Distributed File System)는 MOFL 시스템의 **빅데이터 저장소**이며, Spark은 대규모 데이터 처리 엔진입니다. 이 튜토리얼에서는 간단한 HDFS와 Spark 환경을 Docker로 띄워보고, 기본 파일 작업과 데이터 처리를 경험하게 됩니다.

---

## 우리 시스템에서의 역할

### 주요 역할
- **빅데이터 저장소**: 대규모 거래 데이터, 재고 정보, 품절(결품) 데이터 저장
- **배치 처리**: Spark 작업으로 대용량 데이터 분석 및 변환
- **데이터 동기화**: MongoDB/Citus → HDFS 데이터 복사

### 데이터 흐름
```
MongoDB/Citus (온라인 DB)
    ↓
[Sync Scripts] (Python)
    ↓
HDFS (빅데이터 저장소)
    ↓
Spark (데이터 처리 & 분석)
    ↓
결과 데이터 → MongoDB/Citus 또는 Warehouse
```

### 주요 사용처

#### 1. batch_sold_out (품절 데이터)
- **매일 02:30에 HDFS 업데이트**
- 품절(결품) 상품 정보 저장
- 머신러닝 모델 학습 데이터로 활용

#### 2. 재고/판매 데이터 동기화
- Python 스크립트들이 MongoDB/Citus → HDFS 동기화
- 매일/주간 배치 작업으로 처리

#### 3. Spark 작업
- `sparkForPricing`: 가격 책정 알고리즘용 데이터 처리 ([TODO: 엔지니어 확인 필요] 사용 여부)
- 일반 데이터 분석 및 변환

#### 4. exsight_dash_daemon Python 스크립트
- `third_party/python/` 디렉토리의 스크립트들이 HDFS 연동
- HDFS 데이터 읽기/쓰기, Spark 작업 트리거

---

## 개발 서버에서 띄워보기

### 1. Docker Compose로 Hadoop + Spark 띄우기

`docker-compose.yml` 예제:

```yaml
version: '3.8'

services:
  # HDFS NameNode (마스터)
  namenode:
    image: bde2020/hadoop-namenode:2.0.0-hadoop3.3.1-java8
    container_name: mofl-hdfs-namenode
    environment:
      CLUSTER_NAME: mofl-cluster
      CORE_CONF_fs_defaultFS: hdfs://namenode:8020
      CORE_CONF_hadoop_http_staticuser_user: root
      CORE_CONF_hadoop_proxyuser_hue_hosts: '*'
      CORE_CONF_hadoop_proxyuser_hue_groups: '*'
      HDFS_CONF_dfs_namenode_safemode_threshold_pct: 0
    ports:
      - "9870:9870"  # NameNode Web UI
      - "8020:8020"   # HDFS RPC
    volumes:
      - namenode_data:/hadoop/dfs/name
    networks:
      - mofl-network

  # HDFS DataNode (슬레이브)
  datanode1:
    image: bde2020/hadoop-datanode:2.0.0-hadoop3.3.1-java8
    container_name: mofl-hdfs-datanode1
    environment:
      CORE_CONF_fs_defaultFS: hdfs://namenode:8020
      HDFS_CONF_dfs_datanode_data_dir: /hadoop/dfs/data
    ports:
      - "9864:9864"  # DataNode Web UI
    depends_on:
      - namenode
    volumes:
      - datanode1_data:/hadoop/dfs/data
    networks:
      - mofl-network

  # Spark Master
  spark:
    image: bde2020/spark-master:3.1.1-hadoop3.3.1-java8
    container_name: mofl-spark-master
    environment:
      INIT_DAEMON_STEP: setup_spark
      CORE_CONF_fs_defaultFS: hdfs://namenode:8020
      SPARK_CONF_spark_master_webui_port: 8080
    ports:
      - "8080:8080"   # Spark Master Web UI
      - "7077:7077"   # Spark Master Port
      - "4040:4040"   # Spark Driver UI
    depends_on:
      - namenode
    networks:
      - mofl-network

  # Spark Worker
  spark_worker:
    image: bde2020/spark-worker:3.1.1-hadoop3.3.1-java8
    container_name: mofl-spark-worker
    environment:
      SPARK_MASTER: spark://spark:7077
      SPARK_WORKER_CORES: 2
      SPARK_WORKER_MEMORY: 2G
    ports:
      - "8081:8081"   # Spark Worker Web UI
    depends_on:
      - spark
    networks:
      - mofl-network

volumes:
  namenode_data:
  datanode1_data:

networks:
  mofl-network:
    driver: bridge
```

### 2. Hadoop + Spark 시작하기

```bash
# Docker Compose로 시작
docker-compose up -d

# 상태 확인
docker-compose ps

# 로그 확인 (NameNode 초기화 완료 확인)
docker logs mofl-hdfs-namenode

# NameNode 포맷 (처음 시작 시에만, 자동 처리됨)
# docker exec mofl-hdfs-namenode hdfs namenode -format
```

### 3. HDFS 접속 확인

```bash
# NameNode Web UI 접속
# 브라우저에서 http://localhost:9870 방문

# HDFS 셸로 기본 파일 시스템 확인
docker exec -it mofl-hdfs-namenode hdfs dfs -ls /

# Safe mode 확인 및 해제 (필요시)
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -safemode get
```

---

## 기본 동작 확인

### 1. HDFS 파일 관리

```bash
# HDFS 디렉토리 구조 생성
docker exec -it mofl-hdfs-namenode hdfs dfs -mkdir -p /mofl/data/sold_out
docker exec -it mofl-hdfs-namenode hdfs dfs -mkdir -p /mofl/data/inventory
docker exec -it mofl-hdfs-namenode hdfs dfs -mkdir -p /mofl/data/sales

# 디렉토리 목록 확인
docker exec -it mofl-hdfs-namenode hdfs dfs -ls -R /mofl

# 디렉토리 권한 설정
docker exec -it mofl-hdfs-namenode hdfs dfs -chmod -R 755 /mofl
```

### 2. HDFS에 파일 업로드

```bash
# 로컬 파일 생성
docker exec -it mofl-hdfs-namenode bash -c "
  cat > /tmp/sold_out.csv << 'EOF'
product_id,store_id,product_name,status,created_at
PRD001,STR001,라면,out,2026-03-01
PRD002,STR002,우유,out,2026-03-01
PRD003,STR001,계란,out,2026-03-02
EOF
"

# HDFS에 업로드
docker exec -it mofl-hdfs-namenode hdfs dfs -put /tmp/sold_out.csv /mofl/data/sold_out/

# 업로드 확인
docker exec -it mofl-hdfs-namenode hdfs dfs -ls /mofl/data/sold_out/

# 파일 내용 확인
docker exec -it mofl-hdfs-namenode hdfs dfs -cat /mofl/data/sold_out/sold_out.csv
```

### 3. HDFS 파일 관리 명령어

```bash
# 파일 다운로드 (HDFS → 로컬)
docker exec -it mofl-hdfs-namenode hdfs dfs -get /mofl/data/sold_out/sold_out.csv /tmp/

# 파일 복사 (HDFS 내)
docker exec -it mofl-hdfs-namenode hdfs dfs -cp /mofl/data/sold_out/sold_out.csv /mofl/data/sold_out/sold_out_backup.csv

# 파일 이동
docker exec -it mofl-hdfs-namenode hdfs dfs -mv /mofl/data/sold_out/sold_out_backup.csv /tmp/

# 파일 삭제
docker exec -it mofl-hdfs-namenode hdfs dfs -rm /mofl/data/sold_out/sold_out.csv

# 디렉토리 재귀 삭제
docker exec -it mofl-hdfs-namenode hdfs dfs -rm -r /mofl/data/sold_out

# 파일 크기 확인
docker exec -it mofl-hdfs-namenode hdfs dfs -du -h /mofl
```

### 4. 기본 HDFS 통계

```bash
# 저장소 사용량 확인
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -report

# 클러스터 상태 확인
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -report | grep -A 20 "Live datanodes"

# NameNode 상태 확인
docker exec -it mofl-hdfs-namenode hdfs haadmin -getServiceState namenode
```

---

## 우리 시스템과 연결해보기

### Spark에서 HDFS 데이터 처리

```bash
# Spark 셸 접속 (PySpark)
docker exec -it mofl-spark-master pyspark

# Python 코드:
"""
from pyspark.sql import SparkSession

# Spark 세션 생성
spark = SparkSession.builder \
    .appName("MOFLDataProcessing") \
    .getOrCreate()

# HDFS에서 CSV 읽기
sold_out_df = spark.read.csv("hdfs://namenode:8020/mofl/data/sold_out/*.csv", header=True)

# 데이터 확인
sold_out_df.show()

# 데이터 통계
sold_out_df.groupBy("status").count().show()

# 필터링
active_items = sold_out_df.filter(sold_out_df.status == "out")
active_items.show()

# HDFS에 결과 저장 (Parquet 형식)
active_items.write.mode("overwrite").parquet("hdfs://namenode:8020/mofl/data/output/")
"""
```

### Spark 배치 작업 예제

```python
# [TODO: 엔지니어 확인 필요] 실제 sparkForPricing 위치

# batch_processing.py
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, sum, avg, count

spark = SparkSession.builder \
    .appName("MOFLBatchProcessing") \
    .master("spark://spark:7077") \
    .getOrCreate()

# HDFS 데이터 읽기
inventory = spark.read.parquet("hdfs://namenode:8020/mofl/data/inventory/*")
sales = spark.read.parquet("hdfs://namenode:8020/mofl/data/sales/*")

# 데이터 처리: 판매 현황 집계
sales_summary = sales.groupBy("store_id") \
    .agg(
        count("sale_id").alias("total_sales"),
        sum("amount").alias("total_amount"),
        avg("amount").alias("avg_amount")
    )

# 결과 저장
sales_summary.write \
    .mode("overwrite") \
    .parquet("hdfs://namenode:8020/mofl/data/summary/sales_summary/")

spark.stop()
```

### exsight_dash_daemon과의 통합

```python
# [TODO: 엔지니어 확인 필요] third_party/python/ 스크립트 위치

# hdfs_sync_script.py
import subprocess
import datetime

def sync_mongodb_to_hdfs():
    """MongoDB → HDFS 동기화"""
    # MongoDB에서 데이터 추출
    # → CSV로 변환
    # → HDFS에 업로드

    hdfs_path = f"/mofl/data/inventory/{datetime.date.today()}.csv"
    subprocess.run([
        "hdfs", "dfs", "-put",
        "/tmp/inventory.csv",
        hdfs_path
    ])

def trigger_spark_job():
    """Spark 배치 작업 실행"""
    subprocess.run([
        "spark-submit",
        "--master", "spark://spark:7077",
        "--class", "org.mofl.PricingProcessor",
        "/opt/spark/jars/mofl-spark-jobs.jar"
    ])

# 매일 02:30에 배치 실행
if __name__ == "__main__":
    sync_mongodb_to_hdfs()
    trigger_spark_job()
```

---

## 자주 쓰는 명령어

### HDFS 파일 시스템 명령어

```bash
# 기본 경로 확인
docker exec -it mofl-hdfs-namenode hdfs dfs -pwd

# 파일/디렉토리 목록
docker exec -it mofl-hdfs-namenode hdfs dfs -ls /mofl/data/

# 상세 목록
docker exec -it mofl-hdfs-namenode hdfs dfs -ls -la /mofl/data/

# 파일 내용 확인 (작은 파일)
docker exec -it mofl-hdfs-namenode hdfs dfs -cat /mofl/data/sold_out/sold_out.csv

# 파일 헤더만 확인 (큰 파일)
docker exec -it mofl-hdfs-namenode hdfs dfs -head /mofl/data/sold_out/sold_out.csv

# 파일 통계
docker exec -it mofl-hdfs-namenode hdfs dfs -stat "%b bytes, %n" /mofl/data/sold_out/sold_out.csv

# 재귀적 크기 계산
docker exec -it mofl-hdfs-namenode hdfs dfs -du -sh /mofl/data/
```

### Spark 작업 실행

```bash
# Spark 셸 (Scala)
docker exec -it mofl-spark-master spark-shell

# Spark 셸 (Python - PySpark)
docker exec -it mofl-spark-master pyspark

# Spark 배치 작업 제출
docker exec -it mofl-spark-master spark-submit \
    --master spark://spark:7077 \
    --class org.mofl.BatchProcessor \
    /opt/spark/jars/mofl-processing.jar

# Python Spark 작업 제출
docker exec -it mofl-spark-master spark-submit \
    --master spark://spark:7077 \
    /opt/scripts/batch_processing.py
```

### 클러스터 상태 확인

```bash
# Spark Master 상태 (웹 UI)
# http://localhost:8080 방문

# Spark Worker 상태 (웹 UI)
# http://localhost:8081 방문

# HDFS NameNode 상태 (웹 UI)
# http://localhost:9870 방문

# 명령어로 Spark 상태 확인
docker exec -it mofl-spark-master curl -s http://spark:8080/api/v1/applications | jq .

# HDFS 클러스터 보고서
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -report
```

---

## 장애 대응

### 1. Hadoop/Spark 컨테이너가 시작되지 않을 때

```bash
# 로그 확인
docker logs mofl-hdfs-namenode
docker logs mofl-spark-master
docker logs mofl-spark-worker

# 컨테이너 상태 확인
docker-compose ps

# 강제 재시작
docker-compose down
docker-compose up -d
```

### 2. HDFS Safe Mode에 갇혔을 때

```bash
# Safe Mode 상태 확인
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -safemode get

# Safe Mode 해제
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -safemode leave

# [TODO: 엔지니어 확인 필요] Safe Mode 반복 문제 시 확인 필요
```

### 3. DataNode가 Dead 상태일 때

```bash
# DataNode 상태 확인
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -report

# DataNode 로그 확인
docker logs mofl-hdfs-datanode1

# DataNode 재시작
docker-compose restart datanode1

# [TODO: 엔지니어 확인 필요] 반복되면 디스크 공간 확인
```

### 4. Spark 작업 실패

```bash
# Spark Master 웹 UI에서 작업 상태 확인
# http://localhost:8080 방문

# 실패한 작업의 stdout/stderr 확인
# http://localhost:8080/logPage?appId=<app_id>&attemptId=<attempt_id>

# 로그에서 에러 추적
docker logs mofl-spark-master | grep "ERROR"

# [TODO: 엔지니어 확인 필요] Spark 스크립트 검증
```

### 5. HDFS 디스크 공간 부족

```bash
# 저장소 사용량 확인
docker exec -it mofl-hdfs-namenode hdfs dfsadmin -report

# 테이블/디렉토리별 사용량
docker exec -it mofl-hdfs-namenode hdfs dfs -du -sh /mofl/data/*

# 오래된 파일 삭제
docker exec -it mofl-hdfs-namenode hdfs dfs -rm -r /mofl/data/archive/old_data_*

# 임시 파일 정리
docker exec -it mofl-hdfs-namenode hdfs dfs -rm -r /mofl/tmp/*
```

### 6. 복제 팩터(Replication) 문제

```bash
# 파일 복제 상태 확인
docker exec -it mofl-hdfs-namenode hdfs fsck /mofl/data/

# 복제 부족 파일 확인
docker exec -it mofl-hdfs-namenode hdfs fsck /mofl/data/ -files -blocks -racks

# 복제 팩터 변경
docker exec -it mofl-hdfs-namenode hdfs dfs -setrep 3 /mofl/data/sold_out/

# [TODO: 엔지니어 확인 필요] 복제 진행 상황 모니터링
```

### 7. 네트워크 연결 실패

```bash
# 컨테이너 간 통신 확인
docker exec -it mofl-spark-master ping namenode

# 네트워크 설정 확인
docker network inspect mofl-network

# 호스트명 해석 확인
docker exec -it mofl-spark-master nslookup namenode

# [TODO: 엔지니어 확인 필요] Docker 네트워크 설정 검토
```

---

## 참고 자료

- **HDFS 공식 문서**: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html
- **Spark 공식 문서**: https://spark.apache.org/docs/latest/
- **Hadoop Cluster Setup**: https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/ClusterSetup.html
- **hdfs_cluster 레포**: [GitHub 링크 - TODO: 엔지니어 확인 필요]
- **batch_sold_out 스크립트**: [GitHub 링크 - TODO: 엔지니어 확인 필요]
- **exsight_dash_daemon**: [GitHub 링크 - TODO: 엔지니어 확인 필요]

---

## 다음 단계

1. **데이터 파이프라인 이해** → MongoDB/Citus → HDFS 동기화 프로세스
2. **Spark SQL** 학습 → 대규모 데이터 조회 및 분석
3. **머신러닝 통합** → Spark MLlib으로 가격 책정 모델 학습
4. **모니터링 & 운영** → Spark History Server, HDFS NameNode 메트릭 추적
