# 05. VPN - 원격 접근

## 목적
VPN (Virtual Private Network)은 **공개 네트워크(인터넷)를 통해 안전한 "터널"을 만들어 원격에서 회사 내부망에 접근**할 수 있게 합니다.

MOFL 인프라는 내부망에 있으므로, 원격지에서 개발/운영하려면 VPN 접속이 필수입니다.

## 우리 시스템에서의 역할

| VPN 종류 | 역할 | 설명 |
|---------|------|------|
| **SSTS VPN** | 직원 원격 접근 | 사무실 밖에서 내부 서버 접속 |
| **AWS VPN** | 하이브리드 클라우드 | AWS와 온프레미스 간 안전한 통신 |

### VPN 접속 전/후 차이

```
[VPN 전] 직원 PC (공개 인터넷)
  ↓
  ✗ 직접 접근 불가
  ✗ MOFL 내부 서버 (10.x.x.x) 도달 불가

[VPN 후] 직원 PC → VPN 터널 → MOFL 내부망
  ↓
  ✓ SSH로 서버 접속 가능
  ✓ 내부 데이터베이스 접근 가능
  ✓ web_dashboard 접속 가능
```

### 아키텍처

```
┌─────────────────────────────────────────────────┐
│  직원 PC (원격지)                               │
│  ├─ VPN Client 실행 (WireGuard, OpenVPN 등)    │
│  └─ 가상 네트워크 인터페이스 생성 (tun0)       │
└────────────────┬────────────────────────────────┘
                 │ 암호화된 터널
         ┌───────▼──────────┐
         │  VPN Gateway     │
         │  (인터넷 경계)    │
         └───────┬──────────┘
                 │
┌────────────────▼──────────────────────────────┐
│  MOFL 내부망 (10.x.x.x)                       │
│  ├─ API 서버 (10.0.0.10)                     │
│  ├─ PostgreSQL (10.0.0.20)                   │
│  ├─ Redis (10.0.0.30)                        │
│  └─ NFS 서버 (10.0.0.40)                    │
└───────────────────────────────────────────────┘
```

## VPN 기술 이해

### 1. SSTS VPN (사내 VPN)

#### 특징
- **프로토콜**: WireGuard, OpenVPN, IPSec 등 [TODO: 엔지니어 확인 필요]
- **위치**: MOFL 내부 게이트웨이
- **인증**: 사내 계정 + 인증서
- **포트**: [TODO: 엔지니어 확인 필요]
- **용도**: 직원이 원격지에서 내부 서버 접속

#### 연결 방식

```bash
# VPN 서버 정보 [TODO: 엔지니어 확인 필요]
VPN_SERVER=vpn.mofl.com
VPN_PORT=1194
VPN_PROTOCOL=wireguard

# 클라이언트 인증서 위치
~/.mofl/vpn/client.key
~/.mofl/vpn/client.crt
```

### 2. AWS VPN (사이트 간 VPN)

#### 특징
- **목적**: AWS와 온프레미스(MOFL 데이터센터) 간 연결
- **프로토콜**: IPSec Site-to-Site VPN [TODO: 엔지니어 확인 필요]
- **용도**: 하이브리드 클라우드 데이터 동기화
- **자동화**: Go 기반 vpn 레포에서 관리

#### Go 기반 VPN 관리 도구

```
/path/to/vpn  (Go 레포)
├── main.go
├── config/
│   ├── ssts.yaml  (SSTS VPN 설정)
│   └── aws.yaml   (AWS VPN 설정)
└── scripts/
    ├── connect.sh
    ├── disconnect.sh
    └── status.sh
```

[TODO: 엔지니어 확인 필요]
- vpn 레포 경로
- 정확한 도구 명령어
- 설정 파일 구조

## 개발 환경에서 WireGuard로 VPN 이해하기

### WireGuard란?
- 최신 VPN 프로토콜 (매우 빠르고 간단)
- Linux 커널에 통합
- 256비트 암호화

### WireGuard 설치

```bash
# Ubuntu/Debian
sudo apt-get install wireguard wireguard-tools

# macOS
brew install wireguard-tools

# CentOS/RHEL
sudo yum install wireguard-tools

# 확인
wg --version
```

### 간단한 Point-to-Point VPN 구성

이 실습은 **개념 이해용**입니다. 실제 MOFL VPN 접속은 다릅니다.

#### 구성도
```
┌──────────────────┐ VPN Tunnel ┌──────────────────┐
│  VPN 서버        │◄────────────►│  VPN 클라이언트  │
│  (10.0.0.1)      │  WireGuard   │  (10.0.0.2)     │
│  wg0: 10.0.0.1   │              │  wg0: 10.0.0.2  │
└──────────────────┘              └──────────────────┘
```

#### Step 1: 서버 설정

```bash
# 서버 개인키/공개키 생성
wg genkey | tee server_private.key | wg pubkey > server_public.key

# 클라이언트 개인키/공개키 생성
wg genkey | tee client_private.key | wg pubkey > client_public.key

# 서버 VPN 인터페이스 설정 파일
sudo tee /etc/wireguard/wg0.conf << 'EOF'
[Interface]
PrivateKey = $(cat server_private.key)
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
PublicKey = $(cat client_public.key)
AllowedIPs = 10.0.0.2/32
EOF

# 권한 설정
sudo chmod 600 /etc/wireguard/wg0.conf

# WireGuard 시작
sudo wg-quick up wg0

# 상태 확인
sudo wg show

# 출력 예:
# interface: wg0
#   public key: <server_public_key>
#   private key: (hidden)
#   listening port: 51820
```

#### Step 2: 클라이언트 설정

```bash
# 클라이언트 VPN 인터페이스 설정 파일
tee ~/.wireguard/mofl.conf << 'EOF'
[Interface]
PrivateKey = $(cat client_private.key)
Address = 10.0.0.2/24

[Peer]
PublicKey = $(cat server_public.key)
AllowedIPs = 10.0.0.0/24
Endpoint = <server_external_ip>:51820
PersistentKeepalive = 25
EOF

chmod 600 ~/.wireguard/mofl.conf

# VPN 연결
sudo wg-quick up ~/.wireguard/mofl.conf

# 상태 확인
sudo wg show

# 핑 테스트
ping 10.0.0.1

# 연결 해제
sudo wg-quick down ~/.wireguard/mofl.conf
```

## MOFL VPN 실제 접속

### SSTS VPN 접속 (직원용)

#### 1. VPN 클라이언트 설치
```bash
# 회사에서 제공하는 VPN 클라이언트 설치
# [TODO: 엔지니어 확인 필요] - 클라이언트 다운로드 링크, 버전

# 예시 (실제 도구명 확인 필요)
sudo apt-get install mofl-vpn-client
```

#### 2. VPN 설정 파일 배포
```bash
# 회사에서 제공하는 .ovpn 또는 .conf 파일을 홈디렉토리에 저장
# ~/.mofl/vpn/config.ovpn

# 또는 환경변수 설정
export MOFL_VPN_CONFIG=~/.mofl/vpn/config.ovpn
```

#### 3. VPN 연결
```bash
# SSTS VPN 연결 [TODO: 엔지니어 확인 필요]
# 다양한 도구 중 하나 사용 가능:

# 옵션 1: OpenVPN 클라이언트
sudo openvpn --config ~/.mofl/vpn/config.ovpn

# 옵션 2: NetworkManager GUI
nmtui
# → VPN 선택 → 활성화

# 옵션 3: 명령어 라인
nmcli connection up mofl-vpn

# VPN 연결 확인
ip addr show
# tun0 또는 wg0 인터페이스가 보여야 함

# IP 확인
ifconfig tun0 | grep inet
# inet 10.x.x.x netmask...

# 내부 서버 연결 테스트
ping 10.0.0.20  # PostgreSQL 서버
ssh user@10.0.0.10  # API 서버 SSH
```

#### 4. VPN 연결 해제
```bash
# 연결 해제
sudo openvpn --config ~/.mofl/vpn/config.ovpn &
# Ctrl+C

# 또는
nmcli connection down mofl-vpn
```

### AWS VPN 접속 (DevOps용)

#### Go 기반 VPN 도구 사용

```bash
# vpn 레포 클론 [TODO: 엔지니어 확인 필요]
git clone https://internal-git/mofl/vpn.git
cd vpn

# 설정 확인
cat config/aws.yaml
# endpoint: vpn.aws.mofl.com
# port: 1194
# protocol: ipsec

# VPN 연결
./scripts/connect.sh aws

# 상태 확인
./scripts/status.sh

# 로그 확인
tail -f logs/vpn.log

# 연결 해제
./scripts/disconnect.sh aws
```

## VPN 연결 상태 확인

### 터미널에서 확인

```bash
# 1. VPN 인터페이스 확인
ip addr show | grep -E "tun|wg"

# 2. VPN 라우팅 테이블
ip route | grep "10.0.0"

# 3. VPN 연결 상태
sudo wg show  # WireGuard인 경우

# 4. 내부 서버 접근 테스트
ping 10.0.0.20
ssh user@10.0.0.10

# 5. DNS 확인 (내부 DNS도 사용하는지)
nslookup redis.internal
# 결과: 10.0.0.30 또는 유사한 내부 IP
```

### GUI 도구로 확인 (NetworkManager)

```bash
# NetworkManager 상태 확인
nmcli connection show

# VPN 연결 상태
nmcli connection show mofl-vpn
# Name: mofl-vpn
# UUID: ...
# TYPE: vpn
# DEVICE: tun0
# STATE: activated  ← 활성화 상태
```

## 자주 쓰는 명령어

### VPN 연결/해제

```bash
# NetworkManager 사용
nmcli connection up mofl-vpn
nmcli connection down mofl-vpn

# 상태 확인
nmcli connection show mofl-vpn | grep STATE

# OpenVPN 클라이언트 (백그라운드)
openvpn --config ~/.mofl/vpn/config.ovpn --daemon
openvpn --config ~/.mofl/vpn/config.ovpn --killall

# WireGuard
sudo wg-quick up wg0
sudo wg-quick down wg0
```

### 라우팅 확인

```bash
# 현재 라우팅 테이블
route -n | grep "10.0"

# 특정 IP 라우팅 확인
ip route get 10.0.0.20

# VPN을 통한 트래픽 확인
traceroute 10.0.0.20
# hop 1: 10.0.0.1 (VPN 게이트웨이)
```

### 성능 모니터링

```bash
# VPN 인터페이스 통계
ifconfig tun0 | grep -E "RX|TX|dropped"

# 네트워크 대역폭 사용
iftop -i tun0

# 핑 테스트 (지연시간)
ping -c 10 10.0.0.20 | grep "min/avg/max"
# 예: min/avg/max = 15.234/18.456/22.123 ms

# 속도 테스트 (대용량 파일 전송)
time scp -r ~/large_file user@10.0.0.10:/tmp/
```

## 우리 시스템과 연결해보기

### VPN을 통한 MOFL 접근 플로우

```
1. 원격지 PC에서 VPN 연결
   └─ SSTS VPN 게이트웨이 인증
   └─ 내부망 IP 할당 (10.x.x.x)

2. MOFL 내부 서버 접근
   └─ SSH로 API 서버 접속
   └─ PostgreSQL 클라이언트로 DB 연결
   └─ Redis CLI로 캐시 접근
   └─ 브라우저에서 web_dashboard 접속

3. 개발 작업 수행
   └─ 로그 파일 조회
   └─ 데이터베이스 쿼리
   └─ 서비스 재시작 등

4. VPN 연결 해제
   └─ 내부망 접근 불가능
```

### 개발자 일일 작업 예시

```bash
# 아침: VPN 연결
nmcli connection up mofl-vpn
echo "VPN 연결됨. 내부 서버 접근 준비 완료"

# 1. API 서버 로그 확인
ssh devops@10.0.0.10
tail -f /var/log/mofl/api.log

# 2. 데이터베이스 상태 확인
psql -h 10.0.0.20 -U admin -d mofl_db
SELECT version();  # PostgreSQL 버전 확인

# 3. Redis 캐시 상태 확인
redis-cli -h 10.0.0.30 -p 6379
INFO clients

# 4. web_dashboard 접속
# 브라우저에서: http://10.0.0.50:8000

# 저녁: VPN 연결 해제
nmcli connection down mofl-vpn
echo "VPN 연결 해제됨"
```

## 장애 대응

### 1. VPN 연결 안 됨

```bash
# 진단
nmcli connection show mofl-vpn | grep STATE
# STATE: disconnected

# 원인 확인
journalctl -u NetworkManager -n 20

# 해결
# 1. VPN 설정 파일 확인
cat ~/.mofl/vpn/config.ovpn
# 2. VPN 서버 연결성 확인
ping 203.0.113.1  # VPN 서버 외부 IP
# 3. 방화벽 확인
sudo ufw status
# 4. VPN 재연결
nmcli connection down mofl-vpn
nmcli connection up mofl-vpn
```

### 2. VPN 연결되었지만 내부 서버 도달 불가

```bash
# 진단
ip addr show tun0  # VPN 인터페이스 확인
route -n | grep tun0  # 라우팅 확인

# 원인: 라우팅 설정 누락
# 해결: VPN 설정 파일 수정
cat >> ~/.mofl/vpn/config.ovpn << 'EOF'
route 10.0.0.0 255.255.255.0
EOF

nmcli connection reload
nmcli connection down mofl-vpn
nmcli connection up mofl-vpn

# 재확인
ping 10.0.0.20
```

### 3. VPN 매우 느림

```bash
# 진단
ping -c 10 10.0.0.20 | grep "avg"
# avg > 100ms이면 느린 것

# 원인: 네트워크 혼잡, 멀리 떨어진 게이트웨이

# 해결
# 1. 로컬 연결 확인
ping 8.8.8.8  # 인터넷 속도 확인

# 2. VPN 게이트웨이 변경
# ~/.mofl/vpn/config.ovpn의 remote 값 변경

# 3. VPN 암호화 강도 조정 (빠른 프로토콜로)
# cipher 값 변경: AES-128-CBC (빠르지만 덜 안전)

# 4. 대안: 기숙사 또는 회사 와이파이 사용
```

### 4. VPN 자주 끊김

```bash
# 증상: 몇 분마다 연결 해제됨

# 원인: 방화벽이 오래된 연결 정리, 인터넷 불안정

# 해결
# 1. VPN 설정에 keep-alive 추가
echo "keepalive 10 60" >> ~/.mofl/vpn/config.ovpn

# 2. VPN 프로토콜 변경 (더 안정적인 것으로)
# [TODO: 엔지니어 확인 필요] - 권장 프로토콜

# 3. VPN 서버 변경
# 다른 VPN 게이트웨이 사용

# 4. 재시작
nmcli connection up mofl-vpn --ignore-auto-dns
```

### 5. 회사 내부에서도 VPN이 필요한가?

```bash
# 회사 사무실 내부 와이파이: VPN 불필요
# 직원 개인 핸드폰: VPN 필요 (외부망)
# 출장지/카페: VPN 필수

# VPN 상태 확인
nmcli connection show mofl-vpn | grep STATE

# 상황에 따라 필요시만 연결
nmcli connection up mofl-vpn
```

## 보안 모범 사례

```bash
# 1. VPN 설정 파일 보호
chmod 600 ~/.mofl/vpn/config.ovpn

# 2. VPN 비밀번호 저장 금지
# config.ovpn에서 ask-pass 또는 auth-user-pass 사용

# 3. VPN 사용 후 반드시 해제
nmcli connection down mofl-vpn

# 4. 공용 Wi-Fi에서만 VPN 사용
# (회사 내부 네트워크에서는 불필요)

# 5. VPN 연결 상태 수시 확인
alias check-vpn='nmcli connection show mofl-vpn | grep STATE'
check-vpn

# 6. 로그 확인
tail -20 ~/.vpn-log  # [TODO: 엔지니어 확인 필요]
```

## 다음 단계

마지막 튜토리얼은 **Ansible** - MOFL 서버의 설정과 배포를 자동화하는 도구입니다.
VPN이 "개인이 내부망에 접근하는 터널"이라면, Ansible은 "여러 서버를 일괄 관리하는 도구"입니다.

**VPN 핵심 정리**:
- ✅ **SSTS VPN** - 직원 원격 접근용
- ✅ **AWS VPN** - 하이브리드 클라우드용
- ✅ **WireGuard/OpenVPN** - 암호화된 터널
- ✅ **Go 기반 도구** - VPN 자동화
- ✅ **VPN 연결 후** - 내부 서버 접근 가능 (10.x.x.x)
