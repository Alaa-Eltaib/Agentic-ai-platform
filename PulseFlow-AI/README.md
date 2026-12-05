# PulseFlow AI

Hospital IT support ticket management with a primary React workspace backed by
FastAPI, SQLAlchemy and PostgreSQL. Start with the [React quick start](../README.md#quick-start-react).
The [legacy Streamlit interface](../README.md#legacy-interface-streamlit) runs
independently against the same API.

## Implemented backend features

- JWT authentication and active-user checks.
- Administrator-managed users.
- Role-based ticket access.
- Ticket creation, editing, search and filters.
- Validated ticket status transitions.
- Department assignment and assignment history.
- Ticket audit events.
- Department, category and location lookup endpoints.

See the [project overview](../README.md#features) for the AI workflow and human review.

## Backend-only Docker commands

Run these commands from `PulseFlow-AI/` after setting up `.env` as shown in the
[React quick start](../README.md#quick-start-react):

```sh
docker compose up -d --build api ollama-pull
```

Database migrations run before the API starts.

- API documentation: http://127.0.0.1:8000/docs
- Application health: http://127.0.0.1:8000/health
- Database health: http://127.0.0.1:8000/health/db

Create the initial administrator interactively:

```sh
docker compose exec api python -m pulseflow.database.create_admin
```

View service status and logs:

```sh
docker compose ps -a
docker compose logs --tail 100 migrate api
```

Stop services while retaining database data:

```sh
docker compose down
```

The Docker database is separate from an existing host PostgreSQL database.
Existing host data is not copied automatically. Raw ticket datasets are
not included in the image.

Compose runs Ollama in a container. The `ollama-pull` service downloads the
model; follow the quick start to ingest the knowledge base before testing AI suggestions.

## Tests

Run unit tests in the configured local development environment:

```powershell
python -m pytest tests/unit -q
```

PostgreSQL integration tests require a migrated, separate database named
`pulseflow_test` and a `TEST_DATABASE_URL` pointing to it.

```powershell
python -m pytest tests/integration -q
```

Integration tests are skipped when `TEST_DATABASE_URL` is absent.

Never commit real environment files, passwords or JWT secrets.
