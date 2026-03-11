# 06. Ansible - 자동화된 서버 설정 관리

## 목적
Ansible은 **여러 서버의 설정, 패키지 설치, 배포 등을 자동으로 관리**하는 도구입니다.
MOFL의 모든 서버를 일관되게 프로비저닝하고 배포하는 데 사용됩니다.

## 우리 시스템에서의 역할

| 역할 | 설명 |
|------|------|
| **서버 프로비저닝** | 새로운 서버를 기본 설정으로 준비 |
| **패키지 설치** | Docker, PostgreSQL 등을 여러 서버에 일괄 설치 |
| **설정 동기화** | 모든 서버의 설정을 동일하게 유지 |
| **배포 자동화** | 새 버전 배포 시 여러 서버에 자동 적용 |
| **보안 설정** | 방화벽, SSH 키, 권한 등을 자동 설정 |
| **모니터링 에이전트** | 로깅, 메트릭 수집 도구 설치 |

### MOFL에서의 Ansible 사용 구조

```
┌────────────────────────────────────┐
│   infra-ansible 레포               │
│   (Ansible playbook 관리)          │
├────────────────────────────────────┤
│  ├─ playbooks/                     │
│  │  ├─ provision.yml (초기 설정)   │
│  │  ├─ deploy.yml (배포)           │
│  │  └─ security.yml (보안)         │
│  └─ inventory/                     │
│     ├─ production.ini (운영 서버)  │
│     └─ development.ini (개발 서버) │
└────────────────────────────────────┘
         ↓ 실행 (SSH)
┌─────────────────────────────────────────┐
│      MOFL 서버들 (SSH 접근)             │
├─────────────────────────────────────────┤
│  ds0 (NFS, Redis)                       │
│  pg-primary-01, pg-standby-01 (DB)     │
│  api-01, api-02, api-03 (API 서버)    │
│  ai-01, ai-02, ai-03 (AI 서버)        │
│  worker-01, worker-02, worker-03      │
└─────────────────────────────────────────┘
```

### 레포지토리 정보
- **레포**: infra-ansible [TODO: 엔지니어 확인 필요]
- **경로**: /path/to/infra-ansible
- **관리자**: DevOps 팀

## Ansible 설치

### 호스트 머신에 설치

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y ansible

# macOS
brew install ansible

# CentOS/RHEL
sudo yum install -y ansible

# Python pip로 설치 (권장: 최신 버전)
pip install --upgrade ansible

# 확인
ansible --version
# ansible [core 2.14.x] ...
```

### 필수 파일 준비

```bash
# infra-ansible 레포 클론
git clone https://internal-git/mofl/infra-ansible.git
cd infra-ansible

# 구조 확인
tree -L 2
# infra-ansible/
# ├── ansible.cfg
# ├── inventory/
# │   ├── development.ini
# │   ├── production.ini
# │   └── group_vars/
# ├── playbooks/
# │   ├── provision.yml
# │   ├── deploy.yml
# │   └── roles/
# └── README.md

# SSH 키 확인
ls ~/.ssh/
# id_rsa (개인 SSH 키)
# id_rsa.pub (공개 SSH 키)
```

## 기본 개념

### 1. Inventory (인벤토리)
- **정의**: 관리 대상 서버 목록
- **파일**: `inventory/production.ini` 또는 `inventory/development.ini`
- **형식**: INI 또는 YAML

### 2. Playbook
- **정의**: 실행할 작업들의 순서를 명시한 파일
- **파일**: `.yml` 확장자
- **비유**: "서버에 실행시킬 스크립트" 또는 "요리 레시피"

### 3. Role (역할)
- **정의**: 관련된 작업들을 모아놓은 단위
- **예**: "docker-install" 역할은 Docker 설치에 필요한 모든 작업 포함
- **경로**: `roles/`

### 4. Task (작업)
- **정의**: 실제 실행되는 개별 명령어 또는 스크립트
- **예**: 패키지 설치, 파일 복사, 서비스 재시작 등

## 개발 환경 설정

### docker-compose로 테스트 서버 구성

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Ansible Control Node (실행 서버)
  control:
    image: ubuntu:20.04
    container_name: ansible-control
    hostname: control
    volumes:
      - /root/.ssh:/root/.ssh
      - ./infra-ansible:/ansible
    working_dir: /ansible
    entrypoint: /bin/bash
    command: -c "sleep 3600"
    networks:
      - tutorial

  # Managed Node 1 (대상 서버)
  node1:
    image: ubuntu:20.04
    container_name: ansible-node1
    hostname: node1
    environment:
      - ROOT_PASSWORD=password
    networks:
      - tutorial
    entrypoint: /bin/bash
    command: -c "
      apt-get update &&
      apt-get install -y openssh-server &&
      mkdir -p /run/sshd &&
      service ssh start &&
      sleep 3600
    "

  # Managed Node 2
  node2:
    image: ubuntu:20.04
    container_name: ansible-node2
    hostname: node2
    networks:
      - tutorial
    entrypoint: /bin/bash
    command: -c "
      apt-get update &&
      apt-get install -y openssh-server &&
      mkdir -p /run/sshd &&
      service ssh start &&
      sleep 3600
    "

networks:
  tutorial:
    driver: bridge
```

### 시작

```bash
# 서비스 시작
docker-compose up -d

# Control Node 접속
docker-compose exec control bash

# 컨테이너 내부에서
apt-get update && apt-get install -y ansible
ansible --version
```

## Inventory 파일 이해

### 예시: development.ini

```ini
[all:vars]
ansible_user=root
ansible_password=password
ansible_connection=ssh
ansible_port=22

# API 서버 그룹
[api_servers]
api-01 ansible_host=10.0.0.10
api-02 ansible_host=10.0.0.11
api-03 ansible_host=10.0.0.12

# 데이터베이스 그룹
[database_servers]
pg-primary-01 ansible_host=10.0.0.20
pg-standby-01 ansible_host=10.0.0.21

# AI 서버 그룹
[ai_servers]
ai-01 ansible_host=10.0.0.30
ai-02 ansible_host=10.0.0.31
ai-03 ansible_host=10.0.0.32

# Redis 서버 그룹
[redis_servers]
redis-01 ansible_host=10.0.0.40

# 모든 서버 그룹
[all_servers:children]
api_servers
database_servers
ai_servers
redis_servers
```

### Inventory 검증

```bash
# 인벤토리 호스트 목록
ansible-inventory -i inventory/development.ini --list

# 특정 그룹 호스트
ansible-inventory -i inventory/development.ini --host api-01

# YAML 형식으로 출력
ansible-inventory -i inventory/development.ini --list --yaml
```

## 간단한 Playbook 실행

### Playbook 기본 구조

```yaml
# playbooks/test.yml
---
- name: 테스트 플레이북
  hosts: all_servers
  gather_facts: yes
  tasks:
    - name: 호스트명 출력
      debug:
        msg: "현재 호스트: {{ inventory_hostname }}"

    - name: OS 정보 출력
      debug:
        msg: "OS: {{ ansible_os_family }} {{ ansible_distribution_version }}"

    - name: 메모리 정보
      debug:
        msg: "메모리: {{ ansible_memtotal_mb }} MB"
```

### Playbook 실행

```bash
# 개발 환경에서 실행
ansible-playbook \
  -i inventory/development.ini \
  playbooks/test.yml

# 결과 예:
# PLAY [테스트 플레이북] ********************
# TASK [Gathering Facts] ..................... ok
# TASK [호스트명 출력] ..................... ok
# TASK [OS 정보 출력] ..................... ok
# TASK [메모리 정보] ..................... ok
# PLAY RECAP .....................
# api-01: ok=4
# api-02: ok=4
# ...
```

### 실행 옵션

```bash
# 특정 그룹에만 실행
ansible-playbook -i inventory/development.ini playbooks/test.yml \
  --limit api_servers

# 특정 태스크부터 실행
ansible-playbook -i inventory/development.ini playbooks/deploy.yml \
  --start-at-task="docker-pull"

# Dry-run (실제 실행 없이 예상 결과 확인)
ansible-playbook -i inventory/development.ini playbooks/provision.yml \
  --check

# 더블 verbose (상세 로그)
ansible-playbook -i inventory/development.ini playbooks/test.yml \
  -vv

# 특정 호스트에만
ansible-playbook -i inventory/development.ini playbooks/test.yml \
  --limit api-01
```

## 실습: 패키지 설치 자동화

### Playbook: Docker 설치

```yaml
# playbooks/install-docker.yml
---
- name: Docker 설치
  hosts: all_servers
  become: yes
  gather_facts: yes

  tasks:
    - name: 기존 Docker 제거
      apt:
        name: docker.io
        state: absent
      when: ansible_os_family == "Debian"

    - name: Docker 저장소 추가
      apt_repository:
        repo: ppa:ondrej/docker
        state: present
      when: ansible_os_family == "Debian"

    - name: 패키지 업데이트
      apt:
        update_cache: yes
      when: ansible_os_family == "Debian"

    - name: Docker 설치
      apt:
        name:
          - docker.io
          - docker-compose
          - python3-docker
        state: present
      when: ansible_os_family == "Debian"

    - name: Docker 서비스 시작
      systemd:
        name: docker
        state: started
        enabled: yes

    - name: 사용자 Docker 권한 추가
      user:
        name: ubuntu
        groups: docker
        append: yes

    - name: Docker 버전 확인
      command: docker --version
      register: docker_version

    - name: Docker 버전 출력
      debug:
        msg: "{{ docker_version.stdout }}"
```

### 실행

```bash
# 모든 서버에 Docker 설치
ansible-playbook \
  -i inventory/development.ini \
  playbooks/install-docker.yml

# 진행 상황 확인
# TASK [Docker 설치] ........... ok
# TASK [Docker 서비스 시작] ... ok
# TASK [Docker 버전 출력] ..... ok
```

## 실습: 설정 파일 배포

### Playbook: Redis 설정 배포

```yaml
# playbooks/deploy-redis-config.yml
---
- name: Redis 설정 배포
  hosts: redis_servers
  become: yes

  tasks:
    - name: Redis 설정 디렉토리 생성
      file:
        path: /etc/redis
        state: directory
        owner: redis
        group: redis
        mode: '0755'

    - name: Redis 설정 파일 배포
      template:
        src: templates/redis.conf.j2
        dest: /etc/redis/redis.conf
        owner: redis
        group: redis
        mode: '0644'
      notify: Restart Redis

    - name: Redis 서비스 재시작
      systemd:
        name: redis-server
        state: restarted
        enabled: yes

  handlers:
    - name: Restart Redis
      systemd:
        name: redis-server
        state: restarted
```

### 설정 템플릿 파일

```jinja2
# templates/redis.conf.j2
# Redis 설정 (Ansible 템플릿)

# 바인드 주소
bind 0.0.0.0

# 포트
port 6379

# 접속 타임아웃
timeout 0

# 데이터베이스 수
databases 16

# RDB 저장 설정
save 900 1
save 300 10
save 60 10000

# AOF (Append Only File) 활성화
appendonly yes

# 로그 레벨
loglevel notice

# 로그 파일
logfile "/var/log/redis/redis-server.log"

# 최대 메모리
maxmemory 256mb

# 메모리 제거 정책
maxmemory-policy allkeys-lru
```

### 실행

```bash
ansible-playbook \
  -i inventory/development.ini \
  playbooks/deploy-redis-config.yml
```

## MOFL 실제 사용 사례

### 1. 새 서버 프로비저닝

```bash
# 1. 인벤토리에 새 서버 추가
cat >> inventory/production.ini << 'EOF'
[ai_servers]
ai-04 ansible_host=10.0.0.33
EOF

# 2. Provision 플레이북 실행
ansible-playbook \
  -i inventory/production.ini \
  playbooks/provision.yml \
  --limit ai-04

# 3. 실행 내용:
#   - SSH 키 설정
#   - 기본 패키지 설치
#   - Docker 설치
#   - 모니터링 에이전트 설치
#   - 방화벽 설정
```

### 2. 버전 배포

```bash
# 새 버전의 Docker 이미지를 모든 API 서버에 배포
ansible-playbook \
  -i inventory/production.ini \
  playbooks/deploy.yml \
  --limit api_servers \
  -e "image_version=v2.0.0"

# 변수 설명:
# -e "key=value": extra vars 전달
```

### 3. 보안 패치 적용

```bash
# 모든 서버에 보안 업데이트
ansible-playbook \
  -i inventory/production.ini \
  playbooks/security.yml

# 작업:
# - 시스템 패키지 업데이트
# - SSH 보안 설정
# - 방화벽 규칙 업데이트
# - 서비스 재시작
```

## 자주 쓰는 명령어

### Ad-hoc 명령어 (미리 작성된 playbook 없이 즉시 실행)

```bash
# 모든 서버에 명령어 실행
ansible -i inventory/development.ini all_servers -m command \
  -a "uptime"

# 패키지 상태 확인
ansible -i inventory/development.ini all_servers -m shell \
  -a "apt list --upgradable"

# 서비스 상태 확인
ansible -i inventory/development.ini all_servers -m systemd \
  -a "name=docker state=started enabled=yes"

# 파일 복사
ansible -i inventory/development.ini api_servers -m copy \
  -a "src=/local/file dest=/remote/path"

# 설정 파일 편집
ansible -i inventory/development.ini all_servers -m lineinfile \
  -a "path=/etc/docker/daemon.json regexp='^  \"log-driver\"' \
       line='  \"log-driver\": \"json-file\"'"
```

### Playbook 검증 및 실행

```bash
# Playbook 문법 검사
ansible-playbook --syntax-check playbooks/deploy.yml

# Dry-run (실제 변경 없이 확인)
ansible-playbook -i inventory/production.ini playbooks/deploy.yml --check

# Diff 모드 (변경 사항 미리 보기)
ansible-playbook -i inventory/production.ini playbooks/deploy.yml --check --diff

# 특정 호스트만 실행
ansible-playbook -i inventory/production.ini playbooks/deploy.yml \
  -l api-01,api-02

# 태그별 실행
ansible-playbook -i inventory/production.ini playbooks/deploy.yml --tags docker

# 특정 태그 건너뛰기
ansible-playbook -i inventory/production.ini playbooks/deploy.yml --skip-tags db
```

### 모니터링 및 디버깅

```bash
# 호스트 정보 조회
ansible -i inventory/development.ini api-01 -m setup

# 특정 정보만 조회
ansible -i inventory/development.ini api-01 -m setup \
  -a "filter=ansible_os_family"

# 연결 테스트
ansible -i inventory/development.ini all_servers -m ping

# 변수 확인
ansible -i inventory/development.ini api-01 -m debug \
  -a "var=hostvars['api-01']"

# 타이밍 정보 (각 작업 소요 시간)
ansible-playbook -i inventory/development.ini playbooks/deploy.yml \
  --timer
```

## 실습: 전체 워크플로우

### 1단계: 인벤토리 확인

```bash
ansible-inventory -i inventory/development.ini --list --yaml
```

### 2단계: 모든 서버 헬스 체크

```bash
ansible -i inventory/development.ini all_servers -m ping
# 모든 호스트에서 "pong" 응답되면 정상
```

### 3단계: 현재 상태 수집

```bash
ansible-playbook -i inventory/development.ini playbooks/gather-facts.yml
# (facts.yml이 없으면 다음 대신)
ansible -i inventory/development.ini all_servers -m setup
```

### 4단계: 변경사항 미리 확인

```bash
ansible-playbook -i inventory/development.ini playbooks/deploy.yml --check
```

### 5단계: 실제 배포

```bash
ansible-playbook -i inventory/development.ini playbooks/deploy.yml
```

### 6단계: 배포 결과 확인

```bash
ansible -i inventory/development.ini all_servers -m command \
  -a "docker ps"
```

## 장애 대응

### 1. SSH 연결 실패

```bash
# 증상: "Failed to connect to the host via ssh"

# 진단
ssh -v api-01  # verbose 모드로 연결 시도

# 해결
# 1. SSH 키 확인
ls -la ~/.ssh/id_rsa
# 2. 권한 설정
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
# 3. 공개 키가 원격 서버에 있는지 확인
ssh api-01 "cat ~/.ssh/authorized_keys"
```

### 2. 권한 부족 (Permission Denied)

```bash
# 증상: "Permission denied" 또는 "sudo password required"

# 원인: sudo 권한 필요

# Playbook에서 해결
become: yes  # 각 task에서 또는 play 수준에서

# Or:
ansible-playbook -i inventory/development.ini playbooks/deploy.yml -K
# -K: 대화형으로 sudo 비밀번호 입력

# 또는 설정 파일
# [defaults]
# become_method=sudo
# become_user=root
```

### 3. 호스트 찾을 수 없음

```bash
# 증상: "Unable to parse ... as an int"

# 원인: 인벤토리 파일 문법 오류

# 확인
ansible-inventory -i inventory/development.ini --list
# 에러 메시지 확인

# 수정
cat inventory/development.ini | head -20
# YAML 형식인지 INI 형식인지 확인
```

### 4. 플레이북 변수 오류

```bash
# 증상: "undefined variable"

# 진단
ansible-playbook -i inventory/development.ini playbooks/deploy.yml -vv
# 더블 verbose로 변수 확인

# 해결
# 1. group_vars 또는 host_vars 확인
cat group_vars/api_servers.yml
# 2. 플레이북에서 변수 정의 확인
grep -n "set_fact\|vars:" playbooks/deploy.yml
# 3. -e로 변수 전달
ansible-playbook -i inventory/development.ini playbooks/deploy.yml \
  -e "image_version=v2.0.0"
```

### 5. 작업 시간 초과

```bash
# 증상: "timeout while waiting for"

# 원인: 작업이 오래 걸림

# 해결
# 1. 타임아웃 증가
ansible-playbook -i inventory/development.ini playbooks/deploy.yml \
  -e "ansible_timeout=600"

# 2. 또는 플레이북에서
tasks:
  - name: 시간 오래 걸리는 작업
    command: /long/running/command
    timeout: 600
```

## 다음 단계

Ansible을 통해 MOFL의 모든 서버를 일관되게 관리할 수 있습니다.

이 6가지 튜토리얼을 완료하면:
- ✅ Docker로 컨테이너 실행
- ✅ Redis로 캐시 및 메시지 큐
- ✅ NFS로 데이터 공유
- ✅ etcd로 클러스터 상태 관리
- ✅ VPN으로 원격 접근
- ✅ Ansible로 서버 자동 관리

**MOFL 시스템을 이해하고 운영할 준비가 완료되었습니다!**

## 추가 학습 자료

### infra-ansible 레포 구조 [TODO: 엔지니어 확인 필요]

```
infra-ansible/
├── ansible.cfg              # Ansible 설정
├── inventory/
│   ├── production.ini        # 운영 환경
│   ├── development.ini       # 개발 환경
│   ├── group_vars/
│   │   ├── api_servers.yml
│   │   ├── database_servers.yml
│   │   └── all.yml
│   └── host_vars/
│       └── api-01.yml
├── playbooks/
│   ├── provision.yml         # 초기 프로비저닝
│   ├── deploy.yml            # 배포
│   ├── security.yml          # 보안 설정
│   └── monitoring.yml        # 모니터링
├── roles/
│   ├── docker-install/
│   ├── postgresql-setup/
│   ├── redis-setup/
│   ├── nfs-mount/
│   └── monitoring-agent/
└── README.md
```

### 권장 학습 순서

1. **기본**: Ad-hoc 명령어로 간단한 작업 자동화
2. **중급**: Playbook 작성 및 실행
3. **고급**: Role 구성 및 복잡한 워크플로우
4. **최고급**: 조건부 작업, 루프, 에러 처리

## 핵심 정리

**Ansible 5가지 필수 요소**:
1. **Inventory** - 관리 대상 서버 목록
2. **Playbook** - 실행할 작업들
3. **Module** - 실제 작업 (apt, systemd, copy 등)
4. **Role** - 관련 작업 묶음
5. **Variable** - 설정 및 데이터

**Ansible 실행 흐름**:
```
Playbook → Task → Module → 원격 서버 실행 → 결과 수집
```

**MOFL에서의 중요성**:
- 모든 서버를 동일 상태로 유지
- 신규 서버 배포 자동화
- 일관된 보안 설정 적용
- DevOps 팀의 운영 부담 감소
