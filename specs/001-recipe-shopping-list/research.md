# Research: Recipe Shopping Lists

## Decisions

### API and static frontend

- **Decision**: Use the requested FastAPI application as the single local origin for
  the JSON API and the plain HTML, CSS, and JavaScript frontend. Mount the frontend
  directory as static files; do not add a frontend framework or separate frontend
  server.
- **Rationale**: FastAPI documents mounting static files directly. A same-origin
  frontend can use the session cookie without adding CORS configuration.
- **Alternatives considered**: A separate frontend server or a JavaScript framework
  were not selected because the agreed stack is local-only and explicitly excludes
  frontend frameworks.
- **Sources**: [FastAPI static files](https://fastapi.tiangolo.com/tutorial/static-files/);
  [Starlette middleware](https://github.com/Kludex/starlette/blob/main/docs/middleware.md).

### Form login and session

- **Decision**: Accept `application/x-www-form-urlencoded` login fields through
  FastAPI `Form`, and use Starlette's signed-cookie `SessionMiddleware` through the
  FastAPI ASGI stack. Store only the authenticated user ID in the session. Keep
  recipe reads public; require a session for all shopping-list operations.
- **Rationale**: FastAPI's form support requires `python-multipart`. Starlette
  sessions are signed, `HttpOnly`, and default to `SameSite=Lax`; session contents
  are readable by the browser and must not contain passwords or other secrets. Use
  a random session secret supplied through the environment.
- **Password storage**: Hash passwords with `pwdlib[argon2]`, which FastAPI's security
  guidance recommends for password hashing. Store only hashes. Demo/test credentials
  are fictional and must not be used outside local development and tests.
- **Alternatives considered**: JWT bearer authentication was rejected because the
  user selected form login with a browser session. A separate session database was
  not selected; signed cookies satisfy the local single-application scope.
- **Sources**: [FastAPI form data](https://fastapi.tiangolo.com/tutorial/request-forms/);
  [FastAPI password hashing guidance](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/);
  [Starlette SessionMiddleware](https://github.com/Kludex/starlette/blob/main/docs/middleware.md#sessionmiddleware).

### PostgreSQL and SQL

- **Decision**: Use PostgreSQL in Docker Compose for local execution. Keep schema,
  sample recipe data, and queries in SQL; connect from Python through Psycopg 3.
  Do not add an ORM or a migration framework.
- **Rationale**: The entities are relational, the constitution requires SQL, and
  PostgreSQL constraints can enforce required references, valid states, and positive
  ingredient quantities at the data boundary.
- **Alternatives considered**: A document database, flat files, and ORM-generated
  schema were not selected; they conflict with the user's decision to use PostgreSQL
  and SQL schemas/queries.
- **Sources**: [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html);
  [Psycopg 3 documentation](https://www.psycopg.org/psycopg3/docs/).

### Local startup and integration testing

- **Decision**: Use Docker Compose for the persistent local demo database and
  Testcontainers for isolated PostgreSQL integration tests. Use pytest fixtures to
  start the test database, apply the SQL schema, and clean test state.
- **Rationale**: Compose can wait for the database health check before dependent
  services start. Testcontainers provides disposable containers suitable for
  integration testing without reusing demo data.
- **Alternatives considered**: Tests against a developer's persistent Compose
  database were rejected because test state could leak between runs.
- **Sources**: [Docker Compose startup order](https://docs.docker.com/compose/how-tos/startup-order/);
  [Testcontainers for Python](https://testcontainers-python.readthedocs.io/en/latest/);
  [Testcontainers repository example](https://github.com/testcontainers/testcontainers-python/blob/main/README.md);
  [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html).

FastAPI's `TestClient` is based on HTTPX and requires `httpx` to be installed; it is
the integration-test client, not a separate application framework.
[FastAPI testing](https://fastapi.tiangolo.com/tutorial/testing/).

### Quality gates

- **Decision**: Run unit and endpoint integration tests with pytest and Testcontainers.
  Configure coverage.py to fail below 70% for `backend/app`.
- **Rationale**: This meets the user's test request and the constitutional coverage
  minimum without adding a separate frontend testing framework.
- **Alternatives considered**: A different test runner or frontend framework was not
  selected because neither is required by the agreed scope.

## Scope assumptions

- The existing workspace virtual environment provides Python 3.14.7; the project
  should use that interpreter unless dependency compatibility proves otherwise.
- Newly generated shopping items start as `pendiente`, matching the user story's
  initial pending-item scenario.
- Login uses a unique username and password. Recipe administration and administrator
  accounts are outside this feature; only consumer/demo accounts are seeded.
- The recipe collection is small and local. No performance target, multi-host
  deployment, real-time updates, or public deployment is required.

