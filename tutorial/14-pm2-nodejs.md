# PM2 + Node.js 프로세스 관리 튜토리얼

## 목적
PM2는 Node.js 애플리케이션을 안정적으로 실행하고 관리하는 도구입니다. MOFL에서는 PM2를 사용하여 6개의 배치 프로세스를 24시간 운영하고, 자동으로 재시작하며, 장애 시 팀에 알림을 보냅니다.

## 우리 시스템에서의 역할

### exsight_dash_daemon 컨테이너

MOFL의 노드 기반 배치 시스템이 실행되는 컨테이너:

```
exsight_dash_daemon (Docker Container)
├── PM2 (프로세스 관리자)
├── 6개 배치 프로세스
├── Express API 서버
├── OpsGenie/Teams 알림
└── Prometheus 메트릭 (:9100/metrics)
```

### 6개 배치 프로세스

#### 1️⃣ batch_ssts (본서버 - 프로덕션)
```
목적: 주문/매출 정보 처리
실행: cron 기반 (시간 단위)
출력: Citus 데이터베이스 갱신
오류: OpsGenie/Teams 알림
```

#### 2️⃣ batch_ssts_man (수동 개입용)
```
목적: 예외 주문 처리
실행: 수동 트리거 또는 스케줄
출력: Citus 데이터베이스 갱신
```

#### 3️⃣ batch_ssts_dev (개발 서버)
```
목적: batch_ssts의 개발/테스트 버전
실행: 개발 중 테스트용
```

#### 4️⃣ batch_ssts_man_dev (개발 수동)
```
목적: batch_ssts_man의 개발/테스트 버전
```

#### 5️⃣ batch_sold_out (품절 관리)
```
목적: 품절 상품 업데이트
실행: 정시 기반
```

#### 6️⃣ init_daily (일일 초기화)
```
목적: 매일 아침 시스템 초기화
실행: 매일 05:00
출력: 당일 누적 데이터 리셋
```

### 시스템 구조

```
요청/스케줄
    ↓
┌─────────────────────┐
│   Express API       │
│  (포트 3000)        │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  CLI (cli.js)       │
├─────────────────────┤
│ run <batch>         │
│ run-step <batch> #  │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  PM2                │
├─────────────────────┤
│ batch_ssts          │
│ batch_ssts_man      │
│ batch_sold_out      │
│ init_daily          │
│ ... (6개)           │
└──────────┬──────────┘
           ↓
    Citus Database
```

### 핵심 파일 구조

```
exsight_dash_daemon/
├── cli.js                    (CLI 인터페이스)
├── app.js                    (Express 서버)
├── ecosystem.config.js       (PM2 설정)
├── src/
│   ├── batches/
│   │   ├── batch_ssts.js
│   │   ├── batch_ssts_man.js
│   │   ├── batch_sold_out.js
│   │   ├── init_daily.js
│   │   └── ...
│   ├── common/
│   │   ├── ssts_common.js   (OpsGenie/Teams 알림)
│   │   └── db.js            (Citus 연결)
│   └── steps/
│       ├── step_1.js        (배치 세부 단계)
│       └── ...
├── logs/                     (PM2 로그)
└── ecosystem.config.js
```

### 알림 시스템

#### OpsGenie 연동
```
배치 실패 → ssts_common.js → OpsGenie API → 모바일/이메일 알림
```

#### Teams 연동
```
배치 실패 → ssts_common.js → Teams Webhook → 팀 채널 메시지
```

### Prometheus 메트릭

```
http://localhost:9100/metrics

메트릭 예시:
- batch_ssts_last_run: 마지막 실행 시각
- batch_ssts_success: 성공 횟수
- batch_ssts_failure: 실패 횟수
- batch_ssts_duration: 실행 시간(초)
```

## 개발 서버에서 띄워보기

### 사전 준비물
```bash
# 필수
- Node.js 14.0+
- npm 또는 yarn
- Citus 데이터베이스 접근
- (선택) OpsGenie 계정

# 확인
node --version
npm --version
```

### Node.js 및 PM2 설치

```bash
# 1. Node.js 설치 (macOS)
brew install node

# 또는 nvm으로 설치
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 16
nvm use 16

# 2. PM2 전역 설치
npm install -g pm2

# 3. PM2 완료 메시지 (선택)
pm2 completion install

# 4. 버전 확인
node --version
pm2 --version
```

### 프로젝트 클론 및 설정

```bash
# 1. 저장소 클론
git clone <exsight-dash-daemon-repo>
cd exsight_dash_daemon

# 2. 의존성 설치
npm install

# 3. 환경변수 설정
cat > .env << 'EOF'
# Citus 연결
CITUS_HOST=localhost
CITUS_PORT=5432
CITUS_USER=postgres
CITUS_PASSWORD=password
CITUS_DATABASE=ssts

# OpsGenie (선택)
OPSGENIE_API_KEY=your-api-key
OPSGENIE_TEAM_ID=your-team-id

# Teams (선택)
TEAMS_WEBHOOK_URL=https://outlook.webhook.office.com/webhookb2/...

# 서버 설정
NODE_ENV=development
PORT=3000
EOF

# 4. 권한 설정
chmod 600 .env
```

### PM2 시작

```bash
# 1. ecosystem 파일 확인
cat ecosystem.config.js

# 2. PM2로 앱 시작
pm2 start ecosystem.config.js

# 3. 프로세스 확인
pm2 list

# 예상 출력:
# id  name            status  ↻  cpu memory
# 0   batch_ssts      online  0  0%  45.2 MB
# 1   batch_ssts_man  online  0  0%  42.1 MB
# 2   batch_sold_out  online  0  0%  43.5 MB
# 3   init_daily      online  0  0%  41.2 MB
# ...
```

## 기본 동작 확인

### 1단계: PM2 상태 확인

```bash
# 모든 프로세스 목록
pm2 list

# 특정 프로세스 상세 정보
pm2 show batch_ssts

# 실시간 모니터링
pm2 monit
```

### 2단계: CLI로 배치 실행

```bash
# 1. CLI 인터페이스 확인
node cli.js --help

# 2. 배치 목록 확인
node cli.js list

# 3. 배치 한 번 실행
node cli.js run batch_ssts

# 4. 배치 특정 단계 실행
node cli.js run-step batch_ssts 1

# 5. 상세 로그 보기
node cli.js run batch_ssts --verbose
```

### 3단계: 로그 확인

```bash
# 1. 모든 로그 보기
pm2 logs

# 2. 특정 프로세스 로그
pm2 logs batch_ssts

# 3. 최근 100줄 로그
pm2 logs batch_ssts --lines 100

# 4. 로그 파일 위치
ls logs/

# 예상 구조:
# logs/
# ├── batch_ssts.log
# ├── batch_ssts.err
# ├── batch_ssts_man.log
# └── ...
```

### 4단계: 간단한 배치 만들어보기

```bash
# 1. 새 배치 파일 생성
cat > src/batches/test_batch.js << 'EOF'
const { logger, notifyError } = require('../common/ssts_common');

async function runTestBatch() {
  try {
    logger.info('Test batch 시작');

    // 단계별 처리
    logger.info('데이터 수집 중...');
    await new Promise(resolve => setTimeout(resolve, 1000));

    logger.info('데이터 변환 중...');
    await new Promise(resolve => setTimeout(resolve, 1000));

    logger.info('데이터 저장 중...');
    await new Promise(resolve => setTimeout(resolve, 1000));

    logger.info('Test batch 완료');
    return { success: true, rows: 100 };
  } catch (error) {
    logger.error('Test batch 오류', error);
    await notifyError('test_batch', error);
    throw error;
  }
}

module.exports = { runTestBatch };
EOF

# 2. CLI에 등록
# cli.js에 다음 추가:
# const { runTestBatch } = require('./src/batches/test_batch');
# batches['test_batch'] = runTestBatch;

# 3. 실행
node cli.js run test_batch

# 4. 로그 확인
pm2 logs test_batch
```

## 우리 시스템과 연결해보기

### Citus 데이터베이스 연결

```bash
# 1. .env 파일에서 Citus 설정
cat .env | grep CITUS

# 2. 연결 테스트
node -e "
const pg = require('pg');
const client = new pg.Client({
  host: process.env.CITUS_HOST,
  port: process.env.CITUS_PORT,
  user: process.env.CITUS_USER,
  password: process.env.CITUS_PASSWORD,
  database: process.env.CITUS_DATABASE
});
client.connect();
client.query('SELECT version()', (err, res) => {
  console.log(res.rows[0]);
  client.end();
});
"

# 3. 실제 배치에서 데이터 조회
node cli.js run batch_ssts
```

### OpsGenie 알림 테스트

```bash
# 1. .env에 OpsGenie API 키 설정
# OPSGENIE_API_KEY=your-actual-key

# 2. 알림 테스트
node -e "
const { notifyError } = require('./src/common/ssts_common');
notifyError('test_alert', new Error('Test error message'));
"

# 3. OpsGenie 웹 앱 확인
# https://app.opsgenie.com → Incidents
```

### Teams 알림 테스트

```bash
# 1. .env에 Teams Webhook 설정
# TEAMS_WEBHOOK_URL=https://outlook.webhook.office.com/...

# 2. 알림 테스트
node -e "
const { notifyError } = require('./src/common/ssts_common');
notifyError('test_alert', new Error('Test error message'));
"

# 3. Teams 채널 확인
# MOFL Alerts 채널 확인
```

### Prometheus 메트릭 확인

```bash
# 1. Express API 서버 확인
pm2 list | grep app

# 2. 메트릭 엔드포인트
curl http://localhost:9100/metrics

# 예상 출력:
# batch_ssts_last_run 1710120600
# batch_ssts_success 45
# batch_ssts_failure 2
# batch_ssts_duration 234.5
```

## 자주 쓰는 명령어

### PM2 기본 명령

```bash
# 앱 시작
pm2 start app.js
pm2 start ecosystem.config.js  # 모든 앱 시작

# 프로세스 중지
pm2 stop all              # 모든 프로세스
pm2 stop batch_ssts       # 특정 프로세스

# 프로세스 재시작
pm2 restart all           # 모든 프로세스
pm2 restart batch_ssts    # 특정 프로세스
pm2 restart 0 1 2         # 특정 ID들

# 프로세스 종료
pm2 delete all            # 모든 프로세스 종료 및 제거
pm2 delete batch_ssts     # 특정 프로세스 종료

# 프로세스 목록
pm2 list                  # 전체 목록
pm2 ls                    # 짧은 형식
```

### 모니터링 및 로그

```bash
# 실시간 모니터링
pm2 monit

# 로그 보기
pm2 logs                  # 모든 로그
pm2 logs batch_ssts       # 특정 로그
pm2 logs batch_ssts --lines 50  # 최근 50줄

# 로그 정리
pm2 flush                 # 모든 로그 삭제

# 로그 파일 위치 확인
pm2 log [name]

# 저장된 로그 확인
ls ~/.pm2/logs/
```

### 재시작 및 상태 관리

```bash
# 코드 변경 후 프로세스 재시작 (자동 재로드)
pm2 reload all
pm2 reload batch_ssts

# 프로세스 관보기 모드 (자동 재시작)
pm2 watch ecosystem.config.js

# 시스템 부팅 시 자동 시작
pm2 startup
pm2 save

# 부팅 시 시작 제거
pm2 unstartup
```

### 배치 실행 명령

```bash
# CLI로 배치 실행
node cli.js run batch_ssts
node cli.js run batch_ssts_man
node cli.js run batch_sold_out
node cli.js run init_daily

# 특정 단계만 실행
node cli.js run-step batch_ssts 1
node cli.js run-step batch_ssts 2 3

# 상세 로그와 함께 실행
node cli.js run batch_ssts --verbose

# 배치 목록 확인
node cli.js list
node cli.js list batch_ssts
```

### Express API 서버

```bash
# API 서버 상태 확인
curl http://localhost:3000/health

# 배치 트리거 (REST API)
curl -X POST http://localhost:3000/api/batch/batch_ssts/run

# 배치 상태 조회
curl http://localhost:3000/api/batch/batch_ssts/status

# 메트릭 조회
curl http://localhost:3000/metrics
```

### 고급 PM2 명령

```bash
# 프로세스 정보 상세 보기
pm2 show batch_ssts

# 프로세스 환경변수 확인
pm2 env batch_ssts

# 프로세스 간 통신 설정
pm2 web  # 웹 대시보드 시작 (http://localhost:9615)

# 클러스터 모드로 실행 (멀티 코어)
pm2 start app.js -i max  # 모든 CPU 코어 사용

# PM2 자체 로그
pm2 logs [PM2]
```

## 장애 대응

### 문제 1: "Process is not running"

```
프로세스가 종료되었거나 시작되지 않음
```

**해결**
```bash
# 1. 프로세스 상태 확인
pm2 list

# 2. 프로세스 로그 확인
pm2 logs batch_ssts --lines 50

# 3. 프로세스 재시작
pm2 restart batch_ssts

# 4. 심각한 오류면 시작부터
pm2 delete batch_ssts
pm2 start ecosystem.config.js

# 5. 의존성 확인
npm install
```

### 문제 2: "Cannot find module"

```
오류:
Error: Cannot find module 'pg'
```

**해결**
```bash
# 1. 의존성 재설치
npm install

# 2. 특정 패키지 설치
npm install pg

# 3. 로컬 vs 전역 설치 확인
npm list pg
npm list -g pm2

# 4. node_modules 정리
rm -rf node_modules
npm install

# 5. 캐시 정리
npm cache clean --force
```

### 문제 3: 배치가 매달려 있음 (Hang)

```
배치가 실행 중이지만 완료되지 않음
```

**진단**
```bash
# 1. 프로세스 상태 확인
pm2 show batch_ssts

# 2. 로그 확인 (어디서 멈췄는지)
pm2 logs batch_ssts --lines 100

# 3. 데이터베이스 연결 확인
node -e "
const client = new require('pg').Client({...});
client.connect((err) => {
  console.log(err ? 'Failed' : 'Connected');
});
"

# 4. 타임아웃 설정 확인
# ecosystem.config.js에서 max_memory_restart, watch_delay 확인

# 5. 강제 종료 및 재시작
pm2 kill
pm2 start ecosystem.config.js
```

### 문제 4: 메모리 누수

```
메모리 사용량이 계속 증가함
```

**해결**
```bash
# 1. 메모리 사용량 모니터링
pm2 monit

# 2. 프로세스별 상세 메모리
pm2 show batch_ssts | grep memory

# 3. 자동 재시작 설정 (ecology.config.js)
module.exports = [{
  name: 'batch_ssts',
  script: '...',
  max_memory_restart: '200M',  # 200MB 초과 시 재시작
}];

# 4. 수동 재시작
pm2 restart batch_ssts

# 5. 메모리 프로파일링
node --prof app.js
node --prof-process isolate-*.log > profile.txt
```

### 문제 5: Citus 연결 실패

```
오류:
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**해결**
```bash
# 1. .env 파일 확인
cat .env | grep CITUS

# 2. 데이터베이스 서버 상태
ping [CITUS_HOST]
nc -zv [CITUS_HOST] 5432

# 3. 인증 정보 확인
psql -h [CITUS_HOST] -U postgres -d ssts

# 4. 로그에서 연결 문자열 확인
pm2 logs batch_ssts | grep "connect"

# 5. 데이터베이스 재시작
# (개발 환경) docker restart citus
# (프로덕션) 엔지니어 문의

# 6. 연결 풀 설정 확인
# src/common/db.js에서 max 연결 수
```

### 문제 6: OpsGenie/Teams 알림이 오지 않음

```
배치 오류가 발생했지만 알림이 없음
```

**해결**
```bash
# 1. API 키/Webhook URL 확인
cat .env | grep -E "OPSGENIE|TEAMS"

# 2. 알림 함수 테스트
node -e "
const { notifyError } = require('./src/common/ssts_common');
notifyError('test', new Error('Test message'));
"

# 3. 네트워크 확인
curl -I https://api.opsgenie.com/v2/incidents
curl -I [TEAMS_WEBHOOK_URL]

# 4. 로그에서 알림 전송 확인
pm2 logs batch_ssts | grep "notify\|alert"

# 5. OpsGenie/Teams 설정 확인
# OpsGenie: API Key 활성화, Team 구성 확인
# Teams: Webhook URL 유효성, 채널 권한 확인
```

### 문제 7: PM2 백그라운드에서 실행되지 않음

```
pm2 start 후 종료되거나 시작 안 됨
```

**해결**
```bash
# 1. 포어그라운드에서 테스트
node src/batches/batch_ssts.js

# 2. 오류 메시지 확인
pm2 logs batch_ssts --lines 20

# 3. 최소 예제 테스트
pm2 start -c "node -e 'console.log(1)'"

# 4. 환경변수 확인
pm2 env batch_ssts

# 5. NODE_ENV 설정
export NODE_ENV=development
pm2 start ecosystem.config.js

# 6. PM2 캐시 정리
pm2 update
pm2 save
```

### 모니터링 팁

```bash
# 배치 실행 시간 추적
pm2 logs batch_ssts | grep -E "시작|완료"

# 실패한 배치 찾기
pm2 logs | grep "Error\|error\|FAIL"

# 일일 리포트 생성
pm2 logs batch_ssts --timestamp > daily_report.log

# 주기적 모니터링
watch -n 30 'pm2 list'
```

---

**[TODO: 엔지니어 확인 필요]**
- Citus 연결 정보 (호스트, 포트, 인증)
- OpsGenie API Key 및 Team ID
- Teams Webhook URL
- 각 배치의 정확한 cron 스케줄
- Prometheus 메트릭 수집 설정
- 로그 보관 정책 (용량, 보관 기간)
- PM2 클러스터 모드 사용 여부
