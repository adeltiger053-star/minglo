# Minglo (Random Video Chat)

## Structure
```
mingo/
  backend/
  frontend/
  README.md
```

## Local run (Backend)
```
cd backend
cp .env.example .env
npm install
npm run dev
```
Social login (optional):
- Google: set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`
- Facebook: set `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET`, `FACEBOOK_CALLBACK_URL`
Email features (optional):
- Set SMTP env vars to enable verification and reset emails: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`

Security:
- CSRF protection is enabled; the frontend automatically fetches a CSRF token via `/api/security/csrf`.

## Local run (Frontend)
```
cd frontend
cp .env.example .env
npm install
npm run dev
```
Frontend uses TailwindCSS + Framer Motion + i18next. No extra env vars are required for UI only.

## Google Cloud Run (Backend)
1. From `backend/`, build and deploy:
```
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/minglo-backend

gcloud run deploy minglo-backend \
  --image gcr.io/YOUR_PROJECT_ID/minglo-backend \
  --platform managed \
  --region YOUR_REGION \
  --allow-unauthenticated \
  --set-env-vars MONGO_URI=...,JWT_SECRET=...,SESSION_SECRET=...,CLIENT_ORIGIN=...,TRIAL_MINUTES=15
```
2. Optionally apply the sample service config in `backend/cloudrun.service.yaml`.
3. Scripts: `backend/scripts/deploy-cloudrun.ps1` or `backend/scripts/deploy-cloudrun.sh`.

## Frontend deploy (Vercel/Netlify)
- Set environment variables from `frontend/.env.example` in the UI.
- Build command: `npm run build`
- Output directory: `dist`
- Optional configs: `frontend/vercel.json`, `frontend/netlify.toml`.
- CLI scripts: `frontend/scripts/deploy-vercel.ps1`, `frontend/scripts/deploy-netlify.ps1`.

## Free deploy + remote development
Recommended free MVP stack:
- Frontend: Vercel Hobby
- Backend: Render free web service
- Database: MongoDB Atlas M0
- Remote development: GitHub repo + GitHub Codespaces or any machine that can pull the repo

### 1) Push the repo to GitHub
```bash
git init
git add .
git commit -m "Initial Minglo deploy setup"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/minglo.git
git push -u origin main
```

### 2) Deploy backend on Render
- Create a new Web Service from the GitHub repo.
- Render can read the root `render.yaml` and create the backend service automatically.
- Service root: `backend`
- Build command: `npm install`
- Start command: `npm start`

Set these env vars in Render:
```env
NODE_ENV=production
MONGO_URI=your_mongodb_atlas_uri
CLIENT_ORIGIN=https://your-frontend-domain.vercel.app
SESSION_SECRET=strong_random_secret
JWT_SECRET=strong_random_secret
TRIAL_MINUTES=15
```

Optional social login callback examples:
```env
GOOGLE_CALLBACK_URL=https://your-backend-name.onrender.com/api/auth/google/callback
FACEBOOK_CALLBACK_URL=https://your-backend-name.onrender.com/api/auth/facebook/callback
```

### 3) Deploy frontend on Vercel
- Import the same GitHub repo into Vercel.
- Set the root directory to `frontend`.
- Build command: `npm run build`
- Output directory: `dist`

Set these env vars in Vercel:
```env
VITE_API_URL=https://your-backend-name.onrender.com
VITE_WS_URL=https://your-backend-name.onrender.com
VITE_STUN_URL=stun:stun.l.google.com:19302
VITE_TURN_URL=
VITE_TURN_USER=
VITE_TURN_PASS=
```

### 4) Update Render after Vercel gives you the frontend URL
- Copy the final Vercel domain.
- Update `CLIENT_ORIGIN` in Render to that exact URL.
- Redeploy the backend once.

### 5) Remote development workflow
- Push changes to GitHub from any machine.
- Vercel and Render redeploy automatically on every push to `main`.
- For browser-based remote dev, open the repo in GitHub Codespaces.
- For local IDE remote work, clone the repo on any other machine and keep the same env vars.

## TURN (Coturn quick setup)
1. Install coturn on your VPS.
2. Enable long-term credentials and set a user/pass.
3. Open UDP/TCP 3478 and relay ports (e.g., 49160-49200).
4. Put the TURN details in `frontend/.env`.

Example `/etc/turnserver.conf` (edit values):
```
listening-port=3478
fingerprint
lt-cred-mech
user=minglo:StrongPassHere
realm=minglo.yourdomain.com
server-name=minglo.yourdomain.com
min-port=49160
max-port=49200
```

---

## Notes
- Guests get 15 minutes per day. Usage is tracked server-side by session ID + IP + client ID.
- Admin panel is protected by `role: "admin"` in the JWT user payload.
- Optional reCAPTCHA v3: set `RECAPTCHA_SECRET` in backend and `VITE_RECAPTCHA_SITE_KEY` in frontend.
