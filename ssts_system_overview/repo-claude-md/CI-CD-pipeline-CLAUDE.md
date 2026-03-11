# CI-CD-pipeline CLAUDE.md

## Purpose
Jenkins Groovy 스크립트로 CI/CD 파이프라인 구현. 코드 빌드, Docker image 생성, Harbor registry로 push, 대상 서버에 배포.

## Tech Stack
- **Orchestration**: Jenkins (Groovy pipelines)
- **SCM**: Git (gitlab 또는 github)
- **Build**: Docker
- **Registry**: Harbor (Docker image registry)
- **Deployment**: SSH + Docker commands
- **Notifications**: Teams
- **Configuration**: Environment files, SCP

## Jenkins Setup

### Jenkins Server
- **URL**: jenkins.mofl.ai
- **Authentication**: [TODO: 확인 필요]

## Pipeline Architecture

### Flow Overview
1. **Git Checkout**: 코드 pull (branch 지정)
2. **Docker Build**: Dockerfile로 image 생성
3. **Docker Push**: Harbor registry로 push
4. **SSH to Target**: 배포 대상 서버 SSH 접근
5. **Docker Pull & Run**: image pull → container 시작
6. **Config Deploy**: SCP로 환경파일 전송
7. **Notification**: Teams로 결과 알림

### Key Groovy Scripts

#### web_dev_harbor_ssts_deploy.groovy
- **Environment**: Development (탑텐)
- **Branch**: Feature branches
- **Target**: dev server
- **Trigger**: 자동 또는 수동

#### web_dev_harbor_ssts_man_deploy.groovy
- **Environment**: Development (남성복)
- **Branch**: Feature branches
- **Target**: dev server

#### web_main_harbor_ssts_deploy
- **Environment**: Production (탑텐)
- **Branch**: **main (fixed, 변경 불가)**
- **Target**: production server
- **Requirement**: Code review + merge to main

#### web_main_harbor_ssts_man_deploy
- **Environment**: Production (남성복)
- **Branch**: **main (fixed)**
- **Target**: production server

## Configuration Management

### Config Files Location
**Central Config Server**: `djds0:/home/monitoring/jenkins/`

```
/home/monitoring/jenkins/
├── airflow/
│   ├── .env
│   ├── configs/
│   └── docker-compose.yml
├── web/
│   ├── .env
│   ├── api.env
│   └── worker.env
├── daemon/
│   ├── .env
│   └── configs/
└── ai_interface/
    ├── .env
    └── configs/
```

### Config File Deployment
```bash
# Jenkins pipeline 내 SCP 커맨드
scp -r /home/monitoring/jenkins/web/.env target_server:/app/
```

## Parameter-based Deployment

### Jenkins Job Parameters
- **env_prod**: Production environment flag
- **env_test**: Development environment flag
- **branch**: Git branch 선택 (main, feature/*, develop)
- **docker_image_tag**: Docker image tag 지정

### Parameter Usage
```groovy
// Groovy script 내
if (params.env_prod == 'production') {
    TARGET_SERVER = 'prod-ds8'
    DOCKER_REGISTRY = 'harbor.mofl.ai'
} else {
    TARGET_SERVER = 'dev-ds0'
    DOCKER_REGISTRY = 'harbor-dev.mofl.ai'
}
```

## Build & Deploy Process

### Step 1: Git Checkout
```groovy
checkout(
    scm: [
        $class: 'GitSCM',
        branches: [[name: params.branch]],
        userRemoteConfigs: [[
            url: 'https://github.com/mofl-ai/web_dashboard.git'
        ]]
    ]
)
```

### Step 2: Docker Build
```bash
docker build \
    -f Dockerfile.app \
    -t harbor.mofl.ai/web_dashboard:${BUILD_NUMBER} \
    -t harbor.mofl.ai/web_dashboard:latest \
    .
```

### Step 3: Login to Harbor & Push
```bash
echo $HARBOR_PASSWORD | docker login \
    -u $HARBOR_USER \
    --password-stdin harbor.mofl.ai

docker push harbor.mofl.ai/web_dashboard:${BUILD_NUMBER}
docker push harbor.mofl.ai/web_dashboard:latest
```

### Step 4: SSH to Target & Deploy
```bash
ssh $TARGET_SERVER << 'EOF'
  # 이전 container 중지
  docker stop web_dashboard || true
  docker rm web_dashboard || true

  # 최신 image pull
  docker pull harbor.mofl.ai/web_dashboard:latest

  # 환경파일 준비
  cd /app && source .env

  # Container 시작
  docker run -d \
    --name web_dashboard \
    -p 80:3000 \
    -e DATABASE_URL=$DATABASE_URL \
    -e REDIS_URL=$REDIS_URL \
    harbor.mofl.ai/web_dashboard:latest
EOF
```

### Step 5: Config File Deployment (SCP)
```bash
scp -r /home/monitoring/jenkins/web/.env \
    $TARGET_SERVER:/app/.env

scp -r /home/monitoring/jenkins/web/api.env \
    $TARGET_SERVER:/app/api/.env
```

### Step 6: Notification
```groovy
// Teams notification
sh '''
  curl -X POST $TEAMS_WEBHOOK_URL \
    -H "Content-Type: application/json" \
    -d '{
      "text": "Build successful: web_dashboard:${BUILD_NUMBER} deployed to '$TARGET_SERVER'"
    }'
'''
```

## Common Operations

### Manual Pipeline Execution
1. Jenkins UI: jenkins.mofl.ai
2. 좌측 메뉴 → 해당 Job 선택 (예: `web_main_harbor_ssts_deploy`)
3. "Build with Parameters" 클릭
4. 파라미터 입력:
   - `branch`: main (prod) 또는 feature/* (dev)
   - `env_prod`: production / test
   - `docker_image_tag`: latest 또는 특정 tag
5. Build 클릭

### View Build Logs
1. Jenkins UI → Job 선택
2. "Build History" → 해당 build 번호 클릭
3. "Console Output" 클릭 → 실시간 로그 확인

### Rollback
```bash
# 이전 image tag로 container 재시작
docker run -d \
    --name web_dashboard \
    harbor.mofl.ai/web_dashboard:${PREVIOUS_BUILD_NUMBER}
```

## Environment-specific Configurations

### Development (.env for dev)
```
NODE_ENV=development
DATABASE_URL=postgresql://dev-db:5432/ssts_dev
REDIS_URL=redis://dev-redis:6379/0
API_PORT=3000
LOG_LEVEL=debug
```

### Production (.env for prod)
```
NODE_ENV=production
DATABASE_URL=postgresql://prod-db-citus:5432/ssts
REDIS_URL=redis://prod-redis:6379/0
API_PORT=80
LOG_LEVEL=warn
ENABLE_HTTPS=true
```

## Troubleshooting

### Harbor Login Failures
```
Error: no basic auth credentials
```
- HARBOR_USER, HARBOR_PASSWORD 환경변수 확인
- Harbor API endpoint 재확인
- Jenkins credential store에 저장된 토큰 유효성 확인

### SSH Connection Timeouts
```
ssh: connect to host prod-ds8 port 22: Operation timed out
```
- Target server가 실행 중인지 확인
- SSH key 권한: `chmod 600 ~/.ssh/id_rsa`
- Firewall rules: port 22 열려있는지 확인

### Docker Pull Failures
```
Error: manifest not found
```
- Image tag 정확성 확인
- Harbor에 image가 push되었는지 확인
- Registry credentials 재확인

### Config File Not Applied
```
.env file not found in /app
```
- SCP 커맨드 재확인
- Target server의 /app 디렉토리 존재 여부 확인
- 파일 권한: `chmod 644 .env`

### Pipeline Stuck or Timeout
```bash
# Jenkins UI에서 manual abort
# 또는 Jenkins CLI
jenkins-cli cancel-build <job-name> <build-number>
```

## Security Best Practices

### Credentials Management
- 민감한 정보는 Jenkins Credential Store에 저장
- .env, .secrets 파일은 .gitignore 추가
- SSH key는 Jenkins에서 관리 (~/.jenkins/secrets)

### Harbor Registry Security
- Harbor는 HTTPS 권장
- Regular password rotation
- Image scanning 설정 (vulnerability detection)

### SSH Key Management
- Per-server SSH key 권장 (또는 deploy-specific key)
- Key rotation schedule 정의
- Jenkins에서 key 암호화 저장

## Integration with Repositories

### Repository Webhooks
- Merge to main branch → Jenkins webhook 트리거
- Automatic build + deployment (production)
- Feature branches → 수동 trigger (development)

### Branch Naming Convention
- `main`: Production-ready (CI/CD auto-trigger)
- `develop`: Development baseline (manually triggered)
- `feature/*`: Feature branches (no auto-trigger)
- `hotfix/*`: Critical fixes (direct to main)

## Key Files Reference
- **Web Dev Deploy**: `web_dev_harbor_ssts_deploy.groovy`
- **Web Prod Deploy**: `web_main_harbor_ssts_deploy`
- **Config Location**: `/home/monitoring/jenkins/`
- **Jenkins Config**: `/var/lib/jenkins/jobs/` (Jenkins server)

## Notes
- 프로덕션은 main branch only, 수정 불가
- dev environment는 feature branch 사용 권장
- 모든 배포는 Teams notification 자동 발송
- Config files는 git에 push하지 않음 (중앙 관리)
- Harbor image scanning 정기적으로 확인
- Jenkins job logs는 30일 보관 [TODO: 정책 확인 필요]
