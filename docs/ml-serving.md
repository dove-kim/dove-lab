# ML 모델 서빙

학습은 다른 저장소에서 하고, 여기서는 **등록된 아티팩트를 실행해 점수를 남기는 것**만 한다.
지표 wide 테이블·커서 규칙은 [concurrency-and-jobs.md](concurrency-and-jobs.md) 참고.

## 런타임 버전 계약 (가장 중요)

모델은 pickle로 저장된다. **pickle은 만든 쪽과 읽는 쪽의 라이브러리 버전이 다르면 깨진다.** 그래서 버전을 고정한다.

- 단일 원천은 [scripts/scoring/requirements.txt](../scripts/scoring/requirements.txt) 하나다. 현재 핀: `numpy==2.5.0`, `scikit-learn==1.9.0`, `lightgbm==4.6.0`, `pandas==2.3.3`, `joblib==1.5.3`.
- **api와 scheduler Dockerfile이 같은 파일을 복사해 설치한다.** 두 이미지가 다른 버전으로 빌드되면 한쪽에서만 로드되는 드리프트가 생긴다.
- Python은 `python3.13` 고정(`MODEL_SCORER_PYTHON`). numpy 2.5가 3.12+를 요구한다.
- **모델을 학습한 쪽의 버전과도 일치해야 한다.** 학습 환경 버전을 올리면 이 파일도 같이 올리고 두 이미지를 다시 빌드한다.

> 무핀 설치(`pip install numpy`)는 금지다. 과거에 무핀 때문에 두 이미지의 numpy가 갈려, 채점이 **조용히 0행**(커서는 전진, 에러 없음)으로 끝난 적이 있다.

## 호출 방식 — 프로세스 + stdin/stdout JSON

서버(Java)가 `ProcessBuilder`로 `<python> score.py`를 띄우고 JSON을 주고받는다. 서버 안에 Python을 품지 않는다.

- 입력: `{model_id, model_path, rows:[{ticker, trade_date, features:{...}}]}`
- 출력: `{status:"ok", scores:[{ticker, trade_date, score}]}`
- **서버가 저장값을 그대로 넘기고, 스코어러는 파생을 하지 않는다.** 피처 계산은 전부 `STOCK_FEATURE_DAILY`/`STOCK_RANK_DAILY` 쪽 책임이다. 결측은 NaN 그대로 넘어간다(LightGBM 네이티브 처리).
- 설정: `model.scorer.python` · `model.scorer.script` · `model.scorer.timeout-seconds`(기본 120).

### 종료 코드가 곧 서버의 처리 분기

| 코드 | 뜻 | 서버의 대응 |
|---|---|---|
| 1 | `MODEL_LOAD_FAILED` | 시스템 이벤트 기록, **커서 미전진** |
| 2 | `FEATURE_MISMATCH` | 해당 모델을 **INACTIVE로 강제 전환** |
| 3 | `PREDICT_ERROR` | 시스템 이벤트 기록, **커서 미전진** |

실패해도 커서가 전진하지 않는다는 게 핵심이다 — 다음 배치가 같은 날짜를 다시 시도한다.

## 등록 → 활성화 → 채점

1. **등록**(`ModelRegistrationService`): 아티팩트 + `meta.json`을 받아 **INACTIVE**로 저장한다. 검증은 셋 — ① meta 스키마(name·version·outputType·featureHash·features) ② 전 피처가 피처 레지스트리로 해석되는가 ③ `feature_hash` 재계산 일치. 하나라도 어긋나면 `InvalidModelMetaException`. 채점 대상이 비면 `{KOSPI, KOSDAQ}` · `ADJUSTED`로 둔다.
2. **활성화**(`ModelLifecycleService`): **드라이런을 통과해야 ACTIVE가 된다.** DB에서 진입존 표본 행을 뽑아 실제로 채점기를 돌려 피처 이름 일치와 출력 유효성을 확인한다. 표본이 없거나 채점기 실행이 실패하면 활성화를 막는다 — 틀린 모델이 조용히 활성화되지 않게 하는 장치다.
3. **채점**(`ModelScoreSweepService`): ACTIVE 모델별로 진입존 행을 채점해 `STOCK_MODEL_SCORE`에 저장한다. 저장과 커서 전진은 **거래일 단위로 묶여 CAS**로 진행된다(`ScoreDateCommitService`) — 계산 시점 커서와 다르면 롤백한다.
4. **건강 상태**(`ModelHealthService`): 마지막 채점 성공·실패를 **채점 트랜잭션과 독립적으로** 기록한다. 롤백돼도 실패 사실은 남는다.

운영 조작은 전부 ROOT의 `/admin/ops/models` — 등록·활성/비활성·커서 리셋·점수 삭제.

## 점수 노출

`MODEL_SCORE` capability가 있어야 점수를 본다. 거기에 더해 **모델 단위 접근**(`MEMBER_MODEL_GRANT`)을 따로 부여한다. 모델 아티팩트와 계산식은 어떤 경우에도 API로 내보내지 않는다. 자세한 권한 규칙은 [capability.md](capability.md).
