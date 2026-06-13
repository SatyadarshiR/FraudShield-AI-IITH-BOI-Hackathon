# FraudShield AI

Production-ready frontend and backend foundation for an Android malware and fraud investigation platform.

## Apps

- `frontend` - Next.js dashboard and investigation UI
- `backend` - FastAPI API server

## Quick Start

### Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --host 127.0.0.1 --port 8001
```

Backend runs on `http://127.0.0.1:8001`.

### Frontend

```bash
cd frontend
npm install
copy .env.example .env.local
npm run dev
```

Frontend runs on `http://127.0.0.1:3000` or `http://localhost:3000`.

### Optional local Postgres

If you want a production-like local database, start the included Postgres service:

```bash
docker compose up -d postgres
```

Then update `backend/.env` to point `DATABASE_URL` at your Postgres instance.

## API Docs

When the backend is running:

- Swagger: `http://127.0.0.1:8001/docs`
- Health: `http://127.0.0.1:8001/health`

## Local CORS

The backend allows requests from both local frontend origins:

- `http://localhost:3000`
- `http://127.0.0.1:3000`

The frontend default API URL is `http://127.0.0.1:8001/api/v1`.

## Configuration

The backend uses `backend/.env.example` for defaults:

- `APP_NAME=FraudShield AI`
- `APP_ENV=development`
- `API_V1_PREFIX=/api/v1`
- `DATABASE_URL=sqlite:///./fraudshield.db`
- `UPLOAD_DIR=./storage/uploads`
- `BACKEND_CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000`

The frontend uses `frontend/.env.example`:

- `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8001/api/v1`

## Dependencies

### Backend

- `fastapi==0.115.6`
- `uvicorn[standard]==0.34.0`
- `SQLAlchemy==2.0.36`
- `pydantic-settings==2.7.1`
- `psycopg[binary]==3.2.3`
- `python-multipart==0.0.20`
- `httpx==0.28.1`
- `reportlab==4.2.5`
- `pypdf==5.1.0`

### Frontend

- `next@15.1.2`
- `react@19.0.0`
- `react-dom@19.0.0`
- `typescript@5.7.2`
- `tailwindcss@3.4.17`
- `recharts@2.15.0`
- `lucide-react@0.468.0`
- `@xyflow/react@12.3.6`

## Notes

This project currently implements placeholder analysis, risk scoring, reporting, and AI chat services. The service boundaries are intentionally modular so the future APK reverse-engineering engine and Multi-AI agent system can be added under `backend/app/services`.
