# Implementation Plan: Recipe Shopping Lists

**Branch**: `001-recipe-shopping-list` | **Date**: 2026-12-16 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification and technical decisions in [docs/decisiones.md](../../docs/decisiones.md)

## Summary

Deliver public, read-only recipe browsing and authenticated, per-user shopping lists
with persistent purchased/pending states. Use a local FastAPI application serving a
plain HTML/CSS/JavaScript frontend, PostgreSQL with explicit SQL, form-based login
with a signed session cookie, pytest/Testcontainers, and a 70% backend coverage gate.
Recipe administration and real-time updates are out of scope.

## Technical Context

**Language/Version**: Python 3.14.7 (available in the workspace virtual environment)

**Primary Dependencies**: FastAPI, Uvicorn, Starlette SessionMiddleware,
`python-multipart` for HTML form parsing, `itsdangerous` for signed sessions, Psycopg 3
for PostgreSQL, and `pwdlib[argon2]` for password hashing. Tests use pytest, HTTPX
(FastAPI TestClient), Testcontainers, and coverage.py. Frontend uses browser-native
HTML, CSS, and JavaScript only.

**Storage**: PostgreSQL in Docker Compose; schema and sample recipe data are SQL files.
Application queries use parameterized SQL through Psycopg 3; no ORM or migration
framework is introduced.

**Testing**: pytest unit and endpoint integration tests through FastAPI TestClient;
Testcontainers-managed PostgreSQL; coverage.py with a 70% fail-under threshold for
`backend/app`.

**Target Platform**: Local development/demo in a browser, with the API run locally and
PostgreSQL run in Docker Compose.

**Project Type**: Web application (single FastAPI app and static browser frontend)

**Performance Goals**: No latency or throughput SLA is specified. Preserve the
measurable functional outcomes in the feature specification.

**Constraints**: Local-only deployment; no real-time updates; session secret and
database credentials come from environment variables; recipe reads are public and
shopping-list operations require authentication; integration tests precede endpoint
implementation. Endpoints with request inputs cover success and invalid input; the
input-free public recipe collection covers populated and empty results.

**Scale/Scope**: Local academic demo with fictional test accounts and sample recipes.
No user-volume, concurrent-load, or production-availability target is specified.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Pre-design gate: PASS**

- Python API, plain HTML/CSS/JavaScript frontend, and SQL database comply with the
  amended stack principle.
- Each endpoint will have integration tests written before implementation. Tests cover
  success and invalid input where inputs exist; the input-free recipe collection also
  covers an empty result. Unit tests supplement endpoint tests.
- Coverage is configured to fail below 70%.
- Runtime secrets are supplied through environment variables; example/test credentials
  are fictional.
- Commit messages use Conventional Commits.

**Post-design gate: PASS**. The design adds no frontend framework, ORM, real-time
service, external identity provider, or deployment platform.

## Project Structure

### Documentation (this feature)

```text
specs/001-recipe-shopping-list/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/openapi.yaml
└── tasks.md
```

### Source Code (repository root)

```text
compose.yaml
.env.example
.coveragerc
pytest.ini
database/
├── schema.sql
└── seed.sql
backend/
├── requirements.txt
├── app/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── security.py
│   ├── seed_demo_users.py
│   ├── api/
│   │   ├── auth.py
│   │   ├── recipes.py
│   │   └── shopping_lists.py
│   └── services/
│       └── shopping_lists.py
└── tests/
    ├── conftest.py
    ├── unit/
    └── integration/
frontend/
├── index.html
├── styles.css
└── app.js
```

**Structure Decision**: A small two-part web application. FastAPI serves both API
routes and the static frontend from the same origin. SQL schema and sample recipes
remain in `database/`; endpoint tests use Testcontainers, while unit tests target
Python logic under `backend/app/`. No separate frontend build system is needed.
