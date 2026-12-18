# api

회원 인증, 주식 데이터 조회, 사용자 기능 권한 관리를 제공하는 REST API 서버.

## 엔드포인트 구조

경로·파라미터의 진실은 컨트롤러의 `@RequestMapping`이다. 여기엔 **어떤 영역이 있고 무슨 권한이 필요한지**만 적는다.

| 영역 | 경로 | 권한 |
|---|---|---|
| 인증 | `/auth/{login,register,refresh,logout}` | 공개 (refresh·logout은 토큰) |
| 계정 | `/account/password` | 로그인 |
| 종목 조회 | `/stocks/**` (목록·상세·주가·지표·권리이벤트·투자자동향·재무·밸류에이션·가격소스, 투자의견·추정실적은 api가 KIS를 직접 호출), `/market/**`, `/stock-tags`, `/indicator-presets` | `STOCK_VIEW` |
| 검색·필터 | `/filters` (검색 필터 저장·실행 — 불리언 트리 + FILTER·RANK 파이프라인), `/stock-filters` (종목 필터 — 시스템·개인) | `STOCK_SEARCH` |
| 커스텀 지표 | `/custom-metrics` (요약·시계열) | `CUSTOM_INDICATOR` + 지표별 grant |
| 모델 점수 | `/stocks/{code}/scores`, `/stocks/models` | `MODEL_SCORE` + 모델별 grant |
| 포트폴리오 | `/portfolio/**` (계좌·거래·환전·보유·요약·포지션·라운드트립·계좌별 현금·전 계좌 합산·공유·종목검색) | `PORTFOLIO_LEDGER` |
| 리밸런싱 | `/portfolio/rebalance-plans` | `PORTFOLIO_REBALANCE` |
| 회원·권한 관리 | `/admin/users`, `/admin/{capability,model,custom-metric}-grants`, `/admin/stock-filters/system` | ROLE ADMIN↑ |
| ROOT 전용 | `/admin/users/{id}` 역할·비밀번호 초기화·탈퇴, `/admin/invite-codes`, `/admin/stock-tags/{id}/label`, `/admin/ops/**` | ROLE ROOT |

`/admin/ops/**` — 수집 재조회(`collection/{price,event,stock-sync,stock-detail,fundamental,valuation}` + `tasks` 폴링·재시도), ML 모델 등록·채점 관리(`models`), 커스텀 지표 정의 DSL(`custom-metrics`), 환율·해외 종가(`fx`), 스케줄러 진행률(`scheduler/status`), 운영 이벤트(`system-events`), API 할당량(`api-quota`).

> 주가·지표 조회는 `source`(`KRX|NXT|INTEGRATED`)·`adjusted`·`limit`·`before`(과거 페이지네이션) 파라미터를 받는다.
> 수집 재조회 범위는 ≤어제(오늘은 일일 파이프라인 전담). 투자자동향 재조회는 KIS가 최근 구간만 제공해 백필이 무의미하므로 제거됨 — 과거 데이터는 별도 스크립트(pykrx)로 채운다.

## 환경변수

| 환경변수 | 설명 | 기본값 |
|---|---|---|
| `DB_HOST` | MySQL 호스트 | `127.0.0.1` |
| `DB_PORT` | MySQL 포트 | `3307` |
| `DB_USERNAME` | DB 사용자명 | `dove_app` |
| `DB_PASSWORD` | DB 비밀번호 | `dove1234` |
| `REDIS_HOST` / `REDIS_PORT` | Redis 호스트/포트 (API 할당량·진행률) | `127.0.0.1` / `6379` |
| `KRX_DAILY_QUOTA` | KRX 일일 호출 한도 (scheduler와 공유) | `6000` |
| `DOVE_WORK_DIR` | 임시 작업파일 루트 (ML 아티팩트). 비면 OS 임시폴더 하위 | (비움) |
| `KIS_APP_KEY` / `KIS_APP_SECRET` | KIS 앱키/시크릿 — 투자의견·추정실적 조회에 필요(api가 KIS를 직접 호출) | — |
| `JWT_SECRET` * | JWT 서명 키 (32자 이상) | 로컬용 기본값 |
| `JWT_ACCESS_EXPIRATION_MS` | access 토큰 만료 (ms) | `900000` (15m) |
| `JWT_REFRESH_EXPIRATION_MS` | refresh 토큰 만료 (ms) | `2592000000` (30d) |
| `INIT_ADMIN_USERNAME` | 최초 ROOT 계정 아이디 | — (선택) |
| `INIT_ADMIN_PASSWORD` | 최초 ROOT 계정 비밀번호 | — (선택) |
| `SERVER_PORT` | 서버 포트 | `8081` |

`*` 운영 배포 시 반드시 변경.

> 투자의견·추정실적(`/stocks/{ticker}/{invest-opinion,estimate}`)은 저장된 데이터가 아니라 **요청 때마다 KIS를 호출**한다(웹 종목 상세의 애널리스트 섹션에서 쓴다). 그래서 scheduler뿐 아니라 **api에도 KIS 키가 필요**하다.
> 운영 compose 예시(`docker-compose.prod.yml.example`)의 api 서비스에도 자리표시자로 들어 있다.

## 로컬 실행

```bash
# Linux / macOS — 최초 실행 (ROOT 계정 생성)
INIT_ADMIN_USERNAME=admin INIT_ADMIN_PASSWORD=<pw> ./gradlew :api:bootRun

# Linux / macOS — 이후 실행
./gradlew :api:bootRun
```

```powershell
# Windows — 최초 실행 (ROOT 계정 생성)
$env:INIT_ADMIN_USERNAME="admin"; $env:INIT_ADMIN_PASSWORD="<pw>"; .\gw.ps1 :api:bootRun

# Windows — 이후 실행
.\gw.ps1 :api:bootRun
```

인프라(MySQL) 기동은 루트의 [README.md](../../README.md)를 참고한다.

## 테스트 실행

```bash
# Linux / macOS
./gradlew :api:test
```

```powershell
# Windows
.\gw.ps1 :api:test
```
