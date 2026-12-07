# PulseFlow AI

IT support ticketing for hospitals, with AI suggestions that a human always reviews.

A requester opens a ticket. An AI pipeline (running **locally**, no ticket data leaves your machine) suggests a **category**, a **priority** and a **first-step resolution** drawn from a knowledge base. A support specialist then **approves, corrects or rejects** the suggestion. Nothing changes on the ticket until a person decides, and every step is recorded.

The AI answers in the language of the ticket: Arabic tickets get Arabic suggestions, English tickets get English ones. The primary web interface is the [React workspace](PulseFlow-AI/frontend/README.md). The Arabic (RTL) Streamlit UI is available as a [legacy alternative](#legacy-interface-streamlit).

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
    U["Requester / Support / Admin"] --> R["React workspace :5173 (primary)"]
    U --> W["Streamlit UI :8501 (legacy)"]
    R -->|Vite /api proxy| A["FastAPI :8000"]
    W -->|REST| A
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
| UI | React + Vite (primary); Streamlit (legacy, Arabic RTL) |
| Packaging | Docker Compose |

Python 3.11 or 3.12.

## Quick start (React)

Requirements: Docker Desktop (or Docker Engine with Compose v2), Node.js 22.12+ (or Node.js 20.19+ in the 20.x series), npm, and about 10 GB of free disk space (images plus the language model).

1. From the repository root, enter the application directory and create a `.env` file next to `docker-compose.yml`:

   ```bash
   cd PulseFlow-AI
   cp .env.example .env
   ```

   Then edit it and set at least:

   - `POSTGRES_PASSWORD`: letters and digits only (it is embedded in a URL).
   - `JWT_SECRET_KEY`: a long random value, for example:

     ```bash
     python -c "import secrets; print(secrets.token_urlsafe(48))"
     ```

2. Start FastAPI, PostgreSQL, and Ollama from `PulseFlow-AI/`. Compose runs migrations and seeds reference data before starting the API:

   ```bash
   docker compose up -d --build api ollama-pull
   ```

   Check [database health](http://127.0.0.1:8000/health/db) before signing in. The model (about 2 GB) downloads in the background; follow `docker compose logs -f ollama-pull` and wait for `success` before trying AI analysis.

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

5. In a second terminal, from the repository root, start the React workspace:

   ```bash
   cd PulseFlow-AI/frontend
   npm ci
   npm run dev
   ```

   Open **[React workspace](http://127.0.0.1:5173)** and sign in with the admin account. Vite forwards `/api` requests to FastAPI on port `8000`; no local CORS configuration is needed. See the [React frontend README](PulseFlow-AI/frontend/README.md) for build, testing, and deployment instructions.

   | Service | URL |
   |---|---|
   | React workspace | http://127.0.0.1:5173 |
   | API docs (Swagger) | http://127.0.0.1:8000/docs |
   | PostgreSQL (from the host) | `localhost:5433` |

6. In React, open **Users → Create user** to add a requester or a support user. Assign a department to the support user so they can see tickets routed there.

### Try it

1. Sign in as admin, open **New ticket**, and describe a problem, for example “The label printer in Radiology is offline.”
2. In the ticket’s **AI analysis** panel, use **Refresh** to check for the suggestion. CPU inference can take a few minutes. Once the suggestion is ready, approve, correct, or reject it.
3. Assign the ticket to a department, sign in as a support user from that department and handle it.

### Running without Docker

```bash
cd PulseFlow-AI
python -m venv .venv
# Windows: .venv\Scripts\Activate.ps1      Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
export PYTHONPATH=src
alembic upgrade head
python -m pulseflow.database.seed_reference_data
python -m pulseflow.database.create_admin
uvicorn pulseflow.api.main:app --reload
```

Configure `PulseFlow-AI/.env` with your PostgreSQL `DATABASE_URL` and a `JWT_SECRET_KEY` first. For AI suggestions, run Ollama with the model pulled (`ollama pull qwen2.5:3b`) and follow the knowledge-base ingestion step using `python -m pulseflow.knowledge_base.run_ingestion` instead of Compose. Once the API is running on port `8000`, start React as in step 5 above.

## Legacy interface (Streamlit)

Streamlit can run on its own with the same backend. Follow steps 1–4 above to set up the backend and first admin account, then run this from `PulseFlow-AI/`:

```bash
docker compose up -d --build web
```

Open [Streamlit](http://localhost:8501) and sign in with the same PulseFlow account. Streamlit runs independently of React and uses `http://api:8000` inside Compose.

To run Streamlit without Docker, start the backend first, then use a separate Python virtual environment for the UI. From the repository root:

```bash
cd PulseFlow-AI/streamlit_app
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
| `PULSEFLOW_API_PROXY_TARGET` | React (Vite) | Local proxy target; defaults to `http://127.0.0.1:8000`. |
| `PULSEFLOW_API_URL` | Streamlit | Address of the API (Compose sets `http://api:8000`). |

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

Application paths below are relative to `PulseFlow-AI/`.

```text
frontend/          Primary React workspace
src/pulseflow/
  api/             FastAPI routers, schemas, permissions, CORS
  agents/          LangGraph pipeline: classification, priority, safety, resolution,
                   language detection, tolerant JSON parsing, background runner
  knowledge_base/  document loading, chunking, embeddings, ChromaDB, retrieval, ingestion
  llm/             Ollama client and configuration
  database/        SQLAlchemy models, create_admin, seed_reference_data, ticket import
  core/            settings, security, logging
  data_engineering/ dataset cleaning and profiling utilities
streamlit_app/     Legacy Arabic web UI (pulseflow_ui/: api client, views, labels)
migrations/        Alembic migrations
configs/           llm.yaml and other configuration
data/knowledge_base/raw/documents/   Markdown documents used for retrieval
tests/             unit and integration tests
```

## Tests

See the [React frontend README](PulseFlow-AI/frontend/README.md#build-and-serve) for frontend checks. For backend tests, run the following from the application directory:

```bash
cd PulseFlow-AI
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
