# FraudShield AI Quick Start

This guide explains how to run FraudShield AI locally after downloading the source code.

## 1. Clone or download the repository

Open a terminal and navigate to the folder where you want to keep the project, then clone or unzip the repository.

```bash
cd "C:\Users\balab\OneDrive\Desktop\Works\FraudShield AI"
```

## 2. Start the backend

1. Open a terminal and change into the backend folder:

```bash
cd backend
```

2. Create and activate a Python virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

3. Install backend dependencies:

```bash
pip install -r requirements.txt
```

4. Copy the example environment file:

```bash
copy .env.example .env
```

5. Run the backend server:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8001
```

The backend will be available at `http://127.0.0.1:8001`.

## 3. Start the frontend

1. Open a second terminal and change into the frontend folder:

```bash
cd frontend
```

2. Install frontend dependencies:

```bash
npm install
```

3. Copy the example frontend environment file:

```bash
copy .env.example .env.local
```

4. Run the frontend development server:

```bash
npm run dev
```

The frontend will be available at `http://127.0.0.1:3000` or `http://localhost:3000`.

## 4. Optional: Run local Postgres with Docker Compose

If you want a Postgres database instead of SQLite, start the included service:

```bash
docker compose up -d postgres
```

Then update `backend/.env` with a Postgres `DATABASE_URL` value such as:

```bash
DATABASE_URL=postgresql://fraudshield:fraudshield@localhost:5432/fraudshield
```

## 5. Useful URLs

- Backend health: `http://127.0.0.1:8001/health`
- API docs: `http://127.0.0.1:8001/docs`
- Frontend: `http://127.0.0.1:3000`

## 6. Notes

- The backend defaults to SQLite with `fraudshield.db` in the backend folder.
- The frontend uses `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8001/api/v1` by default.
- This app currently includes placeholder analysis, risk scoring, reporting, and AI chat services.
