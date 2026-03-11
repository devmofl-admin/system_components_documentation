# 17. Traefik - Reverse Proxy & Load Balancer

## 목적
Traefik은 역방향 프록시(Reverse Proxy)로, 들어오는 요청을 올바른 서비스로 라우팅합니다. MOFL에서는 `*.mofl.ai` 도메인 기반으로 요청을 분산 관리합니다.

## 우리 시스템에서의 역할
- **도메인 기반 라우팅**: jenkins.mofl.ai → Jenkins, grafana.mofl.ai → Grafana 등
- **SSL/TLS 관리**: Let's Encrypt 자동 갱신
- **로드 밸런싱**: 여러 인스턴스로 부하 분산
- **고장 시 영향**: Traefik 다운 = 모든 도메인 접속 불가 (직접 IP:포트 접속만 가능)
- **CI/CD 영향**: 배포 후 도메인으로 접속 테스트 불가, Jenkins 웹 UI 접근 불가
- **IaC 관리**: djds1의 infra 레포에 구성 파일
- **Standby 계획**: 중간 우선순위로 redundancy 구축 중

## 개발 서버에서 띄워보기

### Docker Compose 설정

**docker-compose.yml** 생성:

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v2.10
    container_name: traefik
    restart: unless-stopped

    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"

    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"  # Traefik Dashboard

    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - traefik_data:/letsencrypt

    networks:
      - traefik-network

  # 테스트용 서비스 1
  whoami1:
    image: traefik/whoami:latest
    container_name: whoami1
    restart: unless-stopped

    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami1.rule=Host(`whoami1.localhost`)"
      - "traefik.http.routers.whoami1.entrypoints=web"
      - "traefik.http.services.whoami1.loadbalancer.server.port=80"

    networks:
      - traefik-network

  # 테스트용 서비스 2
  whoami2:
    image: traefik/whoami:latest
    container_name: whoami2
    restart: unless-stopped

    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami2.rule=Host(`whoami2.localhost`)"
      - "traefik.http.routers.whoami2.entrypoints=web"
      - "traefik.http.services.whoami2.loadbalancer.server.port=80"

    networks:
      - traefik-network

volumes:
  traefik_data:

networks:
  traefik-network:
    driver: bridge
```

### 실행

```bash
docker-compose up -d

# 상태 확인
docker-compose ps
```

## 기본 동작 확인

### 1단계: Traefik Dashboard 접속

- `http://localhost:8080` 접속
- **HTTP Routers**: 현재 활성 라우팅 규칙 확인
- **Services**: 백엔드 서비스 목록
- **Middleware**: 미들웨어 (인증, rate limiting 등)

### 2단계: 라우팅 규칙 설정 (Docker labels)

각 서비스 컨테이너에 추가:

```yaml
services:
  my-app:
    image: my-app:latest
    labels:
      # Traefik 활성화
      - "traefik.enable=true"

      # 라우터 정의: Host 기반
      - "traefik.http.routers.myapp.rule=Host(`myapp.localhost`)"

      # HTTPS 적용 (본인 환경에 맞춰 설정)
      - "traefik.http.routers.myapp.entrypoints=web"

      # 서비스 포트 지정
      - "traefik.http.services.myapp.loadbalancer.server.port=3000"
```

### 3단계: 로컬 테스트

```bash
# hosts 파일 수정 (Linux/Mac)
echo "127.0.0.1 whoami1.localhost whoami2.localhost" | sudo tee -a /etc/hosts

# 또는 Windows
# C:\Windows\System32\drivers\etc\hosts에 다음 추가:
# 127.0.0.1 whoami1.localhost whoami2.localhost

# curl 테스트
curl -H "Host: whoami1.localhost" http://localhost/
curl -H "Host: whoami2.localhost" http://localhost/
```

## 우리 시스템과 연결해보기

### MOFL 라우팅 설정

**traefik.yml** (Static Configuration):

```yaml
api:
  dashboard: true
  insecure: true

providers:
  docker:
    exposedByDefault: false

  file:
    filename: /etc/traefik/dynamic.yml
    watch: true

entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"

certificatesResolvers:
  letsencrypt:
    acme:
      email: admin@mofl.ai
      storage: acme.json
      httpChallenge:
        entryPoint: web
```

**dynamic.yml** (Dynamic Configuration):

```yaml
http:
  routers:
    jenkins:
      rule: "Host(`jenkins.mofl.ai`)"
      service: jenkins
      entryPoints:
        - web
        - websecure
      tls:
        certResolver: letsencrypt

    prometheus:
      rule: "Host(`prometheus.mofl.ai`)"
      service: prometheus
      entryPoints:
        - web

    grafana:
      rule: "Host(`grafana.mofl.ai`)"
      service: grafana
      entryPoints:
        - web

  services:
    jenkins:
      loadBalancer:
        servers:
          - url: "http://ds0:8080"

    prometheus:
      loadBalancer:
        servers:
          - url: "http://ds1:9090"

    grafana:
      loadBalancer:
        servers:
          - url: "http://ds1:3000"
```

### Docker Compose에서의 서비스 라우팅

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.jenkins.rule=Host(`jenkins.mofl.ai`)"
      - "traefik.http.routers.jenkins.entrypoints=web,websecure"
      - "traefik.http.routers.jenkins.tls.certresolver=letsencrypt"
      - "traefik.http.services.jenkins.loadbalancer.server.port=8080"
    networks:
      - traefik-network

  prometheus:
    image: prom/prometheus:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.prometheus.rule=Host(`prometheus.mofl.ai`)"
      - "traefik.http.services.prometheus.loadbalancer.server.port=9090"
    networks:
      - traefik-network

networks:
  traefik-network:
    driver: bridge
```

## 자주 쓰는 명령어

```bash
# Traefik 로그 확인
docker logs -f traefik

# 라우팅 상태 확인 (API)
curl http://localhost:8080/api/http/routers | jq .

# 특정 라우터 상세 정보
curl http://localhost:8080/api/http/routers/jenkins | jq .

# 서비스 목록
curl http://localhost:8080/api/http/services | jq .

# 설정 리로드 (파일 변경 후)
docker exec traefik traefik-cli reload

# 라우팅 규칙 테스트
curl -v -H "Host: jenkins.mofl.ai" http://localhost/

# SSL 인증서 확인
docker exec traefik cat /letsencrypt/acme.json | jq .
```

## 장애 대응

### 1. Traefik 컨테이너 다운
```
Error: Connection refused to jenkins.mofl.ai
```

**임시 해결** (포트로 직접 접속):
```bash
# Traefik 없이 직접 Jenkins 접속
http://jenkins-server-ip:8080

# 모든 서비스 상태 확인
docker ps -a | grep -E "jenkins|prometheus|grafana"
```

**복구**:
```bash
docker-compose up -d traefik
# 또는
docker start traefik
```

### 2. 도메인 접속 불가, Dashboard는 열림
```
Error: 404 Not Found
```
**확인**:
- `curl http://localhost:8080/api/http/routers | jq .` - 라우터 등록 확인
- Docker labels 문법 확인 (오타, 서비스명 불일치)
- 컨테이너 네트워크 확인: `docker network inspect traefik-network`

### 3. SSL 인증서 발급 실패
```
Error: ACME challenge failed
```
**확인**:
- 도메인이 실제로 Traefik 서버를 가리키는지 확인
- 방화벽에서 80/443 포트 열려있는지 확인
- Let's Encrypt rate limit 확인

### 4. 특정 서비스만 접속 불가
```bash
# 서비스 상태 확인
curl http://localhost:8080/api/http/services/jenkins | jq .

# 백엔드 컨테이너 상태 확인
docker ps | grep jenkins

# 네트워크 연결 확인
docker exec traefik ping jenkins_container_name
```

### 5. 성능 저하 (느린 응답)
**확인**:
```bash
# Traefik 로그에서 응답 시간 확인
docker logs traefik | grep "time="

# 백엔드 서비스 상태
docker stats
```

[TODO: 엔지니어 확인 필요]
- djds1 infra 레포의 실제 traefik 설정
- Let's Encrypt 인증서 갱신 프로세스
- Standby Traefik 구축 상태
- 모든 서비스의 라우팅 규칙 확인
