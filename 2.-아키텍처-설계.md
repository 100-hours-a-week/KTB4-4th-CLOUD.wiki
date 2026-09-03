# Need U V1 — 인프라 구성

---

## 출발점

Need U가 하는 일은 하나다.

**카카오 로그인 → AI 대화로 취향 수집 → 친구 선물 추천 → 카카오 선물하기 아웃링크.**

이 네 단계가 끊기지 않고 돌아가면 V1은 성공이고, 하나라도 막히면 V1은 실패다. 인프라 설계 기준은 이 문장이다.

> 이 네 단계를 **가장 적은 관리 포인트**로, **가장 적은 돈**으로 돌아가게 한다.

V1 예상 Peak는 약 **0.16 RPS**(규모 정의 문서). 이 숫자에서 ALB, 다중 AZ, 관리형 DB, Custom VPC, S3+CloudFront는 “더 좋은 것”이지 “지금 필요한 것”이 아니다. 필요 없는 것을 걷어내면 **Default VPC Public Subnet의 EC2 한 대**가 남는다.

---

## 아키텍처 최종




```
사용자
  │  HTTPS  (needu.com)
  ▼
Route 53
  │
  ▼
Elastic IP  ── Default VPC / Public Subnet
  │
  ▼
EC2  t3.medium  (Paid Plan)     Security Group: 443 (+ 조건부 80, 22)
  │
  ├─ Nginx (Host)
  │    ├─ /      → React/Vite 정적 파일
  │    └─ /api   → 127.0.0.1:8080
  │
  └─ Docker Compose
       ├─ Spring Boot     (ECR 이미지, 외부 LLM API 직접 호출)
       ├─ Redis           (공식 이미지, 볼륨 없음)
       └─ PostgreSQL      (공식 이미지, 데이터 디렉토리 → EBS)
```

V1에는 별도 AI 서버 프로세스가 없다. AI 대화는 Backend가 외부 LLM API를 호출한다.

---

## 한 장 요약

| 항목 | V1 결정 |
| --- | --- |
| 클라우드 | AWS **Paid Plan** (크레딧 $200까지는 Free와 동일, 서비스 제한 없음) |
| 컴퓨팅 | **t3.medium × 1** (2 vCPU, 4 GiB). t3.small 2대와 시간당 비용 동일, 관리 대상은 1대 |
| 네트워크 | **Default VPC + Public Subnet + Elastic IP**. Custom VPC / Private / NAT / ALB 없음 |
| DNS | **Route 53** (가비아 등에서 사도 DNS는 AWS에서 통합 관리) |
| 진입점 | Host **Nginx :443**. FE 정적 파일 + `/api` 리버스 프록시. 동일 Origin |
| 앱 | Spring Boot **Docker** (ECR, 태그 = Git SHA. `latest` 금지) |
| 캐시 | Redis **Docker**, 볼륨 없음 (휘발 = 정상) |
| DB | 데이터 디렉토리 **EBS 마운트** (컨테이너 ≠ 데이터) |
| 시크릿 | 이미지에 굽지 않음. `.env` / GitHub Actions Secrets → 컨테이너 env |
| 재시작 | Compose `restart: unless-stopped` (OOM·크래시 복구. 의도적 stop은 재기동하지 않음) |
| 배포 | 주 2회, 새벽 04:00, 계획 중단. 롤백 = 이전 이미지 태그 |
| IAM | Root는 긴급 전용. Cloud Admin / AI Developer 최소 권한 분리 |
| 공개 포트 | **443** (필요 시 80 redirect, 관리자 IP의 22). **8080 / 6379 / 5432 비공개** |

---

## VPC

### 결론

**Default VPC의 Public Subnet에 EC2 한 대를 두고, 외부에 필요한 Port만 Security Group으로 제한한다.**

V1은 Frontend, Backend, Redis, DB를 한 EC2에 통합하므로 별도 DB EC2나 Private Subnet이 필요 없다. 사용자 요청을 받아야 하므로 Public IPv4(Elastic IP)를 부여한다. Public Subnet에 있다고 해서 EC2 안의 모든 서비스가 인터넷에 공개되는 것은 아니다. 외부는 Nginx **443**만 허용하고, Backend 8080 · Redis 6379 · DB 5432는 열지 않는다. 이들 사이 통신은 localhost / Docker Network다.

### 비교

**1안. Default VPC + Public Subnet — 채택**

- VPC를 직접 그리지 않아 배포가 빠르다.
- 외부 공개는 Security Group으로 포트만 제한하면 된다.

**2안. Custom VPC + Public & Private Subnet — V1에서 기각**

Application EC2를 Private에 두면 사용자 요청을 받기 위해 ALB 같은 별도 진입점이 생길 수 있다. 게다가 Outbound가 필요하다.

- `apt update`, 패키지 설치, Docker Image Pull
- Kakao API, 외부 LLM API

Private에서 이를 처리하려면 NAT Gateway가 필요하고, 비용과 네트워크 복잡도가 올라간다. V1 기준(빠른 배포 + 낮은 비용 + 낮은 운영 복잡도)에는 과도하다.

---

## IAM

Root 계정은 쓰지 않는다. 리소스·결제·IAM까지 닿는 가장 강한 권한이라 일상 작업용 관리자 역할을 따로 둔다.

Need U는 Cloud 팀원뿐 아니라 AI 팀원도 리소스를 쓴다. V1은 최소 권한으로 역할을 나눈다.

```
AWS Account
│
├─ Root
│   └─ 긴급 / 계정 관리 전용
│
├─ Cloud Admin
│   ├─ EC2
│   ├─ VPC
│   ├─ Security Group
│   └─ CloudWatch
│
└─ AI Developer
    ├─ 지정 EC2
    ├─ 지정 S3
    └─ CloudWatch Logs
```

---

## Route 53

서비스를 사용자에게 열려면 도메인이 필요하다. DNS를 반드시 Route 53에서 해야 하는 것은 아니다. 가비아 등 구매처에서도 관리할 수 있다.

Need U는 **AWS 리소스 중심**이라 DNS까지 Route 53에 두면 콘솔이 한곳이다. 크레딧을 쓰는 한, V1에서 DNS를 여기에 둬도 추가 고정비가 거의 없다.

---

## EC2

기준은 **적은 비용으로 빠른 배포**다. 가장 먼저 줄이는 것은 EC2 대수다.

### 세 안 비교

| | 구조 | 비용 | 배포 속도 | 운영 복잡도 | 장애 영향 범위 | DB 안정성 | Frontend 분리 | V1 적합성 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **1안** | FE + Backend + Redis + DB를 **EC2 1대** | **가장 낮음** | **가장 빠름** | **가장 낮음** | **가장 큼** | 중간 | 없음 | **매우 높음** |
| **2안** | FE + Backend + Redis는 EC2 1대, **DB만 별도 EC2** | 중간 | 빠름 | 중간 | 중간 | **높음** | 없음 | 높음 |
| **3안** | **FE는 S3**(실서비스면 CloudFront), 나머지는 EC2 1대 | 낮음 | 빠름 | 낮음~중간 | 큼 | 중간 | **높음** | 높음 |

### 1안 — 채택

```
EC2
├─ Nginx
│  └─ React / Vite 정적 파일
├─ Backend
├─ Redis
└─ DB
```

장점: 대가 하나라 비용·배포·SG·모니터링 대상이 최소. FE와 API를 동일 Origin으로 둘 수 있어 CORS·쿠키가 단순하다. 0.16 RPS에서는 구조적으로 충분하다.

단점: 한 대 장애가 FE부터 DB까지 한 번에 간다. Spring·Redis·DB가 CPU·메모리를 공유한다. FE/BE 배포가 완전히 분리되지 않는다.

적합성: V1 목표가 최소 비용·빠른 배포이므로 가장 맞다.

### 2안 — DB만 분리

장점: DB의 CPU·메모리·디스크를 앱과 분리. 앱 EC2 재배포·장애가 DB 프로세스 자체는 안 죽인다. 

단점: DB용 EBS·SG·모니터링·네트워크 규칙이 늘어난다. **0.16 RPS에서 성능 때문에 반드시 분리해야 할 근거가 없다.**

### 3안 — FE를 S3로

HTTPS면 CloudFront를 같이 두는 구성을 보통 생각한다.

장점: FE/BE 배포 분리. 정적 파일이 앱 EC2 밖에 있다. EC2가 내려가도 HTML 껍데기는 남을 수 있다. 이후 CDN·캐시가 쉽다.

단점: S3와 CloudFront 등의 추가 Resource가 필요할 수 있다, Frontend와 Backend Domain이 분리되면 CORS와 Cookie 설정이 추가된다, Need U는 대부분의 핵심 화면이 Backend API에 의존하므로 Backend 장애 시 Frontend만 살아 있어도 실제 사용 가능한 기능은 매우 제한적이다.

---

## 1안을 고른 이유

### 용량 — Paid Plan + t3.medium

프리티어(또는 1GB 박스)에 FE·Backend·Nginx·Redis·DB를 넣으면 메모리가 부족할 수 있다. 크레딧은 Free/Paid 모두 가입 $100 + 활동 최대 $100, 합 **최대 $200**이다.

| 구분 | Free Plan | Paid Plan |
| --- | --- | --- |
| 가입 시 $100 크레딧 | ✅ | ✅ |
| 활동으로 추가 최대 $100 | ✅ | ✅ |
| 최대 $200 크레딧 | ✅ | ✅ |
| 모든 AWS 서비스 | 일부 제한 | ✅ |
| 크레딧 초과 | 과금 없이 제한/종료 | **이후 종량제** |
| 카드 청구 | 기본적으로 없음 | 있음 |

V1은 서비스 제한이 없는 **Paid Plan**을 고르고, 박스 한 대를 **t3.medium (4 GiB)** 로 둔다.

| 구성 | 총 vCPU | 총 RAM | 시간당 | 월 약 |
| --- | --- | --- | --- | --- |
| `t3.medium` 1대 | 2 | 4 GiB | USD 0.0416 | 약 30.3달러 |
| `t3.small` 2대 | 4 | 4 GiB | USD 0.0416 | 약 30.3달러 |

비용은 같다. 관리 대상은 1대가 이득이다. (근거: https://aws.amazon.com/ko/ec2/pricing/on-demand/)

### Frontend를 S3로 빼지 않는 이유

**성능 이득이 없다.** Peak 0.16 RPS에서 HTML/CSS/JS를 Nginx가 주는 부하는 의미 있는 수준이 되기 어렵다. S3+CloudFront를 붙여도 지금 규모에서 빨라지는 체감이 작다.

**Nginx가 FE와 API의 단일 진입점이 된다.**

```
https://needu.com
        │
      Nginx
      /    \
     ▼      ▼
Frontend   /api → Backend
```

호스팅을 쪼개면 도메인·CORS·쿠키를 따로 관리해야 한다. 인증 서비스에서는 동일 Origin이 세션을 단순하게 만든다.

**FE 장애 분리가 V1의 핵심 요구가 아니다.** S3+CloudFront면 EC2가 내려가도 정적 화면은 남을 수 있다. 다만 친구 조회, AI 대화, 선물 추천, 익명 채팅, 알림, 캘린더는 전부 Backend가 살아 있어야 의미가 있다. FE만 남는 것이 V1 UX를 크게 살리지 않는다. 그 분리를 위해 호스팅을 하나 더 두지 않는다.

### DB를 별도 EC2로 빼지 않는 이유

```
EC2
├─ Nginx
├─ Frontend
├─ Backend
├─ Redis
└─ DB
```

- 0.16 RPS라 DB 성능 때문에 서버를 나눌 단계가 아니다.
- 분리하면 EC2 비용뿐 아니라 SG·모니터링·네트워크가 같이 늘어난다.
- V1 목표는 고가용성보다 **빠른 배포, 낮은 비용, 낮은 운영 복잡도**다.
- 같은 박스면 서버 간 네트워크를 안 짜도 된다.
- 나중에 CPU·메모리·디스크·커넥션 병목이 보이면 그때 별도 EC2 또는 RDS로 옮긴다.

같은 EC2의 단점은 앱과 DB가 CPU·메모리·디스크·호스트 장애를 공유한다는 것이다. V1은 이 위험을 받되 아래를 한다.

- DB 데이터는 **별도 EBS**
- Snapshot + 논리 백업
- DB 포트 외부 비공개
- 메모리·디스크 모니터링

### Redis를 쓰는 이유

Need U에는 짧게만 살아 있으면 되는 상태가 많다. AI 대화 진행, 분석 진행률, 로그인 세션, 임시 인증, Rate Limit, TTL 데이터.

전부 DB에 넣으면 불필요한 읽기·쓰기와 정리 작업이 는다. Redis는 빠르게 넣고 TTL로 만료시킨다. 대화 중 이탈·새로고침용 임시 세션, 사용자별 AI 호출 제한에도 맞다.

**볼륨은 두지 않는다.** Redis에게 휘발은 정상이다. 재시작되며 캐시가 비면 다시 채운다. 영구 데이터(사용자·친구·취향)는 Postgres에만 둔다.

### Nginx를 쓰는 이유

사용자를 Spring·Redis·DB에 직접 보내지 않는다. 외부 요청은 Nginx 하나다.

- `needu.com` → React/Vite 정적 파일
- `/api` → Spring Boot
- HTTPS·인증서를 한곳에서 처리
- 8080 / 6379 / 5432를 외부에 안 연다
- FE와 API의 외부 창구를 하나로 통일

사용자는 `Nginx :443`까지만 본다.

---

## 보안 그룹

Security Group은 EC2 ENI를 드나드는 트래픽만 본다. **같은 EC2 안**(localhost, Docker Network)의 Nginx→Backend, Backend→Redis, Backend→DB는 ENI를 안 지나가므로 SG 대상이 아니다.

사용자가 직접 만져야 하는 것은 Backend가 아니라 Nginx다. FE와 API가 같은 443에서 경로만 나뉘므로, SG 관점에서 포트가 하나 더 늘지 않는다.

### Inbound

| Port | Protocol | Source | 사용 | 이유 |
| --- | --- | --- | --- | --- |
| 443 | TCP | `0.0.0.0/0` | 허용 | HTTPS. FE 화면 + `/api` 전부 |
| 80 | TCP | `0.0.0.0/0` | 조건부 | HTTP → HTTPS Redirect를 쓸 때만 |
| 22 | TCP | - | **미사용** | SSH 자체를 안 씀. 접속은 SSM Session Manager로만 — IAM 권한 기반이라 인바운드 포트가 필요 없음(퍼블릭 서브넷+IGW라 SSM 아웃바운드 통신은 이미 됨) |

**8080 / 6379 / 5432는 표에 넣지 않는다. 넣지 않는 것이 곧 외부 차단이다.**

- **443** — `https://needu.com/`과 `https://needu.com/api/`가 모두 여기로 들어온다. Need U 사용자 누구나 와야 하므로 Source는 인터넷 전체.
- **80** — `http://` 실수 접속을 301/308로 돌릴 때만. HTTPS만 받을 거면 안 연다.
- **22 없음** — SSH 키 관리(분실·유출·회수 누락) 부담과 감사 불가 문제를 구조적으로 없애기 위해 SSM으로 통일. EC2에 `AmazonSSMManagedInstanceCore` 역할만 붙이면 되고, SG에 별도 규칙이 필요 없다. 콘솔·CLI에서 `aws ssm start-session`으로 접속하고, 모든 세션은 CloudTrail에 자동 기록된다.
- **FE 전용 포트 없음** — 정적 파일이라 앱 프로세스가 없다. Nginx `root`가 `/`를 직접 응답한다.
- **8080 비공개** — TLS·리다이렉트·프록시·진입점 통일은 Nginx 몫. 내부는 `127.0.0.1:8080`.
- **6379 비공개** — 세션·Rate Limit·캐시·AI 임시 상태. 사용자에게 Redis를 열 이유 없음. 노출 시 인증 실수·취약점이 내부 데이터로 직행한다.
- **5432 비공개** — Backend만 보면 된다.

### 왜 SSH 대신 SSM인가

Need U는 EC2 한 대에 App·Redis·DB가 전부 있다. 이 서버 하나의 접속 권한이 곧 사용자·친구관계·취향 데이터 전체의 접속 권한과 같다. RPS가 낮다는 사실은 이 접근 경로의 위험도를 낮추지 않는다 — 트래픽이 적어도 SSH 브루트포스 스캐너는 공인 IP를 트래픽량과 무관하게 훑는다.

SSH를 "관리자 IP만 허용"으로 열어도 남는 문제:
- IP가 아니라 **키 파일 자체가 유출**되면(노트북 분실, 실수로 커밋 등) 그대로 뚫린다.
- 접속 기록이 서버 로그에만 남아 팀 밖(AWS 콘솔)에서 추적이 안 된다.
- 팀원 이탈·기기 교체 시 키를 무효화해야 하는데, 누락되면 예전 키로 계속 접속 가능한 상태가 남는다.

SSM은 이 셋을 구조적으로 없앤다:
- 인증 수단이 파일(키)이 아니라 **IAM 자격증명**이라, 이미 구성하는 팀 3명 IAM 계정 권한을 껐다 켜는 것으로 접근을 즉시 제어한다.
- 모든 세션이 **CloudTrail에 자동 기록**된다.
- IAM 콘솔 로그인에 **MFA**를 걸 수 있다 — SSH 키는 구조적으로 MFA 개념이 없다.

전환 비용은 EC2에 `AmazonSSMManagedInstanceCore` 역할을 붙이고 배포 스크립트를 SSH 기반에서 `aws ssm send-command` 기반으로 바꾸는 일회성 작업뿐이다. 지금 EC2가 퍼블릭 서브넷+기본 VPC라 SSM 아웃바운드가 이미 열려 있어 VPC Endpoint 같은 추가 인프라도 필요 없다. 반대로 SSH를 유지했을 때의 부담(키 관리, 감사 부재)은 팀원 변경·기기 교체마다 반복되는 지속적 비용이라, V1의 "배포 우선" 원칙과 크게 부딪히지 않는다고 판단했다.

### Outbound

V1은 **기본 Outbound 허용**을 쓴다. Backend가 Kakao OAuth/API, 외부 LLM, 상품 관련 외부 API에 나가야 하기 때문이다.

---

## 컨테이너

배포 일관성과 서비스 분리를 위해 쓴다. 플랫폼은 **Docker + Compose**. containerd 직접 사용, LXC/LXD는 V1에 과하다.

### 무엇을 컨테이너로 하고, 무엇을 Host에 두는가

```
Application EC2 1대
├─ Nginx (Host)     FE 정적 파일 + /api 프록시. 별도 실행 앱이 아님
├─ Spring Boot      Docker. 외부 LLM 호출. 별도 AI 런타임 없음
├─ Redis            Docker
└─ DB               데이터 디렉토리 EBS 마운트
```

FE는 컨테이너 대상이 아니다. 정적이기에 빌드 산출물(`dist`)을 Nginx `root` 디렉터리에 갈아끼운다. Backend·Redis 재시작과 무관하다.
DB 또한 사용자의 개인정보, 사용자의 취향 등 없어지면 안되는 정보이기에 컨테이너화하지 않는다.

### 왜 Docker인가

컨테이너를 안 쓰면 한 EC2에서 Java와 Redis의 실행 환경이 섞인다. 로컬에서 되던 것이 EC2 Java 버전 차이로 깨질 수 있다. 이미지 기준으로 맞추면 Local → 같은 이미지 → EC2가 된다.

Need U V1은 새벽에 계획 배포하고, 문제 시 이전 버전으로 돌린다. Host에 파일을 깔면 롤백이 파일 복구·의존성·프로세스 재시작이다. Docker면 태그 단위다. `v1.1` 오류 → `v1.0` 재실행.

**DB 데이터는 컨테이너 수명과 같이 죽으면 안 된다.** 이미지는 언제든 갈아끼우고, 데이터 디렉터리는 EBS에 둔다. (아래 “데이터가 안 사라지게”)

### 왜 Compose인가

한 EC2에서 Backend·Redis를 각각 `docker run`으로 올리면 네트워크·볼륨·env를 명령마다 관리한다. `compose.yml` 하나면 내부 네트워크, EBS 마운트, env, `restart`를 같이 적는다. 서버 재시작·배포 때 같은 구성으로 다시 뜬다.

DB는 Compose 밖의 Host 프로세스라 Compose가 관리하지 않는다. 데이터 디렉토리를 EBS에 마운트해서 컨테이너 재생성은 물론 Backend·Redis Compose 자체의 재시작과도 수명주기를 완전히 분리한다.

V1은 EC2가 한 대라 Kubernetes/ECS를 안 넣는다.

### Docker Network: Host vs Bridge

|  | Bridge (기본값) | Host |
| --- | --- | --- |
| 컨테이너 간 접근 | 서비스 이름으로 DNS 조회 (`redis:6379`) | `localhost`로 접근 |
| 격리 | 컨테이너마다 별도 네트워크 네임스페이스 | 호스트와 네트워크 네임스페이스 공유 |
| 포트 게시 | `ports: ["8080:8080"]`로 명시적으로 열어야 함 | 게시 개념 없음, 컨테이너 포트가 곧 호스트 포트 |
| 여러 EC2로 분산 시 | 서비스 디스커버리로 자연스럽게 확장 | 안 됨 (애초에 EC2 1대 전제라 해당 없음) |

V1은 EC2 한 대에 전부 몰려 있어서 Bridge가 주는 이점(네트워크 격리, 여러 노드 간 서비스 디스커버리)이 애초에 쓰일 데가 없다. 대신 Host를 선택한 구체적인 이유:

- **DB(Host 프로세스)와의 통신 방식을 통일할 수 있다.** DB는 컨테이너가 아니라 Host에 떠 있어서, Backend가 DB에 접근하려면 결국 Host IP나 `localhost`로 붙어야 한다. Backend·Redis도 같은 방식(`localhost`)으로 통일하면 컨테이너마다 접근 방식이 갈리지 않는다. Bridge로 가면 Backend→Redis는 `redis:6379`, Backend→DB는 `host.docker.internal`(EC2 Linux 미지원이라 별도 `extra_hosts` 설정 필요)로 방식이 섞여서 설정이 더 복잡해진다.
- **포트 게시 설정이 없어 구성이 짧다.** Bridge는 컨테이너마다 `ports`를 일일이 적어야 하는데, Host는 컨테이너 안에서 리슨하는 포트가 곧 호스트 포트라 이 설정 자체가 없다.
- **Bridge가 주는 유일한 이점(서비스 이름 DNS)은 "여러 컨테이너·여러 노드 사이 위치가 바뀔 수 있을 때" 값어치가 있는데, V1은 어차피 전부 한 EC2 안에 고정돼 있어서 이 이점이 발휘될 상황 자체가 없다.**

트레이드오프도 있다: Host 모드는 컨테이너 간 네트워크 격리가 없어서, 만약 Backend가 악의적 코드에 의해 손상되면 같은 호스트의 다른 포트(Redis, DB)에 더 쉽게 닿을 수 있다는 이론적 약점이 있다. 다만 이건 이미 로컬호스트 안에서 SG로 외부 노출을 막아둔 것과 별개의 위협 모델(컨테이너 자체가 손상되는 경우)이라, V1 규모에서는 Bridge 격리보다 운영 단순성을 우선한다.

### Compose가 관리하는 것 / 안 하는 것

| 구성요소 | Compose 관리 | 비고 |
| --- | --- | --- |
| Spring Boot (Backend) | O | `network_mode: host`, `mem_limit: 1536m`, `restart: unless-stopped`, `.env` 주입 |
| Redis | O | `network_mode: host`, `mem_limit: 256m`, 볼륨 없음, `restart: unless-stopped` |
| Nginx | X | Host에 직접 설치. 443 진입점은 Backend 배포/Compose 재시작과 무관하게 항상 떠 있어야 함 |
| DB (Postgres) | X | Host 프로세스. 데이터가 컨테이너·Compose 수명주기에 묶이면 안 됨(EBS 마운트로 완전 분리) |
| Frontend | X | 컨테이너도 Compose도 아님. 빌드 산출물(`dist`)을 Nginx `root`에 갈아끼움 |

**즉 `compose.yml` 하나의 관리 범위는 "재배포마다 갈아끼워도 되는 두 개(Backend, Redis)"로 한정된다.** Nginx·DB·Frontend가 Compose 밖에 있는 이유는 전부 같다 — Backend 재시작·재배포가 이 셋(HTTPS 진입점, 영구 데이터, 정적 파일)에 영향을 주면 안 되기 때문이다. `docker compose up -d --no-deps backend`로 Backend만 교체할 때, 이 표의 X 항목은 전부 그 명령의 영향 범위 밖에 있다는 뜻이기도 하다.

### Container 간 통신

```
Internet :443
→ Nginx (Host)
→ localhost:8080 Spring (host 모드라 컨테이너가 곧 호스트 포트)
├─ localhost:6379 Redis 세션·OAuth
└─ localhost:5432 Host Postgres
```

- 전부 `localhost`인 이유: host 모드에서는 컨테이너가 호스트와 네트워크를 공유한다. `redis:6379` 같은 서비스명 DNS나 `host.docker.internal`(Docker Desktop 전용, EC2 Linux 기본 미지원) 둘 다 필요 없고, 셋 다 `localhost`로 붙는다.
- Nginx는 Host라 `api` 이름을 모른다. Compose에 넣으면 443이 앱과 같이 내려간다.
- 재배포(SHA 태그 교체)마다 컨테이너가 다시 뜨더라도 `localhost` 주소 자체는 안 바뀌므로, bridge 모드에서 걱정했던 "컨테이너 IP가 배포마다 깨지는" 문제가 발생하지 않는다.
- 보안그룹에서 6379·5432·8080은 인바운드 차단(443만 허용). host 모드는 포트 게시(`ports:`) 개념이 없고 이미 호스트에 열려 있는 상태라, 외부 노출 차단은 SG가 유일한 방어선이다.

### 데이터가 컨테이너 재생성에도 안 사라지게

Backend·Redis 컨테이너는 새 이미지로 언제든 갈아끼운다. DB는 애초에 컨테이너가 아니라 Host 프로세스라 이 수명주기 밖에 있지만, 그래도 EC2 자체 재구성(볼륨 미마운트 상태의 실수 등)에 대비해 **데이터 디렉터리를 EBS에 마운트**한다. Backend·Redis가 재배포되거나 Compose가 재시작돼도 DB 프로세스와 데이터는 전혀 영향받지 않는다.

Redis는 반대로 볼륨을 두지 않는다.

### 설정값과 비밀값

카카오 OAuth 키, LLM API 키, DB 비밀번호는 이미지에 굽지 않는다. `.env` 또는 GitHub Actions Secrets에 두고 배포 때 컨테이너 env로 넣는다. 이미지는 Git·ECR 어디에 있든 안전하고, 키가 바뀌어도 이미지를 다시 안 만든다.

### Container Restart 정책

무중단 배포 인프라는 안 둔다 (“배포 = 계획 중단”). 그래도 **의도치 않은 죽음**(OOM kill, 일시 크래시)까지 방치할 이유는 없다. Compose에 `restart: unless-stopped`를 건다. `always`가 아닌 이유: 배포 중 의도적으로 내린 컨테이너가 다시 살아 새 배포와 충돌하는 것을 막기 위해서다.

---

## 이미지는 어디에 둘 것인가

빌드된 **Need U 자체 이미지(Backend)** 는 **ECR**에 올린다. AWS를 이미 쓰므로 레지스트리를 따로 계약하지 않는다.

“비용만 보면 Docker Hub 아닌가?”는 공개 저장소가 무료일 때의 이야기다. Backend 이미지는 비즈니스 로직이 들어가 **비공개**여야 한다. 그 순간 계산이 바뀐다.

| | Docker Hub | ECR |
| --- | --- | --- |
| 무료로 되는 것 | Private repo **1개**, 저장·pull 제한 | 저장한 만큼(GB당). 계정 안 pull 제한 없음 |
| Need U | 자체 이미지 1개(+ 예전에 가정한 AI 서버까지면 2개). 무료 1개로는 빠듯 | 그대로 됨 |
| 실제 비용 | 무료 1개로 부족하면 **Pro 구독** (고정비, 가격은 시점 확인) | 이미지 몇 GB면 **월 $0.5 안팎** |
| CI | 6시간당 pull 한도에 걸리면 파이프라인 중단 — 흔한 장애 | 계정 안 pull 무제한 |
| 계정 | Docker Hub 토큰 별도 | 이미 쓰는 **IAM** |

비공개가 필요하면 **ECR이 더 싸다.** Docker Hub가 싸 보이는 조건은 “공개 무료”뿐이다.

**Redis, Postgres 공식 이미지는 ECR에 복사하지 않는다.** 공개 이미지라 Docker Hub 무료 조건에 맞고, 저장 비용을 낼 이유가 없다. **우리가 만든 것만 ECR, 남이 만든 공개 이미지는 Docker Hub.**

태그에 `latest`를 쓰지 않는다. `latest`만 쓰면 지금 서버에 무엇이 있는지, 롤백 대상이 무엇인지 모른다. **Git 커밋 해시(또는 배포 순번)** 를 태그로 쓴다. “이전 이미지 태그로 되돌림”이 실제로 재현되려면 이 전제가 필요하다.

---

## 정리

이 모양은 “카카오 로그인부터 선물 아웃링크까지 안 끊기게, 관리 포인트 최소, 돈 최소”를 계속 들이대며 **빼도 되는 것을 뺀 결과**다.

VPC, ALB, S3+CloudFront, 별도 DB EC2, 관리형 Redis는 전부 “더 좋은 것”이지만 지금 서비스·규모·예산에 안 맞아 뺐다. 실제 운영 데이터(WAU/DAU, 배포 빈도, 장애 빈도)가 쌓이면 이 목록 중 다시 넣을 항목이 생긴다. 그건 V2에서 판단한다.

---

## 현재 구조의 한계

지금 구조(EC2 1대, Compose, 자체 Nginx/DB)는 지금 규모엔 맞지만, 아래 지점에서 한계를 안고 시작한다.

- **EC2 자체 장애 = 전체 장애.** App, DB, Redis, Nginx가 한 대다. 하드웨어·AZ 장애면 Need U가 동시에 멈춘다. 분산하려면 로드밸런서·다중 AZ가 필요하고, Peak 0.16 RPS에서 낼 비용이 아니다. → **MAU/DAU가 늘어 단일 장애점에 동시에 걸리는 사용자 수가 커지는 시점**에 재검토.
- **Compose는 호스트를 안 살려 준다.** 컨테이너 하나가 죽으면 `unless-stopped`로 그 컨테이너만 뜬다. EC2가 죽으면 새 인스턴스를 대신 띄워 주는 오케스트레이터가 없다. → **컨테이너를 여러 서버에 나눠야 하는 시점**에 ECS/Kubernetes를 본다.
- **DB가 앱과 같은 EC2다.** Backend 재시작이 DB 컨테이너를 꼭 죽이진 않지만, **인스턴스 장애는 DB까지 같이 내린다.** RDS나 별도 EC2면 이 리스크는 줄지만 지금은 그 비용을 안 낸다. → **데이터 손실 타격이 커지면 우선순위 1번으로 분리.**
- **Nginx 이중화가 없다.** 443 창구가 하나다. 이 프로세스가 죽으면 로그인부터 아웃링크까지 막힌다. → **동시 사용자가 이 진입점을 실제로 병목 만드는 시점**까지 감수.
- **ECR 접근이 소수에게 몰려 있다.** 인원이 늘면 IAM 세분화, 이미지 서명/스캔이 필요해진다. V1은 생략. → **팀 확대·외부 협업 시점**에 재검토.
