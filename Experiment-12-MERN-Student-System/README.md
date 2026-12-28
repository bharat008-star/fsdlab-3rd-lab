# Experiment 12: Student Management System Using MERN, Docker and Render (Value Added)

## Aim
Build a Student Management System using React (Vite), Express, and MongoDB, containerize the backend with Docker, and deploy on Render.

## Steps to Run Locally
**Backend:**
```bash
cd Experiment-12-MERN-Student-System/backend
npm install
cp .env.example .env
npm start
```
**Frontend:**
```bash
cd Experiment-12-MERN-Student-System/frontend
npm install
cp .env.example .env
npm run dev
```

## Result
Deployed and verified end-to-end on **Render (Free tier)** + **MongoDB Atlas (`Cluster0`, M0 Free)**, as well as locally:

### Live Deployment
- **Frontend App (UI):** https://fsd-student-management-frontend.onrender.com (Static Site, Free)
  - Build command: `npm install && npm run build` | Publish directory: `dist`
  - Environment variable: `VITE_API_BASE_URL=https://fsd-student-api-backend.onrender.com`
- **Backend API (Docker, Free):** https://fsd-student-api-backend.onrender.com
  - Environment variables: `MONGODB_URI` (Atlas `studentDB`), `CLIENT_ORIGIN=https://fsd-student-management-frontend.onrender.com`
  - Logs confirmed: `MongoDB connected`, `Backend running on port 10000`, `Your service is live`.
  - **Health Check:** https://fsd-student-api-backend.onrender.com/health → `200 OK` (`{"status":"ok"}`)
  - **Students API:** https://fsd-student-api-backend.onrender.com/api/students → `200 OK` (JSON list from MongoDB Atlas)
  - *Note: Visiting the backend root `/` directly returns Express's default `Cannot GET /` because only `/health` and `/api/students` routes are defined—use the frontend URL above for the UI.*
- **End-to-End Persistence Test (Live):**
  - **Add & View:** Added student `ECE120 - Priya Nair (21) - ECE` through the deployed frontend form, refreshed `https://fsd-student-management-frontend.onrender.com`, and confirmed it persisted from MongoDB Atlas (`GET /api/students` → `200 OK`, no CORS errors).
  - **Delete:** Added temporary student `TMP999 - Temp Delete Test (20) - ECE`, refreshed to confirm it persisted alongside `ECE120`, clicked **Delete** on `TMP999` (status message: `Student deleted`), refreshed again, and confirmed `TMP999` remained deleted while `ECE120 - Priya Nair (21) - ECE` stayed intact.
  - Genuine browser screenshot saved to `output/Experiment-12.png`.

### Local & Docker Build Verification
- Backend Docker image build from `backend/`: `docker build -t sms-backend .` → `sms-backend:latest` (`228MB`, `node:20-alpine`, `npm ci --omit=dev`).
- Frontend production build: `npm run build` (`dist/index.html`, `dist/assets/index-CeZ8kuyt.js` built in `1.23s`).
- Verified locally against local MongoDB (`mongodb://127.0.0.1:27017/studentDB`), adding and deleting test record `ECE120` cleanly.
