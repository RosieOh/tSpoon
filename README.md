# tSpoon

천재교육 티스푼 — 2025년 버전의 레거시 Maven 프로젝트를 마이크로서비스 구조로 다시 만든 백엔드입니다.
(프런트엔드: tSpoon-web)

## 주요 기능

- 회원·인증: JWT, 카카오·네이버 소셜 로그인, 관리자 계정
- 커뮤니티: 게시글·댓글·좋아요, 신고 관리
- Q&A: 질문·답변
- 교육 콘텐츠: 자녀 학년 기반 추천
- 이벤트·공지
- 통합 검색: OpenSearch와 한국어 형태소 분석(nori), 이벤트로 색인
- 실시간 알림: SSE 스트림, 여러 인스턴스는 Redis로 전달
- 파일 업로드: Presigned URL, S3 호환 저장소(SeaweedFS)

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 / 빌드 | Java 25, Gradle (멀티 모듈 + `build-logic` convention plugin) |
| 프레임워크 | Spring Boot 4.0.9, Spring Cloud 2025.1.4 (Gateway, Eureka) |
| 데이터 | PostgreSQL 18, Redis 8 |
| 메시징 | Apache Kafka 4.1 (KRaft 단일 노드), Outbox 패턴 |
| 검색 | OpenSearch (한국어 형태소 분석기 nori) |
| 파일 저장 | SeaweedFS (S3 호환, Presigned URL) |
| 인증 | JWT (jjwt) |
| 관측성 | OpenTelemetry → Grafana LGTM (선택) |
| 테스트 | JUnit, Testcontainers(PostgreSQL), E2E 스크립트 |

## 구조

```
tspoon-msa
├─ services/
│  ├─ api-gateway          외부 진입점 (8080)
│  ├─ eureka-server        서비스 레지스트리 (8761)
│  ├─ user-service         회원·인증·관리자        (8081)
│  ├─ community-service    게시글·댓글·좋아요      (8082)
│  ├─ education-service    교육 콘텐츠             (8083)
│  ├─ qna-service          질문·답변               (8084)
│  ├─ event-service        이벤트·공지             (8085)
│  ├─ notification-service 알림                    (8086)
│  ├─ search-service       통합 검색               (8087)
│  ├─ file-service         파일 업로드             (8088)
│  └─ *-support, core-service   공유 라이브러리
├─ build-logic/            Gradle convention plugin
├─ docker/                 Dockerfile, OpenSearch(nori), PostgreSQL 초기화
├─ deploy/k8s, deploy/kind Kubernetes 매니페스트(kustomize), kind 로컬 클러스터
├─ compose.yaml            기본 스택
├─ compose.observability.yaml  관측성 스택
└─ scripts/e2e.py          API Gateway 경유 E2E 점검
```

외부에서 접근하는 진입점은 API Gateway(8080)와 Eureka 대시보드(8761)뿐이고,
도메인 서비스는 내부 네트워크에서만 접근합니다.
community·qna 서비스가 outbox로 발행한 이벤트를 notification 서비스가 Kafka로 소비해 알림을 만듭니다.

## 빠른 시작 (Docker Compose)

필요한 것: Docker (Compose v2), 그리고 JDK 25 (없으면 Gradle이 자동으로 내려받습니다).

```bash
cp .env.example .env     # 값을 바꿔서 사용합니다 (.env 는 git 에 올라가지 않습니다)
./start-msa.sh           # jar 빌드 → 컨테이너 빌드·기동(헬스체크 순서대로)
```

관측성 스택(Grafana)까지 함께 띄우려면 `./start-msa.sh --observability`.

| 접속 | 주소 |
|---|---|
| API Gateway | http://localhost:8080 |
| API 문서 (Swagger UI) | http://localhost:8080/swagger-ui.html |
| Eureka 대시보드 | http://localhost:8761 |
| Mailpit (메일 확인) | http://localhost:8025 |
| Grafana (관측성 스택) | http://localhost:3000 |

```bash
docker compose ps                          # 상태 확인
docker compose logs -f <service-name>      # 로그
python3 scripts/e2e.py                     # E2E 점검
docker compose down                        # 종료 (관측성 스택을 썼다면 -f 옵션을 똑같이)
```

## 환경 변수

`.env.example`을 복사해 `.env`로 사용합니다.

| 변수 | 설명 |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL 계정 |
| `POSTGRES_PORT`, `REDIS_PORT`, `KAFKA_PORT` | 호스트에 노출할 포트 (5432 등이 이미 쓰이면 변경) |
| `JWT_SECRET` | JWT 서명 키. 최소 32바이트, 예: `openssl rand -base64 48` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | 둘 다 설정하면 관리자가 없을 때 user-service가 기동하며 관리자 계정을 만듭니다 (비밀번호 8자 이상) |
| `CORS_ALLOWED_ORIGINS` | 허용할 프런트엔드 주소 |
| `WEB_BASE_URL` | 메일 속 링크(이메일 인증 등)가 가리킬 웹 주소 |

> `compose.yaml`의 기본값은 로컬 개발용입니다. 운영에서는 반드시 직접 만든 값을 사용하세요.

## 빌드와 테스트

```bash
./gradlew build            # 단위 테스트 + Testcontainers 통합 테스트
./gradlew bootJar          # 실행 가능한 jar
python3 scripts/e2e.py     # 스택을 띄운 뒤 실행하는 E2E
```

CI(GitHub Actions)는 `build`(빌드·테스트)와 `e2e`(컨테이너 스택을 띄워 E2E)를 PR과 `main` 푸시마다 실행합니다.
`k8s.yml`은 `deploy/` 매니페스트가 바뀐 PR과 수동 실행에서만 동작합니다.

## Kubernetes (kind)

필요한 것: docker, kind, kubectl. Eureka 없이 Kubernetes Service로 서비스를 찾습니다.

```bash
deploy/kind/up.sh          # 클러스터 생성 → 이미지 빌드·로드 → 매니페스트 적용
deploy/kind/down.sh        # 클러스터 삭제 (데이터도 함께 삭제)
```

| 접속 | 주소 |
|---|---|
| API Gateway | http://localhost:18080 |
| Mailpit | http://localhost:18025 |
| 파일 저장소 (S3) | http://localhost:18333 |

확인: `E2E_GATEWAY=http://localhost:18080 E2E_MAILPIT=http://localhost:18025 E2E_PLATFORM=kubernetes python3 scripts/e2e.py`

## API 라우팅

API Gateway는 경로를 그대로 각 서비스로 전달합니다.

| 경로 | 서비스 |
|---|---|
| `/api/users/**`, `/api/admin/users/**` | user-service |
| `/api/boards/**`, `/api/comments/**`, `/api/likes/**` | community-service |
| `/api/contents/**` | education-service |
| `/api/questions/**`, `/api/answers/**` | qna-service |
| `/api/events/**`, `/api/notices/**` | event-service |
| `/api/search/**` | search-service |
| `/api/files/**` | file-service |
| `/api/notifications/**` | notification-service |

신고 관리 등 관리자 API는 `/api/admin/**` 아래에 있습니다. 전체 명세는 Swagger UI에서 확인하세요.

## 라이선스

TODO: 라이선스를 정해 주세요.
