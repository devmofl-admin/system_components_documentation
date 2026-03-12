# 엔지니어 퇴사 전 확인 요청 사항

**작성일:** 2026-03-11 (최종 수정: 2026-03-12)
**목적:** CLAUDE.md 인프라 문서와 실제 코드를 대조한 결과, 문서에 누락되거나 불일치하는 내용을 정리한 목록입니다. 퇴사 전에 각 항목에 대해 답변 또는 보충 설명을 부탁드립니다.

**정리 기준:** 코드 분석, Notion Engineering Wiki 교차 검증, 엔지니어 답변을 통해 확인된 항목은 하단 참고 테이블로 이동되었습니다. 아래는 **아직 미해결** 항목들입니다.

**답변 방식:** 각 질문 아래 `> 답변:` 블록에 직접 작성해주세요.

---

## 1. data_warehouse (dbt)

### 1-1. _ca suffix 파일 용도
seeds/ 디렉토리의 `_ca` suffix 파일들(`shop_location_ca.csv`, `warehouse_seed_ca.csv` 등)은 Canada 관련 데이터로 확인되었습니다. Notion wiki에는 "지워도 될 것 같다"는 의견이 있습니다. 실제로 삭제해도 되나요? 현재 사용되는 곳이 있나요?

> 답변:

### 1-2. daily_prediction_pipeline.sh
이 스크립트의 정확한 실행 주기, 트리거 방식, 의존하는 외부 서비스를 설명해주세요. cron으로 돌리나요, 아니면 다른 방식인가요?

> 답변:

### 1-3. delivery/ 디렉토리
`delivery/` 디렉토리가 존재하며, 외부 SI/SM 전달용 복사본으로 보입니다. 이 디렉토리의 정확한 용도, 업데이트 주기, main 브랜치와의 관계를 설명해주세요.

> 답변:

### 1-4. profiles.yml 위치 및 내용
Notion wiki에서 dbt_tasks.py가 `~/.dbt/profiles.yml`을 자동 생성하는 것이 확인되었으나, 프로덕션/개발 환경별 profiles.yml 내용 차이가 있나요? (연결 정보 제외, 민감정보 마스킹 후) target별 스키마/thread 설정을 공유해주세요.
*[참고: Notion "Airflow + DBT" 페이지에서 target 3개 확인: citus-ha(public), dashboard(dashboard), prod(public/레거시)]*

> 답변:

---

## 5. 인프라 & 배포

### 5-1. 서버 목록 및 역할
Notion wiki에 Server List 페이지와 Infra 데이터베이스가 존재하며, Cronjob 서버 별 정리에서 다음 서버들이 확인됨:
- **ds0~ds12** (데이터 서버)
- **dj_ds0~dj_ds4** (대전 데이터 서버)
- **ai0~ai8** (AI 서버)

**추가 질문:** Infra 데이터베이스의 IP, 역할 매핑 정보가 최신인가요? 빠진 서버가 있나요?

> 답변:

### 5-2. Jenkins Pipeline 상세
Notion wiki에서 배포 Flow 확인됨: checkout → docker build → harbor push → SSH deploy → docker run → Teams 알림. Config는 `djds0:/home/monitoring/jenkins/` 디렉토리에 존재.
**추가 질문:**
- 각 서비스별 Jenkins job 이름(pipeline 이름)은?
- 배포 롤백 절차는?
- Jenkins 접속 URL은? (Traefik 경유인가요?)

> 답변:

### 5-3. Harbor Registry
Notion wiki에서 확인됨: `harbor.mofl.ai:55443`. **추가 질문:**
- 이미지 보관 정책(보관 기간, 자동 정리)은 설정되어 있나요?
- 현재 주요 프로젝트(이미지) 목록은?

> 답변:

### 5-4. Traefik 설정
Notion wiki에서 확인됨: djds1 서버에 배포, docker compose로 reverse_proxy 실행, config는 `dynamic_conf.yml`. 대시보드: `traefik.mofl.ai`. SPOF 위험 인지됨 (postgrest.mofl.ai 등 도메인으로 연결하는 서비스에 영향).
**추가 질문:** SSL 인증서 관리 방식은? (자동 갱신 / 수동)

> 답변:

### 5-5. VPN 설정
Notion wiki에 VPN 관련 페이지 다수 존재 (VPN Network, VPN 메뉴얼, Site-to-Site VPN, VPN HA). WireGuard + IPsec Site-to-Site (AWS 연결) 확인.
**추가 질문:** VPN 접속 방법, 인증서/키 위치, 갱신 절차를 정리해주세요.

> 답변:

### 5-6. 환경변수 관리
Notion wiki에서 확인됨: `djds0:/home/monitoring/jenkins/` 아래 서비스별 디렉토리:
- airflow → `exsight_data_config`, `data_collection_config`
- web → `web_dashboard_config` (스테이지별 .env + ssl)
- daemon → `exsight_daemon_worker_config` (config + 스테이지별 .env)
- ai interface → 스테이지별 디렉토리 (코드 + .env)

**추가 질문:** 각 .env 파일 내 변수 종류(DB 접속 정보, API 키, 내부 설정 등)를 민감정보 마스킹 후 정리해주세요.

> 답변:

---

## 6. 데이터베이스

### 6-1. Citus/PostgreSQL HA (Patroni + ETCD)
Notion wiki에서 부분 확인:
- ETCD 클러스터: djds3 (1.209.16.18:52379/52380) + ds12 (183.107.238.29:46379/46380)
- Patroni 확인 명령: `patronictl -c /etc/patroni/patroni.yml list`
- Citus 2 클러스터: Standard (wan01:54444) + HA (wan02:44433)

**추가 질문:**
- Coordinator 노드 / Worker 노드 수와 각 서버 위치는?
- 분산 컬럼 (product_id) 외 추가 분산 전략이 있나요?
- Patroni 자동 Failover 동작이 확인된 적 있나요?

> 답변:

### 6-2. MariaDB (고객사 소스)
MariaDB가 standby 상태의 고객사 소스 DB라고 되어있는데, 정확한 용도와 접근 방식을 설명해주세요. 직접 쓰기를 하나요, 아니면 읽기 전용인가요?
*[참고: Notion "SSTS MariaDB" 페이지 존재하나 테이블 인덱스 정보만 확인됨]*

> 답변:

### 6-3. Redis 설정
Redis의 구체적 용도(캐시 / pub-sub / 세션 / 큐), 메모리 설정, 만료 정책, 클러스터 여부를 설명해주세요.
*[참고: NEW Airflow에서 Redis Sentinel HA를 Celery broker로 사용하는 것은 확인됨]*

> 답변:

### 6-4. ClickHouse / HDFS
ClickHouse와 HDFS의 현재 사용 상태를 알려주세요. batch_sold_out.js에서 HDFS에 반입/반출 이력 업데이트가 확인되었으나 전체 용도가 불분명합니다.
*[참고: Notion "code repo 개요"에서 update_hdfs_*.py 스크립트 다수 확인 — 재고, 정적 데이터, 활성 매장, MongoDB 동기화 등]*

> 답변:

---

## 7. 모니터링 & 알림

### 7-1. Prometheus 수집 대상 상세
코드에서 scrape targets 확인됨 (node_exporters, mysqld, mongodb, mktxp, cadvisor, dcgm, postgre, statsd, celery, hadoop_and_spark, wireguard). **추가 필요:** 각 target의 실제 서버 IP/호스트명과 label 매핑 (node_labels.json, wireguard_labels.json 내용)을 공유해주세요.

> 답변:

### 7-2. Grafana 대시보드
코드에서 확인: grafana/provisioning/alerting/에 alert rule 파일 7개 존재. **추가 필요:** provisioning/dashboards/ 내 실제 대시보드 JSON 파일 목록과 각 대시보드 용도를 설명해주세요. 접속: grafana.mofl.ai

> 답변:

### 7-3. Alert Rules 상세
확인된 rule 파일 7개 (alert_rules.yaml, service_queue_alerts.yaml, web_alerts.yaml, moflai_alerts.yaml, spark_job_alerts.yaml, mongodb_alerts.yaml, postgre_alerts.yaml). **추가 필요:** 각 rule의 정확한 threshold 값과 알림 Contact Point (Teams/OpsGenie/이메일) 설정을 공유해주세요.

> 답변:

### 7-4. Loki 로그 수집
Loki v2.9.1, HTTPS + basic auth, Nginx proxy 경유. **추가 필요:** 각 서버에 배포된 Promtail/log collector의 수집 경로와 retention 설정을 공유해주세요.

> 답변:

---

## 8. 추가 확인 사항 (새로 분석된 repo 기반)

### 8-1. exsight_dash_deamon — Spark 클러스터
Notion wiki "code repo 개요"에서 sparkForPricing이 batch_ssts.js (08:45)와 batch_ssts_man.js (08:30)에서 실행되는 것 확인됨. **추가 질문:**
- Spark 클러스터(hf-master:7077)의 노드 구성과 리소스 현황은?
- 설정값 (3 cores, 20GB executor, 800GB driver memory)은 정확한가요?
- 현재 실제 사용 중인가요? 제거/대체 계획이 있나요?

> 답변:

### 8-2. Infra — Citus 클러스터 구성
Infra repo에 citus primary/secondary, Patroni HA 설정이 있습니다. 현재 Coordinator 노드, Worker 노드 수, 각 서버 위치를 정리해주세요.

> 답변:

### 8-3. Infra — VPN 터널 구성
IPsec VPN의 현재 연결 대상 목록과 Keepalived failover 설정을 설명해주세요.

> 답변:

### 8-4. monitoring — Grafana Alert 알림 채널
monitoring repo의 Grafana alerting에서 알림이 어디로 전달되나요? OpsGenie / Teams / 이메일 중 어떤 채널이 설정되어 있나요? Contact point 설정을 공유해주세요.

> 답변:

### 8-5. monitoring — 서버별 Collector 배포 현황
collector/ 디렉토리의 각 수집기가 어떤 서버에 배포되어 있는지 목록을 작성해주세요.

> 답변:

### 8-6. predbox — Distribution Python CLI
predbox의 distribution/ 디렉토리에 있는 Python CLI 프레임워크의 역할과 알고리즘을 설명해주세요. 어떤 입력을 받아서 어떤 출력을 내나요?

> 답변:

### 8-7. data_collection_py — 활성 수집 대상
data_collection_py에 8개 채널 (economy, chaakan, ssts, data_seoul, dongwon, naver, kma, public_data_portal)이 있습니다. 현재 실제 운영에서 활성화된 채널과 비활성 채널을 구분해주세요.

> 답변:

---

## 9. 기타

### 9-1. Python 버전 불일치
각 서비스별 Python 버전이 다릅니다:
- web_dashboard worker: Python 3.9 (Dockerfile.worker)
- data_warehouse: Python 3.12.9
- exsight_data_pipeline (Old Airflow/master): Python 3.8.8
- exsight_data_pipeline (New Airflow): Python 3.12.12
- prj22_ssts / prj23_ssts_man: 버전 미확인

각 서비스의 정확한 Python 런타임 버전과, 통일 계획이 있었는지 알려주세요.

> 답변:

### 9-2. Node.js 버전
web_dashboard가 Node.js 22를 사용하는데, 다른 Node.js 서비스도 동일 버전인가요? exsight_dash_deamon의 Node.js 버전은?

> 답변:

### 9-3. 장애 대응 매뉴얼 / Runbook
Notion wiki에 "서버 재부팅 메뉴얼", "NFS 장애 메뉴얼", "ETCD 장애 메뉴얼" 등 개별 매뉴얼이 존재합니다. 통합된 장애 대응 runbook이 있나요? 없다면, 가장 빈번한 장애 유형 Top 5와 대응 방법을 작성해주세요.

> 답변:

### 9-4. 접근 권한 정보
각 시스템에 접근하기 위한 계정 정보를 별도 안전한 문서로 정리해주세요:
- 서버 SSH 접근 (키 위치, 계정명)
- DB 접근 정보
- Jenkins / Grafana / Harbor 등 웹 서비스 접속 정보
- VPN 인증서
- GitHub org 관리자 권한 이전

> 답변:

### 9-5. 정기 작업 목록 (PM2, systemd)
Notion wiki "Cronjob 서버 별 정리"에서 crontab 내용은 확인됨. **추가 필요:** PM2, systemd 등으로 등록된 정기 작업의 전체 목록을 서버별로 정리해주세요. `pm2 list` 결과를 각 서버에서 수집해주시면 됩니다.
*[참고: Notion "서버 별 컨테이너&프로세스 정보" 페이지에 HTML 첨부파일 존재하나 내용 미확인]*

> 답변:

### 9-6. 외부 서비스 의존성
MOFL 시스템이 의존하는 모든 외부 서비스(AWS 서비스, 날씨 API, 주식 API, OpenDart, Teams webhook, OpsGenie 등)의 목록, 계정 정보, 만료일을 정리해주세요.

> 답변:

---

## 우선순위 안내

**긴급 (서비스 운영에 필수):**
- 5-1 (서버 목록 최신 확인)
- 5-6 (환경변수 상세)
- 6-1 (Citus 클러스터 상세)
- 8-2 (Citus 클러스터 구성)
- 9-4 (접근 권한)
- 9-5 (PM2/systemd 정기 작업)

**높음 (유지보수에 필요):**
- 8-1 (Spark 클러스터)
- 8-6 (predbox Distribution CLI)
- 6-2 ~ 6-4 (DB 구성)
- 7-1 ~ 7-4 (모니터링 상세)

**보통 (문서 정확도):**
- 나머지 항목들

---

## 엔지니어 답변 및 교차 검증으로 해결된 항목 (참고용)

아래 항목들은 코드 분석, Notion Engineering Wiki, 엔지니어 직접 답변을 통해 확인되어 질문 목록에서 제거되었습니다.

### 코드 분석 / Notion Wiki로 해결

| 원래 번호 | 질문 | 답변 출처 |
|-----------|------|-----------|
| 1-1 (구) | dbt 프로젝트 이름 불일치 | 코드 분석: main=`ssts`, delivery=`client` |
| 1-2 (구) | seeds 디렉토리 미존재 | 코드 분석: main에 10개 CSV 존재 |
| 1-3 (구) | 미문서화 모델 | Notion "code repo 개요 설명": fct_warehouse_inventory, fct_loss 등 전체 모델 상세 기술 |
| 1-4 (구) | simulation 모델 비활성화 | Notion "code repo 개요 설명": "안쓰이는듯 싶다. 제거 가능" |
| 1-7 (구) | selectors.yml 상세 | Notion "Airflow + DBT" 페이지: daily_without_ai, daily_with_ai, predbox_export, order_stats 전체 설명 |
| 2-1 (구) | 신규 Airflow 브랜치 상태 | 코드 분석: Airflow 3.1.5, 10 DAGs, Meltano+Citus |
| 2-8 (구) | delivery 브랜치 vs master | 코드 분석: 59개 파일 sanitize, 기능 차이 없음 |
| 4-2 (구) | batch_ssts/batch_ssts_man 상세 | Notion "code repo 개요 설명": 전체 스케줄 및 함수 상세 |
| 4-3 (구) | AI 운영 cronjob 상세 | Notion "Cronjob 서버 별 정리": ds9(ssts_oper 06:25), ai8(ssts_man_oper 06:25) |
| 4-4 (구) | dbt_without_ai vs dbt_with_ai | Notion "Airflow + DBT": selector 상세, 실행 순서, target 설정 |
| 4-5 (구) | 12:00 추가 동기화 | Notion "code repo 개요 설명": syncSstsAtAfter (추가 데이터 갱신) |
| 5-6 (구) | NFS 공유 스토리지 | Notion "NFS 정리": ds0 NFS 서버, AI서버 SSH 터널링, 마운트 포인트 전체 |
| 6-1 (구) | MongoDB HA 구성 | Notion "SSTS 탑텐 MongoDB ReplicaSet 정보": Primary=ds2, Secondary 4대, Arbiter=AWS |
| 8-1 (구) | app.js 772KB 구조 | Notion "code repo 개요 설명": app.js, ssts_common.js, init_daily.js 등 전체 파일 역할 상세 |
| 8-3 (구) | init_daily 상세 | Notion "code repo 개요 설명": 일일 초기화, 컬렉션 삭제, 집계 리셋 |
| 8-4 (구) | CI-CD config 디렉토리 | Notion "젠킨스와 Harbor를 활용한 배포 Flow": djds0:/home/monitoring/jenkins/ 구조 확인 |
| 9-6 (구) | 정기 작업 목록 (cron) | Notion "Cronjob 서버 별 정리": 전 서버 crontab 상세 |

### 엔지니어 답변으로 해결

| 원래 번호 | 질문 | 답변 요약 |
|-----------|------|-----------|
| 2-1 | OLD Airflow 병행 운영 여부 | **OLD/NEW 모두 프로덕션 운영 중.** OLD=MongoDB 적재, NEW=Citus 적재. 역할 분리됨. |
| 2-2 | 99개 DAG 파일 관리 | **unused/는 완전 폐기.** test DAG은 개발서버 트리거/로깅용이며 현재 미사용. |
| 2-3 | src/main.py 역할 | **CLI 기반 진입점(Entry Point).** sys.argv 기반으로 60여 개 파이프라인 작업을 분기 실행하는 디스패처. 리팩토링 계획 없음. |
| 2-4 | 날씨/주식/공시 DAG | **서비스에 직접 영향 없음.** 과거 프로젝트에서 진행하다 중단된 DAG. |
| 2-5 | Oracle Provider 연결 | **Oracle 연결 불필요.** 현재 사용되지 않음. |
| 2-6 | 인프라 모니터링 DAG | **2024년 3월 이후 중지됨.** 과거 health check용이었으나 현재 미사용. |
| 2-7 | data_collection_py 용도 | **NEW Airflow에서 미사용.** |
| 3-1 | .env.example 환경변수 | **Notion에 정리됨** (https://www.notion.so/31e916a5e8d080569955fc549ed314a7). 해당 변수들로 로컬 동작 확인됨. |
| 3-2 | DualQueryClient 마이그레이션 | **SQL 전환된 것 없음.** primary-client=기존 MongoDB, secondary-client=PostgreSQL→MongoDB 연동 결과물 참조. |
| 3-3 | docs/ 디렉토리 | **개발 과정 중 AI 툴 컨텍스트 관리용.** 모두 제거 가능. |
| 3-4 | ai/ 디렉토리 연동 | **워커에서 AI Python 스크립트 직접 실행.** 실행된 스크립트에서 필요시 워커로 HTTP 요청 통신. |
| 3-5 | TypeORM Entity 수 | **Notion에 정리됨** (https://www.notion.so/SSTS-MariaDB-320916a5e8d0809b9aaadec45c7e092f). 사용/미사용 테이블 구분 완료. |
| 3-6 | MobX Store 크기 | **sstsStore.ts**: SSTS 대시보드의 거의 모든 클라이언트 상태 관리. **exsightStore.ts**: deprecated, 미사용. 리팩토링 계획 없음. |
| 3-7 | Socket.io 실시간 기능 | **진행중 작업의 실시간 현황 파악용.** 프론트엔드에서 Redis 구독, 백엔드/워커에서 발행한 정보를 받아 갱신. |
| 4-1 | init_daily 실패 시 영향 | **후속 배치 실패하지는 않으나 부분적으로 값이 부정확해질 수 있음.** 자동 재시도 없음. 수동: initDailyData를 프로젝트/환경에 맞춰 실행. |
| 4-2 | 12:55 predbox 배포 | **배포와 무관.** predbox 내에서 물류 지시를 위해 분배를 실행하는 DAG. |

---

*이 문서는 CLAUDE.md 인프라 문서, 실제 repo 코드, Notion Engineering Wiki, 엔지니어 직접 답변의 교차 분석을 통해 생성되었습니다.*
