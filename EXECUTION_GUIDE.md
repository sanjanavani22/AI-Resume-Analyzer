# How to Execute the AI Resume Analyzer

## Prerequisites Checklist
- ✅ Python 3.11+ (You have 3.13.5)
- ✅ Node.js 18+ (You have 22.15.0)
- ⚠️ PostgreSQL (needs to be installed and running)
- ⚠️ spaCy English model (needs to be downloaded)

## Quick Start Guide

### Step 1: Install PostgreSQL (if not already installed)

**Windows:**
1. Download from https://www.postgresql.org/download/windows/
2. Install and remember the password you set (default is often `postgres`)
3. Create a database named `ai_resume_db`
   - Open pgAdmin or use psql:
   ```sql
   CREATE DATABASE ai_resume_db;
   ```

**Alternative:** Use PostgreSQL in Docker:
```powershell
docker run --name resume_postgres -e POSTGRES_PASSWORD=kee123 -e POSTGRES_DB=ai_resume_db -p 5432:5432 -d postgres:16
```

### Step 2: Set Up Backend

1. **Navigate to backend directory:**
   ```powershell
   cd backend
   ```

2. **Create a virtual environment:**
   ```powershell
   python -m venv .venv
   ```

3. **Activate virtual environment:**
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

4. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

5. **Download spaCy English model:**
   ```powershell
   python -m spacy download en_core_web_sm
   ```

6. **Create `.env` file in backend directory:**
   Create a file named `.env` with the following content:
   ```env
   DATABASE_URL=postgresql://postgres:kee123@localhost:5432/ai_resume_db
   SECRET_KEY=your-secret-key-change-this-in-production
   JWT_ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=60
   ```

   **Important:** Update the `DATABASE_URL` if your PostgreSQL credentials are different.

7. **Start the backend server:**
   ```powershell
   uvicorn main:app --reload
   ```

   Backend will run at: **http://localhost:8000**
   
   You can check if it's working by visiting: http://localhost:8000/docs (FastAPI auto-generated docs)

### Step 3: Set Up Frontend

1. **Open a NEW terminal window** (keep backend running)

2. **Navigate to client directory:**
   ```powershell
   cd client
   ```

3. **Install dependencies:**
   ```powershell
   npm install
   ```

4. **Start the frontend dev server:**
   ```powershell
   npm run dev
   ```

   Frontend will run at: **http://localhost:5173**

### Step 4: Use the Application

1. Open your browser and go to: **http://localhost:5173**
2. Register a new user account
3. Log in
4. Upload a resume (PDF or DOCX)
5. Enter a job description and analyze your resume

## Troubleshooting

### Backend Issues

**Database connection error:**
- Make sure PostgreSQL is running
- Check that the database `ai_resume_db` exists
- Verify DATABASE_URL in `.env` file matches your PostgreSQL settings

**Module not found errors:**
- Make sure virtual environment is activated
- Run `pip install -r requirements.txt` again

**spaCy model not found:**
- Run: `python -m spacy download en_core_web_sm`

### Frontend Issues

**Port 5173 already in use:**
- Change the port in `client/vite.config.js` or kill the process using port 5173

**Cannot connect to backend:**
- Make sure backend is running on http://localhost:8000
- Check CORS settings in `backend/main.py`

## Alternative: Using Docker Compose

If you have Docker Desktop installed:

```powershell
cd ai-resume-analyzer
docker-compose up --build
```

This will automatically:
- Start PostgreSQL database
- Build and start backend
- Build and start frontend

Access:
- Backend: http://localhost:8000
- Frontend: http://localhost:5173

## API Endpoints

Once backend is running, you can access:
- **API Documentation:** http://localhost:8000/docs
- **Health Check:** http://localhost:8000 (should show API info)

Available endpoints:
- `POST /auth/register` - Register a new user
- `POST /auth/login` - Login and get JWT token
- `POST /resumes/upload` - Upload a resume
- `POST /analysis/analyze` - Analyze resume against job description













