# AI Resume Analyzer

AI Resume Analyzer is a full-stack project that analyzes candidate resumes against job descriptions, produces match scores, and generates PDF reports. The project includes a Python/FastAPI backend and a frontend client built with a modern JavaScript toolchain.

**Quick Links**
- **Backend:** `backend/`
- **Client:** `client/`
- **Docker Compose:** `docker-compose.yml`

## Features
- Parse and analyze resumes (PDF, DOCX)
- Match resumes to job descriptions and score relevance
- Generate downloadable PDF reports
- Authentication, subscriptions, and payment proof uploads
- Simple REST API and a single-page client UI

## Architecture Overview
- Backend: FastAPI (Python), services for parsing, NLP, matching, reporting
- Client: Vite + React (JSX), Tailwind CSS for styling
- Storage: local `uploads/` and S3 helpers in `utils/s3_utils.py`
- Persistence: database layer in `core/database.py` and models in `models/`

## Prerequisites
- Python 3.10+ (recommended)
- Node.js 16+ / npm or Yarn
- Docker & Docker Compose (optional, for containerized run)

## Quick Start (Local)

1. Backend

```bash
cd backend
python -m venv .venv
source .venv/Scripts/activate   # Windows
pip install -r requirements.txt
# Run the API from repo root with module path
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

If you prefer, run from `backend/` directly:

```bash
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

2. Client

```bash
cd client
npm install
npm run dev
# Open the URL printed by Vite (usually http://localhost:5173)
```

3. Docker Compose

```bash
docker-compose up --build
```

## Configuration / Environment
Create a `.env` in `backend/` or set environment variables for:
- `DATABASE_URL` — database connection string
- `SECRET_KEY` — application secret key
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET` — if using S3

Check `backend/core/config.py` for additional configuration options.

## Project Structure (top-level)
- `backend/` — FastAPI application, services, models
- `client/` — React frontend (Vite)
- `docker-compose.yml` — local compose to run both services

## Contributing
PRs, issues, and suggestions are welcome. Please open an issue first for larger changes.

## License
This repository does not include a license file. Add one (for example, MIT) if you plan to open-source the project.

---
If you'd like, I can also:
- add an example `.env.example` in `backend/`
- wire up a short dev script to run both services concurrently
Tell me which you'd prefer.
# AI Resume Analyzer

Full-stack application that parses uploaded resumes, compares them against job descriptions with NLP, and surfaces actionable skill gap insights.

## Project Structure

```
ai-resume-analyzer/
├── backend/            # FastAPI + PostgreSQL API
│   ├── api/
│   │   ├── auth.py
│   │   ├── resumes.py
│   │   └── analysis.py
│   ├── core/
│   │   ├── config.py
│   │   └── database.py
│   ├── models/
│   │   ├── user_model.py
│   │   ├── resume_model.py
│   │   └── analysis_model.py
│   ├── services/
│   │   ├── nlp_service.py
│   │   └── parser_service.py
│   ├── main.py
│   └── requirements.txt
├── client/             # React (Vite) single-page app
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.js
│   └── package.json
└── docker-compose.yml
```

## Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL running locally (database `ai_resume_db`)
- `python -m spacy download en_core_web_sm`

## Backend Setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Configure environment variables
cp .env .env.local  # or edit backend/.env directly
# Ensure DATABASE_URL=postgresql://postgres:kee123@localhost:5432/ai_resume_db

uvicorn main:app --reload
```

API will be available at http://localhost:8000. Available routes:

| Method | Endpoint             | Description                      |
|--------|----------------------|----------------------------------|
| POST   | `/auth/register`     | Create a new user account        |
| POST   | `/auth/login`        | Obtain JWT access token          |
| GET    | `/auth/me`           | Retrieve current user profile    |
| POST   | `/resumes/upload`    | Upload resume file + metadata    |
| GET    | `/resumes/{id}`      | Fetch stored resume metadata     |
| POST   | `/analysis/analyze`  | Run AI match & gap analysis      |
| GET    | `/analysis/{id}`     | Retrieve stored analysis result  |

## Frontend Setup

```bash
cd client
npm install
npm run dev
```

The Vite dev server runs at http://localhost:5173 and communicates with the FastAPI backend via Axios. JWT tokens are stored in `localStorage` and automatically sent in `Authorization` headers.

### Pages
- **Auth** – Register or log in.
- **Upload Resume** – Upload PDF/DOCX resumes and store metadata (resume ID cached for later use).
- **Analyze Resume** – Enter job title and description, trigger AI comparison, and view scores + gap details.

## Docker Compose

A ready-to-run dev stack is provided:

```bash
docker-compose up --build
```

Services exposed:
- Backend: http://localhost:8000
- Client:  http://localhost:5173
- PostgreSQL: localhost:5432 (user `postgres`, password `kee123`)

## NLP Pipeline

`backend/services/nlp_service.py` loads spaCy (`en_core_web_sm`) and the SentenceTransformer model `all-MiniLM-L6-v2` to:
- Extract candidate skills from resume and job description text
- Generate embeddings and compute cosine similarity (overall score)
- Compare extracted skills to produce skill-specific scores and gap categories

Logging output includes computed scores to simplify debugging.

## Test Flow

1. Start PostgreSQL and ensure the `ai_resume_db` database exists.
2. Launch the FastAPI backend (`uvicorn main:app --reload`).
3. Run the frontend (`npm run dev`).
4. Register a user via the Auth page, log in, and upload a resume.
5. Capture the resume ID, provide job details on the Analysis page, and review AI results.

## Notes
- Passwords are hashed with bcrypt (`passlib`).
- JWT tokens secure all protected endpoints.
- Resume text is stored alongside S3 metadata for easy NLP processing.
- Update `backend/.env` to suit deployment environments.
