# bending-machine

절곡기(Bending Machine) **불량 예측 모델 · 생산 모니터링 시스템**의 전체 서비스 모음입니다.
생산 현장의 **엣지 PC**에서 도는 서비스와, 중앙 서버에서 도는 **학습/관리/통합 모니터링**
서비스로 나뉩니다. 모든 레포는 GitHub 조직 [`bending-machine`](https://github.com/bending-machine)
에서 관리됩니다.

이 문서는 두 가지 목적을 가집니다.

1. **조직 README** — 각 레포가 무엇이고 어떻게 맞물리는지에 대한 진입점.
2. **Claude Code / Agent 작성용 컨텍스트** — 이 서비스들을 활용한 Agent 코드를 작성할 때
   참고할 아키텍처 · 인터페이스 · 데이터 흐름 요약. (맨 아래 [Agent 개발 가이드](#agent-개발-가이드) 참고)

---

## 전체 아키텍처

`edge-` 프리픽스가 붙은 레포는 **생산 현장의 호기별 엣지 PC**(Linux/systemd)에서 돌고,
나머지는 **중앙 서버**(Windows)에서 돕니다. 두 영역은 **모델 파일**과 **HTTP 요약 API**
두 접점으로만 느슨하게 연결됩니다.

```
┌────────────────────────────── 중앙 서버 (Windows) ──────────────────────────────┐
│                                                                                  │
│  HMI 서버(호기)                                                                   │
│      │  CSV 로그                                                                  │
│      ▼  (SFTP)                                                                    │
│  [csv-downloader] ──► D:/절곡데이터/{호기}/YYYY-MM-DD.CSV                          │
│                              │                                                    │
│                              ▼                                                    │
│                       [model-trainer] ──► D:/절곡데이터/학습결과/{task}/{train_id}/│
│                       (CatBoost 학습)            │ model.cbm · metrics · plots     │
│                                                  ▼                                │
│                                         [model-management] (Next.js :3030)         │
│                                         학습결과 대시보드 · 호기별 active model 지정 │
│                                                  │                                │
│  [process-monitoring] (Next.js :3000)            │ (모델 배포 / HTTP 다운로드)      │
│  전 호기 통합 현황 대시보드                       │                                │
│      ▲  GET /api/v1/summary (호기별 polling)      │                                │
└──────┼───────────────────────────────────────────┼────────────────────────────────┘
       │                                            │
═══════╪════════════════════════════════════════════╪═══════════ 네트워크 경계 ═══════
       │                                            │
┌──────┼────────────────────── 엣지 PC (호기별, Linux) ┼───────────────────────────────┐
│      │                                            ▼                                │
│      │                            [edge-model-inferencer] (FastAPI :8001)           │
│      │                            active model 다운로드 · 실시간 추론                │
│      │                                    ▲   │ inference_history_*                 │
│      │                       LISTEN/NOTIFY │   ▼                                    │
│      │                                 ┌───────────────┐                            │
│  [edge-monitoring]  ◄──── 조회 ────────►│  PostgreSQL   │                            │
│  (Next.js :3030)                        │  measurements │                            │
│  호기 로컬 대시보드 ·                    └───────────────┘                            │
│  /api/v1/summary 노출                           ▲                                   │
│                                                 │ measurements (적재)               │
│                                        [edge-data-collector] (FastAPI :8000)          │
│                                        EtherCAT 센서 수집                            │
│                                                 ▲                                   │
│                                          EtherCAT 마스터(E3NW) ◄── 절곡기 하드웨어    │
│                                                                                     │
│  └─ 위 3개 엣지 서비스는 [edge-deploy] 가 systemd 로 일괄 배포 ────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

**핵심 연결 지점**

- **모델 배포**: `model-management`(중앙)가 호기별 active model을 HTTP로 서빙 → `edge-model-inferencer`(엣지)가 다운로드/핫스왑.
- **통합 모니터링**: `process-monitoring`(중앙)이 각 호기의 `edge-monitoring`(엣지) `GET /api/v1/summary`를 polling.
- **엣지 내부**: `edge-data-collector`가 PostgreSQL `measurements`에 적재 → `LISTEN/NOTIFY`로 `edge-model-inferencer`가 자동 추론 → `edge-monitoring`이 둘을 조회.

---

## 레포 목록

### 중앙 서버 서비스 (Windows)

| 레포 | 스택 | 포트 | 역할 |
|------|------|------|------|
| [`csv-downloader`](./csv-downloader) | Python · uv (paramiko) | — | HMI 서버에서 CSV 로그를 SFTP로 수집 |
| [`model-trainer`](./model-trainer) | Python · uv (CatBoost · Polars) | — | 호기별 분류/회귀 모델 학습 파이프라인 |
| [`model-management`](./model-management) | Next.js (React 19) | 3030 | 학습결과 대시보드 · active model 관리/서빙 |
| [`process-monitoring`](./process-monitoring) | Next.js (React 19) | 3000 | 전 호기 통합 실시간 현황 대시보드 |

### 엣지 PC 서비스 (Linux / systemd, 호기별)

| 레포 | 스택 | 포트 | 역할 |
|------|------|------|------|
| [`edge-data-collector`](./edge-data-collector) | Python · uv (FastAPI · EtherCAT) | 8000 | EtherCAT 센서 수집 → PostgreSQL 적재 |
| [`edge-model-inferencer`](./edge-model-inferencer) | Python · uv (FastAPI · CatBoost) | 8001 | active model 다운로드 · 실시간 추론 |
| [`edge-monitoring`](./edge-monitoring) | Next.js (React 19) | 3030 | 호기 로컬 대시보드 · 요약 API 노출 |
| [`edge-deploy`](./edge-deploy) | Bash · systemd | — | 위 3개 엣지 서비스 일괄 배포 메타 레포 |

---

## 서비스 상세

### 중앙 서버

#### csv-downloader
- **목적**: 각 호기 HMI 서버(`{HOST_PREFIX}.{호기}:22`)에서 CSV 로그를 SFTP(key 인증)로 받아 `D:/절곡데이터/{호기}호기/`에 저장. 파일 크기 비교로 변경분만 내려받음.
- **실행**: `uv run main.py` / Windows 작업 스케줄러로 매일 01:00 (`setup_task.ps1`).
- **설정(`.env`)**: `DST_DIR`, `EQ_LIST`, `SSH_USER`, `SSH_KEY_PATH`, `REMOTE_PATH`, `HOST_PREFIX`.

#### model-trainer
- **목적**: 누적 CSV를 읽어 호기별 **분류**(향후 불량률이 임계치 초과할지)·**회귀**(불량률 값 예측) CatBoost 모델 학습. 롤링윈도/미분 피처 생성, ONNX export, 평가 plot/metrics 산출.
- **실행**: `uv run ./src/main.py` / 작업 스케줄러로 2일마다 01:00.
- **입력**: `{CSV_DIR}/{호기}호기/YYYY-MM-DD.CSV`.
- **출력**: `{MODEL_RESULT_DIR}/{classification|regression}/{train_id}/` 에 `model.cbm`·`model.onnx`·`train_status.json`·`metrics.json`·`feature_importance.json`·`plots_*/`.
- **설정(`src/.env`)**: `CSV_DIR`, `MODEL_RESULT_DIR`, `EQ_LIST`, `TRAIN_DAYS`, `CLASSFICATION_HORIZON`, `REGRESSION_HORIZON`, `RATE_THRESHOLD`, `DECISION_THRESHOLD`.

> ⚠️ `model-trainer`의 피처 파이프라인(`load_data.py`)은 `edge-model-inferencer/src/trainer_lib/load_data.py`에 **벤더링(복제)** 되어 있습니다. 피처 로직 변경 시 양쪽을 함께 맞춰야 추론이 학습과 일치합니다.

#### model-management
- **목적**: 학습결과를 보는 웹 대시보드 + 호기별 **active model 지정/서빙**. 엣지 inferencer가 여기서 모델을 다운로드.
- **실행**: `npm run build && npm run start` (port 3030) / Windows NSSM 서비스(`deploy/install-service-windows.ps1`).
- **주요 API**: `GET /api/active-model/download?task=&eqNo=`, `POST /api/active-model`, `GET /api/download?task=&trainId=&file=`, `GET/POST /api/trainer-config`(비밀번호 헤더).
- **설정(`.env.local`)**: `TRAINING_RESULTS_DIR`(기본 `d:\절곡데이터\학습결과`), `TRAINER_LOGS_DIR`, `TRAINER_ENV_FILE`, `TRAINER_SETTINGS_PASSWORD`.

#### process-monitoring
- **목적**: 전 호기 통합 현황(불량률·생산수량·속도·경고·알람확률) 대시보드. 등록된 각 호기의 `{url}/api/v1/summary`를 병렬 polling(5초 타임아웃).
- **실행**: `npm run build && npm run start` (port 3000) / NSSM 서비스.
- **주요 API**: `GET /api/machines`, `POST /api/machines`(admin), `GET /api/status`, `GET /api/status/{id}`.
- **설정**: 호기 목록은 `data/machines.json`(`name`·`eq_no`·`url`·`enabled`).

### 엣지 PC

#### edge-data-collector
- **목적**: EtherCAT 마스터(E3NW)에서 절곡 사이클 측정값을 수집해 PostgreSQL `public.measurements`에 적재. 측정 적재/조회 REST API 제공.
- **실행**: `uv run uvicorn app.main:app --host 0.0.0.0 --port 8000` / systemd `edge-data-collector.service`.
- **주요 API**: `GET /measurements/latest`, `POST /measurements`, `POST /measurements/batch`, `POST /e3nw/reset-origin-1|2`.
- **설정(`.env`)**: `DATABASE_URL`(asyncpg), `ETHERCAT_NIC_NAME`, `API_HOST`, `API_PORT`.

#### edge-model-inferencer
- **목적**: `model-management`에서 호기(`EQ_NO`)의 active model을 받아 PostgreSQL 사이클 데이터에 실시간 추론. 무중단 모델 핫스왑, `LISTEN/NOTIFY`(`cycle_inserted`) 기반 자동 추론.
- **실행**: `uv run uvicorn --app-dir src main:app --host 0.0.0.0 --port 8001` / systemd.
- **주요 API**: `GET /health`, `GET /models`, `POST /models/reload`, `POST /predict?task=`, `GET /predict/latest?task=&n_rows=&only_last=`.
- **출력 테이블**: `inference_history_classification`(알람 bool), `inference_history_regression`(예측 불량률).
- **설정(`src/.env`)**: `EQ_NO`(필수), `MODEL_MANAGEMENT_URL`(필수), `PG_*`(필수), `MODEL_CACHE_DIR`, `INFERENCE_NOTIFY_ENABLED`, `INFERENCE_HISTORY_ENABLED`.

#### edge-monitoring
- **목적**: 호기 로컬 실시간 대시보드(생산현황·알람·모델리포트·로그). PostgreSQL을 직접 조회하고 collector/inferencer API를 호출. `process-monitoring`이 쓰는 **`/api/v1/summary`** 를 노출.
- **실행**: `npm run start` (port 3030) / systemd.
- **주요 페이지**: `/`(대시보드), `/history`, `/model-report`, `/logs`, `/api-docs`(Swagger).
- **주요 API**: `/api/v1/summary`, `/api/v1/dashboard/*`, `/api/v1/history/*`, `/api/v1/models/*`, `/api/stream/events`(SSE).
- **설정(`.env.local`)**: `NEXT_PUBLIC_API_BASE`, `DATABASE_URL`(node-pg), `SETTINGS_PASSWORD`.

#### edge-deploy
- **목적**: 위 3개 엣지 서비스를 git submodule로 묶어 `deploy.sh`로 **의존성 순서(inferencer → collector → monitoring)** 대로 systemd 일괄 배포. `env/common.env` **한 파일**만 채우면 각 서비스 env로 렌더링.
- **명령**: `./deploy.sh [--pull|--status|--uninstall|<service>]`.
- 자세한 내용은 [`edge-deploy/README.md`](./edge-deploy/README.md) 참고.

---

## 데이터 흐름 한눈에

1. **수집(중앙)**: `csv-downloader` → HMI CSV → `D:/절곡데이터`.
2. **학습(중앙)**: `model-trainer` → CatBoost 모델 → `학습결과/`. `model-management`에서 결과 확인 후 호기별 active model 지정.
3. **수집(엣지)**: `edge-data-collector` → EtherCAT → PostgreSQL `measurements`.
4. **추론(엣지)**: `edge-model-inferencer` → `model-management`에서 모델 다운로드 → 새 사이클 자동 추론 → `inference_history_*`.
5. **모니터링**: `edge-monitoring`(호기 로컬) + `process-monitoring`(중앙 통합, `/api/v1/summary` polling).

---

## Agent 개발 가이드

이 섹션은 위 서비스들을 활용한 **Agent / 자동화 코드를 Claude Code로 작성할 때** 참고하는 요약입니다.

### 어디에 무엇이 있나
- **모델/학습 관련 작업** → `model-trainer`(학습 로직·피처), `model-management`(active model API).
- **실시간 추론/데이터 작업** → `edge-model-inferencer`(추론 API), `edge-data-collector`(measurements API), PostgreSQL.
- **현황/지표 조회** → `edge-monitoring` `/api/v1/*`, `process-monitoring` `/api/status`.
- **배포/운영** → `edge-deploy`(systemd), 중앙 서비스는 NSSM/작업 스케줄러.

### Agent가 호출할 만한 인터페이스
| 하고 싶은 일 | 사용할 인터페이스 |
|--------------|-------------------|
| 호기별 실시간 요약(불량률·속도·알람) 조회 | `GET {edge-monitoring}/api/v1/summary` 또는 중앙 `process-monitoring` `GET /api/status` |
| 특정 데이터로 추론 실행 | `POST {inferencer}:8001/predict?task=classification\|regression` |
| 최신 사이클 자동 추론 | `GET {inferencer}:8001/predict/latest?task=...` |
| 모델 재배포/리로드 | `POST {inferencer}:8001/models/reload` |
| 호기 active model 변경 | `POST {model-management}:3030/api/active-model` |
| 최신/배치 측정값 적재·조회 | `edge-data-collector:8000 /measurements*` |
| 과거 추세/이력 분석 | `GET {edge-monitoring}/api/v1/history/*` 또는 PostgreSQL 직접 조회 |

### 작업 시 주의점
- **피처 파이프라인 이중 관리**: `model-trainer`와 `edge-model-inferencer`의 `load_data.py`가 동기화되어야 함. 학습 피처를 바꾸면 추론 측도 같이 수정.
- **호기 식별자 `EQ_NO`**: 엣지 inferencer는 배포 시 호기 하나로 고정. 호기별로 별도 인스턴스/포트.
- **스택별 패키지 매니저**: Python 서비스는 `uv`(`uv sync`/`uv run`), Next.js 서비스는 `npm`. 명령을 섞지 말 것.
- **DB 접점**: 엣지는 PostgreSQL(`measurements`, `inference_history_*`) 공유. 자동 추론은 `LISTEN/NOTIFY` 채널 `cycle_inserted` 트리거.
- **중앙/엣지 경계**: 중앙은 Windows, 엣지는 Linux/systemd. 경로·서비스 등록 방식이 다름(NSSM vs systemd).
- **민감 설정**: `*.env` / `common.env` / `.env.local`은 커밋 금지(템플릿·`*.example`만 추적).

### 빠른 시작
```bash
# 엣지 스택 전체 배포 (엣지 PC, Linux)
git clone --recurse-submodules https://github.com/bending-machine/edge-deploy.git
cd edge-deploy && cp env/common.env.example env/common.env   # 값 입력 후
./deploy.sh

# 개별 Python 서비스 (예: inferencer)
cd edge-model-inferencer && uv sync && uv run uvicorn --app-dir src main:app --port 8001

# 개별 Next.js 서비스 (예: model-management)
cd model-management && npm ci && npm run build && npm run start   # :3030
```
