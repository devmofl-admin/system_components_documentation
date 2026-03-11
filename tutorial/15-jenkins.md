# 15. Jenkins - CI/CD 파이프라인 자동화

## 목적
Jenkins는 코드 변경을 자동으로 감지하고, 빌드, 테스트, 배포를 자동화하는 CI/CD(지속적 통합/배포) 도구입니다. 개발자가 코드를 푸시하면 자동으로 배포까지 진행됩니다.

## 우리 시스템에서의 역할
- **프로덕션 배포 자동화**: jenkins.mofl.ai에서 모든 서비스 배포 관리
- **Pipeline 정의**: CI-CD-pipeline 레포의 Groovy 스크립트로 배포 절차 정의
- **배포 Flow**:
  1. Groovy 스크립트 읽기
  2. git checkout (코드 가져오기)
  3. docker build (이미지 생성)
  4. Harbor에 push (이미지 저장소에 업로드)
  5. 배포 서버에 SSH 접속
  6. docker pull (최신 이미지 다운로드)
  7. SCP로 env/config 파일 전송
  8. docker run (컨테이너 실행)
  9. Teams 알림 (결과 보고)

- **Config 관리**: djds0:/home/monitoring/jenkins/ 하위에 서비스별 디렉토리
- **web_dashboard 배포**: web-folder 파이프라인에서 branch/env 파라미터 지정

## 개발 서버에서 띄워보기

### 1단계: Jenkins 이미지 pull & 실행

```bash
# 개발 서버에서 Jenkins 실행
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

### 2단계: Jenkins 초기 설정

```bash
# 초기 admin 비밀번호 확인
docker logs jenkins | grep "initialAdminPassword"
```

- `http://localhost:8080` 접속
- 비밀번호 입력
- "Install suggested plugins" 클릭
- Admin 계정 생성

## 기본 동작 확인

### 간단한 Pipeline 작성

**Dashboard** → **New Item** → Pipeline 선택 → 다음과 같이 구성:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                sh 'echo "Git repository would be cloned here"'
            }
        }
        stage('Build') {
            steps {
                echo 'Building application...'
                sh 'echo "Build process: docker build"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to production...'
                sh 'echo "Deploy process: docker run"'
            }
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
    }
}
```

### Build With Parameters 사용

1. **Pipeline 설정** → **Build with Parameters** 활성화
2. 다음 파라미터 추가:
   - `BRANCH` (기본값: main) - 배포할 브랜치
   - `ENVIRONMENT` (기본값: prod) - 환경 선택 (test/prod)
   - `SERVICE` (기본값: web-dashboard) - 배포할 서비스

```groovy
pipeline {
    agent any

    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Git branch')
        choice(name: 'ENVIRONMENT', choices: ['test', 'prod'], description: 'Deployment env')
        string(name: 'SERVICE', defaultValue: 'web-dashboard', description: 'Service name')
    }

    stages {
        stage('Deploy') {
            steps {
                echo "Deploying ${params.SERVICE} from ${params.BRANCH} to ${params.ENVIRONMENT}"
            }
        }
    }
}
```

## 우리 시스템과 연결해보기

### 실제 web-dashboard 배포 파이프라인

MOFL에서 사용하는 구조:

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'BRANCH', choices: ['main', 'develop'], description: 'Branch')
        choice(name: 'ENV', choices: ['test', 'prod'], description: 'Environment')
    }

    environment {
        DOCKER_REGISTRY = 'harbor.mofl.ai'
        IMAGE_NAME = 'mofl/web-dashboard'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM',
                    branches: [[name: '${BRANCH}']],
                    userRemoteConfigs: [[url: 'https://github.com/mofl/web-dashboard.git']]
                ])
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Push to Harbor') {
            steps {
                sh '''
                    docker login -u $HARBOR_USER -p $HARBOR_PASS ${DOCKER_REGISTRY}
                    docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    ssh deploy@ds9 "cd /app && docker pull ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                    scp /home/monitoring/jenkins/web-dashboard/env_${ENV} deploy@ds9:/app/.env
                    ssh deploy@ds9 "docker rm -f web-dashboard && docker run -d --name web-dashboard ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                '''
            }
        }
    }

    post {
        success {
            sh 'curl -X POST https://teams.microsoft.com/... -d "Build ${BUILD_NUMBER} succeeded"'
        }
    }
}
```

## 자주 쓰는 명령어

```bash
# Jenkins 로그 확인
docker logs -f jenkins

# Jenkins 홈 디렉토리 접근 (Credentials, Job 정의 등)
docker exec jenkins ls -la /var/jenkins_home/jobs/

# 특정 Job의 빌드 파라미터 확인
docker exec jenkins cat /var/jenkins_home/jobs/web-dashboard/config.xml | grep -i "parameter"

# Pipeline 스크립트 검증
docker exec jenkins java -jar /var/jenkins_home/jenkins-cli.jar \
  -s http://localhost:8080 \
  declarative-linter < Jenkinsfile

# Jenkins 재시작
docker restart jenkins
```

## 장애 대응

### 1. Build 실패 - Git credential 오류
```
Error: fatal: Authentication failed
```
**해결**: Manage Jenkins → Manage Credentials → GitHub/GitLab token 확인 및 재설정

### 2. Docker Push 실패 - Harbor 접속 오류
```
Error: denied: unauthorized to access repository
```
**해결**:
- Harbor 로그인 정보 확인: `docker login harbor.mofl.ai`
- Jenkins 환경변수에 credentials 설정

### 3. Deploy 실패 - SSH key 오류
```
Error: Permission denied (publickey)
```
**해결**: SSH key 등록
```bash
docker exec jenkins ssh-keygen -t rsa -f /var/jenkins_home/.ssh/id_rsa -N ""
# 공개키를 배포 서버에 등록
```

### 4. Teams 알림 안 옴
- Teams webhook URL 확인
- `curl -X POST <webhook_url> -d '{"text":"test"}' -H "Content-Type: application/json"`

[TODO: 엔지니어 확인 필요]
- djds0의 실제 Jenkins credentials 위치
- Teams webhook URL 확인
- Harbor private registry 연결 상태
