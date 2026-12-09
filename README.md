# JobFinder

JobFinder is a placement and job-search application for students, companies, and placement administrators. Students can maintain a profile, find placement drives, apply, and follow application progress. Companies can register, publish drives, and review applicants. Administrators manage approvals, users, drives, and applications.

## What it includes

- **Student accounts:** profile and resume management, drive discovery, applications, application history, and CSV export.
- **Company accounts:** company registration, placement-drive management, applicant review, and drive completion.
- **Admin accounts:** company approval or rejection, student and company blocking, dashboards, search, and review of company requests.
- **Background work:** Redis-backed Celery tasks for scheduled placement reminders, monthly reports, and application exports.

Company registrations and drive changes can require administrator approval before taking effect.

## Technology

- **Backend:** Python, Flask, Flask-RESTful, Flask-Security, SQLAlchemy, and SQLite.
- **Frontend:** Vue 3, Vue Router, Pinia, Bootstrap, and Vite.
- **Background services:** Celery and Redis.

## Project layout

```text
backend/
  app.py                 Flask application and service configuration
  config.py              Development configuration
  models.py              Users, profiles, drives, applications, and requests
  resources/             Authentication and API endpoints
  services/              Database and business-logic services
  tasks/                 Email reminders, reports, and CSV export tasks
  scripts/               Database initialization and sample-data scripts
  uploads/resumes/       Uploaded student resumes
  exports/               Generated student application exports
  monthly_reports/       Generated monthly summary reports
frontend/
  src/pages/             Student, company, and admin screens
  src/components/        Shared interface components
  src/router/            Client-side routes
  src/utils/api.js       Frontend API client
```

## Requirements

- Python and pip, compatible with the packages in `requirements.txt`
- Node.js matching the `engines` requirement in `frontend/package.json`, and npm
- Redis running at `localhost:6379` for Redis-backed caching and background tasks

The frontend currently calls the API at `http://localhost:5000/api`, and the backend allows the Vite development origins `http://localhost:5173` and `http://127.0.0.1:5173`.

## Run locally

### 1. Configure the backend

From the repository root, create and activate a virtual environment, then install the Python dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS or Linux, activate the environment with:

```sh
source .venv/bin/activate
```

Set `SECRET_KEY` and `SECURITY_PASSWORD_SALT` in your environment or in a root-level `.env` file. Use private, unique values; do not publish real credentials. Email settings are currently defined in `backend/config.py`; configure them with credentials for an SMTP account before using email tasks. Do not use personal or production credentials in a shared development checkout.

### 2. Start the backend

Make sure Redis is running, then start the Flask server from the backend directory:

```powershell
cd backend
python app.py
```

The API is served at `http://localhost:5000`. The app creates missing SQLite tables when it starts; the development database is stored under `backend/instance/`.

### 3. Start the frontend

In a second terminal, from the repository root:

```powershell
cd frontend
npm ci
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

### 4. Start background services

For scheduled reminders and monthly reports, keep Redis running and start a Celery worker and beat scheduler from the `backend` directory, in separate terminals with the Python environment activated:

```powershell
celery -A app:celery worker --pool=solo --loglevel=info
celery -A app:celery beat --loglevel=info
```

The schedules are configured in `backend/app.py` using the `Asia/Kolkata` timezone. Email tasks also require valid SMTP settings.

## Database and sample data

The application creates missing tables on startup. To initialize the database with roles and a small set of basic accounts, run from `backend`:

```powershell
python scripts/init_db.py
```

To generate a larger sample dataset for local testing, run:

```powershell
python scripts/seed.py
```

**Both scripts drop existing database tables before recreating them.** They erase current application data and should only be used with a disposable development database. The sample seed data uses development credentials; do not reuse them outside a local demo.

## API overview

The Flask API is rooted at `/api`. Important endpoints include:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Sign in and receive an authentication token |
| `POST` | `/api/auth/register` | Register a student or company |
| `GET` | `/api/drive` | List placement drives |
| `GET`, `POST` | `/api/application` | List or submit applications |
| `GET` | `/api/student/dashboard` | Read the signed-in student's dashboard |
| `GET` | `/api/student/history` | View application history |
| `GET` | `/api/company/dashboard` | Read the signed-in company's dashboard |
| `GET` | `/api/admin/dashboard` | Read the administrator dashboard |
| `GET` | `/api/admin/search` | Search students or companies |
| `POST` | `/api/student/export` | Queue a CSV export of the signed-in student's applications |
| `GET` | `/api/student/download` | Download the generated CSV export |

Most account-specific operations require the `Authentication-Token` header returned by the login endpoint. The API also has endpoints for managing individual drives, applications, profiles, company approvals, admin requests, and resumes; see `backend/resources/` for the full route definitions and access requirements.

## Build the frontend

From `frontend/`:

```sh
npm run build
```

The production bundle is generated in `frontend/dist/`.

## Notes

- This repository is configured for local development. Review authentication, email, CORS, database, and secret settings before deploying it.
- If you change the API host or frontend development origin, update both `frontend/src/utils/api.js` and the CORS origins configured in `backend/app.py`.
- Uploaded resumes, generated exports, and monthly reports are written under the backend working directory.
