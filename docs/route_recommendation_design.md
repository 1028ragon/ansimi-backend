  # 경로 추천 방식: 최단경로가 아니라 "제한된 우회 내 최소 위험도"

## 한 줄 요약

**아니다.** 이 서비스는 최단경로만 추천하지 않는다. 출발지~도착지 보행 경로 후보를
여러 개 만든 뒤, **최단 거리 대비 일정 비율(`detour_limit`, 기본 1.2배) 이내로
돌아가는 후보들 중에서 위험도가 가장 낮은 경로**를 추천한다(`RecommendPolicy.java`).
화면에 표시되는 빨강/노랑/초록(RED/YELLOW/GREEN)은 이 추천 로직과는 **독립적으로**,
경로 구간별 위험도 점수를 등급 기준값과 비교해 정해진다(`RiskScoringService.java`).
즉 추천되지 않은 후보 경로에도 색상이 매겨지고, 추천된 경로 역시 리스크 점수만
GREEN/YELLOW/RED 셋 중 하나로 라벨링될 뿐, 색상 자체가 추천 여부를 결정하지는
않는다.

## 왜 이 질문이 나왔는가

일반적인 길찾기(Tmap, 카카오맵 등)는 최단 거리·최단 시간 기준으로만 경로를
고른다. 안심이는 "빠른 길과 안전한 길이 다를 수 있다"는 문제의식에서 출발한
서비스이므로(README.md), 추천 로직이 실제로 안전 쪽에 가중치를 주고 있는지,
아니면 이름만 "안심 경로"이고 실제로는 최단경로를 그대로 추천하는지를 코드로
검증할 필요가 있었다.

## 전체 흐름

```
1. 후보 생성 (RouteCandidateService)
   Tmap searchOption 0/4/10/30 병렬 호출 → 중복 제거
   → 유효 후보가 2개 미만이면 좌/우 우회 경유지로 후보 보강

2. 위험도 스코어링 (RiskScoringService) — 후보마다 독립적으로 계산
   경로가 지나는 위험도 격자를 PostGIS로 교차 조회
   → riskScore(거리 가중평균, 0~100) + riskLevel(GREEN/YELLOW/RED) + redLengthM

3. 추천 결정 (RecommendPolicy) — 후보들 중 "하나"를 고르는 단계
   ① 최단 거리(shortest) 계산
   ② 각 후보의 detourRatio = 후보 거리 / shortest
   ③ detourRatio ≤ detour_limit(기본 1.2) 인 후보만 eligible = true
   ④ eligible 후보 중 riskScore가 가장 낮은 값(bestRiskScore) 확인
   ⑤ bestRiskScore와 차이가 2점 미만인 eligible 후보들 중
      거리가 가장 짧은 것을 recommendedIndex로 선택
```

핵심은 3단계다. **"최단경로"는 2단계(위험도 계산)와 무관하게 거리만으로 정해지는
값이고, "추천 경로"는 3단계에서 위험도를 반영해 최단경로와 달라질 수 있다.**

## 코드 근거

`RecommendPolicy.recommend()` (`src/main/java/com/ansimi/route/RecommendPolicy.java:22-45`):

```java
double detourLimit = appConfigService.getDouble("detour_limit");
int shortest = candidates.stream().mapToInt(ScoredCandidate::distanceM).min().orElseThrow();

List<Double> detourRatios = candidates.stream()
        .map(c -> (double) c.distanceM() / shortest)
        .toList();
List<Boolean> eligible = detourRatios.stream()
        .map(ratio -> ratio <= detourLimit)
        .toList();

int bestRiskScore = eligibleIndices.stream()
        .mapToInt(i -> candidates.get(i).riskScore())
        .min().orElseThrow();

int recommendedIndex = eligibleIndices.stream()
        .filter(i -> candidates.get(i).riskScore() - bestRiskScore < RISK_TIE_THRESHOLD)
        .min(Comparator.comparingInt(i -> candidates.get(i).distanceM()))
        .orElseThrow();
```

클래스 선언 바로 위 주석에도 의도가 명시되어 있다: `// 가장 덜 위험한 경로를
추천한다 (개발 명세 6.2장).`

색상(RED/YELLOW/GREEN)은 별도 서비스에서 계산된다
(`src/main/java/com/ansimi/risk/RiskScoringService.java:62-70`):

```java
private String resolveRiskLevel(int riskScore) {
    if (riskScore >= appConfigService.getDouble("level_red_min")) {
        return RED_LEVEL;
    }
    if (riskScore >= appConfigService.getDouble("level_yellow_min")) {
        return "YELLOW";
    }
    return "GREEN";
}
```

이 메서드는 `RecommendPolicy`를 전혀 참조하지 않는다. `RouteService.buildResponse()`가
모든 후보 각각에 대해 `riskScoringService.score(...)`를 먼저 호출해 riskScore·
riskLevel을 매긴 뒤(`RouteService.java:92-99`), 그 결과를 `RecommendPolicy`에 넘겨
추천 인덱스 하나만 추가로 결정한다. 즉 **"색이 정해지는 것"과 "추천되는 것"은
서로 다른 책임을 가진 별개의 단계**이고, 응답(`RecommendResponse`)에는 추천되지
않은 후보의 riskLevel도 그대로 포함된다(API 응답 예시, README.md:94-113).

## 설정값 (DB `app_config`, 재배포 없이 조정 가능)

| 키 | 역할 | 현재 값 |
|---|---|---|
| `detour_limit` | 최단 거리 대비 허용 우회 비율 상한 | 1.2 (`V1__init.sql:69`) |
| `level_yellow_min` / `level_red_min` | riskScore(0~100) → YELLOW/RED 전환 임계값 | 75 / 92 (실데이터 재조정값, `db/seed/real_level_thresholds.sql`) |

`RISK_TIE_THRESHOLD = 2`는 코드 상수(`RecommendPolicy.java:18`)로, 위험도 차이가
2점 미만이면 "실질적으로 안전도가 같다"고 보고 그중 더 짧은 경로를 우선한다.

## 구체적인 예시로 확인

`RecommendPolicyTest.java`(개발 명세 6.3장 명시 테스트 5종)와 실데이터 검증
(`docs/test_report.md`)에 기록된 실제 동작 사례:

| 상황 | 결과 | 의미 |
|---|---|---|
| 최단(1000m, risk 30) vs 다른 후보(1200m, risk 50) | 최단 경로 추천 | 최단 경로가 이미 가장 안전하면 당연히 그대로 추천 |
| 최단(1000m, risk 50) vs 우회(1150m=1.15배, risk 30) | **우회 경로 추천** | 1.2배 이내로만 돌아가면, 덜 위험한 쪽을 최단경로보다 우선 — "조금 돌아가도 안심 경로" 사례 |
| 최단(1000m, risk 50) vs 우회(1300m=1.3배, risk 20) | 최단 경로 추천 (우회 후보는 `eligible=false`) | 위험도가 훨씬 낮아도 우회가 1.2배를 넘으면 후보에서 제외 — "무한정 돌아가서라도 안전하게"는 아님 |
| 짧은 쪽(1000m, risk 52) vs 긴 쪽(1100m, risk 51) | 짧은 쪽 추천 | 위험도 차이가 2점 미만(1점)이면 거리로 타이브레이크 |
| 실데이터 20건 중 2건(#5, #7, `docs/test_report.md`) | 최단 후보 자체가 detour>1.2인데도 추천은 eligible 중 최저위험 후보 | 실제 Tmap 응답에서도 같은 규칙이 그대로 적용됨을 확인 |

20건 중 추천 규칙 위반 0건(`docs/test_report.md` 완료 조건 체크) — 모든 추천
후보는 `eligible=true`이고, 위험도가 최저 eligible 후보와 2점 미만 차이 안에서만
선택됐다.

## 경로 산출 근거 자료 (단계별 증빙)

이 절은 "경로가 왜 이렇게 뽑히는가"를 **코드·SQL·테스트·실측 데이터**로 하나씩
대조할 수 있게 정리한 것이다. 각 항목은 `근거 유형`을 함께 표기한다.

- **코드**: 저장소 안의 실행 코드(동작 그 자체)
- **테스트**: 자동화 테스트로 검증되는 동작
- **실측**: 실제 Tmap 응답·실데이터로 측정한 결과(`docs/test_report.md`)
- **명세**: 개발 명세 문서(저장소 밖)에서 정한 값 — 저장소 안에 실험적 근거는 없음

### 1. 단계별 처리 규칙과 근거

| 단계 | 규칙 | 값 | 근거 위치 | 근거 유형 |
|---|---|---|---|---|
| 후보 생성 | Tmap 보행자 경로 API를 searchOption 4종으로 병렬 호출 | `0, 4, 10, 30` | `RouteCandidateService.java:30` | 코드 |
| 후보 생성 | 429(호출 한도 초과) 시 병렬 → 순차 재호출 | status 429 | `RouteCandidateService.java:77-81` | 코드 |
| 중복 제거 | 두 경로가 10m 버퍼 기준 **양방향 모두 90% 이상** 겹치면 같은 경로로 보고 긴 쪽 제거 | `OVERLAP_THRESHOLD = 0.9`, 버퍼 10m | `CandidateDeduplicator.java:21,24-30,45-48` | 코드 / 명세 5장 |
| 중복 제거 | 거리 차이가 15% 이상이면 겹침 계산 없이 다른 경로로 간주 | `DISTANCE_DIFF_SKIP_THRESHOLD = 0.15` | `CandidateDeduplicator.java:22,42` | 코드 |
| 후보 보강 | 중복 제거 후 후보 < 2개면 출발·도착 중점에서 **수직 방향 좌/우 150m** 경유지로 Tmap 재호출 | `MIN_CANDIDATES = 2`, `DETOUR_DISTANCE_M = 150` | `RouteCandidateService.java:31,46-48`, `DetourWaypointGenerator.java:10,25-41` | 코드 / 명세 5장 |
| 후보 보강 | 경유지가 서비스 지역 밖이면 해당 우회 후보는 만들지 않음 | `service_area` 포함 여부 | `RouteCandidateService.java:123-125` | 코드 |
| 위험도 계산 | 경로 LineString과 50m 격자(`risk_grid`)를 PostGIS로 교차, 격자별 교차 길이 산출(EPSG:5179, 미터 단위) | — | `RiskScoringRepository.java:20-31` | 코드 |
| 위험도 계산 | riskScore = 교차 길이 가중평균, 반올림 | 0~100 | `RiskScoringService.java:35-45` | 코드 |
| 위험도 원천 | `risk_v1 = 100 - safety_score`(ansimi-ai 규칙 기반 점수 반전) | 0~100 | `docs/risk_v2_adoption_review.md:5-6`, `V1__init.sql:16` | 코드 / 문서 |
| 우회 허용 | detourRatio = 후보 거리 / 최단 거리, **≤ 1.2**만 eligible | `detour_limit = 1.2` | `RecommendPolicy.java:23-31`, `V1__init.sql:69` | 코드 / 명세 6.2장 |
| 추천 | eligible 중 최저 riskScore와 **2점 미만** 차이인 후보 중 최단 거리 | `RISK_TIE_THRESHOLD = 2` | `RecommendPolicy.java:18,34-42` | 코드 / 명세 6.2장 |
| 색상 | riskScore ≥ 92 → RED, ≥ 75 → YELLOW, 그 외 GREEN | 75 / 92 | `RiskScoringService.java:62-70`, `db/seed/real_level_thresholds.sql` | 코드 / 실측 |

### 2. 위험도 점수 계산식

`RiskScoringService.score()`(`RiskScoringService.java:35-45`)가 계산하는 식:

```
              Σ ( 격자 i와 경로의 교차 길이(m) × risk_i )
riskScore = ─────────────────────────────────────────────   (반올림, 교차 길이 합이 0이면 0)
                     Σ ( 격자 i와 경로의 교차 길이(m) )

redLengthM = Σ ( level_i = RED 인 격자의 교차 길이(m) )
```

교차 길이는 `ST_Length(ST_Intersection(rg.geom, r.g))`로 구하며, 경로를
EPSG:5179(미터 단위 투영 좌표계)로 변환한 뒤 계산하므로 단위가 미터다
(`RiskScoringRepository.java:22,26`).

**계산 예시** (가상의 3개 격자를 지나는 300m 경로):

| 격자 | 교차 길이(m) | risk | 길이 × risk |
|---|---|---|---|
| A | 100 | 70 | 7,000 |
| B | 150 | 80 | 12,000 |
| C | 50 | 95 | 4,750 |
| 합계 | 300 | — | 23,750 |

riskScore = 23,750 / 300 = 79.17 → **79** → 75 ≤ 79 < 92 이므로 **YELLOW**,
redLengthM = 50m(격자 C, risk 95 ≥ 92).

단순 평균((70+80+95)/3 = 81.7)이 아니라 **길이 가중**이라, 위험 격자를 짧게
스치는 경로보다 오래 걷는 경로가 더 높은 점수를 받는다.

### 3. 추천 규칙이 항상 성립하는 이유 (코드 기반 논증)

`RecommendPolicy.recommend()`의 구조에서 다음 세 가지가 **입력과 무관하게** 보장된다.

1. **추천 결과가 비지 않는다.** 최단 후보는 `distanceM / shortest = 1.0 ≤ 1.2`이므로
   항상 eligible이다(`RecommendPolicy.java:38` 주석). 따라서 `eligibleIndices`는
   최소 1개이고, `bestRiskScore`를 가진 후보 자신은 `riskScore - bestRiskScore = 0 < 2`
   필터를 통과하므로 최종 후보 집합도 최소 1개다 → `orElseThrow()`는 도달 불가.
   (단, `detour_limit`을 1.0 미만으로 설정하면 이 보장이 깨진다 — 운영 시 주의.)
2. **추천 경로는 최단 거리의 1.2배를 넘지 않는다.** 최종 선택은
   `eligibleIndices.stream()`에서만 이루어지고(`:39`), eligible은 `ratio ≤ detourLimit`
   으로만 정의된다(`:29-31`).
3. **추천 경로의 위험도는 eligible 최저 위험도 + 2점 미만이다.** `:40`의 필터 조건
   그대로다. 즉 "추천 경로보다 2점 이상 안전한 eligible 경로"는 존재할 수 없다.

결과적으로 추천 경로는 **"1.2배 이내 우회"라는 제약 아래 위험도 기준 최적해(동점
허용폭 2점)**이고, 동점 구간 안에서는 거리 기준 최적해다.

### 4. 단위 테스트 근거 (`RecommendPolicyTest.java`, 개발 명세 6.3장)

`detour_limit = 1.2`로 고정한 5개 케이스. `./gradlew test`로 재현 가능하다.

| 테스트 메서드 | 입력 (거리 m, risk) | detourRatio | eligible | 기대 recommendedIndex |
|---|---|---|---|---|
| `최단_경로가_가장_위험도도_낮으면_최단_경로를_추천한다` | (1000, 30), (1200, 50) | 1.0, 1.2 | T, T | 0 |
| `우회_1_15배_경로가_위험도_20점_낮으면_우회_경로를_추천한다` | (1000, 50), (1150, 30) | 1.0, 1.15 | T, T | **1 (우회)** |
| `우회_1_3배_경로는_eligible_false이고_최단_경로를_추천한다` | (1000, 50), (1300, 20) | 1.0, 1.3 | T, **F** | 0 |
| `두_후보_위험도_차이가_1점이면_더_짧은_경로를_추천한다` | (1000, 52), (1100, 51) | 1.0, 1.1 | T, T | 0 (동점 → 짧은 쪽) |
| `후보가_1개면_그_경로를_추천한다` | (1000, 40) | 1.0 | T | 0 |

두 번째 케이스가 "최단경로가 아닌 경로를 추천하는" 동작의 직접 증거이고, 세 번째
케이스가 "무한정 돌아가지는 않는다"는 상한의 증거다.

### 5. 실데이터 검증 근거 (`docs/test_report.md`, 이슈 #12)

강남구 좌표 20건(`docs/test_routes.json`)으로 실제 Tmap + 실제 `risk_grid`
(159,264행)를 사용해 `/api/routes/recommend`를 호출한 결과 요약:

| 지표 | 결과 | 기준 |
|---|---|---|
| 서로 다른 후보 2개 이상 | 20 / 20 | 18 / 20 이상 |
| 후보 수 분포 | 2개 11건, 3개 9건 | — |
| 1.2배 초과 후보가 존재한 요청 | 4건(#5, #7, #13, #16) | — |
| 그중 1.2배 초과 후보가 **추천된** 건수 | 0건 | 0건 |
| 추천 규칙 위반(eligible 아님 or 최저위험+2점 이상) | 0건 | 0건 |
| 평균 응답 시간 | 248.0ms (최대 1,492ms, 콜드 스타트) | 3초 이내 |
| 추천 riskLevel 분포 | GREEN 1 / YELLOW 18 / RED 1 | — |

검증 범위 한계: 시범 지역이 서울 전역으로 확대된 이후(이슈 #36)에도 위 결과는
강남구 좌표 기준이다(`docs/test_report.md:11-14`).

### 6. 색상 기준값(75 / 92)의 근거

초기값 60 / 85(`V1__init.sql:70-71`)는 dev 가짜 데이터용이었다. 실제 `risk_grid`
분포(risk_v1 평균 84, 중앙값 85.7)에 적용하니 절반 이상이 RED로 표시돼 재조정했다
(`db/seed/real_level_thresholds.sql:4-9`, `docs/test_report.md:81-90`).

| 기준값 (yellow / red) | GREEN | YELLOW | RED |
|---|---|---|---|
| 60 / 85 (초기, dev용) | 3,494 (2.2%) | 66,869 (42.0%) | 88,901 (55.8%) |
| **75 / 92 (현재, 실데이터)** | 27,471 (17.2%) | 99,645 (62.6%) | 32,148 (20.2%) |

전체 159,264개 격자 기준. **이 값은 추천 결과에 영향을 주지 않는다** — 추천은 연속값
riskScore만 사용하므로, 재조정 전후로 `recommendedDistanceM`·`detourRatio`·`riskScore`
가 완전히 동일했다(`docs/test_report.md:52-55`).

### 7. Tmap searchOption 4종의 의미

Tmap 보행자 경로 API 공식 정의 기준:

| searchOption | 의미 | 후보로 쓰는 이유 |
|---|---|---|
| 0 | 추천 | Tmap 기본 경로(일반 길찾기와 동일 기준선) |
| 4 | 추천 + 대로 우선 | 큰길 위주 — 밝고 통행이 많은 길이 섞일 가능성 |
| 10 | 최단 | 거리 기준선(detourRatio 분모 후보) |
| 30 | 최단 거리 + 계단 제외 | 최단과 다른 갈래가 나올 가능성 |

서로 다른 기준의 경로를 모아 다양한 후보를 확보하는 것이 목적이며, 실측상 20건
모두 서로 다른 후보 2개 이상을 얻었다(위 5절).

### 8. 근거가 아직 없는 부분 (명시적 한계)

아래 값은 개발 명세(저장소 밖)에서 정한 설계값으로, **저장소 안에는 그 값을 고른
실험·통계 근거가 없다.** 코드가 그 값대로 동작한다는 것만 증명된다.

| 값 | 위치 | 비고 |
|---|---|---|
| `detour_limit = 1.2` | `V1__init.sql:69` | 다른 값(1.1/1.3 등)과의 비교 실험 없음. DB 설정이라 재배포 없이 조정 가능 |
| `RISK_TIE_THRESHOLD = 2` | `RecommendPolicy.java:18` | 코드 상수 — 변경 시 재배포 필요 |
| `OVERLAP_THRESHOLD = 0.9`, 버퍼 10m | `CandidateDeduplicator.java:21,26-27` | — |
| `DETOUR_DISTANCE_M = 150` | `DetourWaypointGenerator.java:10` | 서울 위도 기준 경위도→미터 근사 환산(`:6,11-12`) |
| riskScore 자체의 타당성 | ansimi-ai `safety_score` | 백엔드는 적재된 값을 그대로 사용. 체감과 맞는지는 직접 보행 검증(HITL) 필요(`docs/test_report.md:91-92`) |

이 값들을 정량적으로 뒷받침하려면 `route_request` 로그(`candidates` JSONB에 후보별
거리·위험도 저장, `V1__init.sql:49-59`)를 모아 `detour_limit`별 추천 변경률·평균 위험도
감소폭을 비교하는 분석이 다음 단계가 될 수 있다.

## 정리

- **추천 로직**: 최단경로 기준 1.2배 이내로 "조금 돌아가는" 후보까지 허용하고,
  그 안에서 가장 안전한(또는 위험도가 거의 같다면 더 짧은) 경로를 추천한다.
  무조건 최단경로도 아니고, 무조건 최소위험도(무제한 우회)도 아닌, 둘 사이의
  명시적인 트레이드오프를 `detour_limit`이라는 단일 설정값으로 통제한다.
- **색상 표시**: 추천 여부와 무관하게, 각 후보 경로의 구간을 거리 가중평균
  위험도 점수로 계산해 GREEN/YELLOW/RED 세 등급 중 하나로 독립적으로 분류한다.
  "추천된 경로라서 초록으로 보이는" 것이 아니라, "초록이든 빨강이든 그 점수 그대로
  표시되는 경로 중 하나가 추천 규칙에 따라 추천으로 선택되는" 구조다.

## 참고 코드/문서

- `src/main/java/com/ansimi/candidate/RouteCandidateService.java` — 후보 생성(searchOption 4종, 우회 보강)
- `src/main/java/com/ansimi/candidate/CandidateDeduplicator.java` — 90% 겹침 중복 제거
- `src/main/java/com/ansimi/candidate/DetourWaypointGenerator.java` — 좌/우 150m 경유지 계산
- `src/main/java/com/ansimi/risk/RiskScoringRepository.java` — 경로×격자 PostGIS 교차 쿼리
- `src/main/java/com/ansimi/route/RecommendPolicy.java` — 추천 결정 로직
- `src/main/java/com/ansimi/risk/RiskScoringService.java` — riskScore/riskLevel 계산
- `src/main/java/com/ansimi/route/RouteService.java` — 두 단계를 조립하는 지점
- `src/test/java/com/ansimi/route/RecommendPolicyTest.java` — 개발 명세 6.3장 단위 테스트
- `docs/test_report.md` — 실데이터 20건 검증 결과
- `README.md` "경로 추천 알고리즘" 절 — 전체 흐름 요약
