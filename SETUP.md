# 🛠️ Wi-Fang! 실행 가이드

프로젝트 소개는 [README](../README.md)를 참고하세요.

---

## 🔑 1) 환경 변수

`web-platform` 루트의 `.env` (예시는 `.env.example`). Alembic은 `backend/migrations/env.py`에서 이 파일을 읽습니다.

```env
POSTGRES_DB=appdb
POSTGRES_USER=appuser
POSTGRES_PASSWORD=apppass
POSTGRES_PORT=5432

DATABASE_URL=postgresql://appuser:apppass@localhost:5432/appdb
BACKEND_PORT=8000
FRONTEND_PORT=5173
AI_SERVICE_URL=http://localhost:9000
RF_SERVER_URL=http://localhost:9000
OPENAI_API_KEY=
```

---

## 🗄️ 2) DB 세팅 (PostgreSQL + PostGIS)

**전제:** [Docker Desktop](https://www.docker.com/products/docker-desktop/)이 설치되어 있고 **실행 중**이어야 합니다.  
`docker_engine` 파이프 오류는 데몬이 꺼져 있을 때 납니다.

### 2.1 컨테이너 기동

`web-platform` 루트에서:

```powershell
docker compose up -d
docker compose ps
```

구성 파일: 루트 `docker-compose.yml` (동일 내용: `docker/docker-compose.yml`).

### 2.2 스키마 적용 (Alembic)

`web-platform/backend`에서:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
alembic current
```

Windows에서 Python 버전이 여러 개면 `alembic`이 다른 인터프리터를 쓸 수 있으니, 아래처럼 **같은 버전으로 고정**하는 것을 권장합니다.

```powershell
py -3.12 -m pip install -r requirements.txt
py -3.12 -m alembic upgrade head
py -3.12 -m alembic current
```

성공 시 `alembic current`에 최신 리비전이 `(head)`로 표시됩니다 (현재 head: `20260604_0013`).

### 2.3 마이그레이션이 추가된 브랜치를 받았을 때

`migrations/versions/`에 새 파일이 생긴 PR을 pull 받았으면 컨테이너를 다시 만들 필요 없이 마이그레이션만 다시 올리면 됩니다.

```powershell
cd backend
.venv\Scripts\activate
alembic upgrade head
alembic current
```

올리지 않으면 새 컬럼/테이블을 쓰는 API에서 `column ... does not exist` 같은 런타임 에러가 납니다. 적용했는지 확신이 없으면 `alembic current`로 head 일치 여부를 확인하세요.

### 2.4 DB 완전 초기화 후 다시 올리기

```powershell
cd ..
docker compose down -v
docker compose up -d
cd backend
alembic upgrade head
```

### 2.5 GUI (DataGrip 등)

호스트 `localhost`, 포트 `POSTGRES_PORT`(기본 5432), DB `appdb`, 사용자/비밀번호는 `.env`의 `POSTGRES_*`와 동일하게 맞춥니다. 스키마는 주로 `public`.

---

## 🚀 3) 서비스별 실행

### A. Backend

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

핵심 엔드포인트:
- `POST /upload/floorplan`
- `POST /experiments/wall/rule-based/{fileId}`
- `POST /experiments/wall/unet/{fileId}` (AI로 파일 직접 전송)
- `POST /experiments/objects/yolo/{fileId}` (AI로 파일 직접 전송)
- `POST /experiments/rf/sionna/smoke`
- `POST /floors/{floor_id}/measurement-links` (모바일 측정용 QR 토큰 발급)
- `GET  /measurement-links/{token}/context`
- `POST /measurement-sessions`
- `POST /measurement-sessions/{session_id}/points`
- `POST /measurement-sessions/{session_id}/complete`

### B. Frontend

```powershell
cd frontend
npm install
npm run dev -- --host 0.0.0.0 --port 5173
```

### C. AI 서비스 (별도 레포)

도면 분석(U-Net, YOLO)과 전파 시뮬레이션(Sionna RT)은 [wifi-ai_service](https://github.com/capstone2-08-05/wifi-ai_service)에서 실행합니다. 모델 가중치 위치와 GPU 설정은 해당 레포의 [ai_api 실행 가이드](https://github.com/capstone2-08-05/wifi-ai_service/blob/main/apps/ai_api/README.md)를 따르세요.

```powershell
cd wifi-ai_service\apps\ai_api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn main:app --host 0.0.0.0 --port 9000 --reload
```

---

## 🧪 4) 스모크 테스트

1. Backend health

```powershell
powershell -ExecutionPolicy Bypass -File scripts/test/smoke_backend.ps1
```

2. 업로드

```powershell
powershell -ExecutionPolicy Bypass -File scripts/test/smoke_upload.ps1 -FilePath "C:\path\to\plan.png"
```

---

## 📚 5) 참고 문서

- [EXPERIMENT_SETUP.md](EXPERIMENT_SETUP.md)
- [DB_SETUP.md](DB_SETUP.md)
- `shared/api-contracts/ai-service-contract.json`
- `shared/api-contracts/rf-service-contract.json`
