# 02. Redis - 캐시 & Pub/Sub

## 목적
Redis는 **초고속 인메모리 데이터 저장소**입니다.
데이터베이스보다 빠르게 데이터를 저장하고 조회하며, 메시지 브로드캐스팅(Pub/Sub)도 지원합니다.

## 우리 시스템에서의 역할

| 역할 | 설명 |
|------|------|
| **메시지 큐** | 작업이 Redis에 쌓이면 worker daemon이 꺼내서 처리 |
| **Pub/Sub 서버** | AI 시스템(ai4) pubsub.js와 연계, 실시간 메시지 전송 |
| **웹대시보드 실시간 기능** | web_dashboard의 실시간 업데이트를 위해 사용 |
| **캐시** | 자주 쓰는 데이터를 메모리에 캐싱 |
| **세션 저장** | 사용자 세션 정보 임시 저장 |

### MOFL 인프라에서의 위치
- **ds0 서버**: 베어메탈로 존재
- **외부 포트**: 58022 (원격 접속용)
- **내부 포트**: 6379 (MOFL 시스템 내부 통신)

### Stateless 특성
Redis는 **Stateless** - 메모리에만 저장되므로:
- 장애 시 재시작하면 데이터가 사라짐
- 따라서 영구 저장이 필요한 데이터는 Redis에 저장하면 안 됨
- 다시 복구되어야 하는 데이터는 PostgreSQL 같은 DB에 보관

## 개발 서버에서 띄워보기

### 방법 1: Docker Compose로 실행 (권장)

#### docker-compose.yml 작성
```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    container_name: tutorial-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    networks:
      - tutorial
    environment:
      - REDIS_LOG_LEVEL=notice

volumes:
  redis_data:

networks:
  tutorial:
    driver: bridge
```

#### 실행
```bash
# 서비스 시작
docker-compose up -d

# 확인
docker-compose ps
# STATUS가 "Up" 상태인지 확인
```

### 방법 2: Docker run으로 실행

```bash
docker run -d \
  --name tutorial-redis \
  -p 6379:6379 \
  -v redis_data:/data \
  redis:7-alpine redis-server --appendonly yes
```

## 기본 동작 확인

### Redis CLI 접속

```bash
# 방법 1: docker-compose 사용
docker-compose exec redis redis-cli

# 방법 2: Docker exec 사용
docker exec -it tutorial-redis redis-cli

# 외부에서 접속 (개발용)
redis-cli -p 6379
```

### 기본 데이터 조작

#### SET / GET (문자열 저장)
```redis
# 데이터 저장
SET mykey "Hello Redis"
SET counter 100

# 데이터 조회
GET mykey
# "Hello Redis" 반환

GET counter
# "100" 반환

# 존재하지 않는 키 조회
GET nonexist
# (nil) 반환
```

#### TTL (Time To Live - 만료시간 설정)
```redis
# 10초 후 자동 삭제
SET session:user:123 "token_xyz" EX 10

# 확인 (남은 시간)
TTL session:user:123
# 9, 8, 7... 카운트다운

# 만료 후 조회
GET session:user:123
# (nil) - 데이터 사라짐
```

#### LPUSH / LPOP (리스트 - 작업 큐)
```redis
# 작업을 큐에 추가 (맨 앞에 삽입)
LPUSH job_queue "job_1"
LPUSH job_queue "job_2"
LPUSH job_queue "job_3"

# 큐 확인
LRANGE job_queue 0 -1
# 1) "job_3"
# 2) "job_2"
# 3) "job_1"

# 작업 꺼내기 (FIFO)
LPOP job_queue
# "job_3"

LPOP job_queue
# "job_2"
```

#### HSET / HGET (해시 - 객체 저장)
```redis
# 사용자 정보 저장
HSET user:100 name "Shawn" email "shawn@mofl.com" role "CEO"

# 특정 필드 조회
HGET user:100 name
# "Shawn"

# 전체 조회
HGETALL user:100
# 1) "name"
# 2) "Shawn"
# 3) "email"
# 4) "shawn@mofl.com"
# 5) "role"
# 6) "CEO"
```

## Pub/Sub 테스트

### 개념
- **Publisher**: 메시지를 발행하는 주체
- **Subscriber**: 메시지를 구독하는 주체
- **Channel**: 메시지가 전달되는 경로

### 실습

#### 터미널 1: Subscriber (구독자)
```bash
# Redis CLI 첫 번째 세션
docker-compose exec redis redis-cli

# 채널 구독
SUBSCRIBE mofl:alerts

# 기다리는 상태...
# "Reading messages... (press Ctrl-C to quit)"
```

#### 터미널 2: Publisher (발행자)
```bash
# Redis CLI 두 번째 세션
docker-compose exec redis redis-cli

# 메시지 발행
PUBLISH mofl:alerts "System is down"
# 반환값: 1 (1명의 구독자가 받음)

PUBLISH mofl:alerts "System recovered"
# 반환값: 1

PUBLISH mofl:alerts "Database migration started"
# 반환값: 1
```

#### 결과 확인
터미널 1에서 다음 메시지를 볼 수 있습니다:
```
1) "message"
2) "mofl:alerts"
3) "System is down"

1) "message"
2) "mofl:alerts"
3) "System recovered"

1) "message"
2) "mofl:alerts"
3) "Database migration started"
```

### MOFL에서의 실제 사용
```javascript
// ai4/pubsub.js 예시
const redis = require('redis');
const client = redis.createClient({
  host: 'redis',
  port: 6379
});

// 작업 결과 발행
client.publish('ai:training:complete', JSON.stringify({
  job_id: 'job_123',
  status: 'completed',
  accuracy: 0.95
}));

// 클라이언트에서 수신
const subscriber = redis.createClient({
  host: 'redis',
  port: 6379
});

subscriber.subscribe('ai:training:complete', (message) => {
  console.log('수신:', JSON.parse(message));
  // 웹 클라이언트에 WebSocket으로 전달
});
```

## 모니터링 명령어

### INFO - 서버 상태 확인
```redis
# 전체 정보
INFO

# 클라이언트 정보
INFO clients
# 출력 예:
# # Clients
# connected_clients:2
# client_recent_max_input_buffer:2
# client_recent_max_output_buffer:0
# blocked_clients:0
```

### MONITOR - 실시간 명령어 감시
```redis
# 현재 실행되는 모든 명령어 감시
MONITOR

# 출력 예:
# "2026-03-11 10:00:01.234567 [127.0.0.1:12345] "ping""
# "2026-03-11 10:00:02.345678 [127.0.0.1:12346] "GET" "mykey""
# "2026-03-11 10:00:03.456789 [127.0.0.1:12347] "LPUSH" "queue" "job""

# 종료: Ctrl+C
```

### DBSIZE - 저장된 키 개수
```redis
DBSIZE
# (integer) 42

# 모든 키 확인
KEYS *
# 1) "mykey"
# 2) "session:user:123"
# 3) "job_queue"
# ... 등등

# 주의: 운영 환경에서는 큰 데이터셋에 성능 영향
```

### 메모리 사용량
```redis
INFO memory

# 주요 지표:
# used_memory:1234567  # 사용 중인 메모리 (바이트)
# used_memory_human:1.18M  # 읽기 쉬운 형식
# maxmemory:0  # 최대 메모리 (0=제한없음)
```

## 자주 쓰는 명령어

```bash
# Redis 실시간 모니터링
docker-compose exec redis redis-cli --stat

# 배경에서 INFO 주기적 출력
docker-compose exec redis bash -c 'while true; do redis-cli INFO | grep -E "connected|used_memory"; sleep 5; done'

# Redis 로그 확인
docker-compose logs redis

# Redis 백업 (RDB 파일)
docker-compose exec redis redis-cli BGSAVE

# 메모리 정리 (불필요한 데이터 제거)
docker-compose exec redis redis-cli FLUSHDB  # 현재 DB만
docker-compose exec redis redis-cli FLUSHALL  # 모든 DB

# 클라이언트 연결 목록
docker-compose exec redis redis-cli CLIENT LIST
```

## 우리 시스템과 연결해보기

### MOFL 아키텍처에서 Redis의 역할

```
┌─────────────────────────────────────────────────┐
│                  web_dashboard                   │
│              (실시간 업데이트 요청)                │
└────────────────┬────────────────────────────────┘
                 │ WebSocket / HTTP
┌────────────────▼────────────────────────────────┐
│                 API Server                       │
│          (작업 요청 → Redis에 저장)               │
└────────────────┬────────────────────────────────┘
                 │
         ┌───────▼────────┐
         │     REDIS      │
         │   job_queue    │
         └───────┬────────┘
                 │
        ┌────────▼──────────┐
        │  Worker Daemon    │
        │ (queue 감시 중)    │
        └────────┬──────────┘
                 │
        ┌────────▼──────────────┐
        │  AI Training Server   │
        │  (실제 작업 수행)      │
        └───────────────────────┘
```

### 개발 환경에서 시뮬레이션

#### 1단계: 작업 추가 시뮬레이션
```bash
docker-compose exec redis redis-cli

# 학습 작업 큐에 추가
LPUSH ai:training:queue "{\"job_id\": \"job_001\", \"model\": \"bert\", \"data\": \"training_set_1\"}"

# 확인
LLEN ai:training:queue
# (integer) 1
```

#### 2단계: 실시간 결과 구독
```bash
# 다른 터미널에서
docker-compose exec redis redis-cli
SUBSCRIBE ai:training:complete
```

#### 3단계: 작업 완료 시뮬레이션
```bash
# 또 다른 터미널에서 (worker 역할)
docker-compose exec redis redis-cli

# 작업 꺼내기
LPOP ai:training:queue
# "{\"job_id\": \"job_001\", \"model\": \"bert\", \"data\": \"training_set_1\"}"

# 작업 완료 알림
PUBLISH ai:training:complete "{\"job_id\": \"job_001\", \"status\": \"completed\", \"accuracy\": 0.92}"
```

## 장애 대응

### 1. Redis 응답 없음
```bash
# 증상: 명령어 입력 후 응답 없음

# 진단
docker-compose logs redis
# 에러 메시지 확인

# 복구
docker-compose restart redis

# 확인
docker-compose exec redis redis-cli PING
# "PONG" 반환되면 정상
```

### 2. 메모리 부족
```bash
# 증상: "OOM command not allowed"

# 확인
docker-compose exec redis redis-cli INFO memory
# used_memory와 maxmemory 비교

# 해결 방법 1: 정리
docker-compose exec redis redis-cli FLUSHDB

# 해결 방법 2: 메모리 제한 증대
# docker-compose.yml에서:
# command: redis-server --maxmemory 512mb --maxmemory-policy allkeys-lru
```

### 3. Pub/Sub 메시지 손실
```bash
# 원인: Redis의 Pub/Sub은 구독자가 없으면 메시지 손실
# (메시지가 전달되기 전에 발행되면 받을 수 없음)

# 해결책:
# 1. 지속적인 메시지가 필요 → Redis Streams 사용
# 2. 중요한 메시지 → Redis List + Pub/Sub 조합

# Redis Streams 예시
XADD ai:events "*" status "started" job_id "job_123"
XREAD COUNT 10 STREAMS ai:events 0
```

### 4. Pub/Sub 채널 이름 충돌
```bash
# 주의: 채널 이름은 신중하게 설계
# MOFL 컨벤션:
# - ai:training:complete  (AI 학습 완료)
# - ai:inference:done     (AI 추론 완료)
# - system:alert          (시스템 알림)
# - dashboard:update      (대시보드 업데이트)

# 채널 모니터링
PUBSUB CHANNELS
# 활성 채널 목록

PUBSUB NUMSUB ai:training:complete
# 해당 채널의 구독자 수
```

### 5. 느린 명령어 감지
```bash
# 느린 로그 확인 (기본값: 10ms 이상)
docker-compose exec redis redis-cli SLOWLOG GET 5

# 예시 출력:
# 1) 1) (integer) 10
#    2) (integer) 1678526401
#    3) (integer) 50234
#    4) 1) "KEYS"
#       2) "*"
#    5) "127.0.0.1:12345"

# 설정 변경
docker-compose exec redis redis-cli CONFIG SET slowlog-log-slower-than 1000
```

## 다음 단계

다음 튜토리얼에서는 **NFS** (Network File System)를 학습합니다.
Redis가 메모리 기반 빠른 저장소라면, NFS는 **네트워크를 통한 파일 공유**입니다.

**Redis 핵심 정리**:
- ✅ **초고속 인메모리 저장소** - 데이터베이스보다 빠름
- ✅ **Pub/Sub로 실시간 메시징** - 웹 대시보드 업데이트에 사용
- ✅ **작업 큐** - 작업을 Redis에 쌓고 worker가 처리
- ✅ **Stateless** - 재시작하면 데이터 사라짐 (문제없음)
- ✅ **MOFL ds0 서버에 배포** - 외부 포트 58022로 접속
