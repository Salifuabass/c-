# XAMPP (Local) + Render (Production) — Complete Setup

Do **Part A** on your laptop for development and defense demos.  
Do **Part B** once when you want the live website to work for everyone.

---

## Part A — Local with XAMPP (your laptop)

### A1. Start XAMPP
1. Open **XAMPP Control Panel**
2. Click **Start** on **MySQL** (Apache is optional)
3. phpMyAdmin: http://localhost/phpmyadmin

### A2. Database (already done if you ran the commands)
```powershell
cd C:\Users\pc\Desktop\WORK\artisan\backend
npm install
npm run db:init    # creates artisan_db + tables
npm run db:seed    # demo users & data
```

**XAMPP `.env` settings** (in `backend/.env`):
```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=artisan_db
```

### A3. Run the app
```powershell
# Terminal 1 — backend
cd backend
npm run dev          # http://localhost:5000

# Terminal 2 — frontend
cd frontend
npm run dev          # http://localhost:5173
```

### A4. Log in
Open **http://localhost:5173**

| Role | Email | Password |
|------|--------|----------|
| Admin | admin@artisan.gh | Passw0rd! |
| Client | client1@artisan.gh | Passw0rd! |
| Artisan | artisan1@artisan.gh | Passw0rd! |

---

## Part B — Deploy to Render (live site)

Render hosts the **API**. MySQL must be **cloud** (Render cannot use XAMPP on your laptop).

### B1. Create cloud MySQL (Aiven — free trial)
1. Go to https://aiven.io → sign up
2. **Create service** → **MySQL**
3. Copy connection info and build:
   ```text
   mysql://USER:PASSWORD@HOST:PORT/DATABASE
   ```

### B2. Create tables in cloud MySQL (run once on your laptop)
```powershell
cd C:\Users\pc\Desktop\WORK\artisan\backend

$env:DATABASE_URL="mysql://USER:PASSWORD@HOST:PORT/DATABASE"
$env:DB_SSL="true"
npm run db:migrate
npm run db:seed
```

### B3. Deploy API on Render
1. https://dashboard.render.com → **New** → **Blueprint**
2. Connect repo: https://github.com/khobie/jala
3. Set environment variables for **jala-api**:

| Variable | Value |
|----------|--------|
| `DATABASE_URL` | Your Aiven MySQL URL |
| `CLIENT_URL` | `https://jala-coral.vercel.app,http://localhost:5173` |
| `JWT_SECRET` | Long random string |
| `DB_SSL` | `true` |
| `NODE_ENV` | `production` |
| `SMS_PROVIDER` | `console` |

4. Deploy → note your API URL: `https://jala-api.onrender.com` (name may vary)

### B4. Connect Vercel frontend
1. https://vercel.com → your **jala** project
2. **Settings → Environment Variables**
3. Add: `VITE_API_URL` = `https://YOUR-API-NAME.onrender.com`
4. **Redeploy**

### B5. Test live
- Frontend: https://jala-coral.vercel.app
- API health: `https://YOUR-API-NAME.onrender.com/api/health`

---

## Quick reference

| | Local (XAMPP) | Production (Render) |
|---|---------------|---------------------|
| MySQL | XAMPP on laptop | Aiven / PlanetScale |
| Backend | `npm run dev` :5000 | Render Web Service |
| Frontend | `npm run dev` :5173 | Vercel |
| DB setup | `npm run db:init` + `db:seed` | `npm run db:migrate` + `db:seed` |

---

## Troubleshooting

**XAMPP MySQL won't start** — port 3306 in use (stop Docker: `docker compose down`)

**Render API works but Vercel shows no data** — check `VITE_API_URL` on Vercel and redeploy

**CORS error on live site** — add your Vercel URL to `CLIENT_URL` on Render

**First Render request slow** — free tier cold start (~30 sec); normal for demos
