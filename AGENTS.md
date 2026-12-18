# dove-lab 개발 규칙 (진입점)

개인용 주식 데이터·전략 플랫폼. **헥사고날 멀티모듈 Spring Boot(api·scheduler) + Next.js 웹**,
**저사양 공유 서버** 위에서 돌아간다. 이 두 가지가 거의 모든 설계 결정의 이유다.

## 항상 지키는 것 (요약)

1. **TDD Red → Green → Refactor.** 결함 수정도 실패 테스트부터. 구조적 변경과 행위적 변경을 섞지 않는다(Tidy First).
2. **커밋은 사용자만.** Claude는 `git commit` 실행 금지 — 작업 단위 완료 시 변경 내역 요약만 보고.
3. **빌드·테스트도 사용자가 직접 실행.** Claude는 필요 시 명령을 제안만 한다.
   Windows는 `.\gw.ps1 <task>`(예: `.\gw.ps1 :api:test`). JDK는 21(Corretto 21.0.7로 검증) — `JAVA_HOME`은 각자 환경 경로로 둔다.
4. **자원 예산 안에서 설계한다** — DB 100GB·앱 힙 합계 약 1.8GB(api 700m + scheduler 1100m)·버퍼풀 1.5GB. 풀스캔 의존 기능 금지.
5. **native SQL / JPQL 문자열 금지.** Spring Data JPA 메서드 또는 QueryDSL만.
6. **단순함 우선.** 개인용 도구에 엔터프라이즈급 장치를 넣지 않는다. 최소 장치부터.

## 규칙 문서 지도

작업 성격에 맞는 문서를 **열어서 읽고** 따른다. 이 진입점은 요약일 뿐, 세부는 아래에 있다.

| 문서 | 언제 읽나 |
|---|---|
| [docs/architecture.md](docs/architecture.md) | 새 기능을 어느 모듈에 둘지, 계층 경계(app↔domain↔infra)를 넘을 때 |
| [docs/testing.md](docs/testing.md) | 테스트를 쓸 때 — 패키지 미러링·`@Nested` 구조·strict Mockito·`@WithApiUser` 인증 |
| [docs/code-style.md](docs/code-style.md) | 클래스·메서드를 쓸 때 — Javadoc, 중첩 타입 금지, 서비스의 DTO 변환 금지 |
| [docs/persistence.md](docs/persistence.md) | 쿼리·엔티티·인덱스를 건드리거나 스키마를 바꿀 때(`init.sql`) |
| [docs/resource-budget.md](docs/resource-budget.md) | **대량 테이블·대량 스캔·새 배치를 설계할 때 (필수)** |
| [docs/concurrency-and-jobs.md](docs/concurrency-and-jobs.md) | 병렬 실행·외부 API 호출·스케줄러 잡·수집/지표 커서를 다룰 때 |
| [docs/capability.md](docs/capability.md) | 권한을 추가·게이트할 때(백엔드=capability, 프론트=메뉴 표시) |
| [docs/error-handling.md](docs/error-handling.md) | API 에러 응답을 추가·변경할 때 |
| [docs/frontend.md](docs/frontend.md) | 웹(Next.js)을 건드릴 때 — 디렉터리 구조·Tailwind·JWT·UI 가시성 |
| [docs/ml-serving.md](docs/ml-serving.md) | 모델 등록·채점·score.py를 건드릴 때 — **런타임 버전 핀 계약 필수** |
| [docs/price-data.md](docs/price-data.md) | 주가를 수집·저장·조회할 때 — RAW/ADJUSTED, 거래소 5종, 수정주가 감지와 커서 rewind |
| [docs/portfolio-accounting.md](docs/portfolio-accounting.md) | 포트폴리오 금액·수익률을 다룰 때 — 거래 fold, 이동평균 원가, 통화 환산 시점 |
| [docs/valuation.md](docs/valuation.md) | 재무·시총·PER/PBR을 다룰 때 — PIT 규칙, TTM 조립, 이상치는 쓰는 쪽 책임 |
| [docs/screening.md](docs/screening.md) | 검색 조건·파이프라인을 다룰 때 — FILTER/RANK 순서, 기준일 규칙 |

## 문서를 현행으로 유지하기

이 문서들은 코드와 어긋나는 순간 쓸모가 없어진다. 그래서 두 가지만 지킨다.

- **코드를 바꿨으면 그 코드를 설명하는 문서도 같은 작업에서 고친다.** 상수·기본값·테이블명·클래스명·경로가 문서에 적혀 있으면 특히 그렇다.
- **문서와 코드가 다르면 임의로 맞추지 말고 먼저 알린다.** 어느 쪽이 맞는지는 코드만 봐서는 모른다 — 문서가 의도이고 코드가 버그일 수도 있다. 어느 쪽을 고칠지 정한 뒤에 고친다.

규칙이 두 곳에 적히지 않게 한다. 같은 내용이 필요하면 복사하지 말고 정본 문서를 링크한다.

## 모듈 한눈에

```
application/   api(REST) · scheduler(@Scheduled 배치)        ← Driver adapter
domain/        aggregate 단위 모듈(entity+repo+QueryDSL+CQRS service)
infrastructure/ krx · kis · dart · frankfurter               ← Driven adapter
library/       jpa · logging · api-quota · concurrent · datetime · job-status · workspace
web/           Next.js(App Router) — 소스는 web/src, 구조는 docs/frontend.md
```

도메인 모듈 목록과 각 모듈이 소유한 aggregate는 [docs/architecture.md](docs/architecture.md) 참고.
외부 API의 응답 정책·할당량·에러 처리는 각 어댑터 README에 있다 — [krx](infrastructure/krx/README.md) · [kis](infrastructure/kis/README.md) · [dart](infrastructure/dart/README.md).
