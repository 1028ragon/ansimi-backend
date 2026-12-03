# 안심이 (Ansimi)

**당신의 일상에 안심을.**
늦은 밤 혼자 걷는 귀갓길, 그냥 가장 빠른 길이 아니라 **조금 더 안전한 길**로 안내해주는 서비스입니다.

**지금 바로 써보기:** https://ansimi-frontend.vercel.app/

---

## 안심이는 이런 서비스예요

밤에 집에 갈 때, 어두운 골목이나 인적 드문 길이 괜히 불안했던 적 있으신가요?

안심이에 출발지와 도착지만 입력하면

- 걸어갈 수 있는 몇 가지 길을 찾아보고
- 그중에서 **상대적으로 더 안전한 길**을 추천해주고
- 지도 위에 어느 구간이 안전하고(초록) 어느 구간이 위험한지(노랑/빨강) 색으로 보여주고
- 가는 길 주변에 편의점·병원·약국처럼 도움을 받을 수 있는 곳도 함께 알려주고
- 실제로 걷기 시작하면 다음 안내를 실시간으로 이어서 알려줍니다.

안전 등급은 감으로 매긴 게 아니라, CCTV·가로등 분포, 유흥업소 밀집도, 실제 범죄 통계 같은 공공 데이터를 바탕으로 계산한 값이에요. 아직 데이터가 충분하지 않은 지역은 "위험도 평가 정보 없음"이라고 솔직하게 표시합니다. 현재는 서울 전역에서 시범 서비스 중입니다.

## 화면 구경하기

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/home.jpg" alt="출발지/도착지 입력 화면" /><br/><sub><b>1. 어디로 가시나요?</b><br/>출발지와 도착지를 검색해요</sub></td>
    <td align="center" width="25%"><img src="docs/images/route-result.jpg" alt="위험도 기반 추천 경로" /><br/><sub><b>2. 더 안전한 길 추천</b><br/>초록·노랑·빨강으로 위험 구간 표시</sub></td>
    <td align="center" width="25%"><img src="docs/images/nearby-facilities.jpg" alt="경로 주변 시설 안내" /><br/><sub><b>3. 가는 길 주변 정보</b><br/>편의점·병원·약국 안내</sub></td>
    <td align="center" width="25%"><img src="docs/images/navigation.jpg" alt="귀가 안내(실시간 내비게이션)" /><br/><sub><b>4. 귀가 시작</b><br/>걷는 동안 실시간으로 안내</sub></td>
  </tr>
</table>

## 이 저장소는 무슨 역할을 하나요?

안심이 서비스는 화면(앱)·추천 서버·위험도 데이터, 이렇게 세 부분이 함께 동작해요.

- **화면(프런트엔드)**: 지도를 보여주고 사용자 입력을 받는 부분. (https://ansimi-frontend.vercel.app/)
- **이 저장소(백엔드)**: 출발지·도착지를 받아서 "어떤 길이 더 안전한가"를 계산해 돌려주는 서버예요. 이 README가 설명하는 부분입니다.
- **위험도 데이터(AI 쪽 프로젝트)**: 지역을 작은 칸(격자)으로 나누고, 각 칸이 얼마나 위험한지 미리 계산해서 서버가 읽을 수 있는 데이터베이스에 넣어두는 역할이에요.

간단히 그리면 이런 흐름이에요.

```mermaid
flowchart LR
    FE["화면 (앱)\nansimi-frontend"] -->|"출발지/도착지 전달"| BE["이 서버\nansimi-backend"]
    BE -->|"걸을 수 있는 길 후보 조회"| TMAP["길찾기 API (Tmap)"]
    BE -->|"구간별 위험도 조회"| DB[("위험도 데이터베이스")]
    AI["위험도 데이터 만드는 프로젝트\nansimi-ai"] -->|"미리 계산해서 저장"| DB
    BE -->|"추천 경로 + 위험 구간 표시"| FE
```

---

## 개발자를 위한 안내

여기부터는 이 서버를 직접 실행하거나 API를 연동하려는 개발자를 위한 내용입니다.

### API

| Method | Path | 설명 |
|---|---|---|
| GET | `/api/health` | 서버가 정상 동작 중인지 확인 |
| GET | `/api/service-area` | 현재 서비스 가능한 지역 범위 조회 |
| POST | `/api/routes/recommend` | 출발지/도착지를 받아 안전한 경로 추천 |

로컬에서 실행한 뒤 `http://localhost:8080/swagger-ui/index.html` 에 접속하면 전체 API 문서를 브라우저에서 바로 확인할 수 있어요.

**`POST /api/routes/recommend` 예시**

```json
// 요청: 출발지, 도착지 좌표와 이름
{
  "origin": { "coord": [127.0276, 37.4979], "name": "강남역 2호선" },
  "destination": { "coord": [127.0339, 37.5006], "name": "역삼역 2호선" }
}
```

```json
// 응답: 추천 경로 번호(recommendedIndex)와 후보 경로 목록
{
  "modelVersion": "v1",
  "recommendedIndex": 0,
  "candidates": [
    {
      "index": 0,
      "distanceM": 880,
      "durationMin": 13,
      "riskScore": 42,
      "riskLevel": "YELLOW",
      "detourRatio": 1.0,
      "eligible": true,
      "segments": { "type": "FeatureCollection", "features": ["..."] },
      "navigation": { "path": ["..."], "steps": ["..."] }
    }
  ],
  "notice": "추천 경로는 참고용이며, 실제 보행 시 주변 상황을 직접 확인하세요."
}
```

**오류가 나면 항상 이런 형식으로 응답해요**

```json
{ "code": "OUT_OF_AREA", "message": "출발지 또는 도착지가 시범 지역 밖에 있습니다." }
```

| code | 의미 |
|---|---|
| `INVALID_REQUEST` | 요청 형식이 잘못됨 |
| `INVALID_DISTANCE` | 출발지-도착지 거리가 너무 가깝거나(50m 미만) 너무 멂(5km 초과) |
| `OUT_OF_AREA` | 출발지 또는 도착지가 서비스 지역 밖 |
| `ROUTE_PROVIDER_ERROR` | 외부 길찾기 API 조회 실패 |
| `NOT_FOUND` | 존재하지 않는 경로 요청 |
| `INTERNAL_ERROR` | 그 외 서버 오류 |

### 어떻게 추천 경로를 고르나요?

1. 길찾기 API(Tmap)에 여러 방식으로 동시에 길을 물어봐서 몇 가지 경로 후보를 모아요.
2. 후보가 너무 적으면, 원래 경로에서 좌우로 살짝 벗어난 길도 후보에 추가해요.
3. 각 후보가 지나는 구간마다 미리 계산해둔 위험도를 찾아서, 경로 전체의 평균 위험도를 계산해요.
4. 원래 가장 빠른 길보다 너무 많이 돌아가지 않는 후보(1.2배 이내) 중에서 위험도가 가장 낮은 길을 추천해요.
5. 같은 조건의 요청은 한동안 결과를 기억해뒀다가(캐시) 재사용해서 더 빠르게 응답해요.
6. 누가 언제 어디서 어디로 요청했는지는 정확한 위치가 드러나지 않도록 좌표를 뭉뚱그려(약 100m 단위) 기록만 남겨요.

### 기술 스택

- **언어/프레임워크**: Java 21, Spring Boot 4.1.1
- **데이터베이스**: PostgreSQL + PostGIS (위치 정보 저장/조회), Flyway (테이블 자동 생성)
- **외부 연동**: Tmap 보행자 길찾기 API
- **API 문서**: Swagger UI (springdoc-openapi)
- **테스트**: JUnit 5, MockWebServer(가짜 길찾기 서버로 테스트)
- **배포**: Docker, Docker Compose, Nginx, Let's Encrypt(HTTPS 인증서)

### 폴더 구조

```
src/main/java/com/ansimi/
├── area        # 서비스 가능 지역 범위 조회/검증
├── candidate   # 길찾기 API로 경로 후보 만들기
├── common      # 공통 오류 응답, 헬스체크
├── config      # 운영 중 바꿀 수 있는 설정값 (위험도 기준 등)
├── log         # 요청/결과 기록
├── risk        # 경로 위험도 계산
├── riskimport  # 위험도 데이터 가져오기(적재) 배치
├── route       # 추천 API (컨트롤러/서비스)
└── tmap        # Tmap 길찾기 API 연동
```

### 로컬에서 실행해보기

```bash
# 1. 저장소 내려받고 환경 변수 파일 준비
git clone https://github.com/1028ragon/ansimi-backend.git
cd ansimi-backend
cp .env.example .env   # DB 비밀번호, Tmap API 키 등을 채워 넣기

# 2. 로컬 데이터베이스 실행
docker compose --env-file .env -f infra/docker-compose.yml up -d

# 3. 서버 실행
./gradlew bootRun

# 4. 정상 동작 확인
curl http://localhost:8080/api/health
```

**환경 변수(`.env`)**

| 변수 | 설명 |
|---|---|
| `DB_USER` / `DB_PASSWORD` | 로컬 데이터베이스 계정 |
| `DB_URL` | 데이터베이스 접속 주소 |
| `TMAP_APP_KEY` | [Tmap Open API](https://openapi.sk.com/)에서 발급받은 키 |
| `CORS_ALLOWED_ORIGINS` | 이 서버에 접속을 허용할 화면(프런트엔드) 주소 |

참고로 위험도 데이터가 아직 없는 상태로 실행하면, 위험도 평가 없이 일반 길찾기 결과만 돌려줘요. 실제 위험도 데이터는 자매 프로젝트 `ansimi-ai`가 만들어내는 파일을 `riskimport` 배치로 가져와서 채웁니다.

### 테스트 실행

```bash
./gradlew test
```

외부 길찾기 API는 가짜 서버(MockWebServer)로 대체해서, 인터넷 연결 없이도 테스트할 수 있어요. 실제 데이터로 검증한 결과는 [docs/test_report.md](docs/test_report.md)에서 볼 수 있어요.

### 배포는 어떻게 하나요

운영 서버는 한 대의 VM 위에서 이 저장소(백엔드)·AI 프로젝트·인프라 설정이 함께 돌아가고, 앞단에 Nginx를 둬서 HTTPS 처리와 트래픽 전달을 맡겨요. 데이터베이스는 외부에서 직접 접근할 수 없게 막아두고, 매일 새벽 자동으로 백업합니다. 자세한 절차는 [docs/deploy.md](docs/deploy.md)에 정리되어 있어요.

### 더 읽어보기

- [docs/deploy.md](docs/deploy.md) — 운영 배포 가이드
- [docs/test_report.md](docs/test_report.md) — 실데이터 기반 경로 추천 검증 리포트
- [docs/risk_grid_perf_check.md](docs/risk_grid_perf_check.md) — 위험도 조회 성능 점검
- [docs/risk_v2_adoption_review.md](docs/risk_v2_adoption_review.md) — 더 정교한 위험도 모델(v2) 도입 검토
- [docs/erd](docs/erd) — 데이터베이스 설계(ERD)
