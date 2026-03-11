# 16. Harbor - Private Container Registry

## 목적
Harbor는 Docker 이미지를 안전하게 보관하고 관리하는 프라이빗 레지스트리입니다. Jenkins가 빌드한 이미지를 Harbor에 저장하고, 배포 서버에서 필요할 때 다운로드하여 사용합니다.

## 우리 시스템에서의 역할
- **이미지 저장소**: Jenkins에서 `docker build` 한 이미지 보관
- **배포 흐름**:
  - Jenkins: `docker build` → `docker push harbor.mofl.ai/mofl/web-dashboard:v1.0`
  - 배포 서버: `docker pull harbor.mofl.ai/mofl/web-dashboard:v1.0` → `docker run`
- **IaC 관리**: djds1의 mofl_infra 레포에 Harbor 구성 파일
- **장애 대응**: Harbor 고장 시 다른 서버의 이미지 레지스트리에서 가져와야 함 (시간 소요)

## 개발 서버에서 띄워보기

### 방법 1: Docker Compose (권장)

**docker-compose.yml** 생성:

```yaml
version: '3.8'

services:
  harbor:
    image: goharbor/harbor-core:latest
    container_name: harbor
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      HARBOR_ADMIN_PASSWORD: Admin@123
      POSTGRES_PASSWORD: postgres123
      HARBOR_DATA_VOLUME_PATH: /data
    volumes:
      - harbor_data:/data
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - harbor-network

  harbor-db:
    image: goharbor/harbor-db:latest
    container_name: harbor-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: registry
      POSTGRES_PASSWORD: postgres123
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - harbor-network

  harbor-redis:
    image: redis:latest
    container_name: harbor-redis
    restart: unless-stopped
    networks:
      - harbor-network

volumes:
  harbor_data:
  postgres_data:

networks:
  harbor-network:
    driver: bridge
```

```bash
docker-compose -f docker-compose.yml up -d
```

### 방법 2: 간단한 Docker 실행

```bash
docker run -d \
  --name harbor \
  -p 8080:80 \
  -p 8443:443 \
  -e HARBOR_ADMIN_PASSWORD=Admin@123 \
  -v harbor_data:/data \
  goharbor/harbor-core:latest
```

## 기본 동작 확인

### 1단계: Harbor Web UI 접속

- `http://localhost:8080` 접속
- Admin 로그인 (기본: admin / Admin@123)
- 왼쪽 메뉴: Projects → Create Project 클릭

### 2단계: 새 Project 생성

- **Project Name**: mofl
- **Public/Private**: Private
- **Create** 클릭

### 3단계: Docker Login

```bash
# 로컬 개발 환경에서
docker login localhost:8080
# 사용자명: admin
# 비밀번호: Admin@123
```

**SSL 경고 무시하기** (개발 환경):
```bash
# /etc/docker/daemon.json 수정 (Linux)
# 또는 Docker Desktop → Preferences → Docker Engine
{
  "insecure-registries": ["localhost:8080"]
}
```

### 4단계: 이미지 Push 테스트

```bash
# 기존 이미지를 Harbor 형식으로 태깅
docker tag nginx:latest localhost:8080/mofl/nginx:latest

# Harbor에 Push
docker push localhost:8080/mofl/nginx:latest

# Web UI에서 확인: Projects → mofl → nginx
```

### 5단계: 이미지 Pull 테스트

```bash
# 로컬에서 이미지 삭제
docker rmi localhost:8080/mofl/nginx:latest

# Harbor에서 Pull
docker pull localhost:8080/mofl/nginx:latest

# 확인
docker images | grep nginx
```

## 우리 시스템과 연결해보기

### MOFL 배포 흐름

#### Jenkins에서 Push (CI)

```groovy
pipeline {
    agent any

    environment {
        HARBOR_URL = 'harbor.mofl.ai'
        HARBOR_USER = credentials('harbor-username')
        HARBOR_PASS = credentials('harbor-password')
        IMAGE_REPO = '${HARBOR_URL}/mofl/web-dashboard'
    }

    stages {
        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE_REPO}:${BUILD_NUMBER} .'
            }
        }

        stage('Push to Harbor') {
            steps {
                sh '''
                    docker login -u $HARBOR_USER -p $HARBOR_PASS ${HARBOR_URL}
                    docker push ${IMAGE_REPO}:${BUILD_NUMBER}
                    docker tag ${IMAGE_REPO}:${BUILD_NUMBER} ${IMAGE_REPO}:latest
                    docker push ${IMAGE_REPO}:latest
                '''
            }
        }
    }
}
```

#### 배포 서버에서 Pull (CD)

```bash
#!/bin/bash
# deploy.sh

HARBOR_URL="harbor.mofl.ai"
IMAGE="$HARBOR_URL/mofl/web-dashboard:latest"
CONTAINER_NAME="web-dashboard"

# Harbor 로그인
docker login -u $HARBOR_USER -p $HARBOR_PASS $HARBOR_URL

# 최신 이미지 Pull
docker pull $IMAGE

# 기존 컨테이너 중지 및 삭제
docker stop $CONTAINER_NAME || true
docker rm $CONTAINER_NAME || true

# 새 컨테이너 실행
docker run -d \
  --name $CONTAINER_NAME \
  -p 3000:3000 \
  --env-file /app/.env \
  $IMAGE

echo "Deployment completed"
```

## 자주 쓰는 명령어

```bash
# Harbor 로그인
docker login harbor.mofl.ai

# 이미지 목록 확인 (로컬)
docker images | grep harbor

# Harbor의 모든 이미지 나열
curl -u admin:password -H "Accept: application/json" \
  https://harbor.mofl.ai/api/v2.0/projects

# 특정 Project의 repositories 확인
curl -u admin:password \
  https://harbor.mofl.ai/api/v2.0/projects/mofl/repositories

# 이미지에 Tag 추가
docker tag harbor.mofl.ai/mofl/service:v1.0 harbor.mofl.ai/mofl/service:latest

# 태그된 이미지 Push
docker push harbor.mofl.ai/mofl/service:latest

# Harbor 용량 확인
docker exec harbor curl -s http://localhost/api/v2.0/statistics

# 이미지 삭제 (Web UI에서 수행 권장)
curl -u admin:password -X DELETE \
  https://harbor.mofl.ai/api/v2.0/projects/mofl/repositories/service/artifacts/v1.0
```

## 장애 대응

### 1. Harbor 접속 불가
```
Error: Failed to connect to harbor.mofl.ai
```
**확인 사항**:
- Harbor 컨테이너 상태: `docker ps | grep harbor`
- 방화벽: `telnet harbor.mofl.ai 443`
- DNS: `nslookup harbor.mofl.ai`

### 2. Push 실패 - 인증 오류
```
Error: unauthorized: authentication required
```
**해결**:
```bash
# 로그인 다시 시도
docker logout harbor.mofl.ai
docker login harbor.mofl.ai
# 사용자명/비밀번호 재입력
```

### 3. Push 실패 - Quota 초과
```
Error: Project quota exceeded
```
**해결**: 오래된 이미지 삭제
- Web UI: Projects → mofl → 레포지토리 → 이미지 선택 → Delete
- 또는 CLI: `curl -u admin:password -X DELETE https://harbor.mofl.ai/api/v2.0/projects/mofl/repositories/...`

### 4. 이미지 Pull 느림 (네트워크 문제)
```bash
# 다른 서버의 로컬 레지스트리에서 Export
docker save harbor.mofl.ai/mofl/service:latest -o service.tar
scp service.tar backup-server:/tmp/
ssh backup-server docker load -i /tmp/service.tar
```

### 5. Harbor DB 손상
```bash
# DB 백업
docker exec harbor-db pg_dump -U postgres registry > harbor_backup.sql

# DB 복구
docker exec -i harbor-db psql -U postgres registry < harbor_backup.sql
```

[TODO: 엔지니어 확인 필요]
- djds1 mofl_infra의 Harbor IaC 파일 경로
- 실제 Harbor 크레덴셜
- 백업 및 복구 절차
- 이미지 retention policy 설정
