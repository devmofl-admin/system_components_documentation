# MongoDB 튜토리얼

## 목적
MongoDB는 MOFL 시스템에서 **레거시 데이터 저장소**로 사용되는 NoSQL 데이터베이스입니다. 이 튜토리얼에서는 MongoDB를 직접 띄워보고, 기본 CRUD 작업과 데이터 집계(aggregation)를 경험하게 됩니다.

---

## 우리 시스템에서의 역할

### 주요 역할
- **레거시 데이터 저장소**: 신규 시스템은 Citus로 이전 중이나, 기존 데이터는 MongoDB에 저장
- **Web Dashboard 연결**: `koa-mongo` 라이브러리로 web_dashboard에서 데이터 조회
- **데이터 집계**: `exsight_dash_daemon`에서 일일 집계 데이터 계산 후 저장

### 데이터 흐름
```
활성매장 데이터 → MongoDB 저장 → Web Dashboard에서 조회
                ↓
           exsight_dash_daemon에서 집계 데이터 생성
```

### 주요 컬렉션 (Collections)
프로젝트별로 결정되며, `getCollectionNames()`로 확인 가능:
- `ssts`: 신성통상 기본 데이터
- `ssts_man`: 신성통상 수동 입력 데이터

### HA(High Availability) 구성
MongoDB는 Replica Set으로 구성되어 있어 높은 가용성 보장

---

## 개발 서버에서 띄워보기

### 1. Docker Compose로 MongoDB 띄우기

`docker-compose.yml` 예제:

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:6.0
    container_name: mofl-mongodb
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    networks:
      - mofl-network

volumes:
  mongo_data:

networks:
  mofl-network:
    driver: bridge
```

### 2. MongoDB 시작하기

```bash
# Docker Compose로 시작
docker-compose up -d

# 상태 확인
docker-compose ps
```

### 3. MongoDB 접속

```bash
# mongosh(MongoDB Shell)로 접속
docker exec -it mofl-mongodb mongosh -u admin -p password123 --authenticationDatabase admin
```

---

## 기본 동작 확인

### 1. 데이터베이스 및 컬렉션 생성

```javascript
// admin으로 자동 연결됨
use mofl_legacy

// 컬렉션 생성 및 문서 삽입
db.ssts.insertOne({
  store_id: "STR001",
  store_name: "강남점",
  total_sales: 1500000,
  created_at: new Date(),
  status: "active"
})

// 삽입 확인
db.ssts.find()
```

### 2. 기본 CRUD 작업

```javascript
// CREATE: 여러 문서 삽입
db.ssts.insertMany([
  { store_id: "STR002", store_name: "명동점", total_sales: 2000000 },
  { store_id: "STR003", store_name: "홍대점", total_sales: 1800000 }
])

// READ: 조회
db.ssts.find({ store_id: "STR001" })

// READ: 조건 조회
db.ssts.find({ total_sales: { $gt: 1500000 } })

// UPDATE: 문서 수정
db.ssts.updateOne(
  { store_id: "STR001" },
  { $set: { status: "inactive", updated_at: new Date() } }
)

// DELETE: 문서 삭제
db.ssts.deleteOne({ store_id: "STR003" })

// 컬렉션의 모든 문서 조회
db.ssts.find().pretty()
```

### 3. 집계(Aggregation) 맛보기

```javascript
// 총 매출액 계산
db.ssts.aggregate([
  {
    $group: {
      _id: null,
      total_sales: { $sum: "$total_sales" },
      avg_sales: { $avg: "$total_sales" },
      count: { $sum: 1 }
    }
  }
])

// 매장별 매출 통계
db.ssts.aggregate([
  {
    $match: { status: "active" }
  },
  {
    $group: {
      _id: "$store_name",
      sales: { $sum: "$total_sales" },
      store_count: { $sum: 1 }
    }
  },
  {
    $sort: { sales: -1 }
  }
])

// 매출이 높은 상위 3개 매장
db.ssts.aggregate([
  {
    $sort: { total_sales: -1 }
  },
  {
    $limit: 3
  }
])
```

### 4. 유용한 조회 명령어

```javascript
// 컬렉션 목록 확인
db.getCollectionNames()

// 컬렉션 크기 확인
db.ssts.stats()

// 인덱스 확인
db.ssts.getIndexes()

// 인덱스 생성 (검색 성능 향상)
db.ssts.createIndex({ store_id: 1 })

// 데이터베이스 크기 확인
db.stats()
```

---

## 우리 시스템과 연결해보기

### MongoDB에서 Web Dashboard 로직 이해하기

MOFL의 `web_dashboard`는 `koa-mongo` 라이브러리로 MongoDB와 연결됩니다.

**Node.js 예제 코드:**
```javascript
const MongoClient = require('mongodb').MongoClient;

const client = new MongoClient('mongodb://admin:password123@localhost:27017', {
  authSource: 'admin'
});

async function querySales() {
  try {
    const db = client.db('mofl_legacy');
    const result = await db.collection('ssts').find({}).toArray();
    console.log('매장 데이터:', result);
  } finally {
    await client.close();
  }
}

querySales();
```

### global.js의 MongoDB 스키마 정의

`global.js`의 `init_json`이 MongoDB 컬렉션 스키마를 정의합니다:

```javascript
// [TODO: 엔지니어 확인 필요] 실제 init_json 구조
init_json: {
  store_id: String,
  store_name: String,
  total_sales: Number,
  status: String,
  created_at: Date
}
```

### Daily Sync: batch_ssts 스크립트

`batch_ssts`와 `batch_ssts_man` 스크립트가 매일 데이터를 동기화합니다:

```bash
# 동기화 스크립트 확인 (개발 환경)
# [TODO: 엔지니어 확인 필요] batch_ssts 스크립트 위치
```

---

## 자주 쓰는 명령어

### mongosh 접속 및 기본 명령어

```bash
# MongoDB 셸 접속
docker exec -it mofl-mongodb mongosh -u admin -p password123 --authenticationDatabase admin

# 데이터베이스 선택
use mofl_legacy

# 현재 데이터베이스 확인
db

# 데이터베이스 목록 확인
show databases

# 컬렉션 목록 확인
show collections

# 셸 종료
exit
```

### 데이터 검색 및 통계

```bash
# 모든 매장 조회
db.ssts.find()

# JSON 형식으로 보기
db.ssts.find().pretty()

# 조건 검색
db.ssts.find({ status: "active" })

# 개수 세기
db.ssts.countDocuments()

# 정렬
db.ssts.find().sort({ total_sales: -1 })

# 제한
db.ssts.find().limit(10)
```

### 데이터 관리

```bash
# 데이터 백업
docker exec mofl-mongodb mongodump --uri="mongodb://admin:password123@localhost:27017/mofl_legacy?authSource=admin" --out=/backup

# 데이터 복원
docker exec mofl-mongodb mongorestore --uri="mongodb://admin:password123@localhost:27017?authSource=admin" /backup

# 컬렉션 삭제
db.ssts.deleteMany({})

# 컬렉션 전체 삭제
db.ssts.drop()
```

---

## 장애 대응

### 1. MongoDB 컨테이너가 시작되지 않을 때

```bash
# 로그 확인
docker logs mofl-mongodb

# 컨테이너 재시작
docker-compose restart mongodb

# 강제 재시작
docker-compose down
docker-compose up -d
```

### 2. 접속 불가 (Authentication Failed)

```bash
# 권한 확인
docker exec -it mofl-mongodb mongosh -u admin -p password123 --authenticationDatabase admin

# [TODO: 엔지니어 확인 필요] 기본 계정 초기화 방법
# admin 계정이 없다면 --noauth로 접속하여 생성
docker exec -it mofl-mongodb mongosh --noauth
  # > use admin
  # > db.createUser({ user: "admin", pwd: "password123", roles: ["root"] })
```

### 3. 디스크 공간 부족

```bash
# MongoDB 데이터 크기 확인
docker exec mofl-mongodb mongosh -u admin -p password123 --authenticationDatabase admin
  # > use mofl_legacy
  # > db.stats()

# 불필요한 데이터 삭제
docker exec mofl-mongodb mongosh -u admin -p password123 --authenticationDatabase admin
  # > db.ssts.deleteMany({ status: "deleted" })
```

### 4. 쿼리 성능이 느릴 때

```bash
# 인덱스 생성 (쿼리 성능 향상)
docker exec -it mofl-mongodb mongosh -u admin -p password123 --authenticationDatabase admin
  # > use mofl_legacy
  # > db.ssts.createIndex({ store_id: 1 })
  # > db.ssts.createIndex({ status: 1 })

# 인덱스 확인
  # > db.ssts.getIndexes()

# Explain: 쿼리 실행 계획 분석
  # > db.ssts.find({ store_id: "STR001" }).explain("executionStats")
```

### 5. 연결 타임아웃 (Connection Timeout)

```bash
# Docker 네트워크 확인
docker network ls

# 컨테이너가 같은 네트워크에 있는지 확인
docker inspect mofl-mongodb | grep Networks

# [TODO: 엔지니어 확인 필요] 네트워크 설정 검토
```

---

## 참고 자료

- **MongoDB 운영 정리 문서**: [Notion 링크]
- **koa-mongo 라이브러리**: MongoDB Node.js 드라이버
- **exsight_dash_daemon**: 집계 데이터 생성 로직 참조
- **MongoDB 공식 문서**: https://docs.mongodb.com/

---

## 다음 단계

1. **Citus PostgreSQL** 학습 → 신규 시스템의 메인 데이터베이스
2. **MariaDB** 학습 → 고객사 원본 데이터 저장소
3. **데이터 동기화 프로세스** 학습 → batch_ssts, exsight_dash_daemon 이해
