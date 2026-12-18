# infrastructure/dart

DART(금융감독원 전자공시) OpenAPI 어댑터 모듈.

베이스 URL: `https://opendart.fss.or.kr/api` (`dart.base-url`)
인증: 쿼리 파라미터 `crtfc_key` (`DART_API_KEY`)

> **사용 범위**: 재무제표 수집(`StockFundamental`), 상장주식수 보조, 정기공시 폴링. 수집 결과를 쓰는 쪽은 `domain/fundamental`이다.

---

## 엔드포인트

| 용도 | 경로 | 비고 |
|---|---|---|
| 단일회사 전체 재무제표 | `/fnlttSinglAcntAll.json` | 전 계정 + 표준계정코드 |
| 주식의 총수 현황 | `/stockTotqySttus.json` | 보통주·우선주 발행/감소/유통 주식수 |
| 공시검색 | `/list.json` | 정기공시 신규·정정 감시 |
| 고유번호 매핑 | `/corpCode.xml` | ZIP 다운로드 → XML 파싱 |

공통 파라미터: `corp_code`(DART 고유번호), `bsns_year`, `reprt_code`.

**보고서 코드**(`ReportCode`): `11013`=1분기, `11012`=반기, `11014`=3분기, `11011`=사업보고서.

---

## 재무구분 — 연결 우선, 없으면 별도

`DartFinancialAdapter`는 `fs_div`를 **`CFS`(연결) → `OFS`(별도)** 순서로 시도해 **먼저 잡히는 쪽을 쓴다.**
연결재무제표가 없는 회사(단일 법인 등)를 자동으로 별도로 떨어뜨리기 위한 순서다. 어느 쪽으로 받았는지는 `FinancialStatement.fsDiv`에 남는다.

같은 계정이 중복으로 오면 **먼저 온 값을 쓴다**(`putIfAbsent`). 금액 문자열은 콤마·공백을 제거해 파싱하고, 빈 값·`-`·숫자 아님은 **null**로 둔다 — 0으로 채우지 않는다.

---

## 공시일 = 접수번호 앞 8자리

재무 데이터의 시점은 `rcept_no`(접수번호)의 앞 8자리를 날짜로 파싱해 정한다. **PIT(Point-In-Time) 밸류에이션이 이 날짜에 기댄다** — 공시 전 날짜에 그 재무를 쓰지 않기 위해서다.

공시검색 응답의 보고서명에 `정정`이 들어가면 정정 공시로 표시한다.

---

## 고유번호(corp_code) 동기화

종목코드로는 DART를 조회할 수 없고 **DART 고유번호가 필요하다.** `CorpCodeDownloader`가 `corpCode.xml`을 ZIP으로 받아 상장사 매핑만 추려낸다.

- 주 1회(일 06:00) 동기화한다 — 신규 상장 반영.
- 임시 파일은 `library/workspace`가 관리하는 작업 영역에 받고 작업 전후로 정리된다(`DOVE_WORK_DIR`).
- XML 파싱은 외부 DTD 로딩을 끈 상태로 한다.

---

## 일일 할당량

DART는 일일 호출 한도가 있다. `DartApiQuotaService`가 **Redis 카운터 하나로** 관리하고, **백필·폴링·고유번호 동기화가 그 카운터를 공유한다.**

- 기본 한도 `dart.daily-quota` = 18000 (`DART_DAILY_QUOTA`).
- 로컬 카운터 소진 → `DartRateLimitException("DART_DAILY_QUOTA_EXCEEDED")`.
- DART가 응답 `status`로 한도 초과를 알리면 `markRemoteLimited()`로 로컬 카운터를 즉시 소진 처리하고 `DartRateLimitException`을 던진다 — **원격이 먼저 막았다는 사실을 로컬에도 반영해** 그날 남은 호출을 멈춘다.

---

## 응답 처리

- `status`가 정상이 아니거나 목록이 비면 **데이터 없음으로 보고 조용히 넘어간다**(예외 아님). DART는 해당 보고서가 없는 회사·연도에도 정상 응답을 준다.
- 한도 초과만 예외로 끌어올린다.

| 상황 | 결과 |
|---|---|
| HTTP 4xx/5xx | `FeignException` |
| 한도 초과 `status` | `DartRateLimitException` |
| 로컬 카운터 소진 | `DartRateLimitException` |
| 데이터 없음 | 빈 결과 |
