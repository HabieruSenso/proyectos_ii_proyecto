# Tasks: Recipe Shopping Lists

**Input**: Design documents in this feature directory: `spec.md`, `plan.md`,
`research.md`, `data-model.md`, `contracts/openapi.yaml`, and `quickstart.md`.

**Organization**: Tasks are grouped by user story for independently testable delivery.
Each task is estimated below one hour and states its verifiable definition of done.
FR references appear only where they directly apply.

**TDD**: Write each endpoint's integration test before implementing that endpoint.
Tests cover success and invalid input where the endpoint accepts input. The public
`GET /recipes` collection accepts no input; its integration test covers populated and
empty results. Unit tests supplement integration tests.

**Commits**: Commit each completed task or logical group using Conventional Commits,
for example `feat(us1): add recipe queries`, `test(us2): cover list ownership`, and
`docs: update local quickstart`.

## Phase 1: Setup

**Purpose**: Establish the minimal local stack and test configuration.

- [ ] T001 [P] Add only the required dependencies to `backend/requirements.txt`: `fastapi`, `uvicorn`, `python-multipart`, `itsdangerous`, `psycopg[binary]`, `pwdlib[argon2]`, `pytest`, `httpx`, `testcontainers`, and `coverage`; (45 min; Hecho: `pip install -r backend/requirements.txt` resolves the declared dependencies).
- [ ] T002 [P] Add fictional local PostgreSQL and session-secret placeholders to `.env.example`; (30 min; Hecho: all required variable names are present and no real credential is committed).
- [ ] T003 [P] Define the relational schema in `database/schema.sql` using the canonical definitions in `data-model.md`: `User.id` (primary key), `User.username` (required/unique), `User.password_hash` (required), `Recipe.id` (primary key), `Recipe.name` and `Recipe.description` (required), `Recipe.is_available` (required), `Ingredient.id` (primary key), `Ingredient.recipe_id` (foreign key), `Ingredient.name` and `Ingredient.unit` (required), `Ingredient.quantity` (> 0), `ShoppingList.id` (primary key), `ShoppingList.user_id` and `ShoppingList.recipe_id` (foreign keys), `ShoppingList.created_at` (default), `ShoppingItem.id` (primary key), `ShoppingItem.shopping_list_id` (foreign key), `ShoppingItem.name` and `ShoppingItem.unit` (required), `ShoppingItem.quantity` (> 0), and `ShoppingItem.status` (allowed values/default); (45 min; Hecho: PostgreSQL accepts the schema, rejects zero/negative ingredient and item quantities, defaults items to `pendiente`, rejects other states, permits zero-ingredient recipes, and does not constrain away duplicate ingredient lines; FR-002, FR-003, FR-007, FR-010, FR-012, FR-013).
- [ ] T004 Add fictional recipe and ingredient rows to `database/seed.sql`, following `data-model.md`: `Recipe.name`, `Recipe.description`, `Recipe.is_available`, `Ingredient.recipe_id`, `Ingredient.name`, `Ingredient.quantity`, and `Ingredient.unit`; (35 min; Hecho: schema initialization loads available sample recipes, including one recipe with zero ingredients, and each seeded quantity is positive; FR-013, FR-018).
- [ ] T005 Define a PostgreSQL-only service, SQL initialization mounts, exposed local port, and readiness health check in `compose.yaml`; (45 min; Hecho: `docker compose config` succeeds and the database reports healthy after schema and seed initialization).
- [ ] T006 Configure test discovery in `pytest.ini` and backend source plus a 70% fail-under threshold in `.coveragerc`; (30 min; Hecho: pytest discovers `backend/tests/` and coverage reports fail below 70%).

## Phase 2: Foundational

**Purpose**: Provide configuration, database access, an importable app, and isolated
integration-test infrastructure before implementing user stories.

- [ ] T007 Validate required `DATABASE_URL` and `SESSION_SECRET` environment variables in `backend/app/config.py`; (35 min; Hecho: valid values load and missing values fail explicitly without a success-shaped fallback).
- [ ] T008 Add Psycopg connection and parameterized SQL helpers in `backend/app/database.py`; (45 min; Hecho: a smoke query succeeds against the Compose database and all query values use parameters).
- [ ] T009 Create an importable FastAPI application in `backend/app/main.py` without feature endpoints; (30 min; Hecho: `TestClient` can import and instantiate the app).
- [ ] T010 Create Testcontainers PostgreSQL and app-client fixtures in `backend/tests/conftest.py`; (50 min; Hecho: a test starts an isolated PostgreSQL container, applies `database/schema.sql` and `database/seed.sql`, and does not connect to the persistent demo database).

## Phase 3: User Story 1 - Consultar una receta (Priority: P1)

**Goal**: Anyone can browse available sample recipes and read their ingredients without
logging in.

**Independent Test**: Integration tests read the public catalog, a recipe, and its
ingredients; unknown or unavailable recipe identifiers return not found. The static
home page is served without requiring authentication.

### Integration tests first

- [ ] T011 [P] [US1] Add integration coverage for `GET /recipes` in `backend/tests/integration/test_recipe_list.py`; (35 min; Hecho: populated and empty catalog responses are asserted; this input-free endpoint has no invalid request input; FR-001, FR-018).
- [ ] T012 [P] [US1] Add integration coverage for `GET /recipes/{recipe_id}` in `backend/tests/integration/test_recipe_detail.py`; (40 min; Hecho: available recipe details, malformed/unknown IDs, unavailable recipes, and denied recipe mutations are asserted before the route exists; FR-001, FR-015, FR-017).
- [ ] T013 [P] [US1] Add integration coverage for `GET /recipes/{recipe_id}/ingredients` in `backend/tests/integration/test_recipe_ingredients.py`; (35 min; Hecho: ingredient rows and malformed/unknown recipe IDs are asserted before the route exists; FR-004, FR-015).

### API implementation

- [ ] T014 [US1] Implement the public `GET /recipes` collection in `backend/app/api/recipes.py`, returning available recipe summaries using `data-model.md` definitions `Recipe.id`, `Recipe.name`, `Recipe.description`, and `Recipe.is_available`; (40 min; Hecho: the route returns available sample recipes and an empty array when none are available; FR-001, FR-018).
- [ ] T015 [US1] Implement public `GET /recipes/{recipe_id}` in `backend/app/api/recipes.py`, using `data-model.md` definitions `Recipe.id`, `Recipe.name`, `Recipe.description`, and `Recipe.is_available`; (40 min; Hecho: available recipes include all ingredient data and unknown/unavailable IDs return not found; FR-001, FR-015).
- [ ] T016 [US1] Implement public `GET /recipes/{recipe_id}/ingredients` in `backend/app/api/recipes.py`, using `data-model.md` definitions `Ingredient.recipe_id`, `Ingredient.id`, `Ingredient.name`, `Ingredient.quantity`, and `Ingredient.unit`; (40 min; Hecho: ingredient details are independently retrievable and missing/unavailable recipes return not found; FR-003, FR-004, FR-015).

### Frontend

- [ ] T017 [P] [US1] Add public recipe-list and recipe-detail containers to `frontend/index.html`; (30 min; Hecho: the page has stable elements for recipe summaries, ingredient details, and empty/error messages; FR-001, FR-004).
- [ ] T018 [P] [US1] Style the recipe list and detail states in `frontend/styles.css`; (35 min; Hecho: list, details, and empty/error messages have distinct readable styles without a framework).
- [ ] T019 [US1] Add integration coverage for the static home page in `backend/tests/integration/test_frontend.py`; (30 min; Hecho: `GET /` serves the page and a missing static file returns not found before static mounting).
- [ ] T020 [US1] Mount `frontend/` as static files in `backend/app/main.py`; (35 min; Hecho: both assertions in `test_frontend.py` pass and the recipe page remains public).
- [ ] T021 [US1] Connect the recipe page to the catalog, detail, and ingredient routes in `frontend/app.js`; (45 min; Hecho: selecting a recipe shows its name, description, quantities, units, and a clear empty/error state; FR-001, FR-004).

## Phase 4: User Story 2 - Generar una lista de la compra (Priority: P1)

**Goal**: A user logs in, generates a list from an available recipe, and can retrieve
only their own lists, including a valid empty list for a recipe with no ingredients.

**Independent Test**: Log in as a demo consumer, generate a list, and confirm one
pending item per ingredient. An empty recipe produces zero items. A different user
cannot retrieve the list.

### Authentication tests and implementation

- [ ] T022 [P] [US2] Add unit tests for password hashing and verification in `backend/tests/unit/test_security.py`; (30 min; Hecho: tests require a non-plaintext stored hash, accept the matching password, and reject a different password; FR-019).
- [ ] T023 [P] [US2] Add integration tests for form login in `backend/tests/integration/test_auth.py`; (40 min; Hecho: successful login, invalid credentials, missing fields, and absence of an authenticated session after failure are asserted before the endpoint exists; FR-019).
- [ ] T024 [US2] Implement password hashing and verification in `backend/app/security.py` using `pwdlib[argon2]` and the canonical `data-model.md` fields `User.username` and `User.password_hash`; (40 min; Hecho: the unit tests pass and plaintext passwords are never returned or stored; FR-019).
- [ ] T025 [US2] Implement `POST /auth/login` and signed session middleware in `backend/app/api/auth.py` and `backend/app/main.py`; (45 min; Hecho: `test_auth.py` passes, successful login stores only the user ID in an HttpOnly session cookie, and invalid login creates no session; FR-019).
- [ ] T026 [US2] Add the two fictional consumer accounts through `backend/app/seed_demo_users.py`, using `data-model.md` fields `User.id`, `User.username`, and `User.password_hash`; (40 min; Hecho: the seed command is repeatable and both documented demo accounts can authenticate without storing plaintext passwords; FR-020).

### Shopping-list tests first

- [ ] T027 [P] [US2] Add unit tests for ingredient-to-item copying in `backend/tests/unit/test_shopping_list_generation.py`; (35 min; Hecho: tests require separate duplicate lines, preserved quantity/unit values, pending initial state, and an empty result for an empty recipe; FR-006, FR-013).
- [ ] T028 [P] [US2] Add integration tests for `POST /shopping-lists` in `backend/tests/integration/test_shopping_list_create.py`; (45 min; Hecho: tests assert ownership, all items, empty recipe, unknown/unavailable recipe, malformed input, and missing session before the endpoint exists; FR-005–FR-007, FR-013, FR-015).
- [ ] T029 [P] [US2] Add integration tests for `GET /shopping-lists` in `backend/tests/integration/test_shopping_lists.py`; (40 min; Hecho: tests assert an authenticated user's lists exclude another user's lists and missing session is denied before the endpoint exists; FR-008, FR-014).
- [ ] T030 [P] [US2] Add integration tests for `GET /shopping-lists/{list_id}` in `backend/tests/integration/test_shopping_list_detail.py`; (40 min; Hecho: tests assert own-list items, missing/invalid IDs, and non-owner denial without data disclosure before the endpoint exists; FR-009, FR-014).

### Shopping-list implementation

- [ ] T031 [US2] Implement list-generation logic in `backend/app/services/shopping_lists.py` using `data-model.md` fields `ShoppingList.user_id`, `ShoppingList.recipe_id`, `ShoppingList.created_at`, `ShoppingItem.shopping_list_id`, `ShoppingItem.name`, `ShoppingItem.quantity`, `ShoppingItem.unit`, and `ShoppingItem.status`; (45 min; Hecho: one pending snapshot item is created per ingredient, duplicate lines remain separate, empty recipes create zero items, and ownership comes from the session; FR-006, FR-007, FR-013).
- [ ] T032 [US2] Implement authenticated `POST /shopping-lists` in `backend/app/api/shopping_lists.py`; (45 min; Hecho: `test_shopping_list_create.py` passes and invalid/unavailable recipes create no list; FR-005–FR-007, FR-012, FR-013, FR-015).
- [ ] T033 [US2] Implement authenticated `GET /shopping-lists` in `backend/app/api/shopping_lists.py`, querying only the session owner's `ShoppingList.user_id`; (35 min; Hecho: `test_shopping_lists.py` passes and no client-supplied owner ID can widen the result; FR-008, FR-014).
- [ ] T034 [US2] Implement authenticated `GET /shopping-lists/{list_id}` in `backend/app/api/shopping_lists.py`, using `data-model.md` fields `ShoppingList.user_id`, `ShoppingItem.shopping_list_id`, `ShoppingItem.name`, `ShoppingItem.quantity`, `ShoppingItem.unit`, and `ShoppingItem.status`; (40 min; Hecho: `test_shopping_list_detail.py` passes and non-owned and unknown lists produce the same not-found response; FR-009, FR-014).

### Frontend

- [ ] T035 [P] [US2] Add the login form, list-generation form, and personal-list container to `frontend/index.html`; (35 min; Hecho: forms and result containers have stable IDs used by the script; FR-005, FR-008, FR-009, FR-019).
- [ ] T036 [US2] Connect login feedback, list generation, and own-list retrieval in `frontend/app.js`; (45 min; Hecho: successful form login redirects to the app, list requests use the same-origin session, and errors are shown without displaying other users' data; FR-005, FR-008, FR-009, FR-019).

## Phase 5: User Story 3 - Gestionar el estado de compra (Priority: P2)

**Goal**: The owner can change each item's state between pending and purchased and
see the persisted state on later reads.

**Independent Test**: With an owned list, change an item in both directions, reload the
list, and confirm the state persists. An invalid state leaves the prior state unchanged;
another user is denied.

### Tests first

- [ ] T037 [P] [US3] Add unit tests for the two permitted states in `backend/tests/unit/test_item_status.py`; (30 min; Hecho: `pendiente` and `comprado` are accepted and any other value is rejected; FR-010).
- [ ] T038 [P] [US3] Add integration tests for `PATCH /shopping-lists/{list_id}/items/{item_id}` in `backend/tests/integration/test_item_status.py`; (45 min; Hecho: tests assert both transitions, persisted reads, invalid-state non-mutation, and non-owner denial before the endpoint exists; FR-010, FR-011, FR-014).

### Implementation

- [ ] T039 [US3] Implement owner-scoped status update logic in `backend/app/services/shopping_lists.py` using canonical fields `ShoppingList.user_id` and `ShoppingItem.status` from `data-model.md`; (40 min; Hecho: only the two canonical states can be stored and invalid input leaves the previous value unchanged; FR-010, FR-011, FR-014).
- [ ] T040 [US3] Implement `PATCH /shopping-lists/{list_id}/items/{item_id}` in `backend/app/api/shopping_lists.py`; (40 min; Hecho: `test_item_status.py` passes, including persisted transitions and non-owner denial; FR-010, FR-011, FR-014).
- [ ] T041 [US3] Add purchased/pending controls and refresh behavior in `frontend/index.html` and `frontend/app.js`; (45 min; Hecho: an owner can submit either permitted state and the displayed item reflects the persisted response; FR-010, FR-011).

## Phase 6: Polish and Cross-Cutting Concerns

- [ ] T042 Run the full suite and coverage gate using `.coveragerc` and `backend/tests/`; (45 min; Hecho: pytest passes and coverage.py reports at least 70% for `backend/app`; add focused tests only for uncovered behavior).
- [ ] T043 Validate the local demo walkthrough and align `specs/001-recipe-shopping-list/quickstart.md` with the final commands and fictional credentials; (45 min; Hecho: the documented startup, login, recipe, list, status, and coverage steps are reproducible locally).

## Dependencies and Execution Order

### Phase dependencies

- **Setup (Phase 1)**: T001, T002, and T003 can start in parallel. T004 follows T003; T005 follows T004 so Compose can initialize the completed SQL files. T006 follows T001 so its discovery and coverage settings can be checked with the declared test tools.
- **Foundational (Phase 2)**: T007 precedes T008; T009 and T010 require the schema, database helper, and app bootstrap. Complete Phase 2 before either user story.
- **User stories (Phases 3–5)**: US1 and US2 can proceed independently after Phase 2; both use seeded recipes. US3 follows US2 because its end-to-end UI operates on generated lists.
- **Polish (Phase 6)**: T042 and T043 follow the user stories selected for delivery.

### User story dependencies

- **US1 (P1)**: Depends on Setup and Foundational phases only; public recipe browsing does not require login or shopping-list routes.
- **US2 (P1)**: Depends on Setup and Foundational phases only; login and list generation use seeded recipes and do not depend on the US1 frontend.
- **US3 (P2)**: Depends on US2 list creation/retrieval for the complete user journey.

### Parallel execution examples

- **US1**: Write T011, T012, and T013 together; T017 and T018 can proceed in parallel. Implement recipe routes only after their corresponding integration tests are written.
- **US2**: T022 and T023 can proceed together; after login is implemented, T027–T030 can be prepared in parallel. T035 can proceed alongside backend list implementation because it touches a separate frontend file.
- **US3**: Write T037 and T038 in parallel, then implement the service and endpoint in order.

## Implementation Strategy

### MVP first

Complete Setup and Foundational phases, then deliver **US1 only**: public sample-recipe
catalog, recipe details, independent ingredient view, and static page. It is
independently testable and demonstrates the core recipe consultation flow.

### Incremental delivery

1. Setup and shared database/test infrastructure.
2. US1 public recipe consultation MVP.
3. US2 form login and per-user shopping-list generation/retrieval.
4. US3 persisted purchased/pending status changes.
5. Run the 70% coverage gate and the local quickstart walkthrough.

