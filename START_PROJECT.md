# How to Start the AI Resume Analyzer Project

## Quick Start Guide (Windows CMD)

### Prerequisites Check
- ✅ Python 3.13 installed
- ✅ Node.js installed (check with: `node --version`)
- ✅ PostgreSQL running
- ✅ Database `ai_resume_db` created
- ✅ All Python dependencies installed

---

## Method 1: Run Backend and Frontend Separately (Recommended)

### Step 1: Start the Backend Server

**Open Command Prompt (CMD) #1:**

```cmd
cd C:\Users\Kirthana\OneDrive\Desktop\resume_analyser\ai-resume-analyzer\backend
venv\Scripts\activate.bat
uvicorn main:app --reload
```

**Keep this window open!** The backend will run at: http://localhost:8000

---

### Step 2: Start the Frontend Server

**Open a NEW Command Prompt (CMD) #2:**

```cmd
cd C:\Users\Kirthana\OneDrive\Desktop\resume_analyser\ai-resume-analyzer\client
npm install
npm run dev
```

**Keep this window open too!** The frontend will run at: http://localhost:5173

---

### Step 3: Access the Application

1. **Open your web browser**
2. **Go to:** http://localhost:5173
3. **You should see the AI Resume Analyzer interface!**

---

## Method 2: Using Docker Compose (Alternative)

If you have Docker Desktop installed:

```cmd
cd C:\Users\Kirthana\OneDrive\Desktop\resume_analyser\ai-resume-analyzer
docker-compose up --build
```

This will start:
- PostgreSQL database
- Backend API (http://localhost:8000)
- Frontend (http://localhost:5173)

---

## What You'll See

### Backend (CMD Window #1)
```
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete.
```

### Frontend (CMD Window #2)
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

---

## Using the Application

1. **Register/Login:**
   - Go to http://localhost:5173
   - Click "Register" to create an account
   - Or "Login" if you already have an account

2. **Upload Resume:**
   - After logging in, upload a PDF or DOCX resume
   - The system will parse and store it

3. **Analyze Resume:**
   - Enter a job title and job description
   - Click "Analyze" to get AI-powered insights
   - View skill gaps and match scores

---

## Troubleshooting

### Backend won't start:
- Check PostgreSQL is running
- Verify `.env` file exists in `backend/` directory
- Make sure virtual environment is activated

### Frontend won't start:
- Run `npm install` first
- Check Node.js is installed: `node --version`
- Make sure port 5173 is not in use

### Can't connect to backend:
- Make sure backend is running on port 8000
- Check CORS settings in `backend/main.py`
- Verify `allowed_origins` includes `http://localhost:5173`

### Database errors:
- Ensure PostgreSQL is running
- Verify database `ai_resume_db` exists
- Check `DATABASE_URL` in `.env` file

---

## Quick Test

Once both servers are running:

1. **Backend API Docs:** http://localhost:8000/docs
2. **Frontend App:** http://localhost:5173
3. **Backend Root:** http://localhost:8000/

---

## Stopping the Servers

- **Backend:** Press `CTRL+C` in CMD window #1
- **Frontend:** Press `CTRL+C` in CMD window #2

---

## Next Steps After Starting

1. Register a new user account
2. Upload a resume (PDF or DOCX)
3. Analyze it against a job description
4. View the AI-generated insights and skill gap analysis

Enjoy using the AI Resume Analyzer! 🚀








