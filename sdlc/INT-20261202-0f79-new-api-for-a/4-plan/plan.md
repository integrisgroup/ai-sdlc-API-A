# Plan: Guest dinner reservation API for the ship restaurant

Inputs: `../3-design/spec.md` (v1, G2 approved by Tarcisio Tangerina Gambin), `../2-requirements/requirements.md` (v1, REQ-1 to REQ-10, BR-1 to BR-9), `../1-intent/intent.md`. One repository: `integrisgroup/ai-sdlc-API-A` (home, gitflow, integration branch `develop`). Verify command for every story (`project.md`): `npm run test`, which runs `node --test test/*.test.js`. Every new test file therefore goes directly under `test/` with a `.test.js` suffix; subfolders are not picked up.

Rules for every story (not repeated below): never write to `test/intent.test.js` (protected, `.aicp/protected-tests.json`), `.aicp/`, `.github/`, `deploy/`, `sdlc/` or `tests/intent/`. Keep the behaviour of `GET /healthz`, `GET /tasks`, `POST /tasks` and the `Task` schema unchanged (spec "Protected contracts and files"). All SQL uses prepared statements with bound parameters. No npm dependency other than the five OpenTelemetry packages in TDD-9 (US-8).

## Backlog

### Epic E-1: Guest dinner reservation API for the main dining room

#### Feature F-1: Contract and data foundation
- US-1 Publish the reservation contract 1.1.0 — As a guest app developer I want the `POST /dining/reservations` operation, its schemas and the `apiKeyAuth` scheme published in `openapi/openapi.yaml` 1.1.0 so that I can build the guest app against a fixed contract.
  - implements: TDD-8; REQ-1, REQ-2, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9
  - repo: integrisgroup/ai-sdlc-API-A — touches: `openapi/openapi.yaml`, `src/tasks.js`, `test/unit.test.js`, `test/contract-openapi.test.js`
  - depends_on: —
  - estimate: 3
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: solution_architect — budget_usd: 3 — max_turns: 40
  - notes: In `src/tasks.js` change only the value returned by `contractVersion()` (`1.1.0`); `listTasks` and `createTask` stay as they are. `info.version` stays the first line of the file matching `version:`, and no added key or description contains the text `version:` (the protected `test/intent.test.js` takes the first match of `/version:\s*([0-9.]+)/`). The `/healthz`, `/tasks` paths and the `Task` schema stay byte-identical. Parse the YAML in the test without adding a dependency (text or a small indentation reader). If the `priority` change named in `README.md` lands first and takes 1.1.0, stop and escalate: this story then takes the next minor version (spec Risks).
  - US-1.AC-1 Given the contract at 1.0.0 When the story is merged Then `openapi/openapi.yaml` `info.version` is `1.1.0`, `contractVersion()` returns `1.1.0`, and the protected `test/intent.test.js` passes unchanged.
  - US-1.AC-2 Given the updated contract When a guest app developer reads `POST /dining/reservations` Then it lists request `ReservationRequest` (`date`, `time`, `partySize`), responses `201 ReservationConfirmed`, `200 ReservationDeclined`, `401`, `413`, `415`, `500` with the `Error` schema, and the `apiKeyAuth` scheme (`type: apiKey`, `in: header`, `name: x-api-key`) applied to it.
  - US-1.AC-3 Given the updated contract When the `ReservationDeclined.reason` enum and the `Error.error` enum are read Then they are exactly the seven reasons and the four error codes of TDD-8, and no status value `pending` exists.
  - US-1.AC-4 Given the 1.0.0 contract When the 1.1.0 contract is compared with it Then `/healthz`, `/tasks` and `Task` are unchanged.

- US-2 Create the reservations database with migrations and the development seed — As an on-call engineer I want the reservations database created and upgraded by numbered migrations at start-up, with the 70 main dining room tables and mocked development guests so that the service records reservations durably and every environment has the same schema.
  - implements: TDD-12; REQ-2, REQ-3, REQ-5, REQ-7, REQ-8 — NFR-2, NFR-6, NFR-8
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/db.js`, `db/migrations/001_reservations.sql`, `db/migrations/002_dining_tables.sql`, `db/seed-dev.sql`, `package.json`, `test/db.test.js`
  - depends_on: —
  - estimate: 3
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 4 — max_turns: 60
  - notes: Use only `node:sqlite` (`DatabaseSync`); add `"engines": { "node": ">=22.13" }` to `package.json` and nothing else there (US-8 owns dependencies and the `start` script). `RESERVATIONS_DB_PATH` defaults to `/app/data/reservations.db`; tests use `:memory:` or a temporary file. Tables and columns exactly as TDD-12 (DB-01: no extra columns). The development seed holds only mocked guests and no API key (keys are US-6). Once merged, `001` and `002` are never edited (spec Protected contracts).
  - US-2.AC-1 Given an empty database When `src/db.js` opens it Then `001` and `002` are applied in order, `PRAGMA user_version` is 2, `PRAGMA foreign_keys` is on, and `dining_tables` holds `T4-01` to `T4-50` with 4 seats and `T8-01` to `T8-20` with 8 seats.
  - US-2.AC-2 Given a file database already at version 2 holding a reservation When `src/db.js` opens it again Then no migration is re-applied and the reservation is still there.
  - US-2.AC-3 Given `RESERVATIONS_SEED_DEV=1` When the database is opened twice Then `guests` holds exactly `guest-dev-001` and `guest-dev-002` (2027-03-10 to 2027-03-17) and `guest-dev-003` (2027-03-20 to 2027-03-27), with no duplicates; without the variable `guests` stays empty.
  - US-2.AC-4 Given the schema When a reservation with party size 7, a second reservation for the same guest and date, or a reservation for an unknown guest is inserted Then the database rejects it.

#### Feature F-2: Reservation rules and booking
- US-3 Check a reservation request against the dinner rules — As a guest I want my request checked for missing or badly formed details, dinner hours, my cruise dates and party size so that I am told in plain words why a request cannot be booked.
  - implements: TDD-2, TDD-8 (guest-facing messages); REQ-4, REQ-5, REQ-6, REQ-9 (BR-3, BR-4, BR-5, BR-6)
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservation-rules.js`, `test/reservation-rules.test.js`
  - depends_on: —
  - estimate: 3
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 3 — max_turns: 40
  - notes: Pure functions with no I/O: `checkRequest(body, cruiseDates)` takes `{ firstDate, lastDate }` from the caller and returns the first failure in TDD-2 order (`missing_field`, `invalid_field`, `outside_dinner_hours`, `date_not_in_cruise`, `party_size_not_allowed`) or ok. Constants exported from this file: first time `17:00`, last bookable time `22:00` inclusive (A3 assumption, to change if the product owner decides otherwise), party size 1 to 6. Also export the guest-facing message function for every reason of TDD-8, rendering hours and sizes from those constants; US-5's reasons (`already_reserved_that_night`, `no_table_available`) get their messages here too so all texts live in one file. "Missing" means the key is absent from the body. No advance limit on dates (BR-5).
  - US-3.AC-1 Given a guest on the cruise When they request 16:30 or 22:30 Then the result is `outside_dinner_hours` with the message "That time is outside dinner hours (17:00 to 22:00)."; When they request 17:00 Then the dinner-hours rule passes.
  - US-3.AC-2 Given a guest whose cruise dates are 2027-03-10 to 2027-03-17 When they request 2027-03-09 or 2027-03-18 Then the result is `date_not_in_cruise`; When they request 2027-03-17 Then the cruise rule passes.
  - US-3.AC-3 Given a guest on the cruise When they request a party of 0 or 7 Then the result is `party_size_not_allowed` with "Party size must be between 1 and 6."; When they request 6 Then the party-size rule passes.
  - US-3.AC-4 Given a request with no party size, no date or no time When it is checked Then the result is `missing_field` and `missingFields` names each missing field, with a message such as "Please give the party size."
  - US-3.AC-5 Given a request with a date that is not a real calendar day, a time not in `HH:MM`, or a party size that is not an integer When it is checked Then the result is `invalid_field` naming that field.

- US-4 Look up a guest's cruise dates — As a guest I want the service to know my cruise dates from my identity so that I can only book dinners during my own cruise.
  - implements: TDD-3; REQ-5 (BR-4)
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/cruise-directory.js`, `test/cruise-directory.test.js`
  - depends_on: US-2
  - estimate: 2
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 2 — max_turns: 30
  - notes: Port `getCruiseDates(guestId) → { firstDate, lastDate }` with a development adapter over the `guests` table (D-Q2). The cruise dates never come from the request body. The production adapter is out of this plan (accepted limitation, spec Risks).
  - US-4.AC-1 Given the development seed When the cruise dates of `guest-dev-001` are looked up Then the result is `{ firstDate: "2027-03-10", lastDate: "2027-03-17" }`, and for `guest-dev-003` `{ firstDate: "2027-03-20", lastDate: "2027-03-27" }`.

- US-5 Confirm a reservation only when the guest has none that night and a table is free — As a guest I want my reservation confirmed straight away on the smallest free table that fits my party so that I get an answer at once and no one else is given my table.
  - implements: TDD-4, TDD-5, TDD-6; REQ-2, REQ-3, REQ-7, REQ-8, REQ-10 (BR-7, BR-9) — NFR-5, NFR-6, NFR-7, NFR-8
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservation-store.js`, `src/dining-room.js`, `test/reservation-store.test.js`, `test/reservation-store-concurrency.test.js`
  - depends_on: US-2
  - estimate: 8
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 6 — max_turns: 80
  - notes: `confirmIfAvailable(request)` runs the one-per-night check, the table search and the insert in one `BEGIN IMMEDIATE` transaction and rolls back on any error. `holdMinutes` = 60 lives in `src/dining-room.js`. Overlap is `[start, start + 60)`. Allocation: smallest free table with `seats ≥ partySize`, ties by `table_id`. `reference` = `R-` + `crypto.randomUUID()`. The record holds only `reference, guestId, date, time, partySize, tableId, createdAt`. Tests may build their own `:memory:` inventory (for example one 4-seat table) and insert extra test guests through `src/db.js`; they must not edit the migrations. The store does not check dinner hours, cruise dates or party size (US-3 does).
  - US-5.AC-1 Given a free 4-seat table at 19:00 on 2027-03-12 and no reservation for `guest-dev-001` that night When the guest asks for 19:00 for 4 Then the reservation is confirmed with an `R-` reference and table `T4-01`, and it is stored.
  - US-5.AC-2 Given `guest-dev-001` holds a confirmed reservation on 2027-03-12 When they ask for 20:00 on 2027-03-12 Then the result is `already_reserved_that_night` and nothing is written; When they ask for 2027-03-13 Then it is confirmed.
  - US-5.AC-3 Given an inventory of exactly one 4-seat table taken by guest G at 19:00 on 2027-03-12 When guest H asks for 4 at 19:00 (or any start less than 60 minutes before or after) Then the result is `no_table_available`; When H asks for 20:00 Then it is confirmed.
  - US-5.AC-4 Given the seeded 70 tables When 71 different guests each ask for 4 at 19:00 on the same date Then the first 50 get 4-seat tables, the next 20 get 8-seat tables, and the 71st gets `no_table_available`; a party of 5 or 6 is never given a 4-seat table.
  - US-5.AC-5 Given two connections requesting the last free table at the same time When both run `confirmIfAvailable` Then exactly one is confirmed, and no table slot or guest-night is ever stored twice.
  - US-5.AC-6 Given a confirmed reservation in a file database When the database is closed and reopened Then the reservation is still there and still blocks that guest that night.

#### Feature F-3: Guest authentication
- US-6 Authenticate each guest with their own API key — As a guest I want only my own API key to let requests be made in my name so that nobody else can book dinners as me.
  - implements: TDD-7; REQ-1, REQ-5, REQ-7 — NFR-1, NFR-5
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/auth.js`, `test/auth.test.js`
  - depends_on: US-2
  - estimate: 3
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: solution_architect — budget_usd: 3 — max_turns: 50
  - notes: `authenticate(req) → guestId | null` reads only the `x-api-key` header, hashes it with SHA-256 and looks it up in `api_keys` where `revoked_at` is null. Also export the development key loader for `RESERVATIONS_DEV_API_KEYS`, which US-7 calls at start-up: it stores hashes only (`INSERT OR IGNORE`), runs only when `RESERVATIONS_SEED_DEV=1`, and stops with an error that names the unknown guest id but not the key. The spec says "`guestId:key` pairs" without a separator: use comma-separated pairs and document the format in the runbook (US-9); the tech lead may change this at G3. No raw key in the repository, the database, a log line or an error message. `src/server.js` is US-7's file.
  - US-6.AC-1 Given `RESERVATIONS_SEED_DEV=1` and development keys for `guest-dev-001` and `guest-dev-002` When the keys are loaded twice Then `api_keys` holds one SHA-256 hash per key and no raw key anywhere.
  - US-6.AC-2 Given a development key pair naming `guest-unknown` When the keys are loaded Then loading fails with an error naming `guest-unknown` and not containing the key.
  - US-6.AC-3 Given a loaded key for `guest-dev-001` When `authenticate` gets a request with that key Then it returns `guest-dev-001`; When the header is missing, the key is unknown or its `revoked_at` is set Then it returns null.
  - US-6.AC-4 Given development keys but no `RESERVATIONS_SEED_DEV=1` When start-up loading runs Then no key is stored.

#### Feature F-4: Reservation endpoint
- US-7 Serve `POST /dining/reservations` — As a guest I want to send my dinner request from the guest app and always get back "confirmed" or "declined" with a reason so that I know at once whether I have a table.
  - implements: TDD-1, TDD-11; REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10 (BR-1, BR-2, BR-9) — NFR-1, NFR-5, NFR-6, NFR-7
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservations.js`, `src/server.js`, `test/reservations.test.js`, `test/reservations-api.test.js`, `test/reservations-contract.test.js`, `test/reservations-load.test.js`
  - depends_on: US-1, US-3, US-4, US-5, US-6
  - estimate: 8
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 8 — max_turns: 100
  - notes: `requestReservation(guestId, body, deps)` in `src/reservations.js` takes its collaborators (rules, cruise directory, store, and an optional tracer/meter that defaults to no-op) by injection; US-8 fills in the telemetry. Check order: CORS preflight, `401`, `415`, `413`, then the rules. The restaurant is always `main-dining-room` (BR-1); unknown body fields are ignored; `guestId` never comes from the body. In `src/server.js`: open the database through `src/db.js` and load development keys (US-6) at start-up, add the new route and an `OPTIONS` branch for `/dining/reservations` placed before the existing catch-all `OPTIONS` branch, and add `access-control-allow-origin` to every response of the new route. The existing `cors` object and the `/healthz`, `/tasks` and catch-all branches stay as they are. The server may be split into an exported handler factory plus a `listen` only when run as the entry point, so tests can start it on an ephemeral port with an injected database (TC-7.7, TC-7.10); `node src/server.js` must still start it, and the existing branches keep their behaviour. Log lines never contain a guest id, API key or reference. Do not edit `src/reservation-rules.js`, `src/reservation-store.js`, `src/auth.js` or `src/cruise-directory.js`; a defect found there goes back to its story.
  - US-7.AC-1 Given a guest on the cruise with a valid key, a free table and no reservation that night When they post 19:00 for 4 on a cruise date Then the response is `201` with `status: "confirmed"`, `restaurant: "main-dining-room"`, the date, `19:00`, `partySize: 4` and an `R-` reference.
  - US-7.AC-2 Given any valid authenticated request When it is answered Then `status` is `confirmed` or `declined` and never `pending`, and every body matches its schema in `openapi/openapi.yaml` 1.1.0.
  - US-7.AC-3 Given a request that breaks a rule (dinner hours, cruise dates, party size, missing or bad field, already reserved that night, no table) When it is posted Then the response is `200` `declined` with the matching `reason` and message, and no reservation is written.
  - US-7.AC-4 Given a request with no key, an unknown key or a revoked key, whatever its body When it is posted Then the response is `401` `{ error: "unauthenticated" }` and no rule runs and nothing is written.
  - US-7.AC-5 Given a valid key When the body is over 4 KB, the content type is not `application/json`, the body is not valid JSON or not a JSON object, or the database is unavailable Then the response is `413`, `415`, `200 declined invalid_field` with `field: "body"`, or `500` `{ error: "internal_error" }` respectively, and nothing is written.
  - US-7.AC-6 Given a guest's party of 7 was declined When the same guest asks for 4 at the same date and time with a table free Then it is confirmed.
  - US-7.AC-7 Given the new route When a browser sends `OPTIONS /dining/reservations` Then it gets `allow-methods: POST, OPTIONS` and `allow-headers: content-type, x-api-key`, and `GET /healthz`, `GET /tasks`, `POST /tasks` and `OPTIONS` on other paths answer as before, with `/healthz` reporting `contract: "1.1.0"`.

#### Feature F-5: Observability and deployment
- US-8 Trace and count reservation requests with OpenTelemetry — As an on-call engineer I want a span and a counter for every reservation request by outcome and reason so that I can see refusals, full rooms and errors without reading guest data.
  - implements: TDD-9; REQ-1 (the observed operation; TDD-9 itself serves only NFR-3) — NFR-2, NFR-3, NFR-6
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/telemetry.js`, `src/reservations.js`, `src/server.js`, `package.json`, `package-lock.json`, `test/telemetry.test.js`
  - depends_on: US-7
  - estimate: 5
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 5 — max_turns: 70
  - notes: Precondition outside this backlog: qe (turan.ates@integrisgroup.com) adds `npm ci` before `npm test` in `.github/workflows/ci.yml` and `product-ci.yml` (D-Q5). This story merges only after that change. Runtime dependencies are exactly `@opentelemetry/api`, `@opentelemetry/sdk-node`, `@opentelemetry/auto-instrumentations-node`, `@opentelemetry/exporter-trace-otlp-http`, `@opentelemetry/exporter-metrics-otlp-http`, with a committed `package-lock.json`. The `start` script becomes `node --import ./src/telemetry.js src/server.js`; the `engines` field from US-2 stays. Unit tests inject a fake tracer and meter and do not import the SDK (no extra dev dependency). In `src/server.js` change only what is needed to pass the tracer and meter to `requestReservation`. Shares `src/reservations.js` and `src/server.js` with US-7, so it starts only after US-7 is merged. The `Dockerfile` is US-9's file.
  - US-8.AC-1 Given a fake tracer and meter When a request is confirmed or declined Then one span `reservation.request` is recorded with `reservation.outcome` (and `reservation.reason` when declined), and `reservation.requests` is incremented once with the same attributes.
  - US-8.AC-2 Given the store throws When a request is handled Then the span status is `ERROR`.
  - US-8.AC-3 Given any request When its span, counter and log lines are inspected Then none contains the guest id, the API key or the reference.
  - US-8.AC-4 Given `OTEL_SDK_DISABLED=true` When the server is started with `node --import ./src/telemetry.js src/server.js` Then `GET /healthz` answers `200`.

- US-9 Run the service with a persistent database and a contract health check — As a release engineer I want the image to run with the SQLite file on a mounted volume, a script that checks `/healthz` reports the new contract, and a runbook so that reservations survive a restart and traffic only moves to an instance serving 1.1.0.
  - implements: TDD-10; REQ-3 (reservations kept across restarts; TDD-10 itself serves only NFR-4 and NFR-8) — NFR-4, NFR-8
  - repo: integrisgroup/ai-sdlc-API-A — touches: `Dockerfile`, `scripts/check-health-contract.mjs`, `docs/runbooks/reservations.md`, `test/deploy.test.js`, `test/persistence.test.js`
  - depends_on: US-2, US-8
  - estimate: 3
  - owner: jclements@integrisgroup.com (dev_lead) — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 4 — max_turns: 50
  - notes: `Dockerfile`: copy `package-lock.json` and `db/`, run `npm ci --omit=dev`, create `/app/data`, `CMD ["node", "--import", "./src/telemetry.js", "src/server.js"]`; base stays `node:22-slim`. `.github/workflows/publish-image.yml` is not changed (it is qe's file); wiring `scripts/check-health-contract.mjs` into the release pipeline is for qe/the release owner. The script is how this plan makes the spec's NFR-4 "deployment check in the release pipeline" testable inside `npm run test`; the spec does not name it. Production blue-green waits on the production store (accepted limitation, spec TDD-10); this story delivers the development deployment, the check script and the documented blue-green procedure. Runbook entries: revoking a guest's key (`revoked_at`), database file or volume unavailable (`500`, nothing partial), applying migrations, changing the table inventory (new migration, never edit `002`), the `RESERVATIONS_DEV_API_KEYS` format, and rollback to the 1.0.0 image.
  - US-9.AC-1 Given an instance whose `/healthz` reports `contract: "1.1.0"` When `node scripts/check-health-contract.mjs <url> 1.1.0` runs Then it exits 0; Given `1.0.0` or no answer Then it exits non-zero.
  - US-9.AC-2 Given the server on a file database with a confirmed reservation for `guest-dev-001` on 2027-03-12 When the process is stopped and started again on the same file Then that guest's next request on 2027-03-12 is declined `already_reserved_that_night`.
  - US-9.AC-3 Given the `Dockerfile` When it is read Then it copies `package-lock.json` and `db/`, runs `npm ci --omit=dev`, creates `/app/data`, and starts with `--import ./src/telemetry.js`.
  - US-9.AC-4 Given `docs/runbooks/reservations.md` When on-call opens it Then it has entries for key revocation, database unavailable, migrations, table inventory, development keys, and rollback.

## Test plan
All test cases run under `npm run test`. Integration tests start the server on an ephemeral port with a `:memory:` (or temporary file) database, `RESERVATIONS_SEED_DEV=1` and test keys for the mocked guests; no test uses real guest data.

- TC-1.1 (US-1, proves REQ-1 / TDD-8) — level: contract — data: `openapi/openapi.yaml`, `src/tasks.js` — expected: first match of `/version:\s*([0-9.]+)/` is `1.1.0` and equals `contractVersion()`; `test/unit.test.js` expects `1.1.0`.
- TC-1.2 (US-1, proves REQ-1, REQ-2, REQ-9 / TDD-8) — level: contract — data: `openapi/openapi.yaml` — expected: `POST /dining/reservations` exists with `ReservationRequest`, responses `201`, `200`, `401`, `413`, `415`, `500`, and security `apiKeyAuth` (`apiKey`, `header`, `x-api-key`).
- TC-1.3 (US-1, proves REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9 / TDD-8) — level: contract — data: `openapi/openapi.yaml` — expected: `reason` enum is exactly the seven TDD-8 values; `Error.error` enum is `unauthenticated`, `payload_too_large`, `unsupported_media_type`, `internal_error`; `status` enum is `confirmed`, `declined` only.
- TC-1.4 (US-1, proves REQ-1 / TDD-8, protected contracts) — level: contract — data: the 1.0.0 text of `/healthz`, `/tasks`, `Task` (lines 6–42 and 45–55 of the 1.0.0 file), embedded in the test — expected: identical in 1.1.0.
- TC-2.1 (US-2, proves REQ-2, REQ-8 / TDD-12) — level: unit — data: `:memory:` — expected: `user_version` 2, `foreign_keys` on, four tables, 50 × 4-seat `T4-01..T4-50`, 20 × 8-seat `T8-01..T8-20`.
- TC-2.2 (US-2, proves REQ-3 / TDD-12, NFR-8) — level: unit — data: temporary file database with one reservation, opened twice — expected: no error, no migration re-applied, reservation present.
- TC-2.3 (US-2, proves REQ-5 / TDD-12, NFR-6) — level: unit — data: `RESERVATIONS_SEED_DEV=1`, opened twice; then without the flag — expected: exactly the three mocked guests with the TDD-12 dates, no duplicates; empty `guests` without the flag.
- TC-2.4 (US-2, proves REQ-3, REQ-7 / TDD-12) — level: unit — data: inserts with party size 7, a second row for the same guest and date, an unknown guest — expected: each rejected by CHECK, UNIQUE, FOREIGN KEY.
- TC-2.5 (US-2, proves REQ-3 / TDD-12, NFR-6) — level: unit — data: `PRAGMA table_info` — expected: `reservations` and `guests` columns exactly as TDD-12; `RESERVATIONS_DB_PATH` default is `/app/data/reservations.db`.
- TC-3.1 (US-3, proves REQ-4 / TDD-2) — level: unit — data: times 16:30, 22:30, 17:00, 22:00 — expected: 16:30 and 22:30 → `outside_dinner_hours` with "That time is outside dinner hours (17:00 to 22:00)."; 17:00 and 22:00 pass (22:00 is the A3 assumption).
- TC-3.2 (US-3, proves REQ-5 / TDD-2) — level: unit — data: cruise 2027-03-10 to 2027-03-17; dates 2027-03-09, 2027-03-18, 2027-03-10, 2027-03-17 — expected: first two → `date_not_in_cruise` with "That date is not during your cruise."; last two pass.
- TC-3.3 (US-3, proves REQ-6 / TDD-2) — level: unit — data: party sizes 0, 7, 1, 6 — expected: 0 and 7 → `party_size_not_allowed` with "Party size must be between 1 and 6."; 1 and 6 pass.
- TC-3.4 (US-3, proves REQ-9 / TDD-2) — level: unit — data: bodies without `partySize`, without `date`, without `time`, and `{}` — expected: `missing_field` with `missingFields` `["partySize"]`, `["date"]`, `["time"]`, and all three; message "Please give the party size." for the first.
- TC-3.5 (US-3, proves REQ-9 / TDD-2) — level: unit — data: date `2027-02-30`, time `7pm`, `24:00`, `19:60`, partySize `4.5`, `"4"` — expected: `invalid_field` with `field` `date`, `time`, `time`, `time`, `partySize`, `partySize`.
- TC-3.6 (US-3, proves REQ-4, REQ-6, REQ-9 / TDD-2) — level: unit — data: no time and partySize 9; time 16:00 and partySize 9 — expected: `missing_field`; `outside_dinner_hours` (fixed rule order).
- TC-3.7 (US-3, proves REQ-7, REQ-8 / TDD-8) — level: unit — data: message function for `already_reserved_that_night`, `no_table_available`, `invalid_field` (`date`) — expected: "You already have a dinner reservation that night.", "No table is available at that time.", "The date is not in the right format."
- TC-4.1 (US-4, proves REQ-5 / TDD-3) — level: unit — data: seeded `:memory:` — expected: `guest-dev-001` → 2027-03-10..2027-03-17; `guest-dev-003` → 2027-03-20..2027-03-27.
- TC-5.1 (US-5, proves REQ-2, REQ-3 / TDD-5, TDD-6, NFR-5, NFR-6) — level: unit — data: seeded 70 tables; `guest-dev-001`, 2027-03-12, 19:00, 4 — expected: confirmed, reference matches `^R-[0-9a-f-]{36}$`, table `T4-01`, stored record has exactly the seven TDD-6 fields.
- TC-5.2 (US-5, proves REQ-7, REQ-3, REQ-10 / TDD-4) — level: unit — data: after TC-5.1, same guest 2027-03-12 20:00, then 2027-03-13 19:00 — expected: `already_reserved_that_night` with row count unchanged; then confirmed.
- TC-5.3 (US-5, proves REQ-8 / TDD-5) — level: unit — data: inventory of one 4-seat table; guest G 19:00 confirmed; guest H at 19:00, 19:59, 18:01, 20:00, 18:00 (fresh database per start time) — expected: 19:00, 19:59, 18:01 → `no_table_available`; 20:00 and 18:00 confirmed.
- TC-5.4 (US-5, proves REQ-8 / TDD-5) — level: unit — data: seeded 70 tables; 71 test guests each 4 at 19:00 on 2027-03-12 — expected: 1–50 get `T4-01..T4-50`, 51–70 get `T8-01..T8-20`, 71st `no_table_available`.
- TC-5.5 (US-5, proves REQ-8 / TDD-5) — level: unit — data: party of 6 with 4-seat tables free; party of 5 with all 8-seat tables taken at that time — expected: `T8-01`; `no_table_available`.
- TC-5.6 (US-5, proves REQ-3, REQ-8 / TDD-6) — level: integration — data: temporary file database, one-table inventory, two worker threads calling `confirmIfAvailable` for the same slot (repeated 20 times with different dates) — expected: per slot exactly one confirmed; no two rows share a table with overlapping start, no guest has two rows on one date; a request that is not confirmed is declined or fails with nothing written.
- TC-5.7 (US-5, proves REQ-10 / TDD-6) — level: unit — data: store whose insert is forced to fail (closed database) — expected: error raised, row count unchanged.
- TC-5.8 (US-5, proves REQ-3 / TDD-6, NFR-8) — level: unit — data: temporary file database, confirm, close, reopen — expected: reservation present; same guest same night → `already_reserved_that_night`.
- TC-5.9 (US-5, proves REQ-3 / TDD-6, NFR-5) — level: unit — data: test guest id `x'); DROP TABLE reservations;--` — expected: reservation stored with that literal guest id; `reservations` table intact.
- TC-6.1 (US-6, proves REQ-1 / TDD-7, NFR-5) — level: unit — data: `RESERVATIONS_SEED_DEV=1`, keys for `guest-dev-001`, `guest-dev-002`, loaded twice — expected: 2 rows, `key_hash` = SHA-256 hex of each key, no column equals a raw key.
- TC-6.2 (US-6, proves TDD-7, NFR-5) — level: unit — data: pair `guest-unknown:secret-x` — expected: error message contains `guest-unknown` and not `secret-x`.
- TC-6.3 (US-6, proves REQ-1 / TDD-7, NFR-1) — level: unit — data: requests with the valid key, no header, an unknown key, a key with `revoked_at` set — expected: `guest-dev-001`, null, null, null.
- TC-6.4 (US-6, proves TDD-7, NFR-5) — level: unit — data: keys set, `RESERVATIONS_SEED_DEV` unset — expected: `api_keys` empty.
- TC-7.1 (US-7, proves REQ-1, REQ-2 / TDD-1) — level: integration — data: `guest-dev-001` key; `{date:"2027-03-12", time:"19:00", partySize:4}` — expected: `201`, `confirmed`, `main-dining-room`, same date/time/size, `R-` reference (AC-1.1, AC-2.1).
- TC-7.2 (US-7, proves REQ-3, REQ-7 / TDD-4) — level: integration — data: after TC-7.1, 2027-03-12 20:00; then 2027-03-13 19:00 — expected: `200 declined already_reserved_that_night`; then `201` (AC-3.1, AC-7.1, AC-7.2).
- TC-7.3 (US-7, proves REQ-4 / TDD-2) — level: integration — data: `guest-dev-002`, 16:30, 22:30, then 17:00 — expected: `outside_dinner_hours` twice, then `201` (AC-4.1–4.3).
- TC-7.4 (US-7, proves REQ-5 / TDD-3, TDD-7) — level: integration — data: `guest-dev-003` (cruise 2027-03-20..27) asks for 2027-03-19, 2027-03-28, then 2027-03-27 19:00 — expected: `date_not_in_cruise` twice, then `201` (AC-5.1–5.3).
- TC-7.5 (US-7, proves REQ-6, REQ-10 / TDD-2, TDD-6) — level: integration — data: fresh database; `guest-dev-001` partySize 0, then 7, then 4 at 2027-03-12 19:00; `guest-dev-002` partySize 6 — expected: `party_size_not_allowed` twice, then `201`; `201` for 6 (AC-6.1–6.3, AC-10.1).
- TC-7.6 (US-7, proves REQ-9 / TDD-2) — level: integration — data: bodies missing partySize, date, time — expected: `200 declined missing_field` with `missingFields` naming each (AC-9.1–9.3).
- TC-7.7 (US-7, proves REQ-8 / TDD-5) — level: integration — data: server on a database whose inventory is one 4-seat table; `guest-dev-001` 19:00 for 4, then `guest-dev-002` 19:00 for 4 on the same date — expected: `201`, then `200 declined no_table_available` (AC-3.2, AC-8.1).
- TC-7.8 (US-7, proves REQ-1 / TDD-7, TDD-11, NFR-1) — level: integration — data: no key; unknown key; revoked key; no key with `text/plain` 5 KB body — expected: `401 {error:"unauthenticated", message}` each, reservation count unchanged.
- TC-7.9 (US-7, proves REQ-9 / TDD-11, NFR-7) — level: integration — data: valid key with a 5 KB JSON body; `text/plain`; body `{`; body `[]`; valid body plus `{"note":"x"}` — expected: `413`; `415`; `200 invalid_field field:"body"` twice; `201`.
- TC-7.10 (US-7, proves REQ-10 / TDD-11) — level: integration — data: database closed under a running server — expected: `500 {error:"internal_error", message}` with no cause detail; nothing written; process still serving.
- TC-7.11 (US-7, proves REQ-1 / TDD-11) — level: integration — data: `OPTIONS /dining/reservations`; `201`, `200`, `401` responses; `OPTIONS /tasks`, `GET /healthz` — expected: new route preflight `allow-methods: POST, OPTIONS`, `allow-headers: content-type, x-api-key`; `access-control-allow-origin` on all new-route responses; other paths' headers as before.
- TC-7.12 (US-7, proves REQ-1, REQ-2, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9 / TDD-8) — level: contract — data: every response body from TC-7.1–TC-7.10 — expected: matches its `openapi/openapi.yaml` 1.1.0 schema (required fields, types, enums; `missingFields` only with `missing_field`, `field` only with `invalid_field`; never `pending`). Hand-written, no validator dependency.
- TC-7.13 (US-7, proves REQ-1 / TDD-7, NFR-5) — level: integration — data: `guest-dev-001` key with body `guestId:"guest-dev-002"` for 2027-03-14 19:00; then `guest-dev-002` for 2027-03-14 — expected: reservation stored for `guest-dev-001`; `guest-dev-002` confirmed.
- TC-7.14 (US-7, proves REQ-10 / TDD-1) — level: integration — data: reservation row count before and after every decline in TC-7.2–TC-7.9 — expected: unchanged.
- TC-7.15 (US-7, proves REQ-1 / TDD-8, protected contracts) — level: integration — data: `GET /healthz`, `GET /tasks`, `POST /tasks` — expected: `/healthz` shape `{ ok, service, repo, contract, sha }` with `contract: "1.1.0"`; `/tasks` responses as in 1.0.0.
- TC-7.16 (US-7, proves REQ-2 / TDD-6, NFR-7) — level: integration — data: 50 test guests, 50 concurrent valid requests on a `:memory:` database — expected: every response `201` or `200`, measured p95 under 500 ms.
- TC-7.17 (US-7, proves REQ-1 / NFR-6) — level: integration — data: captured stdout and stderr during TC-7.1–TC-7.10 — expected: no guest id, API key or reference.
- TC-8.1 (US-8, proves REQ-1 / TDD-9, NFR-3) — level: unit — data: fake tracer and meter; one confirmed, one `party_size_not_allowed` request — expected: one `reservation.request` span each with `reservation.outcome` (`confirmed`/`declined`) and `reservation.reason` when declined; `reservation.requests` +1 each with the same attributes.
- TC-8.2 (US-8, proves TDD-9, NFR-3) — level: unit — data: store stub that throws — expected: span status `ERROR`.
- TC-8.3 (US-8, proves TDD-9, NFR-6) — level: unit — data: spans, counter attributes and logs from TC-8.1 and TC-8.2 — expected: no guest id, API key or reference.
- TC-8.4 (US-8, proves REQ-1 / TDD-9, NFR-2) — level: integration — data: `OTEL_SDK_DISABLED=true`, `node --import ./src/telemetry.js src/server.js` — expected: `GET /healthz` `200`; `package.json` `dependencies` are exactly the five TDD-9 packages and `package-lock.json` exists.
- TC-9.1 (US-9, proves TDD-10, NFR-4) — level: integration — data: stub HTTP server answering `contract` `1.1.0`, `1.0.0`; a closed port — expected: `scripts/check-health-contract.mjs` exits 0, non-zero, non-zero.
- TC-9.2 (US-9, proves REQ-3 / TDD-10, NFR-8) — level: integration — data: server process on a temporary file at `RESERVATIONS_DB_PATH`, `guest-dev-001` confirmed 2027-03-12 19:00; process stopped and started — expected: next request 2027-03-12 20:00 → `already_reserved_that_night`.
- TC-9.3 (US-9, proves TDD-10, NFR-2, NFR-4) — level: unit — data: `Dockerfile` text — expected: `FROM node:22-slim`, copies `package-lock.json` and `db`, `npm ci --omit=dev`, `/app/data`, `CMD` with `--import ./src/telemetry.js`.
- TC-9.4 (US-9, proves TDD-10, NFR-4) — level: unit — data: `docs/runbooks/reservations.md` — expected: headings for key revocation, database unavailable, migrations, table inventory, development keys, rollback.

## Order
0. Outside this backlog, before US-8 merges: qe adds `npm ci` before `npm test` in `.github/workflows/ci.yml` and `.github/workflows/product-ci.yml` (D-Q5).
1. US-1 (contract first)
2. US-2 (migrations before code)
3. US-3 (pure rules; can run alongside US-2)
4. US-4 (needs the `guests` table)
5. US-6 (needs `api_keys`)
6. US-5 (needs `dining_tables` and `reservations`)
7. US-7 (consumer of US-1, US-3, US-4, US-5, US-6)
8. US-8 (shares `src/reservations.js`, `src/server.js` with US-7 and `package.json` with US-2; starts after US-7 merges)
9. US-9 (shares the start command with US-8; `Dockerfile` needs `db/` and `package-lock.json`)

Shared files: `package.json` (US-2 `engines`, then US-8 dependencies and `start`); `src/reservations.js` and `src/server.js` (US-7, then US-8). The order above keeps them sequential.

## Coverage
- REQ-1 → US-1, US-6, US-7, US-8; REQ-2 → US-1, US-2, US-5, US-7; REQ-3 → US-2, US-5, US-7, US-9; REQ-4 → US-1, US-3, US-7; REQ-5 → US-1, US-2, US-3, US-4, US-6, US-7; REQ-6 → US-1, US-3, US-7; REQ-7 → US-1, US-2, US-5, US-6, US-7; REQ-8 → US-1, US-2, US-5, US-7; REQ-9 → US-1, US-3, US-7; REQ-10 → US-5, US-7
- TDD-1 → US-7; TDD-2 → US-3; TDD-3 → US-4; TDD-4 → US-5; TDD-5 → US-5; TDD-6 → US-5; TDD-7 → US-6; TDD-8 → US-1 (messages in US-3); TDD-9 → US-8; TDD-10 → US-9; TDD-11 → US-7; TDD-12 → US-2
- NFR-1 → US-6, US-7; NFR-2 → US-2, US-8, US-9 (and code review at G4); NFR-3 → US-8; NFR-4 → US-9 (production blue-green waits on the production store); NFR-5 → US-5, US-6, US-7; NFR-6 → US-2, US-5, US-7, US-8; NFR-7 → US-5, US-7; NFR-8 → US-2, US-5, US-9
- BR-1, BR-2, BR-9 → US-7; BR-3, BR-4, BR-5, BR-6 → US-3; BR-4 → US-4; BR-7 → US-5; BR-8 (no fee) → nothing to build; the contract has no payment field (US-1).
