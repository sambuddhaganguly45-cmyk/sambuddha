# SHAPE UP — Gym Website (Full-Stack)

Bold yellow + black gym website for SHAPE UP Fitness Studio (Kolkata).
React 19 frontend, FastAPI backend, MongoDB, with admin CMS for managing
gallery photos & videos, trainers, packages, reviews, branches, owner profile,
hero images, and more.

---

## ⚡ Quick start (Docker — one command)

Requires: **Docker Desktop** (or Docker Engine + Compose).

```bash
docker compose up --build
```

When it finishes building (first run takes a few minutes):

| Service  | URL                      |
|----------|--------------------------|
| Frontend | http://localhost:3000    |
| Backend  | http://localhost:8001/api|
| MongoDB  | localhost:27017          |

To stop:
```bash
docker compose down
```

To reset all data:
```bash
docker compose down -v
```

> Image uploads use Emergent Object Storage. Set `EMERGENT_LLM_KEY` in
> `docker-compose.yml` (or pass via env) for uploads to work. Without it,
> the rest of the site still works; only image uploads will return errors.

---

## 🛠 Manual setup (no Docker)

### Prerequisites
- Python 3.11+
- Node 20+ and Yarn
- MongoDB running locally on `mongodb://localhost:27017`

### 1. Backend
```bash
cd backend
python -m venv .venv
source .venv/bin/activate                  # Windows: .venv\Scripts\activate
pip install --extra-index-url https://d33sy5i8bnduwe.cloudfront.net/simple/ -r requirements.txt
cp .env.example .env                       # then edit values
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

### 2. Frontend
```bash
cd frontend
yarn install
cp .env.example .env                       # ensure REACT_APP_BACKEND_URL points to your backend
yarn start
```

Frontend opens at http://localhost:3000.

---

## 🔐 Default admin credentials

The first time the backend starts, it auto-seeds an admin user.

| Email                            | Password   |
|----------------------------------|------------|
| sambuddhaganguly45@gmail.com     | gublu&2009 |

Change them from the **Admin** modal → "Change Creds".

---

## 🧱 Project structure

```
.
├── backend/
│   ├── server.py            FastAPI app — all /api endpoints
│   ├── requirements.txt
│   ├── .env.example
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── App.js           Routes + layout
│   │   ├── sections/        Hero/About/Classes/Membership/Packages/Gallery/Owner/Reviews/Contact
│   │   ├── ImageAdjuster.jsx  Crop/zoom/rotate uploader
│   │   ├── Editable.jsx     Inline admin edit
│   │   ├── ContentContext.jsx  Loads /api/content into context
│   │   ├── AdminAuth.jsx    Admin login modal + JWT helpers
│   │   ├── Social.jsx       Facebook/Instagram icons
│   │   ├── data.js          Phones, branches, classes
│   │   ├── utils.jsx        API URL, helpers, Section/SectionTitle
│   │   ├── App.css / index.css  Theme + fonts (Bebas Neue / Montserrat / Sui Generis fallback)
│   │   └── components/ui/   Shadcn primitives
│   ├── package.json
│   ├── .env.example
│   └── Dockerfile
├── memory/
│   ├── PRD.md
│   └── test_credentials.md
├── docker-compose.yml
└── README.md (this file)
```

---

## 🔌 API surface

All routes are prefixed with `/api`.

| Method | Route                                | Auth  | Description |
|--------|--------------------------------------|-------|-------------|
| GET    | /api/                                | —     | health |
| POST   | /api/admin/login                     | —     | login → JWT |
| POST   | /api/admin/change-credentials        | —     | requires current creds |
| POST   | /api/upload                          | admin | generic file upload (Object Storage) |
| GET    | /api/files/{path}                    | —     | serve uploaded file |
| GET / POST / DELETE | /api/gallery             | mixed | photo CRUD |
| GET / POST / DELETE | /api/videos              | mixed | video CRUD |
| GET / POST / PUT / DELETE | /api/trainers      | mixed | trainer CRUD + photo replace |
| GET / POST / DELETE | /api/reviews             | mixed | reviews (POST public) |
| GET / POST / PUT / DELETE | /api/packages      | mixed | package CRUD |
| POST   | /api/packages/{id}/feature           | admin | toggle pin-on-home |
| GET / PUT | /api/owner                        | mixed | owner image + description |
| PUT    | /api/excellence-image                | admin | "25+ years excellence" image |
| GET / PUT | /api/content                      | mixed | inline-edit content store |
| PUT    | /api/logo                            | admin | brand logo image |
| POST   | /api/enquiry                         | —     | contact form (saves + optional SMTP) |

JWT is required as `Authorization: Bearer <token>` for admin routes.

---

## 🎨 Theme

- Colors: pure black (#050505) + bright yellow (#FFE600)
- Fonts: **Bebas Neue** (display), **Montserrat** (body), Sui Generis fallback
- Yellow text-glow on key headings, prices, and stats
- Smooth scale-on-hover for cards
- Trainer ticker (CSS marquee at 30s)

---

## 🚀 Going live

The Emergent platform offers one-click deployment which removes the
"Made with Emergent" badge automatically. Click **Deploy** in the workspace.

Self-hosting (Render, Railway, DigitalOcean, AWS, etc.):

1. Spin up MongoDB (Atlas free tier works).
2. Deploy backend container; set env vars from `backend/.env.example`.
3. Build the frontend with `REACT_APP_BACKEND_URL` pointing at your backend
   public URL, then host the static `build/` folder (Netlify, Vercel, S3+CF, nginx).
4. Make sure the frontend domain is in `CORS_ORIGINS` on the backend.
5. (Optional) configure SMTP for direct enquiry emails.

---

## 📝 License

Proprietary — © SHAPE UP Fitness Studio. All rights reserved.
