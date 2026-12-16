# Quickstart: Recipe Shopping Lists

## Prerequisites

- Python 3.14.7 (the version available in the workspace virtual environment).
- Docker with Docker Compose v2.
- A Docker daemon accessible to Testcontainers.

## Configure and start PostgreSQL

From the repository root in PowerShell:

```powershell
Copy-Item .env.example .env
docker compose up -d db
$env:DATABASE_URL = "postgresql://recipe_app:local-only@localhost:5432/recipes"
$env:SESSION_SECRET = "local-development-only-not-for-production"
```

The `.env.example` supplies the matching `POSTGRES_USER`, `POSTGRES_PASSWORD`, and
`POSTGRES_DB` values for Compose. The API reads `DATABASE_URL` and `SESSION_SECRET`
from the process environment; `.env` is not loaded by the API. Do not commit `.env`;
use fictional local values only.

## Install and seed local demo users

```powershell
python -m pip install -r backend\requirements.txt
Set-Location backend
python -m app.seed_demo_users
```

The seed command creates two fictional consumer accounts for local demonstrations.
Use `demo_owner` / `demo-owner-only` and `demo_other` / `demo-other-only`. These
fictional credentials are for local demonstration and tests only.

## Run the application

From the `backend` directory:

```powershell
python -m uvicorn app.main:app --reload
```

Open `http://localhost:8000`. Recipe examples can be read without login. Log in to
generate or manage shopping lists. A generated list contains one pending item per
recipe ingredient; an empty recipe produces a list with no items and a clear empty
message.

## Run tests and the coverage gate

From the repository root:

```powershell
python -m pytest
python -m coverage run -m pytest
python -m coverage report
```

The root `.coveragerc` configures the `backend/app` source and fails the report below
70% coverage.

Integration tests start isolated PostgreSQL containers through Testcontainers and do
not use the local demo database. Docker must be running.

## Acceptance walkthrough

1. Read the public recipe catalog and open one recipe with its ingredient quantities
   and units.
2. Log in as one demo user and generate a list from a recipe; confirm each ingredient
   appears as a separate pending item.
3. Generate a list from a recipe with no ingredients; confirm the list is valid and
   empty.
4. Read the user's lists, change an item from pending to purchased and back, and
   retrieve the list again to observe the persisted state.
5. Attempt to access another demo user's list; the response must deny access without
   disclosing the list.

