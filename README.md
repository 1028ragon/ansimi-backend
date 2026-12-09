# 안심이 (Ansimi) — Backend

**당신의 일상에 안심을.**
출발지와 도착지만 입력하면, 가장 빠른 길이 아니라 **가장 안전한 귀갓길**을 찾아주는 서비스의 백엔드 저장소입니다.

[![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.1-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20PostGIS-18-336791?logo=postgresql&logoColor=white)](https://postgis.net/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

**Live Demo:** https://ansimi-frontend.vercel.app/

---

## 스크린샷

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/home.jpg" alt="출발지/도착지 입력 화면" /><br/><sub><b>출발지 · 도착지 입력</b></sub></td>
    <td align="center" width="25%"><img src="docs/images/route-result.jpg" alt="위험도 기반 추천 경로" /><br/><sub><b>위험도 구간별 색상 경로 추천</b></sub></td>
    <td align="center" width="25%"><img src="docs/images/nearby-facilities.jpg" alt="경로 주변 시설 안내" /><br/><sub><b>경로 주변 안전시설 안내</b></sub></td>
    <td align="center" width="25%"><img src="docs/images/navigation.jpg" alt="귀가 안내(실시간 내비게이션)" /><br/><sub><b>귀가 안내(실시간 내비게이션)</b></sub></td>
  </tr>
</table>

## 프로젝트 소개

심야 시간 보행자 안전사고에 대한 불안은 실제 통계로도 확인되지만, 기존 내비게이션 서비스는 **최단 거리/최단 시간** 기준으로만 길을 안내합니다. 안심이는 "빠른 길"과 "안전한 길"이 다를 수 있다는 문제의식에서 출발해, CCTV·가로등 분포·유흥업소 밀집도·범죄 통계 등 공공 데이터를 바탕으로 지역을 50m 격자(risk grid)로 나눠 위험도를 계산하고, 이를 실시간 경로 추천에 반영하는 서비스입니다.

이 저장소는 전체 서비스 중 **추천 API 서버**를 담당합니다. 서비스는 세 개의 독립된 저장소로 구성됩니다.

| 저장소 | 역할 |
|---|---|
| `ansimi-frontend` | 사용자 화면 (Kakao Maps 기반 지도 UI), Vercel 배포 |
| **`ansimi-backend`(이 저장소)** | 경로 후보 조회 → 위험도 스코어링 → 추천 결정을 담당하는 API 서버 |
| `ansimi-ai` | 공공 데이터를 가공해 위험도 격자(`risk_grid.geojson`)를 산출하는 배치 파이프라인 |

## 핵심 기능

- **위험도 기반 경로 추천**: 출발지/도착지 사이 보행 경로 후보를 여러 개 생성하고, 구간별 위험도를 계산해 과도하게 돌아가지 않는 선에서 가장 안전한 경로를 추천합니다.
- **위험 구간 시각화**: 추천 경로를 GREEN / YELLOW / RED 구간으로 나눈 GeoJSON을 반환해, 프런트엔드 지도에서 위험 구간을 바로 색으로 표시할 수 있습니다.
- **서비스 권역 검증**: 출발지/도착지가 시범 서비스 권역(현재 서울 전역) 밖이면 `OUT_OF_AREA`로 명확히 거절하거나, 평가 없는 일반 경로로 대체 제공합니다.
- **응답 캐시 & 비동기 로깅**: 동일 조건 요청은 캐시로 재사용하고, 요청/추천 결과는 좌표를 약 100m 단위로 익명화해 비동기로 기록합니다.
- **운영 중 동적 설정**: 위험도 등급 기준값, 활성 모델 버전(v1/v2)을 DB 설정값으로 관리해 재배포 없이 조정할 수 있습니다.
- **일관된 오류 응답**: 모든 예외를 `{code, message}` 형식으로 통일하고, 내부 스택 트레이스는 절대 응답에 노출하지 않습니다.

## 시스템 아키텍처

```mermaid
flowchart LR
    FE["ansimi-frontend\n(Vercel, Kakao Maps)"] -->|"POST /api/routes/recommend"| BE["ansimi-backend\n(이 저장소)"]
    BE -->|"보행자 경로 후보 4종 병렬 조회"| TMAP["Tmap Pedestrian API"]
    BE -->|"경로 교차 위험도 공간 질의"| DB[("PostgreSQL + PostGIS")]
    AI["ansimi-ai\n(위험도 데이터 파이프라인)"] -->|"risk_grid.geojson 배치 적재"| DB
    BE -->|"위험도 구간 GeoJSON + 추천 결과"| FE
```

## 기술 스택

| 구분 | 기술 | 선택 이유 |
|---|---|---|
| 언어 / 프레임워크 | Java 21, Spring Boot 4.1.1 | 최신 LTS·프레임워크로 가상 스레드 등 최신 런타임 특성 활용 |
| 동시성 | WebFlux `WebClient` + Reactor | Tmap의 서로 다른 경로 옵션 4종을 병렬 호출해 응답 지연 최소화 |
| 데이터베이스 | PostgreSQL + PostGIS | 위험도 격자/경로의 교차·거리 계산을 GIST 인덱스 기반 공간 질의로 처리 |
| 스키마 관리 | Flyway | 테이블 생성을 코드로 버전 관리, `ddl-auto: validate`로 JPA 임의 변경 방지 |
| 캐시 | Caffeine | 동일 출발지/도착지/모델 버전 요청의 재계산·재호출 비용 절감 |
| API 문서 | springdoc-openapi (Swagger UI) | 프런트엔드·AI 담당자와의 API 계약을 코드와 동기화 |
| 테스트 | JUnit 5, MockWebServer, Awaitility | 외부 API(Tmap) 의존 없는 결정적 테스트, 비동기 로깅 검증 |
| 인프라 | Docker Compose, Nginx, Let's Encrypt | 단일 VM 운영, 리버스 프록시·TLS 종료·내부망 격리 |

## API

| Method | Path | 설명 |
|---|---|---|
| GET | `/api/health` | DB 연결을 포함한 헬스체크 |
| GET | `/api/service-area` | 현재 시범 서비스 권역 경계(GeoJSON) 조회 |
| POST | `/api/routes/recommend` | 출발지/도착지 기준 안전 경로 추천 |

로컬 실행 후 `http://localhost:8080/swagger-ui/index.html` 에서 전체 API 스펙을 확인할 수 있습니다.

<details>
<summary><b>요청/응답 예시 보기</b></summary>

```json
// POST /api/routes/recommend 요청
{
  "origin": { "coord": [127.0276, 37.4979], "name": "강남역 2호선" },
  "destination": { "coord": [127.0339, 37.5006], "name": "역삼역 2호선" }
}
```

```json
// 응답 (일부 생략)
{
  "modelVersion": "v1",
  "recommendedIndex": 0,
  "candidates": [
    {
      "index": 0,
      "source": "TMAP_OPTION_10",
      "distanceM": 880,
      "durationMin": 13,
      "riskScore": 42,
      "riskLevel": "YELLOW",
      "redLengthM": 0,
      "detourRatio": 1.0,
      "eligible": true,
      "segments": { "type": "FeatureCollection", "features": ["..."] },
      "navigation": { "path": ["..."], "steps": ["..."] }
    }
  ],
  "notice": "추천 경로는 참고용이며, 실제 보행 시 주변 상황을 직접 확인하세요."
}
```

**오류 응답 형식**

```json
{ "code": "OUT_OF_AREA", "message": "출발지 또는 도착지가 시범 지역 밖에 있습니다." }
```

| code | HTTP 상태 | 상황 |
|---|---|---|
| `INVALID_REQUEST` | 400 | 요청 형식이 올바르지 않음 |
| `INVALID_DISTANCE` | 400 | 출발지-도착지 거리가 허용 범위(50m~5,000m) 밖 |
| `OUT_OF_AREA` | 422 | 출발지 또는 도착지가 시범 서비스 권역 밖 |
| `ROUTE_PROVIDER_ERROR` | 502 | Tmap 경로 조회 실패 |
| `NOT_FOUND` | 404 | 정의되지 않은 경로 요청 |
| `INTERNAL_ERROR` | 500 | 처리되지 않은 서버 오류 |

</details>

## 경로 추천 알고리즘

1. **후보 생성**: Tmap `searchOption`(0/4/10/30)을 병렬 호출해 서로 다른 경로 후보를 모으고, 중복 경로는 제거합니다.
2. **후보 보강**: 유효 후보가 2개 미만이면, 출발-도착 직선 기준 좌/우로 치우친 경유지를 추가해 대안 경로를 생성합니다.
3. **위험도 스코어링**: 각 후보가 지나는 위험도 격자를 PostGIS 공간 질의로 교차 조회해, 거리 가중 평균 위험도와 RED 구간 길이를 계산합니다.
4. **추천 결정**: 최단 경로 대비 우회 비율이 1.2배를 넘지 않는 후보(`eligible`) 중 위험도가 가장 낮은 경로를 추천합니다.
5. **응답 캐싱 & 로깅**: 모델 버전·출발지·도착지 조합을 키로 캐시하고, 요청/추천 결과를 비동기로 기록합니다.

## 기술적 의사결정

프로젝트를 진행하며 마주한 문제와 선택의 근거를 정리했습니다.

**1. Tmap API 요청 한도(429) 대응**
경로 후보 4종을 매번 병렬 호출하면 초당 호출 한도를 넘기기 쉬웠습니다. 병렬 호출 중 하나라도 429를 받으면, 해당 요청 전체를 순차 호출로 재시도하도록 설계해 안정성과 응답 속도(병렬 우선) 사이의 균형을 맞췄습니다.

**2. 더 정교한 위험도 모델(LightGBM 기반 v2) 도입을 보류한 이유**
AI 파이프라인 쪽에서 머신러닝 기반 위험도 모델(v2)을 검증했지만, 적용하지 않기로 결정했습니다. 두 모델이 서로 다른 것을 예측하기 때문입니다 — v1은 "현재 안전한 정도"를 직접 추정하지만, v2는 "시설 배치로 미루어 볼 때 범죄주의구역일 가능성"을 학습한 모델이라, 공식 안전 경로로 지정된 구간을 오히려 더 위험하다고 평가하는 역전 현상이 나타났습니다. **모델 성능(정확도)이 아니라 학습 목표와 제품 목적의 불일치**가 채택 보류의 핵심 근거였고, 이 판단 과정을 문서([docs/risk_v2_adoption_review.md](docs/risk_v2_adoption_review.md))로 남겨 이후 재검토가 가능하도록 했습니다. 또한 `active_model=v2`로 전환되더라도 `risk_v2` 데이터가 없으면 자동으로 v1으로 안전하게 폴백하도록 구현해, 설정 실수가 바로 장애로 이어지지 않게 했습니다.

**3. 요청 로그와 개인정보**
서비스 품질 분석을 위해 추천 요청을 로그로 남기되, 좌표를 소수점 3자리(약 100m 단위)로 반올림해 저장하도록 해 개인의 실제 이동 경로가 식별되지 않도록 설계했습니다.

## 성능

위험도 격자가 서울 전역 규모(약 15.9만 행)로 커져도 조회 성능이 유지되는지 사전에 점검했습니다([docs/risk_grid_perf_check.md](docs/risk_grid_perf_check.md)).

| 항목 | 결과 |
|---|---|
| 위험도 격자 공간 질의 (15.9만 행, GIST 인덱스) | **3.5ms** (Seq Scan 없이 인덱스 스캔 확인) |
| `/api/routes/recommend` 평균 응답 시간 (Tmap 실호출 포함) | **374ms** (최대 1,072ms, 콜드스타트 제외 시 더 낮음) |

실데이터 20개 경로에 대한 추천 결과 검증은 [docs/test_report.md](docs/test_report.md)에 정리되어 있습니다(평균 응답 248ms, 20건 모두 서로 다른 후보 2개 이상 확보).

## 테스트 전략

```bash
./gradlew test
```

- **외부 API 격리**: Tmap 호출은 MockWebServer로 대체해, 네트워크 상태와 무관하게 결정적으로 테스트합니다.
- **비동기 검증**: 요청 로그 적재처럼 비동기로 처리되는 동작은 Awaitility로 완료를 기다린 뒤 검증합니다.
- **실데이터 회귀 검증**: 실제 위험도 데이터가 적재된 뒤에는 대표 경로 20건을 직접 호출해 후보 수, 추천 결과, 응답 시간을 수동으로 기록·비교합니다.

## 데이터베이스 설계

PostGIS 공간 인덱스를 활용해 "경로가 어떤 위험 구간을 지나는가"를 빠르게 질의할 수 있도록 설계했습니다.

| 테이블 | 역할 |
|---|---|
| `service_area` | 시범 서비스 권역 경계 (권역 밖 요청 차단용) |
| `risk_grid` | 50m 격자별 위험도(`risk_v1`/`risk_v2`)와 등급 |
| `grid_feature` | v2 모델 학습용 격자별 피처(JSONB) |
| `hazard_facility` | 유흥업소 등 위험 요인 시설 좌표 |
| `crime_zone` | 범죄 다발 구역 |
| `route_request` | 추천 요청/결과 로그 (좌표 익명화) |

전체 ERD는 [docs/erd](docs/erd)에서 확인할 수 있습니다.

## 배포 / 인프라

운영 환경은 하나의 VM 위에 `backend`(이 저장소)·`ai`·`infra`를 형제 디렉터리로 배치하고, Nginx가 리버스 프록시와 TLS(Let's Encrypt) 종료를 담당합니다. DB·AI 서비스는 포트를 열지 않아 외부에서 직접 접근할 수 없고, 프런트엔드(Vercel) 도메인만 CORS를 허용합니다. 배포 시 Docker 이미지에 버전 태그를 붙여 문제 발생 시 이전 버전으로 즉시 롤백할 수 있으며, 매일 새벽 DB를 자동 백업합니다. 전체 절차는 [docs/deploy.md](docs/deploy.md)에 정리되어 있습니다.

## 로컬 개발 환경 실행

```bash
# 1. 저장소 클론 및 환경 변수 준비
git clone https://github.com/1028ragon/ansimi-backend.git
cd ansimi-backend
cp .env.example .env   # DB_PASSWORD, TMAP_APP_KEY 등을 채워 넣는다

# 2. 로컬 DB(PostgreSQL + PostGIS) 기동
docker compose --env-file .env -f infra/docker-compose.yml up -d

# 3. 애플리케이션 실행 (Flyway가 기동 시 스키마를 생성한다)
./gradlew bootRun

# 4. 헬스체크
curl http://localhost:8080/api/health
```

| 환경 변수 | 설명 |
|---|---|
| `DB_USER` / `DB_PASSWORD` | 로컬 PostgreSQL 계정 |
| `DB_URL` | JDBC 접속 URL (기본 `jdbc:postgresql://localhost:5433/ansimi`) |
| `TMAP_APP_KEY` | [Tmap Open API](https://openapi.sk.com/) 발급 키 |
| `CORS_ALLOWED_ORIGINS` | CORS 허용 Origin |

위험도 격자(`risk_grid`) 데이터가 없으면 위험도 평가 없이 일반 도보 경로만 반환됩니다. 실데이터는 `riskimport` 배치(`application-risk-import` 프로필)로, 자매 저장소 `ansimi-ai`가 산출한 `risk_grid.geojson`을 적재해 채웁니다.

## 디렉터리 구조

```
src/main/java/com/ansimi/
├── area        # 시범 서비스 권역 경계 조회/검증
├── candidate   # Tmap 기반 경로 후보 생성 · 중복 제거 · 우회 경유지 생성
├── common      # 공통 오류 응답, 헬스체크
├── config      # DB 기반 동적 설정 (active_model, 위험도 등급 기준값 등)
├── log         # 추천 요청/결과 비동기 로깅
├── risk        # 경로 위험도 스코어링 (PostGIS 공간 질의 → GeoJSON)
├── riskimport  # ansimi-ai가 산출한 risk_grid.geojson 적재 배치
├── route       # 추천 API 컨트롤러/서비스/DTO/정책
└── tmap        # Tmap Pedestrian API 클라이언트
```

## 더 읽어보기

- [docs/deploy.md](docs/deploy.md) — 운영 배포 가이드
- [docs/test_report.md](docs/test_report.md) — 실데이터 기반 경로 추천 검증 리포트
- [docs/risk_grid_perf_check.md](docs/risk_grid_perf_check.md) — 위험도 격자 조회 성능 점검
- [docs/risk_v2_adoption_review.md](docs/risk_v2_adoption_review.md) — risk v2(LightGBM) 도입 검토
- [docs/erd](docs/erd) — ERD 정의
