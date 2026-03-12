# infra-ansible CLAUDE.md

## Purpose
Ansible playbooks for infrastructure operations. Shell-based automation for server provisioning, service management, configuration updates, and maintenance tasks.

## Tech Stack (코드 확인)
- **Orchestration**: Ansible (remote_user: monitoring)
- **Language**: YAML (26 playbooks), Shell (35+ scripts), Jinja2 (9 templates), Python
- **Inventory**: playbooks/hosts.yaml (groups: citus_coordinator, citus_workers, ds1-ds6, ai5 등)
- **Config**: ansible.cfg (host_key_checking disabled, timeout 30s)
- **Fact Cache**: jsonfile at `/home/monitoring/ansible/fact_cache`
- **Log**: `/home/monitoring/ansible/playbooks/ansible.log`
- **Backup**: S3 Glacier IR (bucket: mofl.backupdata, region: ap-northeast-2)

## Directory Structure
```
infra-ansible/
├── inventory/
│   ├── hosts.ini                # Static inventory
│   ├── hosts.yml                # Dynamic inventory (optional)
│   ├── group_vars/
│   │   ├── all.yml              # Variables for all hosts
│   │   ├── web_servers.yml
│   │   ├── db_servers.yml
│   │   └── infra_servers.yml
│   └── host_vars/
│       ├── ds0.yml
│       ├── ds1.yml
│       ├── ds8.yml
│       └── djds0.yml
├── roles/
│   ├── docker/                  # Docker installation
│   │   ├── tasks/
│   │   ├── handlers/
│   │   ├── defaults/
│   │   └── templates/
│   ├── docker-compose/          # Docker Compose setup
│   ├── jenkins-agent/           # Jenkins agent setup
│   ├── monitoring/              # Prometheus, Grafana agents
│   ├── postgresql/              # PostgreSQL setup
│   ├── redis/                   # Redis installation
│   ├── ssh-hardening/           # SSH security
│   └── common/                  # Common utilities
├── playbooks/
│   ├── provision.yml            # Initial server setup
│   ├── deploy-service.yml       # Deploy containers
│   ├── restart-services.yml     # Service restart
│   ├── backup.yml               # Backup jobs
│   ├── security-patch.yml       # Security updates
│   └── health-check.yml         # Service health checks
├── group_vars/
│   └── all.yml                  # Global variables
├── ansible.cfg                  # Ansible configuration
└── Makefile
```

## Inventory Structure

### hosts.ini
```ini
[web_servers]
ds0 ansible_host=10.0.1.10 ansible_user=ubuntu
ds8 ansible_host=10.0.1.20 ansible_user=ubuntu

[db_servers]
djds1 ansible_host=10.0.2.10 ansible_user=ubuntu

[infra_servers]
djds0 ansible_host=10.0.2.5 ansible_user=ubuntu
djds1 ansible_host=10.0.2.10 ansible_user=ubuntu

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### group_vars/all.yml
```yaml
# Global variables
docker_version: "latest"
docker_compose_version: "2.10.0"
timezone: "Asia/Seoul"
ntp_servers:
  - ntp.ubuntu.com

# Ansible settings
ansible_become_method: sudo
ansible_become_user: root
```

### host_vars/ds0.yml
```yaml
# Server-specific variables
hostname: ds0
timezone: Asia/Seoul
memory_gb: 64
docker_daemon_opts:
  registry-mirrors:
    - "https://harbor.mofl.ai"
```

## Roles

### docker
**Purpose**: Docker engine installation and configuration

```yaml
# roles/docker/tasks/main.yml
- name: Install Docker dependencies
  apt:
    name:
      - apt-transport-https
      - ca-certificates
      - curl
      - gnupg
      - lsb-release
    state: present

- name: Add Docker GPG key
  apt_key:
    url: https://download.docker.com/linux/ubuntu/gpg
    state: present

- name: Install Docker
  apt:
    name: docker-ce
    state: present
```

### docker-compose
**Purpose**: Docker Compose installation

```yaml
- name: Download Docker Compose
  get_url:
    url: "https://github.com/docker/compose/releases/download/v{{ docker_compose_version }}/docker-compose-Linux-x86_64"
    dest: /usr/local/bin/docker-compose
    mode: '0755'
```

### common
**Purpose**: Common utilities (git, curl, vim, etc.)

```yaml
- name: Install common packages
  apt:
    name:
      - git
      - curl
      - vim
      - htop
      - net-tools
      - jq
    state: present
```

### monitoring
**Purpose**: Prometheus node exporter installation

```yaml
- name: Install Prometheus node exporter
  apt:
    name: prometheus-node-exporter
    state: present

- name: Start node exporter
  service:
    name: prometheus-node-exporter
    state: started
    enabled: yes
```

## Playbooks

### provision.yml - Initial Server Setup
```bash
# Run on new server
ansible-playbook -i inventory/hosts.ini playbooks/provision.yml --limit ds0

# What it does:
# 1. Update system packages
# 2. Install Docker + Docker Compose
# 3. Install common tools
# 4. Setup SSH hardening
# 5. Configure firewall
# 6. Enable monitoring agents
```

### deploy-service.yml - Deploy Containers
```bash
# Deploy service
ansible-playbook playbooks/deploy-service.yml -e "service=web_dashboard"

# Variables:
service: Service name (web_dashboard, predbox, etc.)
environment: dev / prod
tag: Docker image tag (latest, v1.0.0)
```

**Playbook logic**:
```yaml
- name: Pull latest image
  shell: docker pull harbor.mofl.ai/{{ service }}:{{ tag }}

- name: Stop old container
  shell: docker stop {{ service }} || true

- name: Remove old container
  shell: docker rm {{ service }} || true

- name: Start new container
  docker_container:
    name: "{{ service }}"
    image: "harbor.mofl.ai/{{ service }}:{{ tag }}"
    state: started
    restart_policy: always
```

### restart-services.yml - Service Restart
```bash
# Restart all services on specific host
ansible-playbook playbooks/restart-services.yml --limit ds0

# Restart specific service
ansible-playbook playbooks/restart-services.yml -e "service_name=web_dashboard"
```

### backup.yml - Backup Jobs
```bash
# Run backup on all servers
ansible-playbook playbooks/backup.yml

# What it does:
# 1. Database backups (PostgreSQL, MongoDB)
# 2. Configuration backups
# 3. Upload to backup storage
# 4. Cleanup old backups (retention policy)
```

### security-patch.yml - Security Updates
```bash
# Apply security patches
ansible-playbook playbooks/security-patch.yml --limit all

# Actions:
# 1. apt update && apt upgrade
# 2. Restart services if needed
# 3. Verify security patches applied
```

### health-check.yml - Service Health Checks
```bash
# Run health checks
ansible-playbook playbooks/health-check.yml

# Checks:
# 1. Docker running
# 2. Container status
# 3. Port connectivity
# 4. Database connectivity
# 5. Alert if unhealthy
```

## Build & Deploy

### Prerequisites
```bash
# Install Ansible
pip install ansible

# Install required collections
ansible-galaxy collection install community.docker

# Setup SSH keys
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa
# Copy public key to servers: ssh-copy-id user@host
```

### Development (Dry Run)
```bash
# Test without making changes
ansible-playbook playbooks/provision.yml \
    --inventory inventory/hosts.ini \
    --limit ds0 \
    --check

# Show what would change
--check --diff
```

### Production Deployment
```bash
# Run playbook
ansible-playbook playbooks/deploy-service.yml \
    --inventory inventory/hosts.ini \
    --limit web_servers \
    -e "service=web_dashboard environment=prod tag=latest"

# With become (sudo)
--become --become-user=ubuntu
```

## Common Operations

### Run Playbook on Specific Host
```bash
# Single host
ansible-playbook playbook.yml --limit ds0

# Host group
ansible-playbook playbook.yml --limit web_servers

# Multiple hosts
ansible-playbook playbook.yml --limit ds0,ds8
```

### Execute Ad-hoc Commands
```bash
# Simple command
ansible all -i inventory/hosts.ini -m command -a "uptime"

# Shell command
ansible web_servers -m shell -a "docker ps"

# Copy file to servers
ansible all -m copy -a "src=./config.yml dest=/etc/app/"

# Install package
ansible all -m apt -a "name=curl state=present"
```

### Check Connectivity
```bash
# Ping all hosts
ansible all -i inventory/hosts.ini -m ping

# Gather facts about host
ansible ds0 -i inventory/hosts.ini -m setup
```

### Debugging
```bash
# Increase verbosity
ansible-playbook playbook.yml -vv  # or -vvv for more detail

# Step through playbook
ansible-playbook playbook.yml --step

# Debug specific variables
ansible all -i inventory/hosts.ini -m debug -a "var=hostvars['ds0']"
```

## Configuration

### ansible.cfg
```ini
[defaults]
inventory = inventory/hosts.ini
host_key_checking = False
timeout = 30
log_path = /var/log/ansible.log

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

### SSH Configuration
```bash
# SSH config for Ansible (~/.ssh/config)
Host ds0
    HostName 10.0.1.10
    User ubuntu
    IdentityFile ~/.ssh/id_rsa

Host ds8
    HostName 10.0.1.20
    User ubuntu
    IdentityFile ~/.ssh/id_rsa
```

## Monitoring & Validation

### Gather Server Facts
```bash
ansible all -i inventory/hosts.ini -m setup > facts.json
```

### Test Playbook Syntax
```bash
ansible-playbook playbooks/deploy-service.yml --syntax-check
```

### Monitor Ansible Execution
```bash
# View execution logs
tail -f /var/log/ansible.log

# Real-time monitoring
watch -n 5 'docker ps'
```

## Troubleshooting

### SSH Connection Failures
```
FAILED! => {"msg": "Failed to connect to the host via ssh"
```
- SSH key 권한 확인: `chmod 600 ~/.ssh/id_rsa`
- Host 접근성 확인: `ssh -v user@host`
- Inventory 설정 재확인

### Privilege Escalation Issues
```
Permission denied while trying to connect
```
- User가 sudoers에 있는지 확인
- `become_ask_pass: True` 설정 (비밀번호 필요 시)

### Timeout Errors
```
FAILED - UNREACHABLE! => {"msg": "Failed to connect to the host"
```
- Network connectivity 확인: `ping host`
- Firewall rules 확인 (port 22)
- Ansible timeout 조정 (ansible.cfg)

### Idempotency Issues
```bash
# Task가 매번 변경된다면
# Use proper Ansible modules (not shell) when possible
- name: Bad
  shell: docker restart web_dashboard

# Good
- name: Good
  docker_container:
    name: web_dashboard
    state: restarted
```

## Best Practices

### Playbook Design
- One playbook per purpose
- Use roles for reusability
- Keep tasks idempotent (여러 번 실행해도 안전)
- Use tags for selective execution

### Variables Management
- group_vars for shared variables
- host_vars for host-specific
- Use vault for secrets: `ansible-vault create secrets.yml`

### Error Handling
```yaml
- name: Task with error handling
  docker_container:
    name: service
    state: started
  register: result
  ignore_errors: yes

- name: Handle failure
  debug:
    msg: "Service failed to start"
  when: result.failed
```

### Logging & Audit
- Enable ansible logging: `log_path` in ansible.cfg
- Regular backup of playbooks
- Document changes in git commits

## Key Files Reference
- **Inventory**: `inventory/hosts.ini`, `inventory/group_vars/`
- **Playbooks**: `playbooks/*.yml`
- **Roles**: `roles/*/`
- **Config**: `ansible.cfg`
- **Variables**: `group_vars/`, `host_vars/`

## 실제 Playbooks (코드 확인: 26개)

### Citus 클러스터 (6)
- `deploy_citus_coordinator.yml` — Coordinator (/nvme/citus_coord_prod)
- `deploy_citus_worker.yml` — Workers (/citus/citus_prod)
- `deploy_citus_standby_coordinator.yml` — Standby coordinator
- `deploy_citus_standby_workers.yml` — Standby workers
- `manage_citus_cluster.yml` — status/start/stop/restart/logs
- `prepare_citus_prod.yml` — Production 준비

### 배포 & 설정 (10)
- `deploy_exporter.yml` — Node Exporter, Promtail, cAdvisor
- `deploy_fail2ban.yml` — Fail2Ban (djds5)
- `deploy_harbor_cert.yml` — Harbor 인증서
- `deploy_sshkey.yml` — SSH 키 배포 (morir@sungyoon)
- `deploy_crontab.yml` — Cron job 스케줄 (ds1-ds6)
- `deploy_crontab_check.yml` — Cron 검증
- `deploy_docker_container_info.yml`, `deploy_process_info.yml` — 정보 수집
- `deploy_collect_logs.yml` — 로그 수집
- `deploy_claude_code.yml` — Claude Code 설치

### 데이터 & 백업 (2)
- `backup_data_s3.yml` — S3 Glacier 백업 (compress + GLACIER_IR)
- `collect_hardware_info.yml` — 하드웨어 인벤토리 (dmidecode, lscpu, nvidia-smi, lsblk)

### 보안 & 모니터링 (3)
- `deploy_ForeignIP.yml` / `execute_ForeignIP.yml` — 외국 IP 모니터링
- `deploy_shutdown.yml` — 서버 셧다운

### 기타 (5)
- `deploy_file.yml`, `delete_files.yml`, `update_docker_restart_policy.yml`
- `deploy_aws_cli.yml`, `aws_cli_examples.yml`

## 주요 Scripts (files/ 디렉토리, 35+)
- `backupToS3.sh`, `dailyBackupToS3.sh`, `dailyBackupToDS1NFS.sh` — 백업
- `mtrForeignConnections.sh` — 외국 IP 모니터링
- `cbForgCon_teams_alert.sh`, `np_teams_alert.sh` — Teams 알림
- `citus_prepared_rollback.sh` — Citus 롤백
- `etcd_defrag.sh` — etcd 디프래그
- `ipsec_watch.sh` — IPsec 터널 모니터링
- `cleanup_harbordocker_images.sh` — Harbor 이미지 정리
- `delete_spark_worker_work.sh` — Spark 정리 (cron target)
- `install_nvidia_container_toolkit.sh` — GPU 지원

## Notes
- Ansible은 agentless (각 서버에 agent 설치 불필요)
- remote_user: monitoring (ansible.cfg 기본값)
- SSH key 기반 인증 (host_key_checking disabled)
- 전통적인 roles/ 구조 없음 — playbooks에 직접 태스크 정의
- group_vars/host_vars도 없음 — vars/backup_config.yml + 인라인 변수
- .claude/command/ 디렉토리에 Claude 명령어 (ansiblerun, gitpush 등)
- `--check` 모드로 사전 테스트 권장
