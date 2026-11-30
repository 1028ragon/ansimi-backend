# ansimi-ai v2(LightGBM) 결과를 risk_v2에 반영할지 결정 (이슈 #28)

## 배경

- v1: `ansimi-ai`의 규칙 기반 `safety_score`를 `RiskGridImportService`가
  `risk_v1 = 100 - safety_score`로 뒤집어 적재한다(이슈 #23).
- v2: `ansimi-ai`에 LightGBM 기반 `lgbm_predicted_crime_grade`가 구현되어 있지만,
  `risk_v2`/`level_v2`는 아직 전부 NULL이다(`V1__init.sql`). `ansimi-ai` README에도
  "비교·참고용, feature importance를 액면 그대로 믿지 말 것"이라고 명시돼 있다.
- 개발 명세 7장 HITL: "v2 채택 여부는 AI 담당의 모델 평가 결과로 결정".

## 테스트 제약 사항 (중요)

v2(LightGBM)는 safemap.go.kr WMS의 `crime_hotspot_grade`를 정답(y)으로 학습한다.
이 라벨은 `SAFEMAP_CRIME_WMS_KEY`가 있어야만 받아올 수 있는데, 이 검토를 진행한
백엔드 로컬 환경에는 이 키와 `ansimi-ai`의 `.env`/`data_raw/`가 없어서 파이프라인을
직접 재실행해 재현할 수 없었다(`crime_labels.py`는 키가 없으면 조용히 건너뛰고,
`lightgbm_scoring.py`는 라벨 컬럼이 없으면 학습 자체가 불가능하다).

그래서 아래 비교표는 **직접 재현한 수치가 아니라**, `ansimi-ai` 저장소에서 AI 담당자가
실데이터로 실행하고 PR에 남긴 검증 결과를 인용한 것이다(출처는 문서 맨 아래 참고).
두 PR 모두 같은 데이터 규모(159,264개 격자)를 사용해서 같은 모집단 기준으로 비교할 수
있었다.

## 비교 기준

**공식 안심귀갓길 일치도**: 공식 안심귀갓길(`on_safe_route=1`, 실제로 안전하다고
지정된 구간)을 각 모델이 더 안전한 쪽으로 평가하는지 확인한다. 백엔드가 쓰려는 목적
("더 안전한 경로 추천")에 가장 가까운 practical ground truth라서 택했다.

## 비교표

| 항목 | v1 — `safety_score` (규칙 기반) | v2 — `lgbm_predicted_crime_grade` (LightGBM) |
|---|---|---|
| 점수 의미 | 0~100, 높을수록 **안전** | 0~10, 높을수록 **범죄주의구간(WMS 대리 라벨) 가능성** |
| 학습 방식 | 사람이 정한 가중치 합(비지도, 재학습 불필요) | `crime_hotspot_grade` 대리 라벨 지도학습 회귀 |
| 데이터 규모 | 159,264개 격자 | 159,264개 격자 (라벨 보유 68,425 / 라벨 없음(0등급) 90,839) |
| 자체 held-out 성능 | - (규칙 기반이라 held-out 개념 없음) | MAE 1.46 (20% held-out, 0~10 스케일) |
| 공식 안심귀갓길(`on_safe_route=1`) 평균 | **59.99** | **6.18** (등급) |
| 그 외 구간 평균 | 15.89 | 1.80 (등급) |
| 안심귀갓길 vs 그 외 차이 | +44.1점 | +4.38등급 |
| 공식 안심귀갓길 일치도 | ✅ 안전하다고 지정된 곳이 더 높은 안전 점수 — 의도대로 동작 | ❌ 안전하다고 지정된 곳이 오히려 더 높은 "범죄주의구간" 등급 — 반대 방향 |
| feature 신뢰도 | 사용하는 11종 feature 전부 실데이터/수집 대상 | 상위 중요도 feature 중 `low_night_population_risk`, `crime_rate_risk`가 아직 **mock** — 중요도 해석이 왜곡될 수 있음(`ansimi-ai` README) |
| `risk_v1`/`risk_v2` 스케일 호환 | - (기준 스케일) | ❌ 불가 — `level_red_min=92`/`level_yellow_min=75`는 0~100 스케일 기준인데 LightGBM 출력은 0~10. 그대로 `risk_v2`에 넣으면 모든 경로가 GREEN으로 집계된다(`RiskScoringService.resolveRiskLevel`) |

※ v2 쪽 수치(6.18 / 1.80)는 모델의 예측값이 아니라 학습에 쓴 실제 라벨
(`crime_hotspot_grade`) 평균이다. held-out MAE가 1.46이라 예측값도 비슷한 패턴을
보일 것으로 추정된다.

## 왜 v2가 반대 방향으로 나오는가

`ansimi-ai` README에 원인이 이미 명시되어 있다: 지자체가 원래 위험했던 곳에
CCTV·보안등을 설치해 안심귀갓길로 지정하는 경우가 많아서, "시설이 많음 = 과거에
위험했던 곳"이라는 상관관계가 생긴다. v2는 "현재 시설 배치를 봤을 때 범죄주의구간일
가능성"을 학습한 것이라, "지금 얼마나 안전한가"를 묻는 질문에는 반대 답을 낸다.
버그가 아니라 학습 타깃(`crime_hotspot_grade`)과 백엔드가 원하는 타깃(현재 안전도)
자체가 다르기 때문이다.

## 완료 조건별 확인

- [x] `ansimi-ai` v2 산출물의 현재 신뢰도 재확인 — mock feature(`low_night_population_risk`,
  `crime_rate_risk`)가 feature importance 상위권이고, 공식 안심귀갓길 일치도가 역전되는
  것을 확인. 신뢰도 낮음.
- [x] `active_model=v2` 전환 기준(개발 명세 7장) 재확인 — `RiskScoringService.resolveUseV2()`가
  `risk_v2`가 NULL이면 자동으로 v1 폴백 + 경고 로그를 남기도록 이미 안전하게 구현되어
  있어 코드 변경은 필요 없다. 다만 `risk_v2`에 값이 "있기만" 하면 그대로 쓰므로, 스케일이
  안 맞는 값을 잘못 적재하는 실수는 막아주지 않는다.
- [ ] 반영 여부·시점 결정 — 아래 결론 참고, AI 담당자와 최종 공동 판단 필요
- [ ] 반영하기로 하면 후속 구현 이슈 생성 — 이번엔 보류 결론이라 해당 없음(아래
  "다음에 필요한 것" 참고)

## 결론 (권장): 왜 v2 대신 v1을 계속 쓰는가

**지금은 `risk_v2`에 그대로 반영하지 않는다(보류) → 결과적으로 지금처럼 v1만 계속
쓴다.**

이 결정은 "v1이 v2보다 정확도가 더 높아서"가 아니다. 둘은 애초에 다른 걸 예측하는
모델이라 같은 축에서 정확도만으로 비교할 수 없다(v1=지금의 안전도, v2=시설 배치를
봤을 때 범죄주의구간일 가능성). v1을 쓰는 이유는 다음과 같다:
1. 공식 안심귀갓길 일치도 기준으로 v1은 의도대로 동작하지만(+44.1점, 안전 방향),
   v2는 반대 방향(+4.38등급, 위험 방향)이다. 지금 그대로 "안전도"로 쓰면 안심귀갓길
   구간을 더 위험하다고 안내하는 셈이라 제품 목적에 맞지 않는다.
2. `low_night_population_risk`/`crime_rate_risk`가 아직 mock이라 v2 성능 자체를 액면
   그대로 믿기 어렵다(`ansimi-ai` README에도 명시).
3. 스케일이 달라(0~10 vs 0~100) 그대로 `risk_v2`에 넣으면 등급 임계값
   (`level_red_min=92`/`level_yellow_min=75`)이 전부 무력화된다 — 반영하려면
   재스케일링/재매핑 설계가 선행돼야 한다.

## 다음에 필요한 것 (반영을 다시 검토하려면)

- `low_night_population_risk`/`crime_rate_risk` 실데이터 확보 후 v2 재학습·재검증
- "현재 안전도"에 맞는 타깃으로 재설계(예: `crime_hotspot_grade` 대신 안심귀갓길
  포함 여부 등 안전 방향 라벨로 학습, 또는 v1과 블렌딩)
- 0~10 → 0~100 스케일 변환 및 `level_v2` 산출 로직(이슈 #23 `RiskGridImportService`
  패턴 참고) 설계
- 그 전까지는 이슈 코멘트/본 문서로 보류 결정을 기록하고, AI 담당자 확인 후 재논의

---

**출처**: 위 v1/v2 수치는 직접 재현한 것이 아니라 `ansimi-ai` 저장소 PR #2
("[Feat/#1] v1 규칙 가중치 안전도 스코어링 구현"), PR #6("[Feat/#5] v2 LightGBM
범죄주의구간 대리 라벨 스코어링")의 "검증 결과" 섹션에 AI 담당자가 기록한 값을
인용했다. `SAFEMAP_CRIME_WMS_KEY`가 확보되면 직접 재현해 이 문서를 갱신할 수 있다.
