<h1 align="center"><img align="absmiddle" width="50" height="50" alt="replant 로고" src="https://github.com/user-attachments/assets/dfb1b373-1442-4e0b-879a-317d405e04bd" /> replant</h1>

<p align="center"><b>직접 키운 식물을 사고파는 C2C 식물 마켓</b></p>

<p align="center">
<a href="https://replant.kro.kr"><img alt="Service" src="https://img.shields.io/badge/Service-replant.kro.kr-B7DFCA?style=flat-square&labelColor=0F4C3A"></a>&nbsp;&nbsp;&nbsp;
<a href="https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_FE"><img alt="Frontend" src="https://img.shields.io/badge/Frontend-Repository-B7DFCA?style=flat-square&labelColor=0F4C3A"></a>&nbsp;&nbsp;&nbsp;
<a href="docs"><img alt="Docs" src="https://img.shields.io/badge/Docs-설계_문서-B7DFCA?style=flat-square&labelColor=0F4C3A"></a>&nbsp;&nbsp;&nbsp;
<a href="docs/decisions"><img alt="ADR" src="https://img.shields.io/badge/ADR-35건-B7DFCA?style=flat-square&labelColor=0F4C3A"></a>
</p>

<br>

## 서비스 소개

<p><b>01&nbsp;&nbsp;&nbsp;예치금 안전결제</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;토스페이먼츠로 예치금을 충전해 결제하고, 취소 · 반품 때는 예치금으로 환불합니다.</p>

<p><b>02&nbsp;&nbsp;&nbsp;구매 확정 후 정산</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;구매자가 구매를 확정해야 판매자에게 정산되고, 배송 완료 3일 뒤에는 자동으로 확정됩니다.</p>

<p><b>03&nbsp;&nbsp;&nbsp;품종 정보 · 검색</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;농사로 215개 품종 정보를 제공하고, 문장으로 품종을 찾을 수 있습니다.</p>

<p><b>04&nbsp;&nbsp;&nbsp;AI 추천 · 상담</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;장바구니 품종 기준으로 같이 키우기 좋은 식물을 추천하고, 상품 · 품종 문서를 근거로 챗봇이 답합니다.</p>

<p><b>05&nbsp;&nbsp;&nbsp;사진 검수</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;올라온 상품 사진을 검수하고, 검수 결과에는 이의 신청을 할 수 있습니다.</p>

<br>

## 팀 구성 및 담당

<p align="center"><b>Team JustCommit (일단커밋) · 프로그래머스 백엔드 단기심화 8기 6팀</b></p>

<p align="center">
팀 프로젝트 5인 → 4인 <br>
세미 2026.09.28 – 10.22&nbsp;&nbsp;|&nbsp;&nbsp;최종 2026.10.28 – 11.22&nbsp;&nbsp;|&nbsp;&nbsp;후속 고도화 2026.11.24 – 12.03
</p>

<table align="center">
  <tr>
    <td align="center" width="170"><b>김윤관 (PO)</b></td>
    <td align="center" width="170"><b>김환희</b></td>
    <td align="center" width="170"><b>박지원</b></td>
    <td align="center" width="170"><b>장세미</b></td>
    <td align="center" width="170"><b>박성수</b></td>
  </tr>
  <tr>
    <td align="center" width="170">
      <a href="https://github.com/gasic37200"><img src="https://github.com/gasic37200.png" width="170" alt="김윤관 (PO)"></a>
    </td>
    <td align="center" width="170">
      <a href="https://github.com/rlaksl"><img src="https://github.com/rlaksl.png" width="170" alt="김환희"></a>
    </td>
    <td align="center" width="170">
      <a href="https://github.com/jjuny-won"><img src="https://github.com/jjuny-won.png" width="170" alt="박지원"></a>
    </td>
    <td align="center" width="170">
      <a href="https://github.com/ssem-i"><img src="https://github.com/ssem-i.png" width="170" alt="장세미"></a>
    </td>
    <td align="center" width="170">
      <a href="https://github.com/projectsy1105-source"><img src="https://github.com/projectsy1105-source.png" width="170" alt="박성수"></a>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="170">Shipment<br>Notification<br>AWS</td>
    <td align="center" valign="top" width="170">Member<br>Common</td>
    <td align="center" valign="top" width="170">Product<br>AI</td>
    <td align="center" valign="top" width="170">Payment<br>Settlement</td>
    <td align="center" valign="top" width="170">Market<br><sub>세미&nbsp;프로젝트까지만&nbsp;참여</sub></td>
  </tr>
</table>

<details>
<summary><b>목차</b></summary>

1. [서비스 소개](#서비스-소개)
2. [팀 구성 및 담당](#팀-구성-및-담당)
3. [세미에서 최종으로](#세미에서-최종으로)
4. [성과](#성과)
5. [시스템 아키텍처](#시스템-아키텍처)
6. [서비스 구조](#서비스-구조)
7. [주요 흐름](#주요-흐름)
8. [핵심 설계 결정](#핵심-설계-결정)
9. [기술 스택](#기술-스택)
10. [테스트와 검증](#테스트와-검증)
11. [모니터링](#모니터링)
12. [한계와 다음 과제](#한계와-다음-과제)
13. [더 보기](#더-보기)
14. [문서](#문서)

</details>

<br>

## 세미에서 최종으로

<p align="center"><img src="docs/assets/readme/01-modulith-to-msa.svg" width="100%" alt="세미 모듈러 모놀리스에서 MSA로"></p>

세미 프로젝트의 Spring Modulith 모놀리스를 최종 프로젝트에서 서비스 8개로 나눴습니다. 세미 코드는 태그 [`modulith-final`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/modulith-final)에 보관합니다.

| 구분 | 세미 프로젝트 | 최종 프로젝트 |
|---|---|---|
| 구조 | Spring Modulith 모놀리스 (모듈 6개) | 서비스 8개 + 공통 모듈 7개 (모노레포) |
| 진입점 | Nginx → Spring 1개 | Nginx → Spring Cloud Gateway → 각 서비스 |
| 인증 | HS256, 앱 안에서 검증 | RS256, Gateway 1차 검증 + 서비스 2차 검증 |
| 모듈 간 통신 | 공개 인터페이스 호출 + Kafka | 내부 REST + Kafka (Outbox) |
| DB | 스키마 1개, `ddl-auto` | 서비스별 DB · 계정, Flyway |
| 검색 · 추천 | DB 조건 검색 | OpenSearch 검색, pgvector 품종 의미 검색 · 장바구니 추천 · 챗봇 (RAG) |
| 서버 | EC2 1대, Docker Compose | EC2 2대 (앱 · 데이터), K3s + Docker Compose |
| 배포 | 서버에서 스크립트 실행 | GitHub Actions가 바뀐 서비스만 배포 |
| 운영 | health 확인 | Loki · Tempo · Prometheus · Grafana, 알림 16개 → Slack |

<br>

## 성과

세미와 같은 k6 스크립트 · 판정 기준(p95 2초 또는 에러 5% 초과)으로 세미와 MSA 운영 서버를 쟀습니다. 측정 방법과 원본은 [부하 측정](perf/README.md)에 있습니다.

| 항목 | 전 | 후 | 근거 |
|---|---|---|---|
| 주문 · 결제 처리 한계 | 세미 초당 5건 (10건에서 커넥션 교착) | MSA 초당 10건 (p95 198ms) | #351 · #628 |
| 동시 구매 (구매자 50명이 같은 상품 1개를 동시 주문, 10회) | 세미 통과 | MSA 통과 (상품마다 1명만 결제 · 5xx 0 · 지갑 금액 일치) | #628 |
| 상품 검색 p95 (상품 10만 개, 40 rps, 로컬) | DB `LIKE` 4.1초 | OpenSearch 18ms | #571 |
| 품종 의미 검색 p50 · p95 (운영) | 474 · 584ms | 101 · 223ms (질문 임베딩 캐시) | #636 |
| 과부하 때 Gateway (둘러보기 160 rps) | Gateway 파드 2개 OOMKilled | 재시작 0, 연결 풀을 넘는 요청은 1초 뒤 503으로 끊음 | #661 |

둘러보기(상품 1만 개)의 처리 한계는 세미 80~88 TPS, MSA 80 rps로 비슷했습니다. 병목은 데이터 서버 CPU입니다 → [한계와 다음 과제](#한계와-다음-과제).

### 대표 트러블슈팅

| 문제 | 해결 | 기록 |
|---|---|---|
| 세미 부하 측정에서 결제 커밋 직후 요청 스레드가 택배사를 부르다 커넥션 교착 | 10초 택배 예약 큐로 분리 | [ADR 0026](docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md) |
| 결제 차감 뒤 주문 커밋 전에 장애가 나면 예치금만 빠질 수 있음 | 결제 시도(시도 번호)를 먼저 커밋하고 결제는 트랜잭션 밖에서 호출 | [ADR 0023](docs/decisions/0023-order-payment-transaction-saga.md) |
| 토큰 폐기와 같은 초에 발급한 정상 Access가 거절됨 | 폐기 초보다 큰 발급 초의 Access만 허용 | [ADR 0032](docs/decisions/0032-access-issue-after-revocation-second.md) |

<br>

## 시스템 아키텍처

<p align="center"><img src="docs/assets/readme/02-architecture.svg" width="100%" alt="시스템 아키텍처"></p>

서비스용으로 외부에 여는 포트는 Nginx의 80 · 443뿐이고, 데이터 서버는 앱 서버 보안 그룹에서 오는 요청만 받습니다. 자세한 배치는 [서버 배치 · 배포](docs/infra/deploy.md)에 있습니다.

<br>

## 서비스 구조

| 통신 | 쓰는 곳 | 규칙 |
|---|---|---|
| 외부 API | 프론트 → Gateway → 서비스 | `/api/v1/**`만 라우팅, `/internal/**`은 Nginx · Gateway에서 막음 |
| 내부 REST | 결과가 바로 필요한 호출 (상품 예약, 잔액 차감, 환불, 탈퇴 확인) | `/internal/v1/**` + `X-Internal-Key`, 재시도는 연결 실패만 1회 |
| Kafka 이벤트 | 후속 처리 (판매 완료, 정산, 알림, 회원 복제본, 검색 색인) | 모든 이벤트를 Outbox로 발행, 받는 쪽이 업무 키로 멱등 처리, 실패는 재시도 후 `원래토픽.DLT` |

<p align="center"><img src="docs/assets/readme/03-outbox-event.svg" width="100%" alt="Outbox 이벤트 발행과 소비"></p>

서비스는 다른 서비스의 DB를 읽지 않습니다. 회원 정보가 필요한 서비스는 회원 이벤트로 채운 `MEMBER_REPLICA`를 씁니다.

<details>
<summary><b>디렉터리 구조 보기</b></summary>

```text
beadv8_8_JustCommit_BE
├── gateway                     # Spring Cloud Gateway (WebFlux)
├── services
│   ├── member                  # 회원 · 토큰 발급 · 탈퇴 · 회원 이벤트
│   ├── product                 # 상품 · 품종 · 검색 · 사진 검수
│   ├── market                  # 장바구니 · 주문 · 배송 · 취소 · 반품 · 리뷰, Saga 지휘
│   ├── payment                 # 예치금 · 결제 · 환불 · 정산금 지급 · 인출
│   ├── settlement              # 정산 · 정산 대사
│   ├── notification            # 알림 · SSE
│   └── ai                      # 품종 임베딩 · 추천 · 의미 검색 · 챗봇
├── common
│   ├── common-core             # 공통 응답 형식 · 에러 코드
│   ├── common-web              # 예외 처리 · 페이징 · 내부 API 호출 설정
│   ├── common-security-core    # RS256 토큰 검증
│   ├── common-security-servlet # 서비스용 보안 설정
│   ├── common-messaging        # 이벤트 형식 · 토픽 이름 · 소비 실패 처리
│   ├── common-messaging-outbox # Outbox 저장 · 발행 · 재전송
│   └── common-logging          # JSON 로그 · 추적 ID · 개인정보 마스킹
├── deploy                      # K3s · Nginx · 관측 · 데이터 서버 설정
├── docs                        # 설계 문서 (원본)
├── perf                        # k6 부하 측정 스크립트 · 결과
└── src                         # 세미 모놀리스 (빌드하지 않음, 태그 modulith-final)
```

</details>

<br>

## 주요 흐름

구매 흐름은 market이 지휘합니다. 결과가 필요한 단계는 REST(실선)로, 후속 처리는 이벤트(점선)로 잇습니다.

```mermaid
sequenceDiagram
    participant U as 구매자
    participant M as market
    participant PR as product
    participant P as payment
    participant S as 판매자
    participant ST as settlement
    participant N as notification

    U->>M: 장바구니 주문
    M->>PR: 상품 예약 (REST)
    M->>P: 예치금 차감 (REST)
    M-->>PR: 판매 완료 (이벤트)
    M-->>N: 판매자에게 수락 요청 (이벤트)
    S->>M: 수락
    M->>M: 배송 생성 · 택배 예약
    U->>M: 구매 확정 (또는 자동 확정)
    M-->>ST: 구매 확정 (이벤트)
    ST->>P: 정산금 지급 (REST)
    ST-->>N: 정산 알림 (이벤트)
```

가입 · 취소 · 정산 · 검수 · 검색 흐름은 [흐름 문서](docs/flows)에 있습니다.

<br>

## 핵심 설계 결정

핵심만 추렸습니다. 나머지 결정과 배경 · 다른 선택지는 [`docs/decisions/`](docs/decisions)의 ADR에 남겼습니다.

| 결정 | 내용 | ADR |
|---|---|---|
| RS256 이중 검증 | Gateway가 공개키로 1차 검증하고 토큰을 그대로 넘겨 각 서비스가 2차 검증합니다. 개인키는 member만 가집니다. | [0001](docs/decisions/0001-scg-rs256-double-validation.md) |
| 모든 이벤트 Outbox | 업무 변경과 같은 트랜잭션에 이벤트를 저장해 유실을 막습니다. Inbox 없이 받는 쪽이 업무 키로 멱등 처리합니다. | [0002](docs/decisions/0002-outbox-all-events-no-inbox.md) |
| market 오케스트레이션 Saga | 결제 · 취소 · 환불은 market이 REST로 지휘합니다. 타임아웃은 결과를 확인한 뒤에만 보상합니다. | [0003](docs/decisions/0003-saga-market-orchestration.md) |
| 회원 복제본 | 서비스마다 `MEMBER_REPLICA`를 두고 회원 토픽 3개로 채웁니다. 배송지는 market, 계좌는 payment만 받습니다. | [0004](docs/decisions/0004-member-replica-three-topics.md) |
| 서킷 브레이커 없음 | 죽은 파드는 K3s readiness가 분배에서 빼고, 내부 호출 재시도는 연결 실패만 1회로 줄였습니다. | [0011](docs/decisions/0011-no-circuit-breaker.md) |
| 소비 실패 처리 | 1 · 2 · 4초 제자리 재시도 뒤 `원래토픽.DLT`로 보냅니다. | [0017](docs/decisions/0017-blocking-retry-dlt.md) |

<br>

## 기술 스택

<p><code>Backend&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code>&nbsp;&nbsp;&nbsp;&nbsp;<img alt="Java" src="https://img.shields.io/badge/Java_25-007396?style=flat-square&logo=openjdk&logoColor=white">&nbsp;&nbsp;<img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white">&nbsp;&nbsp;<img alt="Spring Cloud Gateway" src="https://img.shields.io/badge/Spring_Cloud_Gateway-6DB33F?style=flat-square&logo=spring&logoColor=white">&nbsp;&nbsp;<img alt="Spring AI" src="https://img.shields.io/badge/Spring_AI_2.0-6DB33F?style=flat-square&logo=spring&logoColor=white"></p>

<p><code>Data&nbsp;·&nbsp;Messaging</code>&nbsp;&nbsp;&nbsp;&nbsp;<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white">&nbsp;&nbsp;<img alt="pgvector" src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square">&nbsp;&nbsp;<img alt="Redis" src="https://img.shields.io/badge/Redis_8-DC382D?style=flat-square&logo=redis&logoColor=white">&nbsp;&nbsp;<img alt="Kafka" src="https://img.shields.io/badge/Kafka_4.2-231F20?style=flat-square&logo=apachekafka&logoColor=white">&nbsp;&nbsp;<img alt="OpenSearch" src="https://img.shields.io/badge/OpenSearch_2.19-005EB8?style=flat-square&logo=opensearch&logoColor=white"></p>

<p><code>Infra&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code>&nbsp;&nbsp;&nbsp;&nbsp;<img alt="AWS EC2" src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white">&nbsp;&nbsp;<img alt="K3s" src="https://img.shields.io/badge/K3s-FFC61C?style=flat-square&logo=k3s&logoColor=black">&nbsp;&nbsp;<img alt="Docker Compose" src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white">&nbsp;&nbsp;<img alt="Nginx" src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white">&nbsp;&nbsp;<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"></p>

<p><code>Observability&nbsp;&nbsp;&nbsp;</code>&nbsp;&nbsp;&nbsp;&nbsp;<img alt="Grafana" src="https://img.shields.io/badge/Grafana_12-F46800?style=flat-square&logo=grafana&logoColor=white">&nbsp;&nbsp;<img alt="Prometheus" src="https://img.shields.io/badge/Prometheus_3.4-E6522C?style=flat-square&logo=prometheus&logoColor=white">&nbsp;&nbsp;<img alt="Loki" src="https://img.shields.io/badge/Loki_3.5-F46800?style=flat-square&logo=grafana&logoColor=white">&nbsp;&nbsp;<img alt="Tempo" src="https://img.shields.io/badge/Tempo_2.8-F46800?style=flat-square&logo=grafana&logoColor=white"></p>

<p><code>Test&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code>&nbsp;&nbsp;&nbsp;&nbsp;<img alt="JUnit 5" src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white">&nbsp;&nbsp;<img alt="Testcontainers" src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white">&nbsp;&nbsp;<img alt="k6" src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white"></p>

<p><code>External&nbsp;API&nbsp;&nbsp;&nbsp;&nbsp;</code>&nbsp;&nbsp;&nbsp;&nbsp;<img alt="Toss Payments" src="https://img.shields.io/badge/토스페이먼츠-0064FF?style=flat-square&logo=toss&logoColor=white">&nbsp;&nbsp;<img alt="Kakao Login" src="https://img.shields.io/badge/카카오_로그인-FFCD00?style=flat-square&logo=kakaotalk&logoColor=black">&nbsp;&nbsp;<img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white">&nbsp;&nbsp;<img alt="Claude" src="https://img.shields.io/badge/Claude_Haiku-D97757?style=flat-square&logo=claude&logoColor=white"></p>

<br>

## 테스트와 검증

| 단계 | 내용 |
|---|---|
| 단위 · 통합 | Testcontainers로 실제 PostgreSQL · Kafka · Redis를 띄워 검증합니다. 모듈마다 컨테이너를 한 번만 띄워 같이 씁니다. |
| 내부 API | WireMock으로 다른 서비스 · 토스 · 택배사의 성공 · 4xx · 503 · 타임아웃 · 연결 실패 응답을 흉내 냅니다. |
| PR CI | 경로 필터로 바뀐 서비스만 테스트하고, `common/`이 바뀌면 전체를 돌립니다. Gradle 캐시 · 모듈 병렬 실행으로 시간을 줄이고, 실패하면 Claude가 원인 후보를 PR 댓글로 남깁니다. |
| 시나리오 | 인증 · 회원 · 주문 · 결제 · 취소 · 배송 · 정산 · 장애 격리 시나리오에 ID(`S-D02` 등)를 붙여 [시나리오 표](docs/testing/scenarios.md)에 결과를 기록합니다. |

부하 측정 결과는 [성과](#성과)와 [부하 측정](perf/README.md)에 있습니다.

<br>

## 모니터링

로그(Loki) · 추적(Tempo) · 지표(Prometheus)를 Grafana 한 곳에서 traceId로 오가며 보고, 알림 규칙 16개를 Slack으로 받습니다. 구성은 [관측](docs/infra/observability.md)에 있습니다.

<br>

## 한계와 다음 과제

| 항목 | 현재 상태 | 다음 과제 |
|---|---|---|
| 앱 서버 CPU | 주문 · 결제 초당 20건에서 앱 서버(t3.large, vCPU 2) CPU 100% | 주문 처리 경로 CPU 사용 분석, 서버 증설 검토 |
| 데이터 서버 CPU | 둘러보기 160 rps · 섞어서 초당 40에서 데이터 서버 CPU 95% 이상, product DB 연결 대기 | 조회 쿼리 · 인덱스 점검, DB 분리 검토 |
| 과부하 때 Gateway | OOMKilled는 힙 · 연결 풀 상한으로 막았지만(#661), 그 대신 연결 풀을 1초 넘게 기다린 요청은 503으로 끊음 | 요청 수 제한 · 연결 풀 크기 조정 |
| 추적 샘플링 100% | 부하 뒤 Tempo가 데이터 서버 CPU 67~72%를 10분 넘게 사용 (#628) | 샘플링 비율 낮추기 |
| 이중화 | 서버 2대는 역할 분리이고 이중화가 아님. EC2가 꺼지면 함께 멈춤 | – |

<br>

## 더 보기

<details>
<summary><b>주요 기능</b></summary>

| 서비스 | 주요 기능 |
|---|---|
| **gateway** | 외부 경로 라우팅, 토큰 1차 검증 (블랙리스트 · 회원 단위 폐기 확인), IP 기준 요청 수 제한, 타임아웃 · 실패 응답, CORS |
| **member** | 이메일 인증 가입, 카카오 로그인, 토큰 발급 · 재발급 · 폐기, 닉네임 · 비밀번호 · 계좌 변경, 배송지 관리, 판매자 등록, 회원 탈퇴 (30일 재가입 제한), 카카오 연결 해제 웹훅 |
| **product** | 상품 등록 · 수정 · 삭제 · 숨김 · 관리자 강제 숨김, 품종 정보 (농사로 215종), OpenSearch 상품 검색 · 무중단 재색인, 사진 검수 · 이의 신청 |
| **market** | 장바구니, 주문 · 결제 Saga 지휘, 판매자 수락 · 거절, 택배 예약 · 배송 조회 · 지역별 배송비, 취소 · 반품, 구매 확정 (직접 · 자동), 판매자 리뷰 |
| **payment** | 토스페이먼츠 예치금 충전, 예치금 결제 · 환불, 정산금 지급 · 회수, 인출, 토스 거래 대사 |
| **settlement** | 판매자 주문 단위 정산 생성 · 지급, 정산 대사 (payment 원장과 매일 비교), 정산 내역 · 리포트 |
| **notification** | 주문 · 배송 · 취소 · 반품 · 구매 확정 · 정산 · 검수 알림, SSE 실시간 안 읽은 수, 읽음 처리 |
| **ai** | 품종 임베딩, 장바구니 품종 기준 추천 ("같이 키우기 좋은 식물"), 문장으로 품종 찾기, 상품 · 품종 문서 기반 챗봇 (Claude Haiku, SSE 스트리밍) |

</details>

<details>
<summary><b>데이터베이스</b></summary>

PostgreSQL 인스턴스 1개 안에서 서비스마다 Database와 계정을 나눕니다. 다른 서비스 DB를 참조하는 물리 FK는 두지 않고, 테이블은 서비스가 뜰 때 Flyway가 만듭니다.

| DB | 소유 서비스 | 대표 테이블 |
|---|---|---|
| `member_db` | [member](docs/services/member.md#소유-테이블) | `MEMBER` · `ADDRESS` · `SELLER` · `MEMBER_TOKEN_REVOCATION` · `MEMBER_WITHDRAWAL_RECORD` |
| `product_db` | [product](docs/services/product.md#소유-테이블) | `PRODUCT` · `SPECIES` · `PRODUCT_RESERVATION` · `IMAGE_REVIEW` · `SEARCH_INDEX_JOB` |
| `market_db` | [market](docs/services/market.md#소유-테이블) | `CART` · `ORDERS` · `SELLER_ORDER` · `SHIPMENT` · `RETURN_REQUEST` · `REVIEW` |
| `payment_db` | [payment](docs/services/payment.md#소유-테이블) | `WALLET` · `WALLET_TRANSACTION` · `CHARGE` · `CASH_OUT` |
| `settlement_db` | [settlement](docs/services/settlement.md#소유-테이블) | `SETTLEMENT` · `SETTLEMENT_RECONCILIATION_RUN` · `SETTLEMENT_RECONCILIATION_MISMATCH` |
| `notification_db` | [notification](docs/services/notification.md#소유-테이블) | `NOTIFICATION` |
| `ai_db` | [ai](docs/services/ai.md#소유-테이블) | `species_vector_store` · `product_vector_store` (pgvector) · `product_snapshot` · `chat_message` |

이벤트를 내는 서비스는 `OUTBOX_EVENT`(payment는 `OUTBOX`), 회원 정보가 필요한 서비스는 `MEMBER_REPLICA`를 함께 가집니다. 구성과 마이그레이션 규칙은 [DB · Flyway](docs/infra/database.md)에 있습니다.

</details>

<details>
<summary><b>협업 방식</b></summary>

| 항목 | 규칙 |
|---|---|
| 이슈 | GitHub Projects에서 Feature(상위)와 Task(하위)로 나누고, Task 하나를 PR 하나로 끝냅니다. 하위 이슈의 Sprint는 상위 이슈를 따라 자동으로 맞춥니다. |
| 브랜치 | `{GitHub ID}/{도메인}-{이슈 번호}-{설명}`, 기본 브랜치는 `develop` |
| 커밋 · PR 제목 | `Feat` · `Fix` · `Refactor` · `Chore` · `Docs` · `Test` + 한국어 설명 |
| PR | 열리면 Slack으로 알림, `ai-review` 라벨을 붙이면 Claude가 리뷰 코멘트를 남깁니다. |
| 머지 | 승인 1명 뒤 `develop`으로 Squash merge |
| 문서 | 설계의 원본은 `docs/`입니다. 설계와 다르게 구현하면 같은 PR에서 문서를 고치고 [`docs/changelog.d/`](docs/changelog.d)에 이슈별 조각 파일로 변경 기록을 남깁니다. 조각 파일은 Sprint 종료 때 [CHANGELOG](docs/CHANGELOG.md)로 합칩니다. |

</details>

<details>
<summary><b>로컬 실행 방법</b></summary>

### 사전 준비

- Java 25 (Gradle toolchain이 없으면 Temurin JDK를 자동으로 내려받습니다.)
- Docker Desktop 또는 Docker Engine + Docker Compose

### 1. 로컬 인프라 실행

```bash
docker compose up -d
```

| 서비스 | 포트 | 비고 |
|---|---|---|
| PostgreSQL (pgvector) | `5432` | 처음 뜰 때 `docker/postgres/01-service-databases.sql`이 서비스별 DB · 계정을 만듭니다. |
| Redis | `6379` | – |
| Kafka | `9092` | – |
| OpenSearch | `9200` | 한국어 분석기(nori)를 넣은 이미지를 처음에 빌드합니다. |
| S3 (RustFS) | `9000` (API) · `9001` (웹 콘솔) | 로컬 전용 S3 호환 저장소 |

### 2. 토큰 키 만들기

```bash
scripts/generate-jwt-keys.sh
export JWT_PUBLIC_KEY="$(cat ~/.replant/jwt/public.pem)"
export JWT_PRIVATE_KEY="$(cat ~/.replant/jwt/private.pem)"   # member만 씁니다
```

기본값이 없는 환경변수가 비어 있으면 서비스가 뜨지 않습니다. 서비스별 필수 변수는 [환경변수](docs/reference/env-vars.md)에서 확인합니다.

### 3. 서비스 실행

```bash
./gradlew :gateway:bootRun
./gradlew :services:member:bootRun
```

| 서비스 | 로컬 포트 |
|---|---|
| gateway | `8080` |
| member · product · market | `8081` · `8082` · `8083` |
| payment · settlement · notification | `8084` · `8085` · `8086` |
| ai | `8087` |

### 4. 테스트

```bash
./gradlew test                      # 전체
./gradlew :services:member:test     # 서비스 하나
```

통합 테스트는 Testcontainers를 쓰므로 Docker가 켜져 있어야 합니다.

</details>

<details>
<summary><b>운영 환경 배포</b></summary>

`develop`에 머지하면 GitHub Actions(`.github/workflows/cd.yml`)가 배포합니다.

1. 경로 필터로 바뀐 서비스만 고릅니다. (`common/` · `Dockerfile` · Gradle 설정이 바뀌면 전체)
2. 서비스별 Docker 이미지를 빌드해 GHCR에 올립니다. 태그는 커밋 해시 7자리입니다.
3. 앱 서버의 self-hosted 러너가 배포합니다.
   - Docker Compose 서비스: 새 태그로 `docker compose pull` · `up -d`
   - K3s (Gateway · market · ai): `kubectl set image` + `rollout status` (롤링 배포)

| 항목 | 내용 |
|---|---|
| 서버 접속 | 러너가 서버 안에서 실행됩니다. SSH 포트를 GitHub에 열지 않고, AWS 키 · SSH 키를 GitHub에 두지 않습니다. |
| 실패 | 빌드가 하나라도 실패하면 배포하지 않습니다. 롤아웃이 실패하면 옛 파드가 계속 응답합니다. |
| 되돌리기 | K3s는 `kubectl -n replant rollout undo`, Compose는 이전 커밋 태그로 다시 올립니다. |
| 비밀값 | 서버 `~/secrets/`에 두고, 레포에는 변수 이름만 둡니다. |
| 백업 | 매일 서비스 DB를 `pg_dump`로 S3에 올립니다. (7일 보관) |

서버 2대는 역할 분리이고 이중화는 아닙니다. 파드 2개는 프로세스 장애와 배포 공백을 막고, EC2가 꺼지면 함께 멈춥니다. 자세한 내용은 [서버 배치 · 배포](docs/infra/deploy.md)에 있습니다.

</details>

<br>

## 문서

| 문서 | 내용 |
|---|---|
| [프로젝트 개요](docs/overview.md) | 목표 · 범위 · 스프린트 일정 |
| [서비스 카드](docs/services) | 서비스별 책임 · 소유 테이블 · API · 이벤트 |
| [흐름](docs/flows) | 주문 · 결제 · 취소 · 정산 · 검수 · 검색 시퀀스 |
| [규칙](docs/conventions) | API · 인증 · 내부 API · 이벤트 · 장애 처리 · 공통 모듈 |
| [참조](docs/reference) | 외부 · 내부 API, Kafka 토픽, Redis 키, 포트, 환경변수, 스케줄러 |
| [인프라](docs/infra) | AWS · DB · 배포 · 관측 · 운영 절차 |
| [결정 기록](docs/decisions) | ADR 35건 |
| [부하 측정](perf/README.md) | 세미 · MSA 부하 측정, 검색 · 챗봇 · 회원 탈퇴 측정 |
| [용어](docs/glossary.md) | 표준 용어 |
| [문서 지도 (AGENTS.md)](AGENTS.md#문서-지도) | 할 일별로 먼저 읽을 문서 |

<br>

<p align="center"><a href="https://www.figma.com/board/rnZsalDwY3qwQA0zXaRz6J/일단커밋--기획-자료?node-id=953-5785">Figma 기획 자료 ↗</a> · <a href="https://docs.google.com/presentation/d/1aCz4mYfnzOP0Dcl8xI6hImg6rQu3_5OU/edit">최종 프로젝트 발표 자료 ↗</a> · <a href="https://docs.google.com/presentation/d/1Q5_6gDUDwS8OuLEVtGVHGAggYA9iuS1z/edit">세미 프로젝트 발표 자료 ↗</a> · <a href="docs/legacy/module-architecture.md">세미 모듈 아키텍처 ↗</a></p>

품종 정보 및 사진: 농촌진흥청 농사로 (https://www.nongsaro.go.kr)
