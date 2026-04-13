# Sketch2DXF Elite — Deployment Guide

## Architecture
- **Frontend** → Cloudflare Pages (free)
- **Backend + Python AI** → Railway

---

## Step 1: Deploy Backend to Railway

1. Push this repo to GitHub.
2. Go to https://railway.app → New Project → Deploy from GitHub repo.
3. Select the repo. Railway auto-detects `railway.toml`.
4. In Railway dashboard → your service → **Variables**, add:
   ```
   ALLOWED_ORIGIN=https://your-app.pages.dev
   ```
   (You'll get this URL after Step 2 — come back and set it.)
5. Railway will build and deploy. Copy your Railway URL, e.g.:
   `https://sketch2dxf-api.up.railway.app`

---

## Step 2: Deploy Frontend to Cloudflare Pages

1. Go to https://dash.cloudflare.com → Pages → Create a project.
2. Connect your GitHub repo.
3. Set **build settings**:
   - Framework preset: `None`
   - Build command: *(leave empty)*
   - Build output directory: `frontend`
4. Under **Environment variables**, add:
   ```
   SKETCH2DXF_BACKEND_URL=https://sketch2dxf-api.up.railway.app
   ```
5. Deploy. Cloudflare gives you a `*.pages.dev` URL instantly.

---

## Step 3: Wire them together

1. Copy your `*.pages.dev` URL back into Railway as `ALLOWED_ORIGIN`.
2. In `frontend/index.html`, replace `YOUR_RAILWAY_URL` with your actual Railway URL
   (or use the Cloudflare Pages env variable approach below).

### Using Cloudflare Pages env variable (recommended)

Add a `_worker.js` or use Pages Functions to inject the backend URL at build time,
OR simply hardcode the Railway URL directly in `index.html` — Railway URLs are stable.

---

## Local Development

```bash
# Backend
cd backend
npm install
pip install ezdxf opencv-python numpy
ALLOWED_ORIGIN=http://localhost:8080 node server.js

# Frontend — just open frontend/index.html in a browser
# or serve with: npx serve frontend -l 8080
```
