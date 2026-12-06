# PulseFlow AI

IT support ticketing for hospitals, with AI suggestions that a human always reviews.

A requester opens a ticket. An AI pipeline (running **locally**, no ticket data leaves your machine) suggests a **category**, a **priority** and a **first-step resolution** drawn from a knowledge base. A support specialist then **approves, corrects or rejects** the suggestion. Nothing changes on the ticket until a person decides, and every step is recorded.

The AI answers in the language of the ticket: Arabic tickets get Arabic suggestions, English tickets get English ones. The web UI is in Arabic (RTL).

> Status: working prototype (v0.1).

## Features

- Ticket lifecycle: create, list with filters and search, status workflow, assignment to departments, full event history.
- Three roles with different views:
  - **requester**: creates tickets and sees their own.
  - **support**: sees the tickets assigned to their department, changes status, reviews AI suggestions.
  - **admin**: sees everything, assigns departments, manages users.
- AI pipeline (LangGraph): classification, priority, knowledge-base retrieval (RAG), safety check, resolution suggestion.
- Human-in-the-loop review: `approved`, `corrected` or `rejected`. Approving or correcting applies the category and priority to the ticket; rejecting only records the decision.
- Language matching: the reasoning and the resolution follow the language of the ticket. Machine-readable values (category, priority) stay in English.
- JWT authentication, CORS configuration, database migrations (Alembic), reference-data seeding.
- One-command run with Docker Compose.

## Architecture

```mermaid
flowchart LR
    U["Requester / Support / Admin"] --> W["Streamlit UI :8501"]
    W -->|REST| A["FastAPI :8000"]
    A --> P[("PostgreSQL")]
    A -->|background task| G["LangGraph agents"]
    G --> O["Ollama (local LLM)"]
    G --> C[("ChromaDB: knowledge base")]
```



AI pipeline for each new ticket:

```mermaid
flowchart LR
    T["New ticket"] --> CL["Classification"] --> PR["Priority"] --> RT["Retrieval (RAG)"] --> SF{"Safety check"}
    SF -->|passed| RS["Resolution suggestion"] --> HR["Human review"]
    SF -->|failed| HR
```

If a step fails, the failure is recorded on the analysis and the ticket is flagged for manual handling instead of breaking the request.

## Tech stack

| Layer | Technology |
|---|---|
| API | FastAPI, SQLAlchemy 2, Alembic, Pydantic, JWT |
| Database | PostgreSQL 16 |
| AI | LangGraph, Ollama (`qwen2.5:3b` by default), sentence-transformers (multilingual embeddings) |
| Knowledge base | ChromaDB (embedded) |
| UI | Streamlit (Arabic, RTL) |
| Packaging | Docker Compose |

Python 3.11 or 3.12.

## Quick start (Docker)

Requirements: Docker Desktop (or Docker Engine with Compose v2) and about 10 GB of free disk space (images plus the language model).

1. Create a `.env` file next to `docker-compose.yml`:

   ```bash
   cp .env.example .env
   ```

   Then edit it and set at least:

   - `POSTGRES_PASSWORD`: letters and digits only (it is embedded in a URL).
   - `JWT_SECRET_KEY`: a long random value, for example:

     ```bash
     python -c "import secrets; print(secrets.token_urlsafe(48))"
     ```

2. Start everything:

   ```bash
   docker compose up -d --build
   ```

   The first build takes a while. The model (about 2 GB) is downloaded in the background by the `ollama-pull` service. Follow it with `docker compose logs -f ollama-pull` and wait for `success`.

3. Create the first admin account:

   ```bash
   docker compose run --rm api python -m pulseflow.database.create_admin
   ```

   **Windows note:** type the name, e-mail and password with English (ASCII) characters in this prompt. Arabic input in the terminal can fail with an encoding error.

4. Load the knowledge base, then restart the API so it sees the new data:

   ```bash
   docker compose run --rm api python -m pulseflow.knowledge_base.run_ingestion
   docker compose restart api
   ```

   The first run downloads the embeddings model (about 120 MB).

5. Open the app:

   | Service | URL |
   |---|---|
   | Web UI | http://localhost:8501 |
   | API docs (Swagger) | http://localhost:8000/docs |
   | PostgreSQL (from the host) | `localhost:5433` |

6. Create more users from the API docs: click **Authorize** with the admin account, then call `POST /users` with the role `requester` or `support` (support users need a `department_id`, taken from `GET /departments`).

### Try it

1. Sign in as admin, open **تذكرة جديدة** and describe a problem, for example "الإنترنت لا يعمل في قسم الأشعة منذ الصباح".
2. The ticket page shows the AI suggestion after one to a few minutes (CPU inference is slow). Review it: approve, correct or reject.
3. Assign the ticket to a department, sign in as a support user from that department and handle it.

### Running without Docker

```bash
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1      Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
export PYTHONPATH=src
alembic upgrade head
python -m pulseflow.database.seed_reference_data
uvicorn pulseflow.api.main:app --reload
```

You need a PostgreSQL database (set `DATABASE_URL` in `.env`) and an Ollama server with the model pulled (`ollama pull qwen2.5:3b`). The UI has its own requirements; use a separate virtual environment for it:

```bash
cd streamlit_app
pip install -r requirements.txt
streamlit run app.py        # expects the API on http://localhost:8000
```

## Configuration

| Variable | Used by | Meaning |
|---|---|---|
| `POSTGRES_PASSWORD` | compose | Database password (required). |
| `JWT_SECRET_KEY` | API | Secret for signing tokens (required). |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | API | Token lifetime, default 30. |
| `DATABASE_URL` | API | Set by compose; set it yourself when running without Docker. |
| `LLM_BASE_URL` | API | Ollama address (compose sets `http://ollama:11434`). |
| `AI_ANALYSIS_ENABLED` | API | `false` turns the AI analysis off. |
| `CORS_ALLOWED_ORIGINS` | API | Comma-separated browser origins allowed to call the API. `*` is refused. |
| `APP_ENV` | API | With `production` and no `CORS_ALLOWED_ORIGINS`, CORS stays off. |
| `PULSEFLOW_API_URL` | UI | Address of the API (compose sets `http://api:8000`). |

The model, timeout and retries are in `configs/llm.yaml`.

## API overview

Full, interactive documentation is at `/docs`.

| Method and path | Purpose |
|---|---|
| `POST /auth/token` | Log in (form data: `username` = e-mail, `password`). |
| `GET /users/me`, `GET /users/me/roles` | Current user and roles. |
| `POST /users`, `GET /users`, `PATCH /users/{id}/active` | Manage users (admin). |
| `POST /tickets`, `GET /tickets` | Create tickets; list with `status`, `priority`, `search`, `category_id`, `department_id`, `location_id`, paging. |
| `GET /tickets/{id}`, `PATCH /tickets/{id}` | Read or edit a ticket. |
| `PATCH /tickets/{id}/status` | Change status (support/admin). |
| `GET/POST /tickets/{id}/assignments` | Assignment history; assign a department (admin). |
| `GET /tickets/{id}/events` | Event history (audit trail). |
| `GET /tickets/{id}/analysis`, `POST /tickets/{id}/analysis` | Latest AI analysis; request a new one. |
| `GET /analyses/pending` | Analyses waiting for review. |
| `POST /analyses/{id}/review` | Approve, correct or reject an analysis. |
| `GET /departments`, `/categories`, `/locations` | Reference data. |
| `GET /health`, `GET /health/db` | Health checks. |

Ticket status workflow: `Open` or `Assigned` → `In Progress` → `Resolved` → `Closed` (or back to `Open`).

## Project structure

```text
src/pulseflow/
  api/             FastAPI routers, schemas, permissions, CORS
  agents/          LangGraph pipeline: classification, priority, safety, resolution,
                   language detection, tolerant JSON parsing, background runner
  knowledge_base/  document loading, chunking, embeddings, ChromaDB, retrieval, ingestion
  llm/             Ollama client and configuration
  database/        SQLAlchemy models, create_admin, seed_reference_data, ticket import
  core/            settings, security, logging
  data_engineering/ dataset cleaning and profiling utilities
streamlit_app/     Arabic web UI (pulseflow_ui/: api client, views, labels)
migrations/        Alembic migrations
configs/           llm.yaml and other configuration
data/knowledge_base/raw/documents/   Markdown documents used for retrieval
tests/             unit and integration tests
```

## Tests

```bash
pytest tests/unit -q
```

The integration tests need a separate PostgreSQL database named `pulseflow_test` (migrated with `alembic upgrade head`) and:

```bash
export TEST_DATABASE_URL=postgresql+psycopg://postgres:PASSWORD@localhost:5432/pulseflow_test
pytest tests/integration -q
```

## Security and data handling

- The current stack does not include HTTPS, login rate limiting, refresh tokens or automated database backups. Do not expose it to the internet as is.
- Decide what patient data may be written in tickets before using real data.

## Sources
Developed and integrated the AI pipeline for PulseFlow-AI, focusing on model training, optimization, and deployment to enhance system intelligence and automation
[GitHub Repository](https://github.com/margret12344/PulseFlow-AI).
