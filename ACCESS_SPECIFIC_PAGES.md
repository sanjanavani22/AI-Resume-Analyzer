# How to Access Specific Pages in the Frontend

## Available Pages

The frontend has **3 main pages** you can access:

### 1. **Auth Page (Login/Register)**
- **URL:** `http://localhost:5173/` or `http://localhost:5173`
- **Route:** `/`
- **Description:** Login and registration page with toggle between Login and Register modes
- **Features:**
  - User registration
  - User login
  - Beautiful gradient UI with form validation

### 2. **Upload Resume Page**
- **URL:** `http://localhost:5173/upload`
- **Route:** `/upload`
- **Description:** Page for uploading resume files (PDF or DOCX)
- **Features:**
  - Drag and drop file upload
  - File browser option
  - Version tracking
  - Shows authentication required message if not logged in

### 3. **Analyze Resume Page**
- **URL:** `http://localhost:5173/analyze`
- **Route:** `/analyze`
- **Description:** Page for analyzing resume against job descriptions
- **Features:**
  - Resume ID input
  - Job title input
  - Job description textarea
  - AI analysis results display
  - Shows authentication required message if not logged in

---

## How to Start the Server

### Step 1: Navigate to Client Directory
```powershell
cd C:\Users\Kirthana\OneDrive\Desktop\resume_analyser\ai-resume-analyzer\client
```

### Step 2: Start Development Server
```powershell
npm run dev
```

### Step 3: Access Pages
Once the server starts, you'll see:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
```

---

## Direct Page Access

After starting the server, open your browser and navigate to:

### **Login/Register Page:**
```
http://localhost:5173/
```

### **Upload Resume Page:**
```
http://localhost:5173/upload
```

### **Analyze Resume Page:**
```
http://localhost:5173/analyze
```

---

## Quick Navigation

You can also navigate between pages using:
- **Navigation Bar** - Click on links in the navbar
- **Browser Address Bar** - Type the URL directly
- **React Router Links** - Use the Link components in the UI

---

## Page Details

### AuthPage (`/`)
- **Component:** `src/pages/AuthPage.jsx`
- **Features:**
  - Toggle between Login and Register
  - Email and password authentication
  - Full name field for registration
  - Status messages (success/error)
  - Redirects to `/upload` after successful login

### UploadResumePage (`/upload`)
- **Component:** `src/pages/UploadResumePage.jsx`
- **Features:**
  - Checks for authentication token
  - Shows lock screen if not authenticated
  - Drag and drop file upload interface
  - File type validation (PDF, DOCX)
  - Version input field
  - Upload progress indicator

### AnalyzeResumePage (`/analyze`)
- **Component:** `src/pages/AnalyzeResumePage.jsx`
- **Features:**
  - Checks for authentication token
  - Shows lock screen if not authenticated
  - Resume ID input (auto-filled from last upload)
  - Job title input
  - Job description textarea
  - Analyze button with loading state
  - Load last analysis button
  - Analysis results card display

---

## Testing Pages Without Backend

**Note:** The UI will display, but:
- ✅ You can see all the beautiful UI components
- ✅ You can navigate between pages
- ✅ Forms will display
- ❌ API calls will fail (you'll see error messages)
- ❌ Login/Upload/Analysis won't work without backend

---

## Example: View Only the Upload Page

1. Start the server: `npm run dev`
2. Open browser: `http://localhost:5173/upload`
3. You'll see the upload page UI (even without backend)

---

## Example: View Only the Analyze Page

1. Start the server: `npm run dev`
2. Open browser: `http://localhost:5173/analyze`
3. You'll see the analyze page UI (even without backend)

---

## Stopping the Server

Press `CTRL+C` in the terminal to stop the development server.


