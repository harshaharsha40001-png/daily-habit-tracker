# DailyTrack

Python-first daily consistency tracking web application. React/TypeScript frontend, FastAPI backend, SQLite persistence. No paid APIs or API keys required.

## Important architecture changes from the initial plan

This runnable package uses SQLite rather than PostgreSQL and server-side opaque sessions rather than JWT. SQLite removes external database setup and supports persistent, transactional data. It is suitable for local use and a small single-instance deployment, not a horizontally scaled SaaS. Passwords use Argon2; only hashed random session credentials are stored. CSRF-protected state-changing endpoints use a per-session header token. Categories are optional task labels in this version, not a separate category CRUD entity. Reminder time is displayed/stored only; notifications are not implemented. Styling uses reusable CSS theme tokens rather than Tailwind. These choices keep the package self-contained; PostgreSQL/SQLAlchemy/Alembic migration is a separate future milestone, not implemented here.

## Quickest start: Docker

Install Docker Desktop (including Compose), then from this extracted project directory:

```sh
docker compose up --build
```

Open http://localhost:8080. Register your own account. There are no seeded passwords. Data persists in the Docker volume. Stop with `docker compose down`. `docker compose down -v` permanently deletes stored data.

## Local development

Requirements: Python 3.12+, Node.js 22+, npm. Use two terminal windows.

### Backend

```sh
cd backend
python -m venv .venv
```

Windows PowerShell activation: `.venv\Scripts\Activate.ps1`

macOS/Linux activation: `source .venv/bin/activate`

```sh
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

Database initializes automatically in `backend/data/dailytrack.db`. API docs: http://localhost:8000/docs. Protected mutations need the session cookie, a permitted Origin, and the X-CSRF-Token header returned by login/me. The frontend handles these automatically.

### Frontend (second terminal)

```sh
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 (not the numeric IP). Vite proxies /api to FastAPI on port 8000. If port 5173 is unavailable, free it or update ALLOWED_ORIGINS to the port Vite reports and restart the backend.

### Tests

```sh
cd backend
python -m pytest tests -q
```

```sh
cd frontend
npm run build
```

The package includes analytics unit tests and API integration tests for ownership isolation, CSRF, daily history, and the 15-task cap. CI runs both backend tests and the frontend build.

## Features

- Register/sign in/sign out; isolated accounts
- Dashboard with account-timezone greeting, daily completion ring, daily task controls and streaks
- Add/edit/archive, enable/disable, reorder, category labels and optional reminder time
- Enforced 15-active-task cap in an SQLite immediate write transaction
- Per-date pending/completed/missed status, undo by restoring Pending
- History date picker and previous-day navigation
- 7/30-day bar chart and calendar grid with per-task filters
- Current/longest task streak and all-time individual consistency
- Deterministic descriptive insights; no LLM/API required
- Responsive UI, light/dark mode, loading/error feedback

## Tracking semantics

Tasks begin scheduling on their creation day. Disable/archive stops scheduling from tomorrow: today's tasks remain expected, so disabling cannot inflate today's percentage. Reactivation begins today, or reopens today's interval if disabled today. Periods preserve activation gaps; unplanned days do not count or break a scheduled-day streak. Archived tasks remain in historical views and analytics.

All daily percentages are completed / scheduled, including pending items; a zero-task day is no data, not 0% or 100%. Overall consistency excludes today because today is incomplete. Past unresolved pending/no-record scheduled days are derived as missed when read; records are not bulk-written at midnight. Current streak preserves yesterday's streak while today is pending, but an explicit miss today breaks it. Individual consistency and streaks use all scheduled history; chart ranges use 7/30 days. Daily dashboard stats use seven days.

Historical status correction is permitted for today and the previous 30 days. Future records are rejected. Names/categories in history display the current task metadata; task-name snapshots are not implemented. Dates are account-local calendar facts and timezone changes do not rewrite existing records. There is no overall all-tasks streak in this version: streaks are explicitly per-task, and the dashboard shows the longest task streak.

## Security and deployment notes

- Use HTTPS and COOKIE_SECURE=true on public deployments. Update ALLOWED_ORIGINS to your actual HTTPS origin.
- Session lifetime: seven days, server-side revocable on logout. Cookie is HttpOnly, SameSite=Lax, restricted to /api. CSRF token lives in frontend memory, never localStorage.
- All owned queries are scoped to authenticated user; parameters prevent SQL injection. React escapes displayed text.
- Auth rate limit is process-local. Add reverse-proxy/shared rate limiting before public launch. This package is not security-audited.
- Back up the database/volume. SQLite requires persistent local disk and a single backend instance; do not deploy to ephemeral/serverless disk.
- Password reset, email verification, account deletion, changing passwords, notification delivery, sophisticated audit logs, PostgreSQL migrations, and browser E2E tests are not implemented.
- Date expansion is straightforward and proportional to stored history; optimize with database aggregates/cached summaries before large-scale use.
- npm dependencies are version-ranged, not lockfile-pinned in this package. After a successful local install/build, commit package-lock.json for reproducible installs.

## Manual acceptance checklist

1. Register two accounts; ensure each sees only its own habits/history.
2. Create 15 active tasks; verify task 16 is rejected. Disable one, then create another.
3. Complete and undo a task; verify dashboard count/rate follows.
4. Edit task name/category/reminder and move its order.
5. Disable and archive tasks; verify today retains scheduled expectations and history stays visible.
6. Switch 7/30-day ranges, filter by task, inspect tooltip values and table consistency.
7. Verify empty days show no data; future status records are rejected.
8. Switch light/dark and narrow the viewport to mobile width.
9. Restart backend/Docker; confirm data persists.
10. Test logout, refresh, invalid login and missing CSRF rejection.

## Verification honesty

At package creation, the isolated generation environment lacked FastAPI, Argon2, npm/frontend dependencies and network installation access. Python source compilation, dependency-free analytics tests, SQLite schema initialization, and ZIP integrity checks were run. API integration tests, npm build and Docker startup are included for you/CI to execute but were not run in that environment. Do not interpret the package as an independently verified production deployment.
