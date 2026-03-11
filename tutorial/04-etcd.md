# 04. etcd - 분산 설정 저장소

## 목적
etcd는 **분산 시스템의 설정과 상태를 저장하는 키-밸류 저장소**입니다.
여러 서버로 이루어진 MOFL 클러스터의 "뇌" 역할을 합니다.

## 우리 시스템에서의 역할

| 역할 | 설명 |
|------|------|
| **클러스터 상태 관리** | 어떤 서버가 정상/장애 상태인지 추적 |
| **Patroni와 통합** | PostgreSQL HA (고가용성) 관리 |
| **서비스 디스커버리** | API 서버, Worker 등 서비스 위치 관리 |
| **분산 락** | 동시성 제어 (여러 서버가 동시에 작업하지 않도록) |
| **설정 동기화** | 모든 서버에 동일한 설정 배포 |

### MOFL에서의 etcd 사용

```
┌─────────────────────────────────────┐
│         MOFL 클러스터 상태            │
│  - PostgreSQL HA (Primary/Standby)  │
│  - Redis 노드 상태                   │
│  - Worker 상태                       │
│  - 배포 설정                         │
└─────────────────────────────────────┘
           ↑ 관리 by
        etcd 클러스터
```

### IaC (Infrastructure as Code)
- **레포지토리**: infra-ansible
- **관리 방식**: Ansible playbook으로 자동 배포
- [TODO: 엔지니어 확인 필요] - 정확한 경로 및 playbook 파일명

## 개발 서버에서 띄워보기

### docker-compose.yml 작성

```yaml
version: '3.8'

services:
  etcd:
    image: quay.io/coreos/etcd:v3.5.9
    container_name: tutorial-etcd
    environment:
      - ETCD_LISTEN_CLIENT_URLS=http://0.0.0.0:2379
      - ETCD_ADVERTISE_CLIENT_URLS=http://etcd:2379
      - ETCD_INITIAL_ADVERTISE_PEER_URLS=http://etcd:2380
      - ETCD_LISTEN_PEER_URLS=http://0.0.0.0:2380
      - ETCD_INITIAL_CLUSTER=etcd=http://etcd:2380
      - ETCD_INITIAL_CLUSTER_STATE=new
      - ETCD_INITIAL_CLUSTER_TOKEN=etcd-cluster
      - ETCD_NAME=etcd
    ports:
      - "2379:2379"
      - "2380:2380"
    volumes:
      - etcd_data:/etcd-data
    command: etcd --data-dir=/etcd-data
    networks:
      - tutorial
    healthcheck:
      test: ["CMD", "etcdctl", "--endpoints=http://localhost:2379", "endpoint", "health"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  etcd_data:

networks:
  tutorial:
    driver: bridge
```

### 서비스 시작

```bash
# 서비스 시작
docker-compose up -d

# 상태 확인
docker-compose ps
# STATUS가 "healthy" 상태인지 확인

# 헬스 체크
docker-compose exec etcd etcdctl endpoint health
# {"health":"true"} 반환되면 정상
```

## etcdctl 설치 및 기본 동작

### etcdctl 설치

```bash
# 방법 1: Docker에 포함된 etcdctl 사용
docker-compose exec etcd etcdctl [명령어]

# 방법 2: 호스트에 etcdctl 설치
ETCD_VERSION=v3.5.9
wget -q --show-progress \
  "https://github.com/etcd-io/etcd/releases/download/${ETCD_VERSION}/etcd-${ETCD_VERSION}-linux-amd64.tar.gz"
tar xzf etcd-${ETCD_VERSION}-linux-amd64.tar.gz
sudo install etcd-${ETCD_VERSION}-linux-amd64/etcdctl /usr/local/bin/

# 확인
etcdctl version
# etcdctl version: 3.5.9
```

## 기본 동작 확인

### 단일 노드 설정

#### 키-값 저장 (PUT)
```bash
# 문법
etcdctl --endpoints=http://localhost:2379 put [key] [value]

# 예시: MOFL 설정 저장
etcdctl --endpoints=http://localhost:2379 put mofl/redis/host "redis.ds0.internal"
etcdctl --endpoints=http://localhost:2379 put mofl/redis/port "6379"
etcdctl --endpoints=http://localhost:2379 put mofl/postgres/primary "postgres-01.internal"
etcdctl --endpoints=http://localhost:2379 put mofl/postgres/standby "postgres-02.internal"

# 응답
# OK
```

#### 키-값 조회 (GET)
```bash
# 단일 키 조회
etcdctl --endpoints=http://localhost:2379 get mofl/redis/host
# mofl/redis/host
# redis.ds0.internal

# 모든 키 조회 (prefix)
etcdctl --endpoints=http://localhost:2379 get --prefix mofl/

# 모든 키 조회 (상세)
etcdctl --endpoints=http://localhost:2379 get --prefix mofl/ --print-value-only=false
```

#### 키 삭제 (DEL)
```bash
# 단일 키 삭제
etcdctl --endpoints=http://localhost:2379 del mofl/redis/port

# 여러 키 삭제 (prefix)
etcdctl --endpoints=http://localhost:2379 del --prefix mofl/redis/
```

#### 조건부 작업 (--rev)
```bash
# 특정 revision부터 조회
etcdctl --endpoints=http://localhost:2379 get --prefix mofl/ --rev=2

# 특정 revision 시점으로 되돌리기
# (etcd는 version control 지원)
```

### 실습: MOFL 설정 계층 구조

```bash
# 디렉토리 구조처럼 사용 (사실은 단순 문자열 키)
# mofl/
#   ├── redis/
#   │   ├── host
#   │   ├── port
#   │   └── replicas
#   ├── postgres/
#   │   ├── primary
#   │   ├── standby
#   │   └── backup_path
#   └── ai/
#       ├── nfs_path
#       └── model_registry

# Redis 설정
etcdctl --endpoints=http://localhost:2379 put mofl/redis/host "redis.internal"
etcdctl --endpoints=http://localhost:2379 put mofl/redis/port "6379"
etcdctl --endpoints=http://localhost:2379 put mofl/redis/replicas "2"

# PostgreSQL 설정
etcdctl --endpoints=http://localhost:2379 put mofl/postgres/primary "pg-primary.internal"
etcdctl --endpoints=http://localhost:2379 put mofl/postgres/standby "pg-standby.internal"
etcdctl --endpoints=http://localhost:2379 put mofl/postgres/backup_path "/backup/postgres"

# AI 설정
etcdctl --endpoints=http://localhost:2379 put mofl/ai/nfs_path "/mnt/nfs_data"
etcdctl --endpoints=http://localhost:2379 put mofl/ai/model_registry "harbor.internal/mofl/models"

# 전체 조회
etcdctl --endpoints=http://localhost:2379 get --prefix mofl/ --print-value-only=false
```

### 편의를 위한 alias 설정

```bash
# 쉘 rc 파일에 추가 (~/.bashrc 또는 ~/.zshrc)
alias etcdctl='etcdctl --endpoints=http://localhost:2379'

# 이후 간단히 사용
etcdctl get --prefix mofl/
```

## Patroni와 etcd 통합

### Patroni가 etcd를 사용하는 이유

Patroni는 PostgreSQL의 HA(High Availability)를 관리합니다.
etcd를 사용하여:

1. **Primary 선택**: 클러스터에서 누가 Primary(쓰기 가능)인지 결정
2. **Standby 관리**: Primary 장애 시 Standby로 자동 전환
3. **상태 추적**: 각 노드의 정상/장애 상태 모니터링

### etcd에 저장되는 Patroni 정보

```
/patroni/
├── scope/mofl      (클러스터 이름)
│   ├── leader      (현재 Primary: "pg-primary-01")
│   ├── members
│   │   ├── pg-primary-01
│   │   └── pg-standby-01
│   └── history     (장애 전환 기록)
```

### 개발 환경에서 시뮬레이션

```bash
# Patroni 클러스터 상태 저장
etcdctl put /patroni/mofl/scope/leader "pg-primary-01"
etcdctl put /patroni/mofl/members/pg-primary-01 "primary"
etcdctl put /patroni/mofl/members/pg-standby-01 "replica"

# 상태 조회
etcdctl get --prefix /patroni/

# Primary 장애 시뮬레이션 (Standby로 승격)
etcdctl put /patroni/mofl/scope/leader "pg-standby-01"
etcdctl put /patroni/mofl/members/pg-standby-01 "primary"

# 확인
etcdctl get /patroni/mofl/scope/leader
# /patroni/mofl/scope/leader
# pg-standby-01
```

## 클러스터 상태 확인

### 멤버 정보 조회

```bash
# 클러스터 멤버 목록
docker-compose exec etcd etcdctl member list

# 출력 예:
# 8e9e05c52164694d, started, etcd, http://etcd:2380, http://etcd:2379, false
```

### 엔드포인트 헬스 체크

```bash
# 엔드포인트 상태
etcdctl --endpoints=http://localhost:2379 endpoint health

# 출력 예:
# http://localhost:2379, healthy, successfully committed proposal: took = 15.891749ms

# 여러 엔드포인트 확인
etcdctl --endpoints=http://etcd1:2379,http://etcd2:2379,http://etcd3:2379 endpoint health
```

### 데이터베이스 통계

```bash
# etcd 버전
etcdctl version

# 클러스터 통계
docker-compose exec etcd etcdctl --write-out=table member list

# 데이터 크기
docker-compose exec etcd ls -lh /etcd-data/
```

## 자주 쓰는 명령어

### 기본 CRUD

```bash
# Put (저장/수정)
etcdctl put key "value"
etcdctl put key "new value"  # 덮어쓰기

# Get (조회)
etcdctl get key
etcdctl get --prefix key/  # prefix 조회

# Del (삭제)
etcdctl del key
etcdctl del --prefix key/  # prefix 삭제

# 트랜잭션 (여러 명령어 원자성 보장)
etcdctl txn
# 예시:
# if value("key1") = "value1"
# then
#   put key2 new_value2
# else
#   put key3 new_value3
```

### 모니터링

```bash
# 키 변경 감시 (watch)
etcdctl watch mofl/redis/host
# 다른 터미널에서 값 변경하면 즉시 감지

# 여러 키 감시
etcdctl watch --prefix mofl/

# 과거 값 모니터링
etcdctl watch --prev-kv mofl/redis/port
# 변경 전후 값 모두 표시
```

### 성능 모니터링

```bash
# Slow queries
docker-compose exec etcd etcdctl --write-out=json alarm list

# 메모리 사용량
docker-compose exec etcd etcdctl member list --write-out=table

# Revision 정보 (변경 이력)
etcdctl get --prefix mofl/ --print-value-only=false --write-out=table
```

### 백업 및 복구

```bash
# 스냅샷 백업
etcdctl snapshot save backup.db

# 백업 상태 확인
etcdctl snapshot status backup.db

# 복구 (다른 인스턴스에)
etcdctl snapshot restore --data-dir=/new-etcd-data backup.db
```

## 우리 시스템과 연결해보기

### MOFL 전체 아키텍처에서 etcd의 위치

```
┌──────────────────────────────────────────────┐
│          MOFL 시스템 전체                     │
├──────────────────────────────────────────────┤
│  1. API 서버 (web API, 요청 처리)            │
│     ↓ 설정 조회                              │
│  2. etcd (⭐ 중앙 설정 저장소)                │
│     ├─ Patroni (PostgreSQL HA 관리)         │
│     ├─ Redis 위치                           │
│     ├─ Worker 상태                          │
│     └─ 배포 설정                            │
│  3. 여러 데이터베이스/서비스                  │
│     ├─ PostgreSQL (Primary/Standby)         │
│     ├─ Redis                                │
│     └─ 여러 AI 서버                          │
└──────────────────────────────────────────────┘
```

### 개발 환경에서 시뮬레이션

#### 1단계: MOFL 클러스터 설정 저장

```bash
# 기본 설정
etcdctl put mofl/version "1.0.0"
etcdctl put mofl/env "development"

# Redis 설정
etcdctl put mofl/redis/master "redis-01.internal"
etcdctl put mofl/redis/port "6379"
etcdctl put mofl/redis/replicas "redis-02,redis-03"

# PostgreSQL HA 설정 (Patroni)
etcdctl put mofl/postgresql/primary "pg-primary"
etcdctl put mofl/postgresql/standby "pg-standby"
etcdctl put mofl/postgresql/vip "10.0.0.100"  # Virtual IP

# NFS 설정
etcdctl put mofl/nfs/server "ds0.internal"
etcdctl put mofl/nfs/data_path "/data"
etcdctl put mofl/nfs/models_path "/hdd_12"

# API 서버 설정
etcdctl put mofl/api/host "api.internal"
etcdctl put mofl/api/port "8000"

# Worker/Daemon 설정
etcdctl put mofl/worker/count "3"
etcdctl put mofl/worker/queue "mofl:jobs"

# 배포 설정
etcdctl put mofl/deploy/image_registry "harbor.internal"
etcdctl put mofl/deploy/namespace "mofl"
etcdctl put mofl/deploy/replicas "3"
```

#### 2단계: 애플리케이션에서 설정 읽기 시뮬레이션

```bash
# API 서버가 시작될 때 설정 로드
echo "=== API 서버 시작 ==="
echo "Redis 연결:"
etcdctl get mofl/redis/master
etcdctl get mofl/redis/port

echo "PostgreSQL 연결:"
etcdctl get mofl/postgresql/primary

echo "NFS 마운트:"
etcdctl get mofl/nfs/server
```

#### 3단계: 동적 설정 변경

```bash
# 새로운 Redis 복제본 추가
etcdctl put mofl/redis/replicas "redis-02,redis-03,redis-04"

# 변경 감지 (다른 터미널에서 watch 중이면 즉시 감지)
etcdctl watch mofl/redis/replicas

# Worker 수 증가
etcdctl put mofl/worker/count "5"

# 배포 이미지 업그레이드
etcdctl put mofl/deploy/image_registry "harbor.internal:v2.0"
```

## 장애 대응

### 1. etcd 응답 없음

```bash
# 증상: "context deadline exceeded" 에러

# 상태 확인
docker-compose logs etcd

# 재시작
docker-compose restart etcd

# 헬스 체크
docker-compose exec etcd etcdctl endpoint health
```

### 2. etcd 데이터 손상

```bash
# 증상: "hash conflict" 에러

# 진단
docker-compose exec etcd etcdctl alarm list
# NOSPACE 또는 CORRUPT 알람

# 복구
docker-compose down -v
docker-compose up -d

# 주의: 데이터 손실 발생 가능
# 백업에서 복구해야 함
```

### 3. 클러스터 분할 (Split Brain)

```bash
# 증상: 여러 노드가 동시에 leader 역할

# 원인: 네트워크 분할로 etcd 클러스터 단절

# 복구:
# 1. 네트워크 연결 복구
# 2. etcd 클러스터 재시작
docker-compose restart etcd

# 3. 클러스터 멤버 재확인
etcdctl member list
```

### 4. 저장 공간 부족

```bash
# 증상: "database space exceeded"

# 용량 확인
docker-compose exec etcd df -h /etcd-data

# 정리
docker-compose exec etcd etcdctl compact $(docker-compose exec etcd etcdctl endpoint status --write-out=json | jq .[0].header.revision)

# 조각 모음
docker-compose exec etcd etcdctl defrag

# 재시작
docker-compose restart etcd
```

### 5. Patroni etcd 연결 실패

```bash
# 증상: PostgreSQL Primary/Standby 전환 안 됨

# etcd 상태 확인
etcdctl endpoint health

# Patroni 설정 확인
# /etc/patroni/patroni.yml에서 etcd 주소 확인

# Patroni 재시작
systemctl restart patroni

# 상태 확인
patronictl -c /etc/patroni/patroni.yml list
```

## 다음 단계

다음 튜토리얼에서는 **VPN** (Virtual Private Network)을 학습합니다.
etcd가 "내부 설정 저장소"라면, VPN은 "원격 접근 통로"입니다.

**etcd 핵심 정리**:
- ✅ **분산 설정 저장소** - MOFL 클러스터의 중앙 설정
- ✅ **Patroni와 통합** - PostgreSQL HA 관리
- ✅ **키-값 저장** - 설정을 계층적으로 관리
- ✅ **실시간 감시** - 설정 변경을 즉시 감지
- ✅ **높은 신뢰성** - 분산 합의 알고리즘으로 데이터 안전성 보장
