# Project Audit Report — `shy_xhaTodo`

**Audit Date:** 2026-12-31  
**Status:** Minimal Non-Destructive Fixes Applied & Compiled Locally (no GitHub push, no Railway redeploy, no DB changes)

---

## 1. Existing Architecture

- **Repository:** `https://github.com/shikha-code0/TODO.git` (branch `main`, commit `da486c4`)
- **Frontend (`frontend/`):** Static multi-page HTML5 / CSS3 / Vanilla JS / Bootstrap 5.3.3 (+ Chart.js on `analytics.html`). No build tool or bundler required.
  - Core logic: `frontend/script.js`
  - Public pages: `index.html`, `login.html`, `signup.html`, `404.html`
  - Protected pages: `dashboard.html`, `analytics.html`, `calendar.html`, `notes.html`, `habits.html`, `pomodoro.html`, `passwords.html`, `profile.html`, `settings.html`
  - API Base URL selection (`frontend/script.js`):
    - Local (`file:`, `localhost`, `127.0.0.1`): `http://localhost:8080/api`
    - Production: `https://todo-production-de49.up.railway.app/api`
- **Actual Backend (`todo-backend/`):** Spring Boot **3.5.4**, Java **17** (`pom.xml` + `system.properties`), Maven Wrapper (`mvnw` / `mvnw.cmd`).
- **Database:** MySQL via Spring Data JPA / Hibernate (`MySQLDialect`).
  - Config: `todo-backend/src/main/resources/application.properties`
  - Tables: `users`, `tasks`, `notes`, `habits`, `password_entries`
- **REST API Endpoints:**
  - `/api/health`: `GET /api/health` *(added)*
  - `/api/auth`: `POST /register`, `POST /login`, `GET /profile?email=`, `PUT /profile`
  - `/api/tasks`: `POST /`, `GET /?email=`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}`, `GET /search?email=&keyword=`, `PUT /{id}/status?status=`, `GET /stats?email=`
  - `/api/notes`: `GET /?email=`, `POST /`, `PUT /{id}`, `DELETE /{id}`, `GET /search?email=&keyword=`
  - `/api/habits`: `GET /?email=`, `POST /`, `PUT /{id}/toggle`, `PUT /{id}`, `DELETE /{id}`
  - `/api/passwords`: `GET /?email=`, `POST /`, `PUT /{id}`, `DELETE /{id}`
- **Extra / Non-core Folders (Preserved Untouched):**
  - `backend/` (untracked, contains only `.idea/`)
  - `database/` (empty)
  - `TODO/` (tracked nested gitlink `160000`)
  - `frontend/MOVA-Website.html`, `frontend/MOVA-Website (1).html`
  - `todo-backend/src/main/java/com/shyxha/todo/service/impl/test.java`

---

## 2. Problems Identified

### Fixed in This Pass
1. **No health check endpoint** — Railway had no `/api/health` endpoint to verify backend uptime.
2. **Hardcoded CORS origin** — `CorsConfig.java` could not be overridden via environment variables.
3. **Hardcoded JWT secret & deprecated JJWT API** — `JwtService.java` contained a literal secret and triggered a deprecation warning.
4. **Always-on SQL logging** — `spring.jpa.show-sql=true` and `format_sql=true` were hardcoded in `application.properties`.
5. **No Java version pin** — No `todo-backend/system.properties` file existed.
6. **Editing a completed task reset its status to `PENDING`** — `frontend/script.js` always sent `status: "PENDING"`.
7. **Stray `g` character** after `</head>` in `frontend/index.html`.
8. **Invalid `setAttribute("textContent", ...)`** in `initAnalyticsPage()` in `frontend/script.js`.
9. **Missing `Logout` link** in the navbar of 8 protected pages.
10. **Missing error toasts / `401` handling** on non-2xx responses in task toggle, note delete, habit toggle/delete, and password delete.

### Remaining / Deferred Issues (Documented, Not Changed)
11. **Both deployed Railway URLs currently return HTTP `404` (`x-railway-fallback`):**
    - Backend: `https://todo-production-de49.up.railway.app/api/tasks?email=test@test.com` → `404`
    - Frontend: `https://gleaming-purpose-production-52e8.up.railway.app/` → `404`
12. **Hardcoded `PROD_API` URL** in `frontend/script.js` (must be updated only if Railway gives you a new backend domain).
13. **Security (intentionally preserved for compatibility per user request):**
    - **JWT is generated on login but not enforced server-side:** `SecurityConfig.java` keeps `.permitAll()` on `/api/**` and has no JWT authentication filter, so controllers trust client-supplied `email` and `id`.
    - **No ownership verification on `PUT`/`DELETE` by ID:** An authenticated/unauthenticated caller supplying another user's record ID can modify or delete it.
    - **Plaintext password vault:** `PasswordEntry.java` stores `vault_password` unencrypted (should use AES encryption with a user-derived or server-managed key before storing real passwords).
14. **Local MySQL is not running:** No `mysql*` service exists and port `3306` is closed.
15. **OneDrive file lock during `mvnw clean`:** `Failed to delete target\classes\com\shyxha\todo\exception` (`.\mvnw.cmd -B compile` succeeds cleanly without `clean`).
16. **Repo hygiene items left untouched:** nested `TODO/` gitlink, empty `backend/` and `database/` folders, `MOVA-Website*.html`, and empty `test.java`.

---

## 3. Root Causes

| Issue | Root Cause |
| --- | --- |
| Railway URLs return `404` (`x-railway-fallback`) | Railway edge has no active running deployment mapped to those domains (stopped/crashed service, changed domain, or wrong root directory). |
| Editing a task resets status | `initTaskForm()` in `frontend/script.js` hardcoded `status: "PENDING"` for both create and edit submissions. |
| CORS breaks when domain changes | `CorsConfig.java` had a single hardcoded URL with no `CORS_ALLOWED_ORIGINS` env var support. |
| JWT secret leaked in source | `JwtService.java` defined `SECRET_KEY` as a literal string instead of loading `JWT_SECRET` from env vars. |
| Live CRUD tests blocked locally | No local MySQL server is listening on port `3306`, and remote Railway DB credentials are not set locally. |

---

## 4. Files Modified

### New Files Added
- `todo-backend/src/main/java/com/shyxha/todo/controller/HealthController.java`
- `todo-backend/system.properties`
- `PROJECT_AUDIT_REPORT.md`

### Existing Files Modified
- `todo-backend/src/main/java/com/shyxha/todo/security/SecurityConfig.java`
- `todo-backend/src/main/java/com/shyxha/todo/config/CorsConfig.java`
- `todo-backend/src/main/java/com/shyxha/todo/security/JwtService.java`
- `todo-backend/src/main/resources/application.properties`
- `frontend/index.html`
- `frontend/script.js`
- `frontend/analytics.html`
- `frontend/calendar.html`
- `frontend/habits.html`
- `frontend/notes.html`
- `frontend/passwords.html`
- `frontend/pomodoro.html`
- `frontend/profile.html`
- `frontend/settings.html`

---

## 5. Fixes Implemented

1. **Added `GET /api/health`** (`HealthController.java`) returning `{ "status": "UP", "service": "todo-backend", "timestamp": "..." }`, and permitted `/api/health` in `SecurityConfig.java`.
2. **Environment-based CORS** (`CorsConfig.java` + `application.properties`): Reads comma-separated origins from `CORS_ALLOWED_ORIGINS` (defaults to the existing Railway frontend domain + localhost/127.0.0.1/file).
3. **Environment-based JWT secret** (`JwtService.java` + `application.properties`): Reads `JWT_SECRET` (must be 32+ chars for HS256). No secret is hardcoded or committed; if unset locally, generates a temporary random key at startup with a warning log. Updated to non-deprecated JJWT `Keys.hmacShaKeyFor` and `Jwts.parserBuilder()`.
4. **Configurable SQL logging** (`application.properties`): `spring.jpa.show-sql=${JPA_SHOW_SQL:false}` and `format_sql=${JPA_FORMAT_SQL:false}`.
5. **Pinned Java 17** (`todo-backend/system.properties`): `java.runtime.version=17`.
6. **Preserved task status on edit** (`frontend/script.js`): Added `editingTaskStatus` so editing a `COMPLETED` task keeps it `COMPLETED` instead of resetting it to `PENDING`.
7. **Fixed frontend bugs** (`frontend/index.html`, `frontend/script.js`): Removed stray `g` after `</head>` and removed the invalid `setAttribute("textContent", ...)` line on `analyticsTotal`.
8. **Added error handling** (`frontend/script.js`): Added `401` handling and error toasts for non-2xx responses in task status toggle, note delete, habit toggle/delete, and password delete.
9. **Added `Logout` buttons** (`id="logoutBtn"`) to the navigation bar of all 8 protected pages that were missing it (`analytics`, `calendar`, `habits`, `notes`, `passwords`, `pomodoro`, `profile`, `settings`).

---

## 6. Database Status

- **Credentials:** Loaded purely via environment variables (`MYSQLHOST`, `MYSQLPORT`, `MYSQLDATABASE`, `MYSQLUSER`, `MYSQLPASSWORD`). No secrets exposed or committed.
- **Schema safety:** `spring.jpa.hibernate.ddl-auto=update` and `spring.sql.init.mode=never` — existing tables and records are preserved.
- **Live connectivity:** Not tested yet (local MySQL is not running on port `3306`).

---

## 7. Test Results

| Check | Result | Notes |
| --- | --- | --- |
| Maven compile (`.\mvnw.cmd -B compile`) | **PASS** | 40 source files compiled for Java 17, **0 errors, 0 warnings** |
| Maven clean (`.\mvnw.cmd -B clean compile`) | **SKIPPED / LOCKED** | OneDrive locks `target\classes\com\shyxha\todo\exception` |
| Frontend JS syntax (`node --check frontend\script.js`) | **PASS** | Exit code `0` |
| Backend startup & `GET /api/health` runtime | **NOT RUN** | Requires a running MySQL instance for Spring Data JPA DataSource |
| Full CRUD runtime tests (tasks, notes, habits, passwords, auth) | **NOT RUN** | Local MySQL port `3306` is not running; Railway backend returns `404` |

---

## 8. Deployment Readiness & Next Steps

**Status: Code is ready to push and redeploy once Railway services/variables are verified.**

### Next Steps (No Action Taken Yet — Awaiting Your Approval)
1. **Check Railway Dashboard** (do **not** delete existing services or MySQL database):
   - Verify the **MySQL**, **Backend**, and **Frontend** services exist and note their current active domains.
   - Verify **Backend Root Directory** is `todo-backend` and **Frontend Root Directory** is `frontend`.
2. **Set Backend Environment Variables on Railway:**
   - `MYSQLHOST`, `MYSQLPORT`, `MYSQLDATABASE`, `MYSQLUSER`, `MYSQLPASSWORD` (linked to your existing Railway MySQL service)
   - `JWT_SECRET` (a strong random string of **at least 32 characters**)
   - `CORS_ALLOWED_ORIGINS` (your exact Railway frontend URL, e.g., `https://gleaming-purpose-production-52e8.up.railway.app`)
   - `JPA_SHOW_SQL` = `false`
   - `PORT` (automatically injected by Railway)
3. **Verify Backend Build/Start Commands:**
   - Build: `./mvnw -DskipTests package` (or Railway's default Maven build)
   - Start: `java -jar target/todo-0.0.1-SNAPSHOT.jar`
   - Health check path: `/api/health`
4. **Update `PROD_API` in `frontend/script.js` only if your Railway backend domain changed.**
5. **Approve `git add`, `git commit`, and `git push`** when ready to trigger Railway redeployment.
