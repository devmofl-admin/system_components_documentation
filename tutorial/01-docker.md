# 01. Docker & Docker Compose 기초

## 목적
Docker는 애플리케이션을 **컨테이너**라는 격리된 환경에 담아 어디서나 동일하게 실행하는 기술입니다.
MOFL의 거의 모든 서비스(Redis, PostgreSQL, API 서버 등)가 Docker 컨테이너로 실행됩니다.

## 우리 시스템에서의 역할

| 역할 | 설명 |
|------|------|
| **서비스 배포** | 모든 MOFL 서비스를 일관된 방식으로 배포 |
| **개발-운영 동일성** | 개발 서버와 운영 서버에서 동일한 환경 보장 |
| **스케일링** | 필요시 여러 컨테이너 실행으로 성능 향상 |
| **이미지 관리** | Harbor(사내 private registry)에서 이미지 관리 |

## 설치 확인

### Docker 설치 확인
```bash
docker --version
# Docker version 20.10.x 이상 필요

docker run hello-world
# 정상이면: "Hello from Docker!" 출력
```

### Docker Compose 설치 확인
```bash
docker-compose --version
# Docker Compose version 2.x 이상 필요
```

## 기본 개념

### 1. 이미지 (Image)
- **정의**: 애플리케이션 실행에 필요한 모든 것을 담은 "설계도"
- **비유**: 요리 레시피
- **예시**: `redis:7-alpine` (Redis 7.0 버전)
- **확인**: `docker images`

### 2. 컨테이너 (Container)
- **정의**: 이미지를 실제로 실행한 인스턴스
- **비유**: 요리로 만든 음식
- **특징**: 독립적인 프로세스, 자신의 네트워크/스토리지 격리
- **확인**: `docker ps`

### 3. 볼륨 (Volume)
- **정의**: 컨테이너 외부에 데이터를 저장하는 방식
- **용도**: 컨테이너 삭제 후에도 데이터 보존
- **예시**: Redis 데이터, 로그 파일
```yaml
volumes:
  - redis_data:/data  # 이름있는 볼륨
  - ./logs:/var/log   # 호스트 경로 마운트
```

### 4. 네트워크 (Network)
- **정의**: 컨테이너 간 통신을 위한 네트워크
- **용도**: Redis, PostgreSQL 등 여러 컨테이너가 통신
- **예시**: `docker-compose`에서 같은 파일의 서비스들은 자동으로 같은 네트워크 사용

## Docker 기본 명령어

### 컨테이너 실행
```bash
# 기본 형식
docker run [옵션] [이미지이름] [명령]

# 예시: nginx 웹서버 실행
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  nginx:latest

# 옵션 설명
# -d: 백그라운드 실행
# --name: 컨테이너 이름 지정
# -p 8080:80: 호스트 8080 포트 → 컨테이너 80 포트 매핑
```

### Docker Compose 사용
```bash
# 서비스 시작 (docker-compose.yml 파일 필요)
docker-compose up -d

# 로그 확인
docker-compose logs -f [서비스이름]

# 서비스 중지
docker-compose down

# 서비스 재시작
docker-compose restart [서비스이름]
```

## Dockerfile 읽는 법

```dockerfile
# 기본 이미지 지정
FROM redis:7-alpine

# 패키지 설치 (선택적)
RUN apk add --no-cache curl

# 파일 복사
COPY config.conf /etc/redis/

# 포트 노출
EXPOSE 6379

# 서비스 시작
CMD ["redis-server", "/etc/redis/config.conf"]
```

| 명령어 | 설명 |
|--------|------|
| `FROM` | 기본 이미지 지정 |
| `RUN` | 이미지 빌드 중 실행할 명령어 |
| `COPY` | 호스트 파일 → 컨테이너 |
| `EXPOSE` | 컨테이너가 사용할 포트 (실제 포트 오픈 X) |
| `CMD` | 컨테이너 시작 시 실행할 명령어 |
| `ENV` | 환경변수 설정 |
| `WORKDIR` | 작업 디렉토리 설정 |

## MOFL에서의 Docker Registry

### Harbor (사내 Private Registry)
- **위치**: `harbor.mofl.internal` [TODO: 엔지니어 확인 필요]
- **용도**: 사내 Docker 이미지 저장소
- **이미지 풀 예시**: `harbor.mofl.internal/mofl/redis-worker:latest`
- **로그인**:
```bash
docker login harbor.mofl.internal
# username, password 입력
```

## 실습 1: nginx 컨테이너 띄워보기

### 목표
간단한 웹서버(nginx)를 Docker로 실행하고 브라우저에서 접속

### docker-compose.yml 작성
```yaml
version: '3.8'

services:
  nginx:
    image: nginx:latest
    container_name: tutorial-nginx
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
    networks:
      - tutorial

networks:
  tutorial:
    driver: bridge
```

### 실행
```bash
# 현재 디렉토리에 docker-compose.yml 저장

# 간단한 index.html 생성
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<body>
  <h1>Hello MOFL! Docker 첫 번째 성공!</h1>
</body>
</html>
EOF

# 서비스 시작
docker-compose up -d

# 확인
docker-compose ps
# STATUS가 "Up" 상태인지 확인

# 브라우저에서 접속
# http://localhost:8080
# 또는 터미널에서
curl http://localhost:8080
```

### 종료
```bash
docker-compose down
```

## 실습 2: 간단한 Dockerfile 작성

### 목표
커스텀 Dockerfile을 작성하여 이미지 빌드 및 실행

### 파일 구조
```
myapp/
├── Dockerfile
├── app.sh
└── docker-compose.yml
```

### Dockerfile 작성
```dockerfile
FROM alpine:latest

RUN apk add --no-cache bash curl

COPY app.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/app.sh

WORKDIR /app

CMD ["app.sh"]
```

### app.sh 작성
```bash
#!/bin/bash
echo "=== MOFL 시스템 점검 ==="
echo "시간: $(date)"
echo "메모리 사용량: $(free -h)"
sleep 10
```

### docker-compose.yml 작성
```yaml
version: '3.8'

services:
  myapp:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: tutorial-myapp
    networks:
      - tutorial

networks:
  tutorial:
    driver: bridge
```

### 빌드 및 실행
```bash
# 이미지 빌드
docker-compose build

# 컨테이너 실행
docker-compose up

# 로그 확인
docker-compose logs myapp

# 종료
docker-compose down
```

## 자주 쓰는 명령어

### 상태 확인
```bash
# 실행 중인 컨테이너 확인
docker ps

# 모든 컨테이너 확인 (중지된 것도 포함)
docker ps -a

# 로컬 이미지 목록
docker images

# 컨테이너 상세 정보
docker inspect [컨테이너ID]
```

### 로그 및 모니터링
```bash
# 실시간 로그
docker logs -f [컨테이너ID]

# 최근 100줄만
docker logs --tail 100 [컨테이너ID]

# 실시간 리소스 사용량
docker stats

# 디스크 사용량
docker system df
```

### 컨테이너 조작
```bash
# 컨테이너 내부에서 명령어 실행
docker exec -it [컨테이너ID] /bin/bash

# 파일 복사
docker cp [컨테이너ID]:/app/file.txt ./local-file.txt

# 컨테이너 리소스 제한 조회
docker stats [컨테이너ID]
```

### 정리 및 최적화
```bash
# 중지된 컨테이너 제거
docker container prune

# 사용하지 않는 이미지 제거
docker image prune

# 전체 정리 (사용하지 않는 모든 것)
docker system prune -a

# 로컬 이미지에 태그 붙이기
docker tag [이미지ID] harbor.mofl.internal/myimage:v1.0
```

## 장애 대응

### 1. 컨테이너가 계속 재시작되는 경우
```bash
# 원인: 앱 실행 실패, 메모리 부족 등
# 대응:
docker logs [컨테이너ID]  # 에러 메시지 확인
docker inspect [컨테이너ID]  # RestartCount 확인

# docker-compose인 경우
docker-compose logs [서비스이름]
```

### 2. 포트 충돌
```bash
# 증상: "port is already allocated"
# 원인: 같은 포트를 사용하는 다른 프로세스 존재

# 포트 사용 확인
sudo lsof -i :8080

# 해결: 다른 포트로 변경
# docker-compose.yml에서 ports: - "8081:80" 변경
```

### 3. 디스크 부족
```bash
# 증상: "no space left on device"
docker system df  # 전체 사용량 확인
docker system prune -a  # 사용하지 않는 리소스 제거
```

### 4. 네트워크 연결 실패
```bash
# 컨테이너 간 통신 확인
docker network ls  # 네트워크 목록
docker network inspect [네트워크이름]  # 연결된 컨테이너 확인

# docker-compose: 같은 파일 내 서비스는 자동으로 같은 네트워크 사용
# 서비스명으로 호스트명 자동 할당 (예: redis:6379)
```

### 5. 이미지 풀 실패 (Harbor)
```bash
# 증상: "image not found" 또는 "unauthorized"
docker login harbor.mofl.internal  # 재로그인
docker pull harbor.mofl.internal/mofl/image:tag  # 수동 다운로드 시도

# 네트워크 확인
ping harbor.mofl.internal
```

## 다음 단계

다음 튜토리얼에서는 각 MOFL 시스템 컴포넌트(Redis, PostgreSQL, NFS 등)를
Docker Compose로 실행하고 동작을 확인해봅니다.

**주요 개념 정리**:
- ✅ Docker 이미지 = "설계도"
- ✅ Docker 컨테이너 = "실행 중인 인스턴스"
- ✅ Docker Compose = "여러 컨테이너를 함께 관리하는 도구"
- ✅ Harbor = "MOFL의 이미지 저장소"
