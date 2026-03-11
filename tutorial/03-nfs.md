# 03. NFS (Network File System) - 네트워크 파일 공유

## 목적
NFS는 **네트워크를 통해 파일 시스템을 공유**하는 기술입니다.
MOFL의 AI 서버들이 학습 데이터와 로그를 중앙 서버(ds0)에서 공유받아 사용합니다.

## 우리 시스템에서의 역할

| 역할 | 설명 |
|------|------|
| **AI 데이터 공유** | 모든 AI 서버가 동일한 학습 데이터에 접근 |
| **로그 중앙화** | ts_logs 디렉토리에서 학습 로그 수집 |
| **모델 저장소** | 학습된 AI 모델을 여러 서버에서 공유 |
| **백업 저장소** | AI 운영 데이터의 60일 이상 된 백업 보관 |

### MOFL 인프라의 NFS 구성

#### Primary NFS Server: ds0
```
ds0:/hdd_12      10.9TB 독립 디스크 (AI 모델 저장)
ds0:/hdd         일반 데이터 저장소
ds0:/data        AI 학습 데이터
ds0:/ts_logs     시계열 데이터 로그
ds0:/backup/operation  60일 이상 된 데이터 이관
```

#### Standby NFS Server: ds1
- Primary ds0 장애 시 대체 역할
- 동일한 디렉토리 구조 유지

### NFS 장애의 영향
```
ds0 NFS 장애
    ↓
┌───────────────────────────────────────┐
├─ daemon (작업 처리)         → 중단
├─ spark (데이터 처리)        → 중단
├─ AI 서버 (모델 학습)        → 중단
└─ web_dashboard (로그 조회)  → 조회 불가
```

**중요**: NFS 장애는 MOFL 전체 시스템에 영향을 미칩니다.

## 개발 서버에서 NFS 띄워보기

### 필수 조건
- Docker 설치
- sudo 권한 (NFS는 root 권한 필요)

### docker-compose.yml 작성

```yaml
version: '3.8'

services:
  # NFS Server (ds0 역할)
  nfs-server:
    image: ewocker/nfs-server:latest
    container_name: tutorial-nfs-server
    privileged: true
    cap_add:
      - SYS_ADMIN
      - NET_ADMIN
    ports:
      - "2049:2049"
      - "111:111"
      - "111:111/udp"
    volumes:
      - nfs_data:/export/data
      - nfs_models:/export/models
      - nfs_logs:/export/logs
    environment:
      - NFS_EXPORT_0=/export/data *(rw,fsid=0,insecure,no_subtree_check,async)
      - NFS_EXPORT_1=/export/models *(rw,fsid=1,insecure,no_subtree_check,async)
      - NFS_EXPORT_2=/export/logs *(rw,fsid=2,insecure,no_subtree_check,async)
    networks:
      - tutorial

  # NFS Client 테스트 컨테이너
  nfs-client:
    image: ubuntu:20.04
    container_name: tutorial-nfs-client
    depends_on:
      - nfs-server
    entrypoint: /bin/bash
    command: -c "sleep 3600"
    volumes:
      - nfs_mount_data:/mnt/data
      - nfs_mount_models:/mnt/models
      - nfs_mount_logs:/mnt/logs
    networks:
      - tutorial

volumes:
  nfs_data:
  nfs_models:
  nfs_logs:
  nfs_mount_data:
  nfs_mount_models:
  nfs_mount_logs:

networks:
  tutorial:
    driver: bridge
```

### 서비스 시작

```bash
# 필요한 패키지 설치 (호스트 머신)
sudo apt-get update
sudo apt-get install -y nfs-common

# 서비스 시작
docker-compose up -d

# 상태 확인
docker-compose ps
```

## NFS 마운트 테스트

### 방법 1: Docker 내부에서 마운트

```bash
# NFS 클라이언트 컨테이너 접속
docker-compose exec nfs-client bash

# 마운트 필요한 패키지 설치
apt-get update && apt-get install -y nfs-common

# NFS 마운트
# NFS 서버: nfs-server (docker-compose 내 서비스명)
# 포트: 2049

# 문제 해결을 위해 먼저 NFS 서버 확인
showmount -e nfs-server

# 마운트 실행
mount -t nfs nfs-server:/export/data /mnt/data
mount -t nfs nfs-server:/export/models /mnt/models
mount -t nfs nfs-server:/export/logs /mnt/logs

# 마운트 확인
mount | grep nfs
df -h | grep nfs

# 정상이면:
# nfs-server:/export/data on /mnt/data type nfs4 (rw,relatime,vers=4.2,...)
# nfs-server:/export/models on /mnt/models type nfs4 (rw,relatime,vers=4.2,...)
# nfs-server:/export/logs on /mnt/logs type nfs4 (rw,relatime,vers=4.2,...)
```

### 방법 2: 호스트 머신에서 마운트

```bash
# 호스트에서 NFS 서버 확인
showmount -e 127.0.0.1

# 마운트 위치 생성
mkdir -p ~/nfs/data ~/nfs/models ~/nfs/logs

# 마운트
sudo mount -t nfs 127.0.0.1:/export/data ~/nfs/data
sudo mount -t nfs 127.0.0.1:/export/models ~/nfs/models
sudo mount -t nfs 127.0.0.1:/export/logs ~/nfs/logs

# 확인
df -h | grep nfs
```

## 기본 동작 확인

### 데이터 쓰기 및 읽기 테스트

```bash
# NFS 클라이언트 컨테이너에서 실행

# 1. 데이터 디렉토리에 파일 작성
echo "AI 학습 데이터 샘플" > /mnt/data/sample_dataset.txt
echo "모델 v1.0 저장됨" > /mnt/models/model_v1.bin

# 2. 파일 확인
ls -la /mnt/data/
ls -la /mnt/models/

# 3. 읽기 테스트
cat /mnt/data/sample_dataset.txt
cat /mnt/models/model_v1.bin

# 4. 파일 속성 확인
stat /mnt/data/sample_dataset.txt
# 출력 예:
#   File: /mnt/data/sample_dataset.txt
#   Size: 27        Blocks: 8          IO Block: 1048576 regular file
```

### 대용량 파일 처리

```bash
# 로그 파일 시뮬레이션 (AI 학습 로그)
dd if=/dev/zero of=/mnt/logs/training_log_2026_03_11.log bs=1M count=100
# 100MB 파일 생성 (~3초)

# 생성 확인
ls -lh /mnt/logs/training_log*.log

# 읽기 속도 테스트
time cat /mnt/logs/training_log_2026_03_11.log > /dev/null
# 약 0.x초 소요 (네트워크 속도에 따라 다름)

# 파일 삭제
rm /mnt/logs/training_log_2026_03_11.log
```

### 동시 접근 테스트

#### 터미널 1: 데이터 쓰기
```bash
# NFS에 계속 쓰기
cd /mnt/data
for i in {1..100}; do
  echo "Training step $i" >> training_progress.log
  sleep 0.1
done
```

#### 터미널 2: 동시에 읽기
```bash
# 다른 터미널에서 같은 파일 읽기
cd /mnt/data
while true; do
  tail -5 training_progress.log
  sleep 0.5
done
```

**결과**: 두 작업이 동시에 진행되며, 읽기가 최신 데이터를 반영합니다.

## SSH 터널링을 통한 NFS 마운트

MOFL의 일부 서버는 **내부 IP가 없어서** 직접 NFS 접근이 불가능합니다.
SSH 터널링을 사용하여 NFS에 접근합니다.

### 구조
```
┌────────────────────┐         ┌────────────────┐         ┌──────────────┐
│   외부 AI 서버     │         │  Jump Server   │         │  ds0 (NFS)   │
│  (내부IP 없음)     │─SSH───▶│  (접근 가능)    │─NFS───▶│  :2049       │
└────────────────────┘         └────────────────┘         └──────────────┘
```

### 설정 (개념)

```bash
# SSH 터널 구성
ssh -L 2049:ds0:2049 jump-server

# 로컬에서 NFS 마운트
mount -t nfs localhost:/export/data /mnt/data
```

[TODO: 엔지니어 확인 필요]
- Jump Server 정보 (호스트명, IP)
- SSH 키 위치
- NFS 경로 상세 정보

## 우리 시스템과 연결해보기

### MOFL AI 데이터 흐름

```
┌─────────────────────────────────────────────┐
│          데이터 입수 (외부)                  │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────▼─────────────────────────┐
│    data_ingestion 서비스                      │
│    (데이터 수집 및 전처리)                     │
└────────────────────┬─────────────────────────┘
                     │
         ┌───────────▼──────────┐
         │  ds0 NFS:/data       │  ← 데이터 저장
         │  (학습 데이터)        │
         └───────────┬──────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
    ┌───▼──────┐            ┌───▼──────┐
    │ AI 학습  │            │ AI 추론  │
    │ 서버 1,2,3│            │ 서버 A,B │
    │ ↓        │            │ ↓        │
    │ 모델학습  │            │ 예측실행 │
    └───┬──────┘            └───┬──────┘
        │                        │
    ┌───▼────────────────────────▼──┐
    │  ds0 NFS:/hdd_12 (모델 저장)   │
    │  ds0 NFS:/ts_logs (로그 저장)   │
    └─────────────────────────────────┘
```

### 개발 환경 시뮬레이션

#### 1단계: AI 데이터 준비
```bash
# NFS 클라이언트에서
cd /mnt/data

# 학습 데이터 시뮬레이션 (CSV 형식)
cat > training_data.csv << 'EOF'
id,feature1,feature2,label
1,10.5,20.3,A
2,15.2,25.1,B
3,12.8,22.4,A
4,18.9,28.7,C
5,14.3,24.2,B
EOF

# 확인
wc -l training_data.csv
cat training_data.csv
```

#### 2단계: AI 서버에서 데이터 접근 시뮬레이션
```bash
# 다른 NFS 클라이언트에서 (다른 AI 서버 역할)
cd /mnt/data

# 데이터 읽기
head training_data.csv

# 처리된 데이터 저장
cat >> training_data.csv << 'EOF'
6,16.1,26.5,A
7,19.3,29.1,C
EOF

# 모델 저장 (다른 경로)
cd /mnt/models
echo "Model trained on $(date)" > ai_model_v1.txt
echo "Accuracy: 0.95" >> ai_model_v1.txt
```

#### 3단계: 로그 수집
```bash
# 학습 로그 저장
cd /mnt/logs

cat > training_2026_03_11.log << 'EOF'
2026-03-11 10:00:00 - Training started
2026-03-11 10:01:00 - Epoch 1/100 - Loss: 0.8234
2026-03-11 10:02:00 - Epoch 2/100 - Loss: 0.7145
2026-03-11 10:03:00 - Epoch 3/100 - Loss: 0.6234
2026-03-11 10:04:00 - Training completed
EOF

# 확인
tail training_2026_03_11.log
```

## 자주 쓰는 명령어

### 마운트 관련
```bash
# NFS 서버 노출 경로 확인
showmount -e nfs-server

# 마운트된 디렉토리 확인
mount | grep nfs

# 마운트 정보 상세 조회
df -h | grep nfs

# 마운트 해제
umount /mnt/data

# 강제 마운트 해제 (필요시)
umount -f /mnt/data
```

### 파일 작업
```bash
# 디렉토리별 사용량 확인
du -sh /mnt/data/*
du -sh /mnt/models/*

# 전체 사용 공간
df -h /mnt/data

# 특정 확장자 파일 찾기
find /mnt/data -name "*.log" -type f

# 오래된 파일 찾기 (30일 이상)
find /mnt/data -name "*.log" -mtime +30

# 오래된 파일 정리 (60일 이상 → 백업으로 이동)
find /mnt/data -name "*.log" -mtime +60 \
  -exec mv {} /mnt/backup/operation/ \;
```

### NFS 성능 모니터링 (호스트)
```bash
# NFS 통계
nfsstat -c  # 클라이언트 통계
nfsstat -s  # 서버 통계

# 네트워크 I/O 모니터링
iotop -b -n 1 | grep nfs

# 느린 NFS 연산 확인
# 마운트 옵션 추가: timeo, retrans 조정
```

## 장애 대응

### 1. NFS 마운트 실패

```bash
# 증상: "mount.nfs: Connection refused"

# 진단
showmount -e nfs-server
# 응답 없음

docker-compose logs nfs-server
# 에러 메시지 확인

# 복구
docker-compose restart nfs-server
sleep 5

# 재마운트
umount /mnt/data || true
mount -t nfs nfs-server:/export/data /mnt/data
```

### 2. NFS 응답 없음 (Hang)

```bash
# 증상: 명령어 실행 후 멈춤

# 진단
mount | grep nfs
# hung이 아니면 괜찮음

# 복구 (강제 언마운트)
umount -f /mnt/data
umount -l /mnt/data  # Lazy unmount

# 서버 재시작
docker-compose restart nfs-server

# 재마운트
mount -t nfs nfs-server:/export/data /mnt/data
```

### 3. 권한 거부 (Permission Denied)

```bash
# 증상: "Permission denied"

# 원인: NFS 서버와 클라이언트의 UID/GID 불일치
# 또는 export 옵션 제한

# 확인
ls -n /mnt/data
# UID/GID 숫자로 표시

# docker-compose.yml 확인
# NFS_EXPORT 옵션에 rw 추가되어 있는지 확인
# NFS_EXPORT_0=/export/data *(rw,fsid=0,insecure,...)

# 재설정 후 재부팅
docker-compose down -v
docker-compose up -d
```

### 4. 용량 부족

```bash
# 증상: "No space left on device"

# 용량 확인
df -h /mnt/data
df -h /mnt/models

# 오래된 파일 정리
find /mnt/data -name "*.tmp" -delete
find /mnt/logs -name "*.log" -mtime +60 -delete

# 상세 확인
du -sh /mnt/data/* | sort -h
```

### 5. 네트워크 레이턴시 증가

```bash
# 증상: 파일 접근 속도 저하

# 성능 모니터링
time cat /mnt/data/large_file > /dev/null

# 마운트 옵션 조정 (빠른 네트워크)
umount /mnt/data
mount -t nfs -o rsize=8192,wsize=8192 \
  nfs-server:/export/data /mnt/data

# 마운트 옵션 조정 (느린 네트워크)
umount /mnt/data
mount -t nfs -o timeo=30,retrans=5 \
  nfs-server:/export/data /mnt/data
```

### 6. ds0 NFS 장애 시 ds1으로 전환

```bash
# 상황: ds0 NFS가 응답하지 않음
# 해결: ds1 standby NFS로 전환

# 현재 마운트 해제
umount -f /mnt/data
umount -f /mnt/models

# ds1에서 마운트 (standby 서버 사용)
mount -t nfs ds1:/export/data /mnt/data
mount -t nfs ds1:/export/models /mnt/models

# 확인
ls /mnt/data
ls /mnt/models

# 주의: ds1은 read-only일 수 있음
# [TODO: 엔지니어 확인 필요] - ds1 쓰기 권한 여부
```

## AI 운영 백업 전략

### 백업 자동화

```bash
# 60일 이상 된 데이터 정기적으로 backup으로 이관
# (cron job으로 실행)

CUTOFF_DATE=$(date -d "60 days ago" +%Y-%m-%d)

# /ts_logs에서 오래된 로그 이동
find /mnt/logs -name "*.log" -mtime +60 \
  -exec mv {} /mnt/backup/operation/ \;

# 이동 확인
ls -lh /mnt/backup/operation/
```

## 다음 단계

다음 튜토리얼에서는 **etcd** (분산 설정 저장소)를 학습합니다.
NFS가 파일 시스템 공유라면, etcd는 **서버 클러스터 상태를 공유**합니다.

**NFS 핵심 정리**:
- ✅ **네트워크 파일 공유** - 여러 서버가 동일 데이터 접근
- ✅ **AI 학습 데이터 공유** - /data, /ts_logs, /hdd_12
- ✅ **ds0 Primary, ds1 Standby** - 장애 시 자동 전환
- ✅ **SSH 터널링** - 내부IP 없는 서버에서도 접근 가능
- ✅ **60일 백업 정책** - 오래된 데이터는 /backup/operation으로 이관
