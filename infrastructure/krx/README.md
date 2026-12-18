# infrastructure/krx

KRX(한국거래소) Open API 어댑터 모듈.

베이스 URL: `https://data-dbg.krx.co.kr/svc/apis`  
인증: 요청 헤더 `AUTH_KEY: {키값}`

> **사용 범위**: **종목 목록 조회**(`StockSyncService`)와 **일별시세**(`KrxShareCountAdapter` 상장주식수, `KrxTradingDayAdapter` 거래일 판단)에 사용된다. 종목 주가 이력은 KIS(infrastructure/kis) 어댑터가 담당한다.
> 거래일 판단 경로는 둘이다 — 종목 동기화·수집은 `TradingDayPort` 구현인 `KrxTradingDayAdapter`(종목 응답 유무로 역추론), 일일 파이프라인은 KIS 국내휴장일조회(`KisTradingDayAdapter`)를 쓴다.

---

## 엔드포인트

| 용도 | KOSPI | KOSDAQ | KONEX |
|------|-------|--------|-------|
| 종목 목록 | `/sto/stk_isu_base_info` | `/sto/ksq_isu_base_info` | `/sto/knx_isu_base_info` |
| 일별시세 (상장주식수·거래일) | `/sto/stk_bydd_trd` | `/sto/ksq_bydd_trd` | `/sto/knx_bydd_trd` |

공통 파라미터: `basDd=yyyyMMdd` (기준일)
인증키는 `krx.api.auth-key`(`KRX_API_AUTH_KEY`).

---

## 율제한·할당량

`KrxApiQuotaService.tryAcquire()`가 호출 전에 **초당 제한 → 일일 한도** 순으로 확인한다.

- **초당**: `krx.api.per-second` = **15**. KIS와 같은 Redis 분산 limiter(`RedissonRateLimiter`, 키 `krx:rate`)라 api·scheduler가 한도를 합산해 공유하며, `1000/N` ms당 1건으로 균등 분산한다.
- **일일**: `krx.api.daily-quota`(`KRX_DAILY_QUOTA`) = **6000**. Redis 카운터 하나를 종목 동기화·상장주식수·거래일 조회가 공유한다.
- 서버가 한도 초과를 알리면 `markRemoteRateLimited()`로 로컬 카운터를 한도까지 채워 그날 남은 호출을 멈춘다.

### 에러 처리

| 상황 | 예외 | 어댑터 처리 |
|---|---|---|
| 일일 한도 소진 | `KrxDailyQuotaExceededException` | 로컬 카운터 소진 처리 + 시스템 이벤트 기록 후 **빈 결과** |
| rate 슬롯 타임아웃·인터럽트 | `KrxRemoteRateLimitException` | 위와 같음 |
| HTTP 403 (과도한 요청 일시 차단) | `KrxAccessBlockedException` | **전파** — 빈 응답과 구분해야 하므로 삼키지 않는다 |
| HTTP 401 (인증 오류) | `FeignException.Unauthorized` | 시스템 이벤트 기록 후 빈 결과 |
| 그 외 Feign 오류 | `FeignException` | 경고 로그 후 빈 결과 |

> 403을 전파하는 이유: 빈 결과로 삼키면 "그날 상장 종목이 없다"로 읽혀 수집이 조용히 비어버린다.

---

## API 응답 정책 (실측)

### 종목 조회

| 조회 날짜 | 응답 |
|----------|------|
| 과거 영업일 | 데이터 반환 |
| 과거 주말·공휴일 | **데이터 반환** (직전 영업일 종목 목록 그대로 반환) |
| 당일 (미확정) | 빈 배열 `{"OutBlock_1":[]}` |

### 요약

- 날짜를 기준으로 "그 날 기준의 상장 종목 목록"을 반환하며, 비영업일에는 직전 영업일 목록을 그대로 돌려준다.
- **당일 날짜는 빈 배열을 반환한다.**

---

## T+1 데이터 제공 정책

D일 데이터는 **D+1일 약 08:00 KST 이후**에 제공된다.

```
D일 거래 마감 → D+1 08:00~ KRX 업로드 → 조회 가능
```

- 연휴 직후에는 연휴 전 마지막 영업일 데이터가 연휴 종료 다음 날 08:00에 제공된다.
- StockSyncJob(08:05 KST)은 **당일 종목 스냅샷**을 받아 최신 상태로 upsert한다(최근 거래일 목록이 곧 현재 상장 종목 전체). 과거 누락분은 백필 API로 보정한다.
