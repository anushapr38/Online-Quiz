# ⚡ QuizArena — Online Quiz Platform

A full-stack online quiz platform with authentication, 6 quiz categories, leaderboards, and history tracking.

## Features
- ✅ Register / Login with JWT auth + bcrypt password hashing
- ✅ 6 categories: General, Science, History, Tech, Math, Sports
- ✅ 30-second countdown timer per question
- ✅ Live score tracking during quiz
- ✅ Result page with accuracy & time stats
- ✅ Personal history dashboard
- ✅ Global leaderboard
- ✅ Responsive mobile-friendly UI

## Deploy on Render.com

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/quiz-platform.git
git push -u origin main
```

### 2. Create Web Service on Render
1. Go to https://render.com → **New Web Service**
2. Connect your GitHub repo
3. Configure:
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
   - **Environment:** Node

### 3. Add Environment Variables on Render
Go to your service → **Environment** tab and add:

| Key | Value |
|-----|-------|
| `MONGO_URI` | `mongodb+srv://anushapr39_db_user:...` |
| `JWT_SECRET` | `your_random_secret_string_here` |
| `PORT` | `3000` |

### 4. Deploy
Click **Create Web Service** — Render will build and deploy automatically!

## Local Development
```bash
npm install
cp .env.example .env  # Edit with your values
npm run dev
```
Visit: http://localhost:3000
