# 김효대 | Backend / AI Platform Engineer

TCP proxy, MySQL wire protocol, MCP/OAuth infrastructure, AI Chat streaming을 경험한
backend/platform engineer입니다.

단순 CRUD 기능보다 시스템 경계에서 생기는 문제에 관심이 많습니다. TCP connection,
protocol parsing, OAuth token lifecycle, SSE streaming, Redis Stream buffering,
cross-pod coordination처럼 여러 시스템 사이의 상태와 책임 경계를 다루는 일을 선호합니다.

## 관심 영역

- Backend Platform / Infrastructure Engineering
- AI Agent Infrastructure / MCP Connector Platform
- Auth Infrastructure / OAuth 2.0 / OIDC / PKCE
- Network / Protocol / Proxy Architecture
- LLM Streaming / SSE / Redis Stream
- Production Debugging / Reliability / SRE

## 기술 스택

### Languages

- Kotlin, TypeScript, Java, C#, Python

### Backend / Framework

- Spring Boot, NestJS, FastAPI, Node.js
- JPA, Hibernate, Flyway, Gradle Kotlin DSL

### Infra / Data

- Redis Stream, Redis Pub/Sub, PostgreSQL, MongoDB
- Docker, Docker Compose, AWS EC2, AWS S3, AWS Bedrock, MinIO

### Protocol / Platform

- TCP Socket, MySQL Wire Protocol
- OAuth 2.0, OIDC, PKCE
- MCP Protocol, SSE, LLM streaming

### Observability / Workflow

- Datadog APM, dd-trace
- GitHub Actions, Spotless, pre-commit hooks, mise

## Experience

### QueryPie Inc. | Software Engineer

2024.11 - Present

- 2024.11 - 2025.02: Software Engineer Intern
- 2025.02 - Present: Software Engineer

#### DB Proxy / Network / Protocol

- DB별 application protocol을 구현하지 않고도 endpoint 단위 접근 제어와 감사를 제공할 수 있도록 C# 기반 TCP layer proxy를 구현했습니다.
- MySQL wire protocol과 `COM_SET_OPTION` 흐름을 분석해 JDBC batch update audit logging을 지원했습니다.
- TCP 재연결 상황에서 Athena query context가 유실되지 않도록 connection lifecycle과 context preservation 문제를 다뤘습니다.

#### MCP / OAuth / AI Agent Platform

- MCP connector가 외부 SaaS와 안정적으로 연동할 수 있도록 OAuth 2.0/OIDC/PKCE 기반 인증 인프라와 token refresh lifecycle을 설계하고 운영했습니다.
- Slack, GitHub, Atlassian, Microsoft Entra ID 등 외부 플랫폼별 OAuth policy, scope, consent UX, discovery 방식 차이를 제품 인증 흐름에 반영했습니다.
- OAuth token refresh 문제를 분석하던 중 MCP Java SDK의 request customization lifecycle 문제를 발견했고, upstream PR을 통해 공식 SDK 개선에 기여했습니다.

#### LLM Streaming / Reliability

- AI Chat에서 SSE 연결 생명주기와 LLM 실행 생명주기를 분리하고, Redis Stream 기반 이벤트 버퍼링으로 재연결/이어받기 구조를 설계했습니다.
- Redis `XADD/EXPIRE`와 Datadog span이 token 단위로 폭증하는 문제를 Redis pipeline batching과 수동 instrumentation으로 개선했습니다.
- LLM provider routing, streaming fallback, tool-call history sanitizing, Agent Web App Builder 등 AI Agent runtime 운영 경험을 쌓았습니다.

## Featured Work

### MCP OAuth Infrastructure

MCP connector 인증 인프라를 OAuth 2.0/OIDC/PKCE 기준으로 표준화하고, token refresh lifecycle과 provider별 discovery 호환성을 개선했습니다.

- OAuth token을 정적 값이 아니라 request마다 최신 credential을 주입해야 하는 lifecycle object로 보고 구조를 재설계했습니다.
- OAuth 401 token refresh 관련 hidden bug를 정리하고, connector별 인증 흐름을 공통 interface로 표준화했습니다.
- 제품에서 발견한 SDK API semantics 문제를 upstream contribution으로 연결했습니다.

Open source contribution:

- [modelcontextprotocol/java-sdk #791](https://github.com/modelcontextprotocol/java-sdk/pull/791)
- [modelcontextprotocol/java-sdk v2.0.0 release](https://github.com/modelcontextprotocol/java-sdk/releases/tag/v2.0.0)

### AI Chat Streaming Reliability

SSE 연결 종료와 LLM 실행 abort가 강하게 묶여 있던 구조를 분리하고, Redis Stream 기반 이벤트 버퍼링과 운영 관측 구조를 개선했습니다.

- SSE disconnect와 user cancel을 구분해 네트워크 단절 시에도 LLM 실행을 유지하고 재연결 후 응답을 이어받을 수 있는 구조를 만들었습니다.
- Redis Stream writer 경로에서 token 단위 `XADD/EXPIRE` 호출을 batch flush로 줄였습니다.
- Datadog APM에서 대화당 수천 개의 ioredis span이 생기는 문제를 차단하고, pipeline 단위 span과 batch size tag로 관측 단위를 재정의했습니다.

### TCP Endpoint Proxy

신규 DB vendor 지원을 위해 DB별 protocol parser를 매번 구현하지 않고도 TCP endpoint 단위 접속 제어와 감사가 가능하도록 proxy 흐름을 구현했습니다.

- 기존 DB Proxy 시스템의 connection 처리 흐름과 audit/policy 적용 지점을 분석했습니다.
- socket accept, upstream connect, relay, close lifecycle을 기존 제품 흐름에 통합했습니다.
- query 단위 제어를 포기하는 대신 신규 DB PoC와 초기 도입 검토 속도를 높이는 trade-off를 선택했습니다.

## Projects

### [RESCENE](https://github.com/gyeo009/RESCENE)

운영 장애 상황을 웹 기반 시나리오와 격리된 sandbox runtime에서 재현하고, 사용자가 원인 분석과 복구 과정을 학습할 수 있게 만드는 troubleshooting learning platform입니다.

- Java 21, Spring Boot 3.5, Gradle multi-module, JPA, Flyway, PostgreSQL 기반 backend control plane을 설계했습니다.
- 사용자, 시나리오 목표, 시나리오 명세, 시나리오 실행, sandbox allocation 도메인 모델을 구현했습니다.
- backend는 modular monolith로 시작하고, scenario runtime은 독립 실행 단위로 격리하는 방향으로 경계를 정의했습니다.

### AI 맞춤 동화 서비스

아이의 음성 입력을 기반으로 사회적 규범을 담은 개인 맞춤형 동화를 생성하는 컴퓨터공학 종합설계 프로젝트입니다.

- FastAPI, AWS EC2/S3, AWS Bedrock, STT/TTS/LLM/Image Generation, MCP Server를 활용했습니다.
- 사용자 음성, STT 결과, 동화 스크립트, 이미지, TTS, 메타데이터를 S3와 DB로 분리해 관리했습니다.
- 2025 컴퓨터공학 종합설계 프로젝트 장려상을 수상했습니다.

### Apache Storm Image Pipeline

Apache Storm 기반 실시간 이미지 처리 분산 시스템 구축 프로젝트입니다.

- JNI로 Windows shared memory의 이미지 프레임을 수집하고 Storm topology로 classification/storage pipeline을 구성했습니다.
- Java, Apache Storm, MongoDB, MinIO, JNI, Python DL server를 사용했습니다.
- 최대 관측 처리량은 `3 PC, 3 DL Server, Max frame 14` 조건에서 초당 15.21개 이미지였습니다.

## Education

### Inha University

- B.S. in Computer Science and Engineering
- Double major in Statistics
- 2019.03 - 2025.08

## Awards

- 2025 컴퓨터공학 종합설계 프로젝트 / 인하대학교 / 장려상
- 2024 산림 빅데이터 해커톤 / 산림청 / 동상
- 2023-2 융합프로젝트 성과 발표회 / 인하대학교 / 동상
- 2023 인하대학교 아이디어톤 / 인하대학교 / 동상
- 2022 인하 AI 챌린지 / 인하대학교 / 우수상

## Links

- GitHub: [gyeo009](https://github.com/gyeo009)
