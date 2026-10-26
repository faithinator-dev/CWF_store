# CWF Store

**A personal app store and portfolio platform** — browse, preview, and download APKs for apps built by Faith Toluwanimi (CWF).

Live demo: [https://cwf-store.vercel.app](https://cwf-store.vercel.app) *(update with your actual URL)*

---

## What is this?

CWF Store is a self-hosted app store backend + frontend, inspired by the App Store UI.
It lets you:

- 🗂️ List and showcase your Flutter/Android apps with icons, screenshots, and metadata
- ⬇️ Serve APK downloads directly (tracked with download analytics)
- ⭐ Collect star ratings and comments from users
- 🔐 Manage everything through a built-in Admin Panel
- 📊 Track installs, unique downloaders, and site visits

---

## Stack

| Layer       | Technology                    |
|-------------|-------------------------------|
| Backend     | Node.js + Express             |
| Database    | MongoDB (Mongoose)            |
| Auth        | JWT (Bearer tokens)           |
| Frontend    | React (bundled via Vite/esbuild into `public/store.js`) |
| File upload | Multer (APKs)                 |
| Deploy      | Vercel / Railway / Render / Any Node host |

---

## Project Structure

```
CWF Store/
├── applications/          ← Per-app asset folders (icons, APKs, screenshots)
│   ├── README.md          ← Guide: how to add a new app
│   └── sqi-chessclub-app/
│       ├── icon.png
│       ├── app.apk        (git-ignored — upload after deploy)
│       └── info.md
│
├── public/                ← Static files served to the browser
│   ├── index.html         ← Main store frontend (SPA root)
│   ├── store.js           ← Compiled React bundle
│   ├── store.css
│   ├── admin.html         ← Admin panel (served at /admin)
│   ├── admin.js / admin.css
│   ├── account.html       ← Login/register (served at /login)
│   ├── account.js / account.css
│   ├── applications/      ← Icons/assets mirrored here for fast static serving
│   └── list.json          ← App catalog seed file (auto-imported to MongoDB on start)
│
├── server.js              ← Main Express server + API
├── package.json
├── .env                   ← Local environment (git-ignored)
├── .env.example           ← Template for environment variables
└── .gitignore
```

---

## Quick Start (Local)

### 1. Clone & install
```bash
git clone https://github.com/your-username/cwf-store.git
cd cwf-store
npm install
```

### 2. Configure environment
Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

### 3. Run
```bash
npm run dev        # development (auto-reload)
npm start          # production
```

Open [http://localhost:3000](http://localhost:3000) — the homepage loads directly.

---

## Environment Variables

| Variable         | Required | Description                                     |
|-----------------|----------|-------------------------------------------------|
| `MONGODB_URI`   | Yes      | MongoDB connection string (Atlas or local)       |
| `JWT_SECRET`    | Yes      | Random string ≥ 32 chars for token signing       |
| `JWT_EXPIRES_IN`| No       | Token lifetime, default `7d`                     |
| `PORT`          | No       | HTTP port, default `3000`                        |
| `ADMIN_EMAIL`   | No       | Auto-creates an admin account on first run       |
| `ADMIN_PASSWORD`| No       | Password for the auto-created admin              |
| `ADMIN_NAME`    | No       | Display name for the auto-created admin          |
| `NODE_ENV`      | No       | `production` enables combined logging & caching  |
| `MAX_APK_BYTES` | No       | Max upload size in bytes, default 500 MB         |
| `TRUST_PROXY`   | No       | Express trust proxy hops, default `1`            |

---

## API Reference

Base URL: `/api/v1`  
Full OpenAPI spec: [`GET /api/openapi.json`](http://localhost:3000/api/openapi.json)

| Method | Endpoint                        | Auth     | Description                        |
|--------|---------------------------------|----------|------------------------------------|
| GET    | `/api/v1/health`                | —        | Server + DB status                 |
| GET    | `/api/v1/apps`                  | —        | List/search apps (`?q=&category=`) |
| GET    | `/api/v1/apps/:slug`            | —        | App detail + comments              |
| GET    | `/api/v1/apps/:slug/download`   | Optional | Download APK (tracked)             |
| GET    | `/api/v1/apps/:slug/comments`   | —        | Paginated comments                 |
| POST   | `/api/v1/apps/:slug/comments`   | User     | Post a comment + rating            |
| POST   | `/api/v1/auth/register`         | —        | Create account                     |
| POST   | `/api/v1/auth/login`            | —        | Login → JWT                        |
| GET    | `/api/v1/auth/me`               | User     | Current user info                  |
| POST   | `/api/v1/analytics/visit`       | —        | Track page visit                   |
| GET    | `/api/v1/admin/overview`        | Admin    | Dashboard stats                    |
| GET    | `/api/v1/admin/apps`            | Admin    | All apps (incl. inactive)          |
| POST   | `/api/v1/admin/apps`            | Admin    | Create app                         |
| PUT    | `/api/v1/admin/apps/:slug`      | Admin    | Update app                         |
| DELETE | `/api/v1/admin/apps/:slug`      | Admin    | Soft-delete app                    |
| POST   | `/api/v1/admin/apps/:slug/apk`  | Admin    | Upload APK file                    |
| GET    | `/api/v1/admin/comments`        | Admin    | Moderate comments                  |
| PATCH  | `/api/v1/admin/comments/:id`    | Admin    | Approve / hide comment             |
| DELETE | `/api/v1/admin/comments/:id`    | Admin    | Delete comment                     |
| GET    | `/api/v1/admin/users`           | Admin    | List users                         |

---

## Adding a New App

See [`applications/README.md`](applications/README.md) for the full guide.

Short version:

1. Create `applications/<slug>/` with `icon.png`
2. Add the app to `public/list.json`
3. Restart the server — it auto-seeds to MongoDB
4. Upload the APK via `/admin` after the server is running

---

## Deploying to GitHub + Hosting

### Push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/your-username/cwf-store.git
git push -u origin main
```

> `.env` and `*.apk` files are excluded from git automatically.

### Deploy to Vercel
```bash
npm i -g vercel
vercel
```
Set environment variables in the Vercel dashboard (Settings → Environment Variables).

### Deploy to Railway / Render
- Connect your GitHub repo
- Set environment variables from the table above
- Build command: *(none)*
- Start command: `npm start`

---

## License

MIT — do what you want, give credit if you share.

| Variable         | Required | Description                                     |
|-----------------|----------|-------------------------------------------------|
| `MONGODB_URI`   | Yes      | MongoDB connection string (Atlas or local)       |
| `JWT_SECRET`    | Yes      | Random string ≥ 32 chars for token signing       |
| `JWT_EXPIRES_IN`| No       | Token lifetime, default `7d`                     |
| `PORT`          | No       | HTTP port, default `3000`                        |
| `ADMIN_EMAIL`   | No       | Auto-creates an admin account on first run       |
| `ADMIN_PASSWORD`| No       | Password for the auto-created admin              |
| `ADMIN_NAME`    | No       | Display name for the auto-created admin          |
| `NODE_ENV`      | No       | `production` enables combined logging & caching  |
| `MAX_APK_BYTES` | No       | Max upload size in bytes, default 500 MB         |
| `TRUST_PROXY`   | No       | Express trust proxy hops, default `1`            |

---

## API Reference

Base URL: `/api/v1`  
Full OpenAPI spec: [`GET /api/openapi.json`](http://localhost:3000/api/openapi.json)

| Method | Endpoint                        | Auth     | Description                        |
|--------|---------------------------------|----------|------------------------------------|
| GET    | `/api/v1/health`                | —        | Server + DB status                 |
| GET    | `/api/v1/apps`                  | —        | List/search apps (`?q=&category=`) |
| GET    | `/api/v1/apps/:slug`            | —        | App detail + comments              |
| GET    | `/api/v1/apps/:slug/download`   | Optional | Download APK (tracked)             |
| GET    | `/api/v1/apps/:slug/comments`   | —        | Paginated comments                 |
| POST   | `/api/v1/apps/:slug/comments`   | User     | Post a comment + rating            |
| POST   | `/api/v1/auth/register`         | —        | Create account                     |
| POST   | `/api/v1/auth/login`            | —        | Login → JWT                        |
| GET    | `/api/v1/auth/me`               | User     | Current user info                  |
| POST   | `/api/v1/analytics/visit`       | —        | Track page visit                   |
| GET    | `/api/v1/admin/overview`        | Admin    | Dashboard stats                    |
| GET    | `/api/v1/admin/apps`            | Admin    | All apps (incl. inactive)          |
| POST   | `/api/v1/admin/apps`            | Admin    | Create app                         |
| PUT    | `/api/v1/admin/apps/:slug`      | Admin    | Update app                         |
| DELETE | `/api/v1/admin/apps/:slug`      | Admin    | Soft-delete app                    |
| POST   | `/api/v1/admin/apps/:slug/apk`  | Admin    | Upload APK file                    |
| GET    | `/api/v1/admin/comments`        | Admin    | Moderate comments                  |
| PATCH  | `/api/v1/admin/comments/:id`    | Admin    | Approve / hide comment             |
| DELETE | `/api/v1/admin/comments/:id`    | Admin    | Delete comment                     |
| GET    | `/api/v1/admin/users`           | Admin    | List users                         |

---

## Adding a New App

See [`applications/README.md`](applications/README.md) for the full guide.

Short version:

1. Create `applications/<slug>/` with `icon.png`
2. Add the app to `public/list.json`
3. Restart the server — it auto-seeds to MongoDB
4. Upload the APK via `/admin` after the server is running

---

## Deploying to GitHub + Hosting

### Push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/your-username/cwf-store.git
git push -u origin main
```

> `.env` and `*.apk` files are excluded from git automatically.

### Deploy to Vercel
```bash
npm i -g vercel
vercel
```
Set environment variables in the Vercel dashboard (Settings → Environment Variables).

### Deploy to Railway / Render
- Connect your GitHub repo
- Set environment variables from the table above
- Build command: *(none)*
- Start command: `npm start`

---

## License

MIT — do what you want, give credit if you share.

#   C W F _ s t o r e  
 