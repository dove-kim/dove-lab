# dove-lab

다양한 기능의 집합체.
귀찮은 무언가 있다면? 조금이라도 편해지고 싶다.

한없이 게으른 자를 위한 프로젝트

## 시스템 구조

![system](./docs/system.svg)

1. **scheduler**: 잡마다 독립 스레드로 수집·지표 계산·보정을 돌린다. 잡 목록과 시각은 [application/scheduler/README.md](./application/scheduler/README.md) 참고. 역사적 수집은 ROOT 전용 백필 API(비동기, 재조회 ≤어제) + 대량 과거 데이터는 별도 스크립트. 진행률은 ROOT 대시보드로 조회.
2. **api**: REST API 서버 — 회원 인증 + 주식 데이터 조회 + 사용자 기능 권한 관리 + 운영(수집·스케줄러) 관리
3. **web**: Next.js 기반 UI

## 프로젝트 구성

Spring Boot 3 / Java 21. 헥사고날(Ports & Adapters) 멀티모듈, DDD 전술 패턴.

```
application/     api(REST :8081) · scheduler(@Scheduled 배치)   ← Driver adapter
domain/          aggregate 단위 모듈 (entity + repo + QueryDSL + CQRS service)
infrastructure/  krx · kis · dart · frankfurter                 ← Driven adapter
library/         jpa · logging · api-quota · concurrent · datetime · job-status · workspace
```

도메인 모듈 목록과 각 모듈이 소유한 aggregate, 계층 경계 원칙은 **[docs/architecture.md](./docs/architecture.md)** 에 있다(단일 원천).

> ML 모델 아티팩트 실행(score.py ProcessBuilder)은 `domain/model-serving` 이 담당하며, api·scheduler Dockerfile에 python + 런타임이 포함된다 — [docs/ml-serving.md](./docs/ml-serving.md).

## 개발 규칙·도메인 정책

모듈 경계, 테스트, 영속성, 자원 예산 같은 개발 규칙과 주가·포트폴리오·밸류에이션·검색·모델 서빙의 도메인 정책은 **[AGENTS.md](./AGENTS.md)** 의 문서 지도에서 찾는다(`docs/` 아래, 단일 원천).

## 애플리케이션별 문서

각 애플리케이션의 환경변수·로컬 실행·테스트 방법은 아래 README를 참고한다.

| 앱 | 문서 |
|---|---|
| scheduler | [application/scheduler/README.md](./application/scheduler/README.md) |
| api | [application/api/README.md](./application/api/README.md) |

외부 API 어댑터는 모듈별 README에 응답 정책·할당량이 정리돼 있다 —
[krx](./infrastructure/krx/README.md) · [kis](./infrastructure/kis/README.md) · [dart](./infrastructure/dart/README.md).
(frankfurter는 환율 조회 하나뿐이라 별도 문서 없음)

## 사전 준비

### Java 21 설정

Java가 여러 버전 설치된 경우 Gradle이 사용할 JDK 경로를 `gradle.properties`에 지정한다.

```powershell
cp gradle.properties.example gradle.properties
```

`gradle.properties`를 열어 본인의 Java 21 경로를 입력한다.

```properties
# Windows
org.gradle.java.home=C:/Users/<username>/.jdks/corretto-21.x.x

# macOS / Linux
org.gradle.java.home=/Users/<username>/.jdks/corretto-21.x.x
```

> `gradle.properties`는 `.gitignore`에 등록되어 레포에 올라가지 않는다.

**빌드 실행**

```bash
# Linux / macOS
./gradlew clean build
```

```powershell
# Windows — gradlew.bat 은 시스템 JAVA_HOME 만 읽으므로 gw.ps1 을 사용한다.
# gw.ps1 은 gradle.properties 에서 경로를 읽어 JAVA_HOME 을 자동 설정한다.

# 최초 1회 — 스크립트 실행 권한 허용
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

.\gw.ps1 clean build
.\gw.ps1 :api:bootRun
```

## 로컬 실행

### 1. 인프라 기동

```bash
# 기존 컨테이너·볼륨 정리 (최초 실행 또는 DB 초기화가 필요한 경우)
docker compose -f docker-compose.local.yml down -v --remove-orphans

# MySQL(3307) + Redis(6379) 기동
docker compose -f docker-compose.local.yml up -d
```

> api·scheduler 둘 다 Redis를 쓴다 — KIS 분산 율제한(`RedissonRateLimiter`)과 스케줄러 진행률(`JobStatusRegistry`).

> `-v` 플래그는 MySQL 데이터 볼륨까지 삭제한다.
> DB는 유지하고 컨테이너만 재시작할 때는 `-v` 없이 실행.

### 2. DB 초기 데이터

`docker-entrypoint-initdb.d`는 볼륨이 비어 있을 때 한 번만 실행된다.
`docker-compose.local.yml`에 마운트된 파일로 제어한다.

| 파일 | 내용 | 기본 포함 |
|---|---|---|
| `scripts/init.sql` | 스키마 DDL | ✅ |
| `scripts/init_data.sql` | 로컬 개발용 사용자 계정 (비밀번호: `1234`) | ✅ |

종목·주가 데이터는 시드하지 않는다. 로컬에서 화면을 확인하려면 운영에서 필요한 구간만 복제한다.

**로컬 개발 계정 (비밀번호 공통: `1234`)**

| username | name | role |
|---|---|---|
| `manager` | 관리자 | ADMIN |
| `alice` | Alice | USER |
| `bob` | Bob | USER |
| `charlie` | Charlie | USER |

### 3. 애플리케이션 실행

각 앱의 상세 실행 방법은 앱별 README를 참고한다.

```bash
# Linux / macOS — api
INIT_ADMIN_USERNAME=admin INIT_ADMIN_PASSWORD=<pw> ./gradlew :api:bootRun

# Linux / macOS — scheduler (상세 옵션은 application/scheduler/README.md 참고)
KRX_API_AUTH_KEY=<key> ./gradlew :scheduler:bootRun
```

```powershell
# Windows — api
$env:INIT_ADMIN_USERNAME="admin"; $env:INIT_ADMIN_PASSWORD="<pw>"; .\gw.ps1 :api:bootRun

# Windows — scheduler (상세 옵션은 application/scheduler/README.md 참고)
$env:KRX_API_AUTH_KEY="<key>"; .\gw.ps1 :scheduler:bootRun
```

### 4. web (Next.js)

```bash
cd web

# 최초 실행 시 의존성 설치
npm install

# 환경변수 설정
cp .env.example .env.local
# INTERNAL_API_URL 기본값: http://localhost:8081

# 개발 서버 실행 (http://localhost:3600)
npm run dev
```

## 운영 배포

이미지는 **main 푸시·태그에 GitHub Actions가 빌드해 GHCR로 올린다**(`.github/workflows/main.yml` — api·scheduler·web 3개).
운영 서버는 그 이미지를 받아 compose로 띄운다.

[docker-compose.prod.yml.example](./docker-compose.prod.yml.example)을 복사하여
`<...>` 자리에 실제 값을 채운다.

```bash
cp docker-compose.prod.yml.example docker-compose.prod.yml

# 스키마 초기화 (최초 1회)
mysql -u <user> -p <DB명> < scripts/init.sql

# 서비스 기동
docker compose -f docker-compose.prod.yml up -d
```

> 운영 DB에는 `init_data.sql`을 **실행하지 않는다.**
> 스키마(`init.sql`)만 적용하고 데이터는 수집 파이프라인이 채운다.

> 백필 이후의 거래일은 일일 파이프라인이 자동 등록한다. 재수집 창·거래일 회수·저장 형식(enum ordinal) 등 주가 데이터 규칙은 [docs/price-data.md](./docs/price-data.md) 참고.

## scripts/

| 파일 | 설명 |
|---|---|
| `init.sql` | 스키마 DDL (단일 진실 원천) |
| `init_data.sql` | 로컬 개발용 사용자 시드 |
| `scoring/score.py` | 모델 채점 스코어러 — 서버가 stdin/stdout JSON으로 호출 |
| `scoring/requirements.txt` | 채점 런타임 버전 핀(단일 원천) — api·scheduler Dockerfile이 함께 설치. [docs/ml-serving.md](./docs/ml-serving.md) |
