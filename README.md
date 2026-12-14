# Mini Jira API

A multi-project issue tracker REST API built with FastAPI, SQLAlchemy 2 and SQLite, with a React + Vite UI. It supports authenticated users, per-project roles, filtered and paginated issue lists, a status board, comments with @mentions, attachments, issue links, an activity history and notifications.

## Stack

- **API:** Python, FastAPI, SQLAlchemy 2 (typed ORM), Pydantic v2
- **Auth:** JWT bearer tokens (`python-jose`), bcrypt password hashes
- **Database:** SQLite by default (`DATABASE_URL` is configurable)
- **UI:** React, Vite, React Router
- **Tests:** pytest + httpx (37 tests, all passing on Dec 14, 2026)

## Architecture

```text
React UI (frontend/)
      │  HTTP/JSON, Authorization: Bearer <JWT>
      ▼
FastAPI app (app/main.py)  ── CORS, lifespan, error handling
      │
      ├── routers/        auth, projects, bugs (issues), comments, notifications
      ├── auth.py         password hashing, JWT issue/verify, current-user dependency
      ├── permissions.py  project roles (owner > member > viewer) and issue visibility
      ├── crud.py         queries, filters, and write side effects (activity, notifications)
      ├── notifications.py  @mention parsing, in-app notifications, optional SMTP email
      ├── serializers.py  ORM → response shapes
      ├── schemas.py      request/response contracts (Pydantic)
      └── models.py       SQLAlchemy tables
                │
                ▼
             SQLite
```

A request goes through the router, then a permission check, then CRUD, then a serializer. Database sessions are scoped to each request. Business-rule violations (for example, an epic from another project, or a parent issue that would create a cycle) return HTTP 400, and unique conflicts return HTTP 409.

### Data model

`users`, `projects`, `project_members`, `bugs` (issues), `comments`, `attachments`, `bug_links`, `activity_events`, `notifications`, and per-project catalogs: `epics`, `sprints`, `labels`, `components`, `versions`. Join tables `bug_labels`, `bug_watchers`, and `comment_mentions` connect issues to labels, watchers, and @mentions.

### Auth and roles

- `POST /auth/register`, `POST /auth/login`, and `GET /` are public, as are the generated docs at `/docs`, `/redoc`, and `/openapi.json`. Every other application route needs a bearer token, reads included. Inactive users can't log in or use an existing token.
- **Owner:** manages the project catalog, membership, and every issue action.
- **Member:** creates and edits issues, comments, and uploads files.
- **Viewer:** reads, watches, and comments.
- The reporter can edit or delete an issue they filed, and the assignee can edit one assigned to them, including attachments. That holds for a viewer as well as a member. Delete is available to the reporter and the project owner.
- The creator of a project becomes its owner. Issues without a project are visible only to their reporter and assignee. A project issue key is the project key plus the id, for example `PORT-12`. An issue with no project uses the prefix `ISSUE`.

### Schema setup

The SQLite schema is created at startup. `init_db()` runs `create_all` and then an additive step that adds missing columns and indexes to databases created by older versions. That step is covered by `tests/test_database.py`. There are no versioned migrations (Alembic) yet.

## Setup

```bash
# API (from the repo root)
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload          # http://127.0.0.1:8000, docs at /docs

# Optional demo data (owner "jai", teammate "mina", password "demo-pass-1", project "PORT")
python scripts/seed.py

# UI (second terminal)
cd frontend
npm install
npm run dev                            # http://127.0.0.1:5173

# Tests
python -m pytest
```

In development, Vite proxies `/auth`, `/bugs`, `/projects`, `/comments`, and `/notifications` to the API. Comment routes live under `/bugs/{bug_id}/comments`, so the `/bugs` proxy already reaches them. For a production build on another host, set `VITE_API_BASE_URL` (see `frontend/.env.example`). When that variable is unset, a production build calls `http://127.0.0.1:8000`.

### Configuration

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | SQLAlchemy URL. Default `sqlite:///./mini_jira.db` (relative to the working directory). |
| `JWT_SECRET_KEY` | HMAC secret for tokens. The development default is refused when `APP_ENV` is `production` or `prod`. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime (default 720 minutes, 12 hours). |
| `CORS_ORIGINS` | Comma-separated browser origins. Default `http://localhost:5173,http://127.0.0.1:5173`. |
| `ATTACHMENTS_DIR` | Upload directory. Default is the repository's `uploaded_attachments/` directory. |
| `MAX_UPLOAD_BYTES` | Upload size cap (default 5 MB). Allowed suffixes: `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.txt`, `.md`, `.pdf`, `.log`, `.csv`, `.json`. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_USE_TLS` | Optional email delivery. Mail is sent only when both `SMTP_HOST` and `SMTP_FROM` are set; otherwise notifications stay in the app. `SMTP_PORT` defaults to 587 and `SMTP_USE_TLS` defaults to true. |

## API overview

The routes below, other than register, login, and `GET /`, require `Authorization: Bearer <token>`. Paginated lists (projects, issues, a project's issues, comments, activity, and notifications) return `{ items, total, limit, offset }`. Catalog lists and the member list return a JSON array.

| Area | Endpoints |
| --- | --- |
| Health | `GET /` |
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `PATCH /auth/me/preferences` |
| Projects | `GET/POST /projects`, `GET/PATCH/DELETE /projects/{project_id}`, `GET /projects/{project_id}/catalog`, `GET /projects/{project_id}/bugs` |
| Members | `GET/POST /projects/{project_id}/members`, `PATCH/DELETE /projects/{project_id}/members/{user_id}` |
| Catalog | `GET/POST /projects/{project_id}/{epics\|sprints\|labels\|components\|versions}`, `PATCH/DELETE .../{item_id}` |
| Issues | `GET/POST /bugs`, `GET /bugs/summary`, `POST /bugs/reorder`, `GET/PATCH/DELETE /bugs/{id}` |
| Issue extras | `GET /bugs/{id}/activity`, `POST /bugs/{id}/links`, `DELETE /bugs/{id}/links/{link_id}`, `POST/DELETE /bugs/{id}/watch`, `POST /bugs/{id}/attachments`, `GET /bugs/{id}/attachments/{attachment_id}/download`, `DELETE /bugs/{id}/attachments/{attachment_id}` |
| Comments | `GET/POST /bugs/{bug_id}/comments`, `PATCH/DELETE /bugs/{bug_id}/comments/{comment_id}` |
| Notifications | `GET /notifications`, `PATCH /notifications/{notification_id}` |

`POST /bugs/reorder` takes an optional `project_id` query parameter. `GET /notifications` accepts `unread_only` (default false). `GET /bugs/summary` accepts an optional `project_id` and returns counts for total, open, in progress, closed, high priority, and unassigned issues the caller can see.

### Listing and filtering issues

`GET /bugs` accepts:

- **Filters:** `status`, `priority`, `issue_type`, `project_id`, `epic_id`, `sprint_id`, `assignee_id`, `reporter_id`, `label_id`, `component_id`, `fix_version_id`, `affects_version_id`
- **Search:** `q`, a case-insensitive match on title and description
- **Sorting:** `sort_by` (`id`, `created_at`, `updated_at`, `title`, `status`, `priority`, `backlog_rank`, `due_at`, `issue_type`, `story_points`; default `created_at`) and `order` (`asc`/`desc`, default `desc`)
- **Pagination:** `limit` (1–100, default 20) and `offset` (default 0)

`status` is `open`, `in_progress`, or `closed`. `priority` is `low`, `medium`, or `high`. `issue_type` is `bug`, `story`, `task`, or `spike`. Results only include issues the caller is allowed to see.

### Example

```bash
# Login takes an OAuth2 form body (username + password), not JSON.
TOKEN=$(curl -s -X POST http://127.0.0.1:8000/auth/login \
  -d 'username=jai&password=demo-pass-1' | python3 -c 'import sys,json;print(json.load(sys.stdin)["access_token"])')

curl -s "http://127.0.0.1:8000/bugs?status=open&sort_by=priority&limit=10" \
  -H "Authorization: Bearer $TOKEN"
```

## Not included (by design)

From `feature-ideas.md`: custom workflows, automation and webhooks, burndown and velocity, saved filters, full-text search, bulk edit, optimistic concurrency, Slack or GitHub sync, and Alembic migrations.
