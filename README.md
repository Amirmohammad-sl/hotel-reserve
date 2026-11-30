# Hotel Booking — Web Programming Course Project

Django + PostgreSQL backend, React + Vite + Tailwind frontend. Built by two operators with AI agents (Antigravity).

## Start here
1. Read `docs/USAGE_GUIDE_FA.md` (Persian guide to the kit and the command cycle).
2. Open this folder in Antigravity. Run `/bootstrap`, then `/sync`, then `/next`.
3. Project plan: `docs/PLAN.md` · tasks: `docs/tasks/` · board: `python scripts/board.py --me`.

## Backend quick start

1. **Prerequisites**: Python 3.12+ and PostgreSQL 16+ running locally or via Docker (`docker compose up -d`).
2. **Environment configuration**:
   ```bash
   cp .env.example backend/.env
   # Edit backend/.env if your PostgreSQL credentials differ
   ```
3. **Virtual environment & dependencies**:
   ```bash
   cd backend
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # Linux / macOS:
   source .venv/bin/activate

   pip install -r requirements.txt
   ```
4. **Database migration & verification**:
   ```bash
   python manage.py check
   python manage.py migrate
   python manage.py test
   ```
5. **Run development server**:
   ```bash
   python manage.py runserver
   # Health check: curl http://localhost:8000/api/health/
   ```
## Frontend quick start

1. **Prerequisites**: Node.js 20+ and npm.
2. **Install dependencies**:
   ```bash
   cd frontend
   npm install  # or npm ci
   ```
3. **Run development server**:
   ```bash
   npm run dev
   # Server starts at http://localhost:5173 (proxies /api -> http://localhost:8000)
   ```
4. **Lint and build verification**:
   ```bash
   npm run lint
   npm run build
   ```
## Demo accounts / seed data (P2-10 + UI/data expansion)

Populate the database with course-required test fixtures (2 managers, 5 guests, 18 hotels across 8 cities, 39 room types, discount codes, 21 bookings):

```bash
# From backend directory with venv activated:
python manage.py seed_demo

# To wipe existing demo records and reseed from scratch:
python manage.py seed_demo --reset
```

### Pre-configured Demo Users

| Username | Email | Password | Role | Description |
|---|---|---|---|---|
| `manager1` | `manager1@hotel.com` | `Manager123!` | Manager | Owns 9 hotels in Tehran, Isfahan, Mashhad, and Tabriz |
| `manager2` | `manager2@hotel.com` | `Manager123!` | Manager | Owns 9 hotels in Shiraz, Yazd, Kish, and Ramsar |
| `guest1` | `guest1@test.com` | `Guest123!` | Guest | Verified guest user with past/current/future bookings |
| `guest2` | `guest2@test.com` | `Guest123!` | Guest | Verified guest user with past/current/future bookings |
| `guest3` | `guest3@test.com` | `Guest123!` | Guest | Verified guest user with past/current/future bookings |
| `guest4` | `guest4@test.com` | `Guest123!` | Guest | Verified guest user with past/current/future bookings |
| `guest5` | `guest5@test.com` | `Guest123!` | Guest | Verified guest user with past/current/future bookings |

### Demo Hotels & Cities

- **Tehran (تهران)**: هتل اسپیناس پالاس (5★), هتل پارسیان آزادی (5★), هتل بین‌المللی اسپیناس بلوار (5★)
- **Isfahan (اصفهان)**: هتل عباسی (5★), هتل بین‌المللی کوثر (5★), هتل سنتی قصر منشی (4★)
- **Mashhad (مشهد)**: هتل مجلل درویشی (5★), هتل بین‌المللی پارس مشهد (5★)
- **Tabriz (تبریز)**: هتل صخره‌ای لاله کندوان (5★)
- **Shiraz (شیراز)**: هتل بزرگ چمران (5★), هتل هما شیراز (5★), هتل الیزه شیراز (4★)
- **Yazd (یزد)**: هتل داد یزد (4★), هتل پارسیان صفائیه یزد (5★), هتل باغ مشیرالممالک (4★)
- **Kish (کیش)**: هتل دریایی ترنج کیش (5★), هتل بزرگ داریوش کیش (5★)
- **Ramsar (رامسر)**: هتل قدیم و جدید رامسر (4★)


## Session management & maintenance (P3-06)

Authentication uses database-backed sessions (`django.contrib.sessions.backends.db`) with secure cookies:
- **Security Flags**: `HttpOnly=True` (guards against XSS), `SameSite=Lax` (guards against CSRF), and `Secure=True` in production (`DEBUG=False`).
- **Session Duration & Remember-Me**: Standard session cookie (expires when browser closes) if `remember_me=False`; 14 days (`SESSION_COOKIE_AGE=1209600`) if `remember_me=True`.
- **Session Flush**: Complete session invalidation and deletion from DB upon `/api/auth/logout/`.
- **Maintenance Command (`clearsessions`)**:
  Database-backed sessions accumulate expired records over time in `django_session`. Clean them periodically with:
  ```bash
  python manage.py clearsessions
  ```
  In production, this should be scheduled as a daily cron job.

## Branch model
See `docs/PHASE_BRANCHES.md` (stacked phase branches; `main` = delivered phases only).
