<div align="center">

<img src="frontend/src/assets/brand/logo-wordmark.png" alt="잘타슈" width="300" />

# 잘타슈 JalTaShu

### 지금 남은 자전거에서, 도착할 때 탈 자전거까지

대전 공공자전거의 현재 현황과 도착 시점의 예상 잔여 수를 확인하고,<br />
일반 경로와 오르막이 적은 경로를 비교하는 서비스입니다.

**삼성청년SW·AI아카데미(SSAFY) 15기 특화 프로젝트 — 우수 프로젝트 선정**

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=20232A" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&amp;logo=capacitor&amp;logoColor=white" alt="Capacitor" />
  <img src="https://img.shields.io/badge/LightGBM-29844A?style=flat-square" alt="LightGBM" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&amp;logo=redis&amp;logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&amp;logo=apachekafka&amp;logoColor=white" alt="Kafka" />
</p>

[프로젝트 소개](#프로젝트-소개) · [서비스 화면](#서비스-화면) · [시스템 설계](#시스템-설계) · [팀과 개인 기여](#팀과-개인-기여) · [개발 안내](#개발-안내)

</div>

---

## 프로젝트 소개

대여소에 지금 자전거가 있어도, 걸어서 도착했을 때는 없을 수 있습니다. 가까운 길을 골라도 오르막이 많으면 자전거로 이동하기 부담스럽습니다. 타슈 공식 앱은 대여·반납만 다루고, 지도 앱은 공유자전거 재고를 모릅니다.

**잘타슈**는 대여소의 현재 정보와 **도착 시점의 예상 잔여 수·고갈 확률**을 함께 보여주고, 이동 시간과 고도를 비교해 경로를 고를 수 있게 만든 서비스입니다. 사용자는 모바일에서 대여소 탐색부터 도보 → 자전거 → 도보 음성 안내, 이동 기록, 고장 제보까지 이용하고, 관리자는 별도 웹에서 이용 현황과 제보 처리 상태를 확인합니다.

| 구분 | 내용 |
| --- | --- |
| 개발 기간 | 2026.08.18–2026.10.02 (7주) |
| 팀 구성 | 6명 — Frontend 및 AI 2명, Backend 2명, Data 1명, Infrastructure 1명 |
| 클라이언트 | 모바일 웹/PWA, Capacitor 기반 Android 앱, 관리자 웹 |
| 개인 역할 | 이경호 — **Frontend 리드** (모바일 앱·관리자 웹·Android 빌드) · **AI** (도착 시점 잔여 수 예측) |
| 팀 수상 | 삼성청년SW·AI아카데미 특화 프로젝트 우수 프로젝트 선정 (2026.09) |

### 사용자 흐름

**목적지 검색 → 대여소와 예상 잔여 수 확인 → 경로 비교 → 길 안내 → 이동 기록 및 제보**

아래 기능은 **팀이 함께 만든 서비스 전체**를 소개합니다. 이경호가 직접 담당한 화면과 예측 모델은 [팀과 개인 기여](#팀과-개인-기여)에서 구분합니다.

## 서비스 화면

### 1. 현재 현황과 도착 시점의 예측을 함께 확인

대여소를 누르면 현재 자전거 수와 함께, 다이얼을 움직여 1~60분 뒤의 예상 대수를 확인합니다. 목적지를 정하면 경로마다 **도착 시점의 예상 대수**를 비교하고 바로 안내를 시작합니다.

| 시점별 잔여 수 예측 | 경로 비교 | 경로 상세 |
| :---: | :---: | :---: |
| <img src="docs/readme-assets/station-forecast.jpg" width="220" alt="대여소 시트의 현재 대수와 1~60분 뒤 예상 대수 다이얼" /> | <img src="docs/readme-assets/route-compare.jpg" width="220" alt="확보 우선·오르막 적게 토글과 경로별 이동 시간, 도착 시 예상 대수" /> | <img src="docs/readme-assets/route-detail.jpg" width="220" alt="도보·자전거 구간과 고도 그래프, 반납 대여소 안내" /> |

### 2. 음성 안내를 따라 이동하고, 기록과 제보를 남김

도보 → 자전거 → 도보 전 구간을 안내 카드와 음성으로 안내하고, 도착하면 실제 이동 경로를 요약합니다. 이용 후에는 이동 기록의 고도 그래프를 확인하거나 QR로 자전거를 골라 고장·방치를 제보할 수 있습니다.

| 턴바이턴 안내 | 도착 요약 | 민원·제보 | 이동 기록 |
| :---: | :---: | :---: | :---: |
| <img src="docs/readme-assets/navigation.jpg" width="180" alt="안내 카드와 음성 끔 버튼, 남은 거리가 보이는 길 안내 화면" /> | <img src="docs/readme-assets/arrival.jpg" width="180" alt="지도 위 이동 경로와 총 시간·거리 도착 요약" /> | <img src="docs/readme-assets/report-hub.jpg" width="180" alt="QR 자전거 상태 확인과 고장·방치 신고 메뉴" /> | <img src="docs/readme-assets/ride-history.jpg" width="180" alt="이동 기록의 고도 그래프와 도보·자전거 구간 안내" /> |

### 3. 관리자 웹에서 대여소 현황과 제보 처리

관리자는 지도에서 대여소별 대여·반납 흐름을 시간대별로 재생해 봅니다. 사용자 이용 제한, 자전거별 기록 조회, 제보 처리 상태 변경과 공지 관리 기능도 제공합니다.

<img src="docs/readme-assets/admin-heatmap.jpg" width="860" alt="관리자 웹: 지도 위 대여소별 빠져나간 곳·쌓인 곳과 시간대 재생" />

> 실기기(Galaxy S22) 시연 영상과 관리자 웹에서 캡처한 화면입니다. 화면의 수치는 시연 당시 표시된 값이며, 예측 정확도 지표를 뜻하지 않습니다.

---

## 시스템 설계

### 예측값은 매분 미리 계산하고, 서비스는 캐시만 조회

```mermaid
flowchart LR
  APP[잘타슈 앱<br/>React · Capacitor] --> NG[Nginx]
  ADM[관리자 웹] --> NG
  NG --> API[Spring Boot API<br/>경로 · 대여 · 민원]
  API -->|예측값 조회만| R[(Redis<br/>pred:station:h<br/>TTL 180초)]
  API --> OSRM[OSRM · 고도 데이터]
  EXT[타슈 Open API · 날씨] --> K[Kafka] --> S[Spark · Data sink] --> M[(MySQL<br/>48시간 스냅샷)]
  M -->|읽기 전용| AI[AI 서빙 · 매분 배치<br/>LightGBM 포아송 ×2<br/>Skellam 고갈 확률]
  AI -->|1,374 대여소 × 60 지평| R
```

- 요청마다 추론하지 않습니다. AI 배치가 매분 **1,374개 대여소 × 1~60분 지평 = 82,440개 키**를 Redis에 갱신하고, Backend는 그 값을 읽기만 합니다.
- 오르막이 적은 경로는 **OSRM과 고도 데이터**를 사용하는 별도 경로 계산입니다.
- 서버 두 대는 역할을 나눈 구성(서비스·수집 / 데이터 처리·AI·Jenkins)이며 서비스 이중화가 아닙니다.

<details>
<summary><b>예측 모델의 3층 구조</b></summary>

<br />

| 층 | 하는 일 |
| --- | --- |
| 1. 율 학습 | 15분 버킷당 대여율 λ̂·반납율 μ̂를 **LightGBM 포아송 회귀** 두 개로 학습 |
| 2. 지평 계산 | 1~60분 지평의 기대값은 버킷의 시간 비례 가중합 — 모델 2개로 60개 지평을 한 번에 산출 |
| 3. 고갈 확률 | 예상 잔여 = 실시간 대수 + μ − λ, 고갈 확률은 **Skellam 분포 꼬리 × 지평별 보정계수** |

학습과 서빙은 같은 `features.py`를 import해 피처가 어긋나지 않게 했습니다.

</details>

### 프로젝트 전체 기술

| 영역 | 사용 기술 |
| --- | --- |
| Frontend 및 Mobile | React 19, TypeScript, Vite, TanStack Query, Tailwind CSS, Capacitor 8, msw, Vitest, Naver Maps |
| AI | Python, pandas, LightGBM, scipy, scikit-learn, pytest |
| Backend | Java, Spring Boot, Spring Data JPA, Spring Security |
| Data | Kafka, Spark Structured Streaming, Parquet |
| Database 및 Cache | MySQL, Redis |
| Routing | OSRM, DEM 고도 데이터 |
| Infrastructure 및 CI/CD | AWS EC2, ECR, S3, Docker Compose, Nginx, Jenkins |
| Observability | Prometheus, Grafana, Loki |

팀 전체 기술 목록입니다. 개인이 직접 작성한 범위와는 구분합니다.

---

## 팀과 개인 기여

### 팀 역할

| 담당 | 인원 | 주요 범위 |
| --- | ---: | --- |
| **Frontend 및 AI — 이경호 외 1명** | **2명** | **모바일 및 관리자 화면, AI 모델과 예측 기능** |
| Backend | 2명 | 사용자, 대여소, 경로, 이용 기록, 제보 및 관리자 API |
| Data | 1명 | 데이터 수집과 변환, 스트리밍 처리 로직 |
| Infrastructure | 1명 | 서버, 실행 환경, CI/CD, 관측 및 백업·복원 |

### 이경호 / Frontend · AI

모바일 앱과 관리자 웹을 설계·구현하고 Android 빌드와 실기기 검증을 맡았습니다. AI 파트에서는 **도착 시점 잔여 수·고갈 확률 예측**의 모델 구조와 데이터 파이프라인을 만들었습니다.

| 영역 | 직접 수행한 작업 |
| --- | --- |
| 모바일 앱 | 24개 화면 구현. 경로 비교 → 상세 → 안내를 URL 단계로 표현, 대여소 시트의 1~60분 예측 다이얼, 턴바이턴 음성 안내(백그라운드 위치·나침반·화면 꺼짐 방지), QR 대여·반납, 이동 기록 |
| 공통 기반 | 토큰 재발급을 동시 1회로 제한하는 API 클라이언트, 실서버와 같은 경로·스키마의 msw 목업, Android 뒤로가기·safe-area 브리지 |
| 관리자 웹 | 별도 토큰 로그인, 대여소 이용 현황 히트맵, 사용자 정지·해제, 민원·제보, 공지·팝업, 통계 |
| Android 빌드 | 팀 공용 디버그 서명 키 고정, 위치·카메라·알림 권한 연동, 시연용 APK 빌드·배포 |
| AI 모델 | 3층 예측 구조 설계, LightGBM 포아송 학습(1.5억 행), 예측 지평 1~60분 확장, 지평별 보정계수 확정 |
| AI 파이프라인 | 1~6단계 구현(CSV 70개 → 1,747만 건 → 15분 버킷 1.5억 행), 미기록 장애 구간 자동 탐지, 미래 정보 누출 차단, 계약 검수 pytest |
| 협업 | 피처 스키마 계약·설계서를 팀 기준 문서로 작성하고 데이터·인프라·백엔드와 실시간 구조 합의 |

| 지표 | 값 |
| --- | --- |
| 직접 작성한 커밋 / 병합된 MR | 61회 / 47건 (Frontend 56·43, AI 5·4) |
| 테스트 | Frontend Vitest 289개 · AI pytest 130개 (develop 기준) |
| 모델 성능 | 가장 강한 베이스라인 대비 Poisson deviance 4.9% · MAE 18% 개선 |

### 주요 문제 해결과 검증

#### 로그인 직후 다시 로그아웃되던 문제

카카오 로그인은 성공하는데 몇 초 뒤 로그아웃됐습니다. 요청 순서를 보니 첫 토큰 갱신은 200, 다음 두 번은 401이었습니다. 콜백 URL에서 **웹 앱이 로그인 창 안에서 부팅**해 네이티브 앱과 동시에 refresh를 보냈고, 서버는 토큰 재사용을 감지해 세션 전체를 폐기하고 있었습니다. 서버의 재사용 감지는 보안상 옳은 동작이므로 그대로 두고, **콜백 URL에 도달하는 순간 창을 닫아** 중복 갱신 주체를 없앴습니다. 비 HTTP 스킴에서 창이 일찍 닫히는 회귀는 테스트로 잡아 막았습니다.

#### 세운 폰에서 나침반 화살표가 널뛰던 문제

기록기를 심어 120초·372샘플을 모으니, 폰을 거의 수직으로 들면 방위가 1초 안에 66 → 254 → 223 → 187로 튀었습니다. alpha만 쓰는 계산이 **짐벌 락**에 걸린 것이었습니다. 세 각으로 회전 행렬을 만들어 눕힌 폰은 윗변, 세운 폰은 카메라 축을 지면에 투영하고, 더 길게 드리운 축을 고르게 했습니다. 제자리 한 바퀴 회전에서 방위가 매끄럽게 +330° 이어졌고, 변환은 순수 함수로 분리해 테스트 9건으로 고정했습니다.

#### Spark 학습 테이블과 파이썬 파이프라인의 불일치

데이터 담당의 Spark 테이블과 내 파이프라인 결과가 다르면 학습과 서빙이 어긋납니다. 행수·대여소 수·마스크·공휴일 등을 항목별로 비교하는 교차 검증 스크립트로 **불일치 4건**을 찾았습니다. 내 쪽 3건(관제센터 제외 범위, 분 단위 마스크, 임시공휴일 분류)을 고치고, 상대 쪽 1건은 근거와 함께 전달해 재생성받았습니다. 재수령본은 전 항목을 통과했고, 합의 결과는 피처 스키마 계약에 바로 반영했습니다.

#### 단일 보정계수에서 지평별 보정계수로

포아송 꼬리는 실측보다 낙관적이라 기존에는 단일 계수 1.25로 보정했습니다. 지평을 60분으로 늘려 8일 스냅샷(2,186만 표본)을 다시 돌려 보니 **지평이 길수록 보정이 덜 필요한 추세**가 보였습니다. 5분 1.35 → 45분 이상 1.00의 선형 보간으로 바꾸고, 서빙과 평가가 같은 함수를 쓰게 했습니다. 결과는 잔여 대수 15분 ±1대 이내 89.5%, 60분 MAE 0.68대입니다.

<details>
<summary><b>검증 범위</b></summary>

- 나침반·지도·탭 관련 수치는 실기기(Galaxy S22)에서 adb와 DevTools로 잰 값입니다.
- 모델 성능은 2026년 1~3월 검증 구간(1,188만 행) 기준입니다. 신규 대여소 10곳(콜드스타트)은 deviance가 베이스라인보다 나빴고(MAE는 우위) 한계로 그대로 기록했습니다.
- 고갈 비율이 10.9%라 accuracy는 지표로 쓰지 않았습니다. "항상 고갈 안 됨"만으로도 89%가 나오기 때문입니다.
- 매분 서빙 배치의 기반은 다른 팀원이 구현했고, 이경호는 이를 60개 지평으로 확장했습니다.

</details>

---

## 개발 안내

### 저장소 구조

```text
backend/good-tashu/  Spring Boot API
frontend/           모바일 웹, 관리자 웹 및 Android 프로젝트
data-pipeline/      대여소·날씨 수집과 스트리밍 처리
tashu-ai/           모델 학습과 주기적 예측 배치
osrm/               도보·자전거·오르막 회피 경로 엔진
infra/              실행 환경, Jenkins, 관측, DB 및 백업 설정
docs/               피처 스키마 계약과 AI 설계 문서
exec/               빌드·배포 안내와 시연 시나리오
```

<details>
<summary><b>Frontend 로컬 개발</b></summary>

Node.js 22 환경을 기준으로 합니다. 저장소 루트에서 실행합니다.

```bash
cd frontend
npm ci
# .env.example을 .env.local로 복사하고 필요한 개발 설정 입력
npm run dev
```

Backend 없이 화면을 개발하려면 예제 설정의 `VITE_ENABLE_MSW=true`를 사용합니다. 실제 지도와 외부 API 연동에는 별도 설정이 필요합니다.

```bash
npm test
npm run lint
npm run build
```

</details>

<details>
<summary><b>Backend 및 전체 환경 안내</b></summary>

JDK 21을 사용합니다. Windows에서는 `gradlew.bat`를 사용합니다.

```bash
cd backend/good-tashu
./gradlew test
```

서비스 실행에는 MySQL, Redis와 환경 설정이 필요하며 데이터·AI 모듈에는 외부 API, 모델 파일 및 경로 데이터가 추가로 필요합니다.

</details>

| 문서 | 내용 |
| --- | --- |
| `docs/피처_스키마_계약.md` | 학습·서빙 공용 피처 계약 |
| `docs/AI_설계서.md` | 예측 모델 설계 |
| `tashu-ai/README.md` | 모델과 예측 배치 실행 |
| `exec/01-launching.md` | 빌드, 배포와 앱 실행 |
| `exec/04. 시연시나리오.md` | 사용자 및 관리자 시연 순서 |
| `data-pipeline/streaming/README.md` | Kafka에서 MySQL까지의 처리 |
| `infra/redis/README.md` | DB 번호와 서비스별 연결 계약 |

---

<p align="center"><b>도착할 때 탈 수 있도록 — 잘타슈</b></p>
