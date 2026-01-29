# How to Run Only the Frontend UI

## Quick Steps to Show Only the UI

### Step 1: Navigate to Client Directory

Open PowerShell or Command Prompt and run:

```powershell
cd C:\Users\Kirthana\OneDrive\Desktop\resume_analyser\ai-resume-analyzer\client
```

### Step 2: Install Dependencies (First Time Only)

If you haven't installed dependencies yet:

```powershell
npm install
```

### Step 3: Start the Frontend Development Server

```powershell
npm run dev
```

### Step 4: Open in Browser

Once the server starts, you'll see:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
```

**Open your browser and go to:** http://localhost:5173

---

## What You'll See

✅ **The UI will load and display:**
- Login/Register page
- Navigation bar
- All UI components and styling

⚠️ **Note:** 
- The UI will be visible and functional for navigation
- **API calls will fail** if backend is not running (you'll see error messages)
- You can still see the beautiful UI design and navigate between pages

---

## Alternative: Build and Preview Static UI

If you want to see a production build of the UI:

```powershell
# Build the frontend
npm run build

# Preview the built version
npm run preview
```

---

## Stopping the Server

Press `CTRL+C` in the terminal to stop the development server.

---

## Troubleshooting

### Port 5173 Already in Use
- Kill the process using port 5173, or
- Change the port in `vite.config.js`

### npm install fails
- Make sure Node.js is installed: `node --version`
- Try deleting `node_modules` folder and `package-lock.json`, then run `npm install` again

### UI loads but shows errors
- This is normal if backend is not running
- The UI will still display, but API calls will fail
- To make it fully functional, you need to start the backend server too

---

## Full Functionality

To make the UI fully functional (with working login, upload, analysis):
- You need to start the backend server as well
- See `EXECUTION_GUIDE.md` for complete setup instructions


