# Technical design: Guest dinner reservation API for the ship restaurant

## Context and constraints
- Guardrail GR-1 (`guardrails.md`, line 3): "Must use NodeJS".
- Architect's NFR input NI-1 (`nfr-input.md`, line 3): "All API routes must be authenticated".
- Architect's answers to the design questions (Tarcisio Tangerina Gambin, 2026-12-02): D-Q1 "adopt an API key strategy. For development, use mocked data stored on sqlite."; D-Q2 "don't have the API contracts yet. For now, we will work with recommended mocked data in development using sqlite."; D-Q3 "50 tables for 4, and 20 tables for 8. Must hold for 60 minutes."; D-Q4 "use sqlite for development."; D-Q5 "yes".
- Inputs: requirements v1 (`../2-requirements/requirements.md`, REQ-1 to REQ-10, BR-1 to BR-9, no NEED-n), intent (`../1-intent/intent.md`).
- Stack today: Node.js 22 (`Dockerfile` `FROM node:22-slim`, `.github/workflows/ci.yml` `node-version: '22'`), ES modules (`package.json` `"type": "module"`), the built-in `node:http` server with no framework and no runtime dependencies (`package.json` has no `dependencies`), tests on `node:test` (`npm test`).
- What exists (brownfield, `integrisgroup/ai-sdlc-API-A` at `e2077242a2`): the task inbox service `accel-api` — `src/server.js` routes `GET /healthz`, `GET /tasks`, `POST /tasks`; `src/tasks.js` keeps tasks in an in-memory array and returns `contractVersion()` = `1.0.0`; contract `openapi/openapi.yaml` 1.0.0. The image is built by `Dockerfile` and pushed by `.github/workflows/publish-image.yml` on `main`. There is no database and no migration tooling.
- Scope of this version: the development environment, with SQLite holding the reservations and mocked guest, API-key and cruise-date data (D-Q1, D-Q2, D-Q4). The production identity source, cruise-dates source and production store are not yet known. They are recorded as accepted limitations, and the ports in TDD-3, TDD-6 and TDD-7 are where they plug in.
- Time model: every date and time in this design is the ship's local wall-clock date (`YYYY-MM-DD`) and time (`HH:MM`, 24-hour) as the guest app sends it (requirements A3). The service does no time-zone conversion. "Night" (BR-7) means the dinner date.

## Brownfield assessment
- `src/server.js` serves every route without authentication, while NI-1 requires all API routes to be authenticated — owner: solution_architect — new route resolved by TDD-7; existing `/tasks` and `/healthz` are accepted limitation until the next intent that changes `/tasks` or `/healthz`, under proposed exception EX-1 (the requirements put changes to them out of scope).
- `src/server.js` CORS allows only `GET, OPTIONS` and the `content-type` header, so a browser-hosted client could not send an authenticated `POST` — owner: tech_lead — resolved by TDD-11.
- `src/tasks.js` holds data in process memory, lost on restart; REQ-3 needs reservations recorded — owner: solution_architect — resolved by TDD-6 and TDD-12 (SQLite, D-Q4) for development; the production store is accepted limitation until the solution architect names it, before the first production release.
- `src/server.js` and `package.json` have no OpenTelemetry instrumentation (only `console.log`) — owner: tech_lead — resolved by TDD-9.
- `.github/workflows/ci.yml` (`npm test`) and `.github/workflows/product-ci.yml` (`npm test --if-present`) run the tests without installing dependencies, so the first runtime dependency (TDD-9) would break CI — owner: qe (protected definitions owner per `project.md`) — resolved by TDD-9: qe adds an `npm ci` step (agreed in D-Q5).
- `src/tasks.js` hard-codes `contractVersion()` = `1.0.0`, and the protected `test/intent.test.js` asserts it equals the first match of `/version:\s*([0-9.]+)/` in `openapi/openapi.yaml`; `test/unit.test.js` asserts `1.0.0` — owner: tech_lead, with qe informed because the protected suite reads this value — resolved by TDD-8.
- `src/server.js` `POST /tasks` calls `JSON.parse` without a guard, so a malformed body throws in the request handler — owner: tech_lead — accepted limitation until the next intent that changes `/tasks` (out of scope here); the new route does not reuse this code (TDD-11).
- `src/server.js` `/healthz` reports `repo: 'joshclements518/gh-cc-test-api'`, while the code is in `integrisgroup/ai-sdlc-API-A` (`deploy/IDENTITY.md` names only the service, `accel-api` / `gh-cc-test-api`) — owner: tech_lead, who decides the right value — accepted limitation until the next intent that changes `/healthz` (out of scope here).
- No source in the repository for guest identity, guest cruise dates, or main dining room tables (requirements A1, A10) — owner: solution_architect — resolved by TDD-3, TDD-5, TDD-7 and TDD-12 for development (mocked data in SQLite, table figures from D-Q3); the production identity and cruise-dates sources are accepted limitation until the solution architect provides their API contracts (D-Q2), before the first production release.

## Design items
- TDD-1 (serves REQ-1, REQ-2, REQ-10) New operation `POST /dining/reservations` in the existing service, routed from `src/server.js` to `requestReservation(guestId, body, deps)` in a new `src/reservations.js`. Request body: `{ "date": "YYYY-MM-DD", "time": "HH:MM", "partySize": <integer> }`. There is no restaurant field: the service always books the main dining room (BR-1). The response body always has `status` `confirmed` or `declined`, never `pending` (BR-9): `201` with `{ status: "confirmed", reference, restaurant: "main-dining-room", date, time, partySize }`, or `200` with `{ status: "declined", reason, message, missingFields?, field? }` (`missingFields` only for `missing_field`, `field` only for `invalid_field`). Check order: CORS preflight, then authentication (TDD-7, `401`), then `415` and `413` (TDD-11), then the rules (TDD-2), so an unauthenticated caller only ever gets `401`. Rejected: a separate service (see ADR-001); `4xx` for business declines (the guest app would have to read two shapes for one outcome).
- TDD-2 (serves REQ-4, REQ-6, REQ-9) Pure rule functions in a new `src/reservation-rules.js`, evaluated in this fixed order, returning the first failure:
  1. Missing fields → `missing_field`, listing every missing one in `missingFields` (REQ-9).
  2. Badly formed fields → `invalid_field` naming the field: `date` not a real calendar date, `time` not `HH:MM`, or `partySize` not an integer.
  3. Time before 17:00 or after the last bookable time → `outside_dinner_hours` (REQ-4). 17:00 is inclusive per AC-4.3. The last bookable time is a constant set to 22:00 inclusive until the product owner settles A3.
  4. Date outside the guest's cruise dates → `date_not_in_cruise` (REQ-5, via TDD-3).
  5. `partySize` < 1 or > 6 → `party_size_not_allowed` (REQ-6).
  6. Then TDD-4 and TDD-5.

  Rejected: returning every failing rule at once (the requirements give one reason per decline).
- TDD-3 (serves REQ-5) Cruise-dates lookup behind a port `getCruiseDates(guestId) → { firstDate, lastDate }` in a new `src/cruise-directory.js`. A date is allowed when `firstDate ≤ date ≤ lastDate` (inclusive, AC-5.1 to AC-5.3), with no advance limit (BR-5). The development adapter reads the mocked `guests` table from TDD-12 (D-Q2). A production adapter is added behind the same port once the architect supplies the guest system's API contract. Rejected: taking cruise dates from the request body (the guest could widen them).
- TDD-4 (serves REQ-7, REQ-3) One-reservation-per-night check: decline with `already_reserved_that_night` when the store holds a confirmed reservation for the same `guestId` and `date`. Only the requesting guest is counted (requirements A7). `UNIQUE (guest_id, dinner_date)` on `reservations` (TDD-12) backs the check.
- TDD-5 (serves REQ-2, REQ-8) Table availability against the main dining room inventory set by the architect (D-Q3):
  - Tables: 50 tables of 4 seats (`T4-01` to `T4-50`) and 20 tables of 8 seats (`T8-01` to `T8-20`), seeded into `dining_tables` (TDD-12).
  - Hold: `holdMinutes` = 60, a constant in a new `src/dining-room.js`.
  - Free table: one with `seats ≥ partySize` and no confirmed reservation on the same date whose start is less than 60 minutes before or after the requested start (overlap of `[start, start + 60)` intervals).
  - Allocation: the smallest free table that fits, ties broken by `table_id`. Parties of 1 to 4 take a 4-seat table, or an 8-seat table when no 4-seat table is free. Parties of 5 to 6 need an 8-seat table.
  - No table → `no_table_available`.

  Rejected: a per-slot covers count (it cannot express table sizes, AC-3.2); fixed seatings (not decided, A9).
- TDD-6 (serves REQ-3, REQ-10, REQ-2) Reservation store port in a new `src/reservation-store.js`:
  - One write operation, `confirmIfAvailable(request)`. In one SQLite transaction opened with `BEGIN IMMEDIATE`, it runs TDD-4, finds a table per TDD-5 and inserts the record, so two concurrent requests cannot take the same table or give one guest two reservations a night.
  - A declined request writes nothing (REQ-10); a failure rolls back.
  - Record: `{ reference, guestId, date, time, partySize, tableId, createdAt }`.
  - `reference` is `R-` plus `crypto.randomUUID()`, not sequential like task ids, so references cannot be guessed.
  - Adapter: SQLite through Node's built-in `node:sqlite` (`DatabaseSync`), which adds no npm dependency and needs Node ≥ 22.13 (`engines` in `package.json`). Tests open `:memory:` databases.

  Rejected: `better-sqlite3` (a native add-on build in `node:22-slim` and in CI, for no gain over the built-in module); keeping the in-memory array (lost on restart, REQ-3).
- TDD-7 (serves REQ-1, REQ-5, REQ-7; supplies the guest identity of requirements A1 that the cruise-dates and one-per-night checks key on) API-key authentication (D-Q1) on `POST /dining/reservations` in a new `src/auth.js`:
  - Each guest has their own key, so the key identifies the guest (ADR-002).
  - Header: `x-api-key: <key>`.
  - Lookup: the service computes SHA-256 of the key and looks it up in `api_keys` (TDD-12), where `revoked_at` must be null. `guestId` comes from that row, never from the body.
  - A missing, unknown or revoked key → `401` with no reservation logic run.
  - Development keys are mocked: they are read from the environment variable `RESERVATIONS_DEV_API_KEYS` (`guestId:key` pairs) and stored only as hashes at start-up. No raw key is committed. This is only allowed with `RESERVATIONS_SEED_DEV=1`, which is applied first. The insert is idempotent (`INSERT OR IGNORE`). A pair naming a guest that is not in `guests` stops start-up with an error that names the guest id, not the key.
  - The production key issuance and lookup are not yet known and plug in behind the same `authenticate(req) → guestId | null` function.

  Rejected: one shared app key with a guest id in a header or the body (any key holder could book as any guest, which breaks BR-7 and REQ-5); a guest id or cabin number with no secret.
- TDD-8 (serves REQ-1, REQ-2, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9) Contract changes to `openapi/openapi.yaml`:
  - Add the operation and an `apiKeyAuth` security scheme (`type: apiKey`, `in: header`, `name: x-api-key`) applied to it.
  - Add schemas `ReservationRequest`, `ReservationConfirmed` and `ReservationDeclined`. The `reason` enum is `missing_field`, `invalid_field`, `outside_dinner_hours`, `date_not_in_cruise`, `party_size_not_allowed`, `already_reserved_that_night`, `no_table_available`.
  - Responses listed: `201`, `200`, `401`, `413`, `415`, `500`.
  - Bump `info.version` to `1.1.0` (additive, minor). `contractVersion()` in `src/tasks.js` returns `1.1.0`, and the expectation in `test/unit.test.js` moves with it.
  - `info.version` stays the first line of the file matching `version:`, and no new key or description text contains `version:`. The protected `test/intent.test.js` regex `/version:\s*([0-9.]+)/` has no word boundary and takes the first match.
  - Guest-facing `message` texts (English), with hours and sizes rendered from the same constants the rules use so they cannot drift:
    - "That time is outside dinner hours (<first> to <last>)."
    - "That date is not during your cruise."
    - "Party size must be between <min> and <max>."
    - "You already have a dinner reservation that night."
    - "No table is available at that time."
    - "Please give the <field name>." (for example "Please give the party size.")
    - "The <field name> is not in the right format." (`invalid_field`)
  - `401`, `413`, `415` and `500` share one schema, `Error` `{ error: <code>, message }`, with codes `unauthenticated`, `payload_too_large`, `unsupported_media_type` and `internal_error`; no detail of the cause is returned.
- TDD-9 (serves NFR-3) OpenTelemetry:
  - A new `src/telemetry.js` starts the OpenTelemetry Node SDK with HTTP auto-instrumentation and an OTLP exporter configured by the standard `OTEL_*` environment variables. It loads before the server: `node --import ./src/telemetry.js src/server.js` in `npm start` and in the `Dockerfile` `CMD`.
  - `src/reservations.js` adds a span `reservation.request` with attributes `reservation.outcome` and `reservation.reason`, and a counter `reservation.requests` with the same attributes.
  - No guest id, API key or reference appears in any attribute or log line.
  - Runtime dependencies added: `@opentelemetry/api`, `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`, `@opentelemetry/exporter-trace-otlp-http`, `@opentelemetry/exporter-metrics-otlp-http`, with a committed `package-lock.json` and an `npm ci --omit=dev` step in the `Dockerfile`.
  - qe adds `npm ci` before `npm test` in `.github/workflows/ci.yml` and `product-ci.yml` (agreed in D-Q5); this item merges after that change.
  - The reservation modules take the tracer by injection, so their unit tests do not import the SDK.

  Rejected: hand-rolled metrics without OpenTelemetry (no traces, and a second instrumentation to replace later).
- TDD-10 (serves NFR-4, NFR-8) Deployment of the existing image (`publish-image.yml`, triggered on `main`, → ACR `aicp-demo-api:<sha>`; `develop` is the integration branch per the gitflow in use):
  - Development: one instance, with the SQLite file at `RESERVATIONS_DB_PATH` (default `/app/data/reservations.db`) on a mounted volume, so reservations survive a restart or redeploy.
  - Production: blue-green. The new colour starts, passes `GET /healthz` reporting `contract: 1.1.0`, and takes traffic in one switch; the old colour is kept until the switch is confirmed.
  - Both colours need one shared store, which a per-instance SQLite file is not, so blue-green waits on the production store (accepted limitation, see Brownfield assessment).
- TDD-11 (serves REQ-1, REQ-9) Request handling for the new route:
  - `OPTIONS /dining/reservations` answers `allow-methods: POST, OPTIONS` and `allow-headers: content-type, x-api-key`. Every response of the new route, including `401`, `413`, `415` and `500`, carries `access-control-allow-origin` the same way the existing `cors` object does. Other paths keep the existing `cors` headers unchanged.
  - Bodies over 4 KB → `413`.
  - `content-type` other than `application/json` → `415`.
  - An unexpected failure (for example the database unavailable) → `500`, with no reservation written.
  - A body that does not parse, or is not a JSON object, is declined with `invalid_field` (`field: "body"`) instead of throwing.
  - Unknown body fields are ignored.
- TDD-12 (serves REQ-3, REQ-5, REQ-2, REQ-8, REQ-7) SQLite schema, migrations and development seed. A new `src/db.js` opens the database at `RESERVATIONS_DB_PATH` (`:memory:` in tests), turns on `PRAGMA foreign_keys`, and applies the numbered SQL files in a new `db/migrations/` in order at start-up, tracked by `PRAGMA user_version` (the repo has no migration tool; DB-02 in `docs/reviews/database.md`).
  - `db/migrations/001_reservations.sql` creates four tables:
    - `guests (guest_id TEXT PRIMARY KEY, first_cruise_date TEXT NOT NULL, last_cruise_date TEXT NOT NULL)`
    - `api_keys (key_hash TEXT PRIMARY KEY, guest_id TEXT NOT NULL REFERENCES guests, revoked_at TEXT)`
    - `dining_tables (table_id TEXT PRIMARY KEY, seats INTEGER NOT NULL CHECK (seats > 0))`
    - `reservations (reference TEXT PRIMARY KEY, guest_id TEXT NOT NULL REFERENCES guests, dinner_date TEXT NOT NULL, dinner_time TEXT NOT NULL, start_minute INTEGER NOT NULL, party_size INTEGER NOT NULL CHECK (party_size BETWEEN 1 AND 6), table_id TEXT NOT NULL REFERENCES dining_tables, created_at TEXT NOT NULL, UNIQUE (guest_id, dinner_date))`, with an index on `(dinner_date, table_id, start_minute)`.
  - `db/migrations/002_dining_tables.sql` seeds the 70 tables from TDD-5 (real figures, D-Q3).
  - `db/seed-dev.sql` (mocked data, D-Q2) is applied only when `RESERVATIONS_SEED_DEV=1`, with `INSERT OR IGNORE` so it is safe on every start of a persistent file database. It holds guests `guest-dev-001` and `guest-dev-002` with cruise dates 2027-03-10 to 2027-03-17 and `guest-dev-003` with 2027-03-20 to 2027-03-27, matching the dates in the acceptance criteria.

## Component contracts
- `POST /dining/reservations` (operation, request `ReservationRequest`, responses `201 ReservationConfirmed`, `200 ReservationDeclined`, `401`/`413`/`415`/`500 Error`) — 1.1.0 — OpenAPI `openapi/openapi.yaml` — guest app on the guest's phone (BR-2).
- `ReservationRequest`, `ReservationConfirmed`, `ReservationDeclined`, `Error` schemas and `apiKeyAuth` security scheme (`x-api-key` header) — 1.1.0 — OpenAPI `openapi/openapi.yaml` `components` — guest app.
- Reservations database schema (`guests`, `api_keys`, `dining_tables`, `reservations`) — schema version 2 (`PRAGMA user_version` after `002`) — `db/migrations/*.sql`, SQLite — `src/reservation-store.js`, `src/cruise-directory.js`, `src/auth.js`.
- Cruise-dates port `getCruiseDates(guestId)` — 1 (internal) — `src/cruise-directory.js` — `src/reservations.js`.
- Authentication function `authenticate(req) → guestId | null` — 1 (internal) — `src/auth.js` — `src/server.js`.
- Reservation store port `confirmIfAvailable` — 1 (internal) — `src/reservation-store.js` — `src/reservations.js`.
- Telemetry: span `reservation.request`, counter `reservation.requests` (attributes `reservation.outcome`, `reservation.reason`) — 1 — OTLP export — on-call dashboards.

## Dependency impact
- `openapi/openapi.yaml` 1.0.0 → 1.1.0: additive only; `/healthz`, `/tasks` and `Task` unchanged.
- `src/tasks.js` `contractVersion()` `1.0.0` → `1.1.0`; consumers `src/server.js` (`/healthz` `contract` field), `test/intent.test.js` (protected), `test/unit.test.js`.
- `GET /healthz` response shape unchanged; the `contract` value becomes `1.1.0` (`src/server.js` returns `{ ok, service, repo, contract, sha }`, of which `deploy/IDENTITY.md` documents `ok`, `contract` and `service`; any reader of `contract` sees the new value).
- `src/server.js`: new route, new `OPTIONS` branch for the new path, database open at start-up, telemetry import; existing branches unchanged.
- `package.json`: first runtime dependencies (OpenTelemetry, TDD-9), `engines.node` `>=22.13` (for `node:sqlite`), `start` script, new `package-lock.json`.
- `Dockerfile`: copy `package-lock.json` and `db/`, `npm ci --omit=dev`, `CMD` with `--import ./src/telemetry.js`, a `/app/data` directory for the SQLite file. The image build in `.github/workflows/publish-image.yml` then needs npm registry access; the workflow file itself is unchanged.
- `.github/workflows/ci.yml`, `.github/workflows/product-ci.yml`: an `npm ci` step before `npm test`, changed by qe (D-Q5), not by this design's stories.
- New shared data: the SQLite reservations database (schema version 2). No existing data changes.
- `README.md` names a later candidate change that also bumps the contract to 1.1.0 (`priority` on tasks); see Risks.

## Non-functional requirements
The requirements state no NEED-n (A12). NFR-1 and NFR-2 come from the architect's inputs. The rest are marked (model-proposed) and are for the architect to accept, change or drop at G2. TDD-9 (OpenTelemetry, which brings the only npm dependencies and the CI change) and TDD-10 serve only model-proposed NFRs and can be dropped without affecting any REQ-n.
- NFR-1 (security, satisfied by TDD-7, TDD-11, source NI-1 / nfr-input.md) `POST /dining/reservations` rejects any request without a valid, unrevoked API key with `401` before any rule runs. Existing routes: EX-1.
- NFR-2 (stack, satisfied by TDD-1 to TDD-12, source GR-1 / guardrails.md) All new code is JavaScript on Node.js; SQLite is used through Node's built-in `node:sqlite`; no other runtime is added. (GR-1 names no version; the design needs Node.js ≥ 22.13 within the 22 line already used by `Dockerfile` and CI.)
- NFR-3 (observability, satisfied by TDD-9) (model-proposed) Every reservation request emits an OpenTelemetry server span and increments `reservation.requests` by outcome and reason; errors set span status `ERROR`.
- NFR-4 (deployment, satisfied by TDD-10) (model-proposed) Production deploys blue-green: one traffic switch after the new colour passes `/healthz` with `contract: 1.1.0`; rollback is switching back. Development runs one instance.
- NFR-5 (security, satisfied by TDD-7, TDD-12, TDD-6) (model-proposed) A guest can only book as themselves: `guestId` comes only from their own API key; keys are stored as SHA-256 hashes, can be revoked, and never appear in logs; references are random UUIDs.
- NFR-6 (data handling, satisfied by TDD-6, TDD-9, TDD-12) (model-proposed) A reservation record holds only `reference, guestId, date, time, partySize, tableId, createdAt` — no name, cabin or contact data; the `guests` table holds only id and cruise dates; guest id, API key and reference never appear in spans, metrics or logs. Development data is mocked, not real guest data.
- NFR-7 (performance, satisfied by TDD-6, TDD-11, TDD-12) (model-proposed) Server-side p95 under 500 ms for `POST /dining/reservations` with the SQLite store and the 70-table inventory; bodies over 4 KB rejected. No owner figure exists (requirements A12).
- NFR-8 (data handling, satisfied by TDD-6, TDD-10, TDD-12) (model-proposed) Confirmed reservations survive a process restart and a redeploy in development (SQLite file on a mounted volume); surviving a blue-green switch depends on the production store (accepted limitation).

## Security
- Authentication: per-guest API key in `x-api-key` (TDD-7, ADR-002). Keys are looked up by SHA-256 hash; raw keys are never stored or logged. Development keys come from the `RESERVATIONS_DEV_API_KEYS` environment variable, not from the repository.
- Authorization: an authenticated guest may request for themselves only; the guest is the key's owner. There is no staff or admin operation.
- Input: strict JSON object, 4 KB limit, field formats checked before use (SEC-01 in `docs/reviews/security.md`); all SQL uses prepared statements with bound parameters, never string concatenation.
- Data handling: NFR-6. No payment data (BR-8).
- Secrets: API keys, the database path and OpenTelemetry endpoints come from environment variables injected at deploy time; none in the repository or image.
- An attacker must not be able to: book as another guest, book without a key, recover keys from the database, enumerate or guess references, inject SQL, crash the process with a malformed body, or read guest identifiers from telemetry.
- Residual risk: an API key held by a phone app is a long-lived bearer secret; a leaked key lets its holder book as that one guest until the key is revoked.

## Operations
- Deployment: TDD-10. Development: one instance with the SQLite file on a mounted volume, `RESERVATIONS_SEED_DEV=1` to load mocked guests. Production: blue-green once the production store is named.
- Observability: TDD-9. On-call sees `reservation.requests` by `reservation.outcome`/`reservation.reason` and span errors. A spike of `no_table_available` means the room is full or `dining_tables` is wrong. A spike of `401` means a key-distribution problem or misuse. `500`s with database errors mean the SQLite file or volume is unavailable.
- Rollback: redeploy (development) or switch back (production) to the previous 1.0.0 image. That removes the endpoint. Migrations only add tables, so the old image ignores them, and the reservations stay in the database for the next 1.1.0 deploy.
- Runbook: add entries for revoking a guest's key (`revoked_at`), database file or volume unavailable (requests fail with `500`, no partial reservation), applying migrations, and changing the table inventory (a new migration, not an edit of `002`).

## Protected contracts and files
- `openapi/openapi.yaml` paths `/healthz`, `/tasks` and schema `Task` — existing consumers of the task inbox; out of scope (requirements "Out of scope") — ask solution_architect.
- `GET /healthz` response shape `{ ok, service, repo, contract, sha }` and its unauthenticated access — deploy probe and service identity (`deploy/IDENTITY.md`) — ask solution_architect.
- `GET /tasks`, `POST /tasks` behaviour in `src/server.js` and `src/tasks.js` (`listTasks`, `createTask`) — out of scope — ask product_owner.
- `test/intent.test.js` — protected suite listed in `.aicp/protected-tests.json`; it reads `info.version` and `contractVersion()`, which TDD-8 changes together to `1.1.0` without touching the test — ask qe.
- `deploy/IDENTITY.md`, `deploy/RELEASE_TIP.txt` — release identity and release-roll inputs; not changed by this design — ask solution_architect.
- `.aicp/protected-tests.json` and `.github/workflows/*.yml` — protected definitions, owner qe (`project.md`); only qe adds the `npm ci` step (D-Q5) — ask qe.
- `db/migrations/001_reservations.sql`, `db/migrations/002_dining_tables.sql` once merged — applied migrations are never edited; changes go in a new numbered file — ask tech_lead.

## Test strategy
- REQ-1 → integration (`node:test`, server started on a `:memory:` database with mocked guests and test API keys): a valid request returns `status` `confirmed` or `declined`, never `pending`. A contract test, hand-written with `node:test` and no validator dependency, checks that every response's fields, types and `reason`/`error` values match the schemas in `openapi/openapi.yaml` 1.1.0. Integration: CORS headers are present on `201`, `200` and `401`; a request with no key and a `text/plain` 5 KB body gets `401`.
- REQ-2 → integration: free table, rules met → `201` with date, time, party size and an `R-` reference (AC-2.1, AC-4.3, AC-5.3, AC-6.2).
- REQ-3 → unit on the SQLite store plus integration: a confirmed reservation blocks the same guest that night (AC-3.1) and takes the table (AC-3.2); a reservation is still there after the database file is closed and reopened.
- REQ-4 → unit on `src/reservation-rules.js`: 16:30 and 22:30 declined `outside_dinner_hours`, 17:00 allowed (AC-4.1 to AC-4.3); 22:00 allowed, as a test of the A3 assumption that is changed if the product owner decides otherwise.
- REQ-5 → unit with the mocked `guests` rows: 9 and 18 March declined `date_not_in_cruise`, 17 March allowed (AC-5.1 to AC-5.3).
- REQ-6 → unit: 0 and 7 declined `party_size_not_allowed`, 6 allowed (AC-6.1 to AC-6.3).
- REQ-7 → integration: second request the same night declined `already_reserved_that_night`, next night confirmed (AC-7.1, AC-7.2).
- REQ-8 → integration with a test inventory of one 4-seat table: a second party at an overlapping time declined `no_table_available` (AC-8.1), a start 60 minutes later confirmed. With the seeded 70 tables: the 51st party of 4 at 19:00 gets an 8-seat table and the 71st is declined, and a party of 6 is never given a 4-seat table. A concurrency test on `confirmIfAvailable` allocates a table once.
- REQ-9 → unit: each missing field is named in `missingFields` (AC-9.1 to AC-9.3); malformed JSON and a non-object body are declined `invalid_field`, with no throw. Integration: a 5 KB body → `413`, `text/plain` → `415`, a closed database → `500` with nothing written.
- REQ-10 → integration: reservation row count unchanged after any decline; party of 7 then party of 4 confirmed (AC-10.1).
- Intent Tests: one protected file per story, written by qe from the AC-n above.
- NFR-1 → integration: missing, unknown and revoked API keys → `401` and the database untouched.
- NFR-2 → code review at G4: the diff adds only JavaScript under `src/`, SQL under `db/` and npm packages, and the image base stays `node`.
- NFR-3 → unit with an in-memory span exporter: span and counter carry outcome and reason, and no attribute contains the guest id.
- NFR-4 → deployment check in the release pipeline: `/healthz` on the new instance reports `contract: 1.1.0` before traffic moves.
- NFR-5 → integration: a `guestId` in the body is ignored; the reservation belongs to the key's guest; `api_keys` holds only hashes.
- NFR-6 → unit: the stored record has exactly the listed fields; log capture contains no guest id or API key.
- NFR-7 → load check on the SQLite store (e.g. 50 concurrent requests) reporting p95; `413` for a 5 KB body.
- NFR-8 → integration: start the server on a file database, confirm a reservation, restart, and the guest's next request that night is declined `already_reserved_that_night`.

## Risks and areas of concern
- Production sources not yet known (D-Q1, D-Q2, D-Q4 answered for development only): API-key issuance to the guest app, the guest system's cruise-dates API, and the production store. Before the first production release, the solution architect provides them and a design revision adds the adapters behind TDD-3, TDD-6 and TDD-7.
- API-key strategy (D-Q1) read as one key per guest (ADR-002). If the architect meant one shared app key, the service has no trustworthy guest identity and REQ-5 and REQ-7 cannot be enforced; the solution architect confirms at G2.
- NI-1 scope over the existing `/tasks` and `/healthz` was not answered. EX-1 is proposed. If the architect will not accept it, the product owner must move `/tasks` into scope; `/healthz` is also the deploy probe.
- Table allocation: smaller parties fall through to 8-seat tables when the 4-seat tables are full, which can leave parties of 5 to 6 with no table. This is a business policy for the product owner to confirm.
- `node:sqlite` is marked experimental in Node 22 and prints a warning at start-up; acceptable for development, to be revisited with the production store.
- Contract version collision: `README.md` plans a `priority` change that also bumps to 1.1.0; whichever lands second must take the next minor version.
- Assumptions that are the product owner's to confirm, built as stated and not blocking design: 22:00 bookable inclusive (A3), any minute within dinner hours (A9), past times on the current day are not declined (A8), the one-per-night limit counts only the requesting guest (A7), and the fixed rule order in TDD-2 decides which reason a guest sees when several rules fail.
- Ship's local time: the service trusts the date and time the guest app sends; if the app and the ship disagree across a time-zone change, a guest may see a decline for dinner hours.

## Exceptions
- EX-1 (deviation from NI-1, `nfr-input.md`):
  - Deviation: `GET /healthz`, `GET /tasks` and `POST /tasks` stay unauthenticated.
  - Scope: those three existing operations in `src/server.js` only; every route this design adds is authenticated.
  - Owner: solution_architect.
  - Expiry: the next intent that changes `/tasks` or `/healthz`.
  - Mitigation: neither route reads or returns reservation or guest data, and `/healthz` must stay open as the deploy probe (TDD-10).
  - If the architect wants `/tasks` authenticated in this release instead, the product owner has to move it into scope.

## Decisions (ADRs)
- ADR-001 (adr/ADR-001-reservations-in-existing-service.md, Proposed): add the reservation API to the existing `accel-api` service and its contract as 1.1.0 instead of a new service; shapes TDD-1, TDD-8, TDD-10.
- ADR-002 (adr/ADR-002-per-guest-api-keys.md, Proposed): authenticate with one API key per guest, stored hashed, and take the guest identity from the key; shapes TDD-7, TDD-12.

## Revision notes
- 2026-12-02, after answers to D-Q1 to D-Q5 (Tarcisio Tangerina Gambin):
  - D-Q1: TDD-7 changed from bearer tokens to per-guest API keys (`x-api-key`, hashed lookup, mocked development keys), and ADR-002 was added. TDD-8 now uses the `apiKeyAuth` scheme, TDD-11 allows the `x-api-key` header, and NFR-1, NFR-5 and Security were updated.
  - D-Q2 and D-Q4: SQLite for development with mocked guest data. TDD-3 and TDD-6 got SQLite adapters, and TDD-12 (schema, migrations, development seed) was added. Production sources and store became accepted limitations.
  - D-Q3: TDD-5 now uses 50 tables of 4 and 20 tables of 8 with a 60-minute hold.
  - D-Q5: the CI install step by qe is agreed; TDD-9 is no longer gated.
  - TDD-10, NFR-4 and NFR-8 now separate development (single instance, SQLite volume) from production blue-green.
  - Brownfield blockers re-dispositioned. TDD-1 to TDD-11 and NFR-1 to NFR-8 keep their numbers.
