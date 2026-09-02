<p>Need U V1의 목적은 카카오톡 선물하기 수준의 대규모 트래픽을 처리하는 것이 아니라, 다음 핵심 플로우를 <strong>낮은 운영 복잡도로 안정적으로 실행하는 것</strong>이다.</p>
<blockquote>
<p>카카오 로그인 → 니쥬 대화로 취향 수집 → 친구 선물 추천 → 카카오톡 선물하기 아웃링크</p>
</blockquote>
<p>따라서 모든 구성요소를 무조건 Docker에 넣지 않고, <strong>애플리케이션 실행 환경을 통일해야 하거나 언제든 다시 생성할 수 있는 구성요소만 컨테이너화</strong>한다.</p>
<h2>1. 컨테이너화 기준</h2>
<p>Need U에서는 다음 기준으로 컨테이너화 여부를 결정한다.</p>
<h3>컨테이너화하는 경우</h3>
<ul>
<li>실행 환경과 라이브러리 버전을 고정해야 하는 경우</li>
<li>개발 환경과 운영 환경의 차이를 줄여야 하는 경우</li>
<li>배포 및 롤백 절차를 동일한 방식으로 관리해야 하는 경우</li>
<li>장애가 발생했을 때 언제든 새 컨테이너로 교체할 수 있는 경우</li>
</ul>
<p>즉, 컨테이너는 <strong>언제든 새로 생성하거나 삭제할 수 있는 실행 단위</strong>로 본다.</p>
<h3>컨테이너화하지 않는 경우</h3>
<p>반대로 다음 특성을 가진 구성요소는 컨테이너 수명 주기와 분리한다.</p>
<ul>
<li>데이터가 유실되면 안 되는 Stateful 구성요소</li>
<li>애플리케이션 배포와 독립적으로 항상 실행되어야 하는 구성요소</li>
<li>정적 파일처럼 별도의 애플리케이션 서버 프로세스가 필요하지 않은 구성요소</li>
</ul>
<h2>2. 컨테이너화가 필요한 이유</h2>
<p>현재 팀은 Spring Boot, Python 기반 AI, Redis 등 서로 다른 실행 환경을 함께 사용한다.</p>
<p>서버에 각 런타임과 라이브러리를 직접 설치하면 다음 문제가 발생할 수 있다.</p>
<ul>
<li>개발자별 Java 버전 차이</li>
<li>Python 라이브러리 버전 차이</li>
<li>로컬에서는 정상인데 운영 서버에서는 실패하는 문제</li>
<li>운영 서버에서 직접 수정한 설정이 Git에 남지 않는 문제</li>
<li>배포 시 반복되는 수동 설치 및 설정 작업</li>
<li>장애 발생 시 코드 문제인지 서버 환경 문제인지 구분하기 어려움</li>
</ul>
<p>Need U에서는 Docker Image를 실제 배포 단위로 사용하여 이러한 차이를 줄인다.</p>
<p>Dockerfile과 Compose 설정을 Git으로 관리하면 <strong>실행 환경 자체를 코드로 관리할 수 있고</strong>, 같은 Image를 이용하여 재배포하거나 이전 버전으로 롤백할 수 있다.</p>
<h2>3. 컨테이너화하는 구성요소</h2>
<h3>Spring Boot Backend</h3>
<p>Spring Boot Backend는 Docker Container로 실행한다.</p>
<p>Backend는 카카오 로그인, 친구 관리, 취향 조회, 추천 요청 등 Need U의 대부분의 비즈니스 로직을 담당하기 때문에 배포 빈도가 높다.</p>
<p>따라서 서버에 JAR 파일을 직접 실행하는 방식보다 Docker Image를 배포 단위로 사용하는 것이 적절하다고 판단하였다.</p>
<ul>
<li>검토한 방식</li>
</ul>

방식 | 판단 | 이유
-- | -- | --
EC2에 JDK 설치 후 java -jar 실행 | 기각 | 서버에 설치된 JDK 버전과 설정에 의존하며 배포 환경 재현성이 낮음
systemd로 JAR 관리 | 기각 | 프로세스 관리는 가능하지만 JDK, 환경변수 등 서버 설정 의존성은 그대로 남음
Docker Image로 실행 | 채택 | JDK 및 실행 환경을 Image에 고정하고 CI/CD에서 동일한 방식으로 배포·롤백 가능


<pre><code>                         Internet
                         /      \
                        /        \
                       ▼          ▼
                CloudFront     Host Nginx
                    │            :80 / :443
                    ▼                │
                    S3               ▼
             React / Vite     ┌────────────────────┐
                              │   Application EC2  │
                              │                    │
                              │ Spring Boot        │
                              │ Container :8080    │
                              │        │           │
                              │        ▼           │
                              │ Redis Container    │
                              └─────────┬──────────┘
                                        │
                                        ▼
                                   DB EC2 + EBS

Spring Boot
     │
     ├────── Kakao OAuth
     │
     └────── External LLM API
</code></pre>
<p>이 구조에서는 <strong>Frontend 정적 리소스는 CloudFront + S3로 분리하고, 실행 환경의 재현성이 필요한 Backend와 Redis는 Docker로 관리하며, 영구 데이터와 API 외부 진입점은 Application Container의 수명 주기에서 분리</strong>한다.</p>
<p>V1 규모에서는 이 구성이 Docker의 장점을 활용하면서도 불필요하게 모든 구성요소를 컨테이너화하지 않는 적절한 Trade-off라고 판단한다.</p>
<!-- notionvc: cd8a2af5-57a8-4fae-a8cf-15da1da66023 -->