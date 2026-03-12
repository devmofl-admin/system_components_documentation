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
- **URL**: https://jenkins.mofl.ai
- **Harbor Registry**: harbor.mofl.ai:49543
- **Harbor Projects**: web (dashboard+daemon), predbox, ai
- **Harbor Credentials**: harbor_webMaintainer (web/daemon/predbox), harbor_aiMaintainer (AI)
- **Shared Library**: `@Library('shared-lib') _` (notifyTeams.groovy 등)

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

## Groovy Scripts (코드 확인: 26개 파일)

### Web Dashboard (6 files)
- `web/web_main_harbor_ssts_deploy.groovy` (322행) — Prod 탑텐 → ec2, ai4 (port 443), test → ds0
- `web/web_main_harbor_ssts_man_deploy.groovy` (321행) — Prod 남성복
- `web/web_dev_harbor_ssts_deploy.groovy` (190행) — Dev 탑텐 (동적 branch)
- `web/web_dev_harbor_ssts_man_deploy.groovy` (192행) — Dev 남성복
- `web/web_feature_harbor_deploy.groovy` (193행) — Feature → djds0:49388
- `web/web_feature_test_deploy.groovy` (263행) — Feature 테스트 CI

### Daemon Worker (5 files)
- `daemon/daemon_main_harbor_worker_deploy.groovy` (264행) — Prod → ds0(58401,58402), ds8(42203,42204), memory 10g/swap 12g
- `daemon/daemon_dev_ssts_deploy.groovy` (166행) — Dev SSTS
- `daemon/daemon_dev_ssts_man_deploy.groovy` (166행) — Dev SSTS_MAN
- `daemon/daemon_feature_deploy.groovy` (177행) — Feature branch
- `daemon/daemon_CD_ai_interface.groovy` (114행) — AI interface 사전 배포

### Predbox (2 files)
- `predbox/predbox_deploy.groovy` (300행) — main push → ds8(42333/42334), 테스트 자동화 포함
- `predbox/predbox_test_deploy.groovy` (302행) — test push → ds8(42335/42336)

### AI (1 file)
- `ai/ai_CD_deploy.groovy` — ts_engine 배포 → ai7 (ports 22022-22024)

### Airflow (1 file)
- `airflow/airflow_CD.groovy` (96행) — config 배포 to 7 MongoDB cluster nodes (ds0-ds6, ds8)

### Monitoring (3 files, 대부분 미완)
- `monitoring/deployment.groovy`, `djds1_code_deploy.groovy`, `test_ansible.groovy`

### Shared (1 file)
- `vars/notifyTeams.groovy` (57행) — Teams Adaptive Card 알림

### Legacy (5 files)
- `legacy/` — 이전 버전 파이프라인 (web_CD_ssts, deamon_CD_ssts 등)

## Deploy Targets (코드 확인)

| Host | Account | Role | Ports |
|------|---------|------|-------|
| ec2 | user | Prod web | 443 |
| ai4 | user | Prod web | 443 |
| ds0 | user | Prod daemon worker | 58401, 58402 |
| ds0 | ssts_dev | Test web | 443 |
| ds8 | user | Dev worker, predbox | 42203, 42204, 42333-42336 |
| djds0 | dev | Feature web | 49388 |
| djds1 | monitoring | Monitoring SSH | - |
| ai7 | monitoring | AI ts_engine | 43022-43024 |
| ds0-ds6, ds8 | mongodb_cluster | Airflow config | - |

## Docker Settings (코드 확인)
- **Memory**: daemon worker 10GB (--max-old-space-size=8192)
- **Swap**: 12GB
- **Logging**: json-file, 80MB max, 5 file rotation
- **Restart**: unless-stopped
- **Image Tag**: `yyyyMMddHHmm` timestamp

## Config Directories Referenced
- `/etc/web_dashboard_config/`
- `/etc/exsight_daemon_worker_config/`
- `/etc/predbox_config/`
- `/etc/exsight_data_config/`
- `/etc/data_collection_py_config/`
- `/etc/ai_*_interface/` (dev/prod)

## Key Files Reference
- **Web Dev Deploy**: `web/web_dev_harbor_ssts_deploy.groovy`
- **Web Prod Deploy**: `web/web_main_harbor_ssts_deploy.groovy`
- **Teams Notify**: `vars/notifyTeams.groovy`
- **Config Location**: `/home/monitoring/jenkins/`

## Notes
- 프로덕션은 main branch only, 수정 불가
- dev environment는 feature branch 사용 권장
- 모든 배포는 Teams Adaptive Card notification 자동 발송 (Power Automate 연동)
- Config files는 git에 push하지 않음 (중앙 관리)
- Harbor image scanning 정기적으로 확인
- "Publish Over SSH" Jenkins plugin으로 SSH 배포
