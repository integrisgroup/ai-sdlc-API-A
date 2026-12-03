# Technical design: Dinner reservation API for the cruise ship restaurant

## Context and constraints
- Intent INT-20261203-909a; requirements version 1 (REQ-1 to REQ-10, BR-1 to BR-5, AC-1.1 to AC-10.2). The requirements state no NEED-n.
- Tech guardrails (`guardrails.md`), quoted: "Must use NodeJS".
- Architect's NFR input (`nfr-input.md`), quoted: "All API routes must be authenticated". Cited below as NI-1.
- Architect's answers on this design (Tarcisio Tangerina Gambin, 2026-12-03), cited as Q1–Q5:
  - Q1: "use an API key management initially for the users".
  - Q2: "Change the contract to be compatible with the guidelines".
  - Q3: "keep on memory storage".
  - Q4: "I'm not the QE". This routes the question: `project.md` names the qe as turan.ates@integrisgroup.com, the protected-definitions owner. Q4 stays open for the qe, and TDD-10 means the design does not depend on the answer.
  - Q5: "use always local time".
- Stack today (brownfield, integrisgroup/ai-sdlc-API-A at `cbe8356`):
  - Runtime: Node 22 (`Dockerfile` `node:22-slim`; `.github/workflows/ci.yml` node-version 22), ES modules (`package.json` `"type": "module"`), no runtime dependencies.
  - Server: Node built-in `http` server in `src/server.js`, with a catch-all `OPTIONS` → 204 and routes `GET /healthz`, `GET /tasks`, `POST /tasks`, none authenticated.
  - Data: in-memory task store in `src/tasks.js`.
  - Contract: published `openapi/openapi.yaml` "Accel Tasks API" v1.0.0.
  - Tests: `node:test`, in `test/unit.test.js` and `test/intent.test.js` (protected per `.aicp/protected-tests.json`).
  - CI: runs `npm test` with no install step (`ci.yml:13`, `product-ci.yml:15`).
  - Image: built and pushed to ACR by `.github/workflows/publish-image.yml`.
  - Deployment: the repository holds no deployment or traffic-switching mechanism; `deploy/RELEASE_TIP.txt` points to a release roll outside this repository.
  - Nothing about guests, cabins, identity or reservations exists today.
- Placement (OQ-10, "brand new API") is set out in ADR-003; guest identity in ADR-004.
- Product-owner assumptions OQ-1 to OQ-7 are designed as the requirements state them. OQ-8 (listing a guest's reservations) is not designed, because no requirement exists for it.

## Brownfield assessment
- `src/server.js:14-47` serves `OPTIONS *`, `GET /healthz`, `GET /tasks` and `POST /tasks` with no authentication, which contradicts NI-1 — owner: solution_architect — resolved by TDD-5 and TDD-12 (Q2: the Tasks contract moves to 2.0.0 and every route is authenticated)
- `src/server.js:14-18` answers `OPTIONS` on every path with 204 and CORS headers before any routing or authentication — owner: tech_lead — resolved by TDD-2 and TDD-5 (authentication runs first for every request; reservation dispatch runs before the `OPTIONS` branch)
- `src/server.js:41` calls `JSON.parse` without a guard inside the request `end` handler. A malformed `POST /tasks` body throws an uncaught exception and stops the process. That stops the reservation routes too and empties the in-memory reservation store the architect chose under Q3 — owner: solution_architect — resolved by TDD-12 (malformed JSON on `POST /tasks` → 400, documented in Tasks 2.0.0; a one-line guard, in scope because it protects the in-memory reservations)
- `src/server.js:25` `/healthz` reports `repo: 'joshclements518/gh-cc-test-api'` while the attached repository is integrisgroup/ai-sdlc-API-A — owner: solution_architect — accepted limitation until the architect changes the health response body in a separate change (TDD-12 changes only its authentication)
- `src/server.js:52` starts listening as a side effect of importing the module, so tests cannot start the server on an ephemeral port — owner: tech_lead — resolved by TDD-2
- `test/unit.test.js:15` asserts contract version `1.0.0`, which the Tasks 2.0.0 change of Q2 makes false — owner: tech_lead — resolved by TDD-12 (expected value updated to `2.0.0`; the protected `test/intent.test.js` passes unchanged)
- `deploy/IDENTITY.md:4` documents `GET /healthz` as open — owner: solution_architect — resolved by TDD-12 (documents the `health`-scope key)
- `.github/workflows/ci.yml:13` and `.github/workflows/product-ci.yml:15` run `npm test` without `npm ci`, so runtime dependencies are not installed in CI — owner: qe (turan.ates@integrisgroup.com; Q4 open) — resolved by TDD-10 (no module needs an installed package to load or to pass its tests; OpenTelemetry packages are loaded only if present)

## Design items
- **TDD-1 (serves REQ-1, REQ-6, REQ-7, REQ-8) Placement.**
  - The create, retrieve, change and cancel API is a set of new routes in the existing accel-api Node process.
  - Code: new modules under `src/reservations/` (`routes.js`, `validate.js`, `store.js`, `telemetry.js`), with authentication in `src/auth/` (TDD-5, TDD-13).
  - Contract: a separate document, `openapi/reservations.yaml` "Cruise Dinner Reservations API" 1.0.0. `reservationsContractVersion()`, exported from `src/reservations/routes.js`, returns the same value.
  - Rejected:
    - adding the reservation paths to `openapi/openapi.yaml` (couples two products in one version line);
    - a new repository or service (none attached or provisioned).
  - See ADR-003.
- **TDD-2 (serves REQ-1, REQ-6, REQ-7, REQ-8, REQ-9) Routes, dispatch and bootstrap.**
  - Routes:
    - `POST /reservations` → 201 with the reservation and `Location: /reservations/{reservationId}`;
    - `GET /reservations/{reservationId}` → 200;
    - `PATCH /reservations/{reservationId}` → 200 with the updated reservation;
    - `DELETE /reservations/{reservationId}` → 204 with no body.
  - Dispatch: every request is authenticated first (TDD-5). Then `src/server.js` dispatches any path that is `/reservations` or starts with `/reservations/` to `src/reservations/routes.js`, before the existing `OPTIONS` branch.
    - A path under `/reservations` that matches neither template → 404 `NOT_FOUND`.
    - Any other method on a reservation path, including `OPTIONS` → 405 with `Allow`.
    - No CORS headers are sent on reservation paths; the consumer is a native mobile app.
  - Bootstrap: `src/server.js` exports `createAppServer({ keys, store })`, which returns an un-started `http.Server`. It calls `listen` only when run as the entry point, which reads the key registry from `ACCEL_API_KEYS_FILE` (TDD-13) and creates the store. So `node src/server.js` (the Dockerfile `CMD`) still starts the service.
  - Once a request is authenticated and has the right scope (TDD-12), the `/healthz`, `/tasks`, `OPTIONS` and 404 branches for all other paths behave as at `cbe8356`.
  - No list route (OQ-8 not decided).
  - Rejected:
    - PUT for change (REQ-7 keeps unchanged items, which is PATCH semantics);
    - a web framework (five routes, and the existing code uses `node:http`).
- **TDD-3 (serves REQ-1, REQ-4, REQ-5, REQ-6, REQ-7) Reservation time representation.**
  - Two required fields:
    - `date`: `YYYY-MM-DD`, a real calendar date;
    - `time`: `HH:MM`, 24-hour.
  - Both are always local time: the ship's local wall-clock time where the restaurant is. They carry no offset and are returned exactly as stored (Q5).
  - Opening hours (BR-2 as read by the requirements, OQ-2) are one constant pair in `validate.js`: a time is inside opening hours when `17:00 <= time < 22:00`.
  - No slot granularity is enforced (OQ-2 open).
  - Rejected: an ISO-8601 instant with offset or UTC (Q5).
- **TDD-4 (serves REQ-1) Identifiers.**
  - `reservationId` is `crypto.randomUUID()` (UUID v4), assigned on create, never reused and never changed by PATCH.
  - Rejected: the sequential `t${n}` scheme of `src/tasks.js` (guessable, and can repeat after a delete).
- **TDD-5 (serves REQ-10, NFR-1, NFR-7) Authentication by API key on every route.**
  - `src/auth/authenticate.js` runs first for every request on every path and method: reservations, `/healthz`, `/tasks`, `OPTIONS`, and unknown paths.
  - The caller sends the key in the `X-API-Key` header, format `ak.<keyId>.<secret>`. The separator is `.`, which is not in the base64url alphabet. Verification:
    1. parse the key: it must split on `.` into exactly three parts, with prefix `ak`, `keyId` matching `^[A-Za-z0-9_-]{12}$` and `secret` matching `^[A-Za-z0-9_-]{43}$`;
    2. look up `keyId` in the in-memory registry (TDD-13);
    3. compare SHA-256 hashes of the secret with `crypto.timingSafeEqual`;
    4. require `status: active`.
  - On success the request carries `{ principalId, scopes }`.
  - A missing, malformed, unknown, revoked or mismatching key gets 401 `UNAUTHENTICATED`, with `WWW-Authenticate: ApiKey realm="accel-api"` and the same body in every case. The body is not read and the store is not touched.
  - No third-party library is needed (`node:crypto` only).
  - See ADR-004.
- **TDD-6 (serves REQ-10, REQ-9, NFR-1, NFR-5) Ownership.**
  - Each stored reservation records `ownerId`, the `principalId` of the guest key that created it.
  - GET, PATCH and DELETE load by `reservationId`. A reservation whose `ownerId` differs from the caller's `principalId` is treated exactly like a missing one: 404 `NOT_FOUND`, same body, nothing changed.
  - This refuses guest B on guest A's reservation (AC-10.1, AC-10.2) without revealing that it exists.
  - `ownerId` is never returned.
  - Rejected: 403 for another guest's reservation (it confirms that the identifier exists).
- **TDD-7 (serves REQ-2, REQ-3, REQ-4, REQ-5, REQ-7, NFR-4) Validation.**
  - `src/reservations/validate.js` exports pure functions `validateCreate(body)` and `applyChange(current, patch)`. Each returns either the valid record or a list of violations, each `{field, rule}`.
  - Create: the body must be a JSON object holding only `partySize`, `date`, `time`.
    - Absent `partySize`, `date` or `time` → rule `MISSING_FIELD` on that field (REQ-5).
    - Wrong type or format (non-integer `partySize`, malformed `date`/`time`, `null`) → `INVALID_FIELD`.
    - Any other key → `UNKNOWN_FIELD`.
    - Integer `partySize` > 6 or < 1 → `PARTY_SIZE_RULE` (REQ-2, REQ-3, BR-1).
    - `time` not from 17:00 and before 22:00 → `OPENING_HOURS_RULE` (REQ-4, BR-2).
  - Change: the body must be a JSON object holding at least one of `partySize`, `date`, `time`.
    - Otherwise → `EMPTY_CHANGE`, field `body`.
    - Other keys, such as `reservationId` or `ownerId` → `UNKNOWN_FIELD`.
    - A field set to `null` → `INVALID_FIELD`.
    - The patch is merged over the current values, and the merged result is checked with the same rules as create (BR-5, REQ-7).
  - All violations found are returned together.
  - Validation completes before any store write, so a refused request saves or changes nothing.
- **TDD-8 (serves REQ-1, REQ-6, REQ-7, REQ-8, REQ-9, NFR-5, NFR-6) In-memory store (Q3).**
  - `src/reservations/store.js` defines a `ReservationStore` interface: `create(record)`, `get(reservationId)`, `replace(reservationId, record)`, `remove(reservationId)`.
  - Its in-memory implementation is a `Map` keyed by `reservationId`, with constant work per operation.
  - A record holds only `reservationId`, `ownerId`, `partySize`, `date`, `time`.
  - Cancel removes the record (OQ-6), so a later GET, PATCH or DELETE answers 404 (REQ-8, REQ-9, AC-9.3).
  - Each operation runs synchronously within one event-loop turn, so a validated change is applied whole or not at all.
  - The store is created once per process and injected through `createAppServer`.
  - Reservations live only as long as the process: a restart, crash, release or rollback empties the store. The service runs as a single instance. The architect accepted this for this increment (Q3).
- **TDD-9 (serves REQ-2, REQ-3, REQ-4, REQ-5, REQ-9, NFR-4, NFR-5) Request handling and error model.**
  - Order of checks on a reservation path:
    1. authentication (TDD-5), else 401 `UNAUTHENTICATED`;
    2. route template match, else 404 `NOT_FOUND`;
    3. `reservations` scope (TDD-12), else 403 `FORBIDDEN`;
    4. method allowed, else 405 `METHOD_NOT_ALLOWED`;
    5. for POST/PATCH, `Content-Type: application/json`, else 415 `UNSUPPORTED_MEDIA_TYPE`;
    6. body at most 16 KiB, else 413 `PAYLOAD_TOO_LARGE`;
    7. JSON parsed inside `try/catch`, else 400 `MALFORMED_JSON`;
    8. for GET/PATCH/DELETE, lookup and ownership (TDD-6), else 404 `NOT_FOUND`;
    9. validation (TDD-7), else 400 `VALIDATION_FAILED`.
  - Because the scope check comes before the method check, a key without the `reservations` scope gets 403 on any reservation path and method, including `OPTIONS`. A PATCH with malformed JSON on an unknown id gets 400 `MALFORMED_JSON`, not 404.
  - Robustness: the request stream's `error` event is handled, and each handler is wrapped so that an unexpected exception returns 500 `INTERNAL` instead of stopping the process.
  - Every error body is `application/json`: `{"error": {"code": "<code>", "message": "<text>", "details": [{"field": "<field>", "rule": "<rule>"}]}}`.
    - `code` is one of `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `METHOD_NOT_ALLOWED`, `UNSUPPORTED_MEDIA_TYPE`, `PAYLOAD_TOO_LARGE`, `MALFORMED_JSON`, `VALIDATION_FAILED`, `INTERNAL`.
    - `details` appears only with `VALIDATION_FAILED`; its `rule` is one of `MISSING_FIELD`, `INVALID_FIELD`, `UNKNOWN_FIELD`, `EMPTY_CHANGE`, `PARTY_SIZE_RULE`, `OPENING_HOURS_RULE`.
    - The `message` names the rules broken, for example "party size must be between 1 and 6" and "reservation time must be from 17:00 and before 22:00". So the refusal names the rule (REQ-2, REQ-3, REQ-4) or the missing item (REQ-5).
  - Every response on a reservation path, success or error, carries `Cache-Control: no-store`.
- **TDD-10 (serves NFR-2, NFR-5; supports REQ-1 to REQ-10) Observability with OpenTelemetry built into the code.**
  - `src/reservations/telemetry.js` is a small facade with `startRequest(route, method)` → `end({ status, outcome, errorCode, rule })`.
  - It forwards to OpenTelemetry through `src/otel.js`, which `src/server.js` imports first. At start-up `src/otel.js` loads `@opentelemetry/api`, `@opentelemetry/sdk-node` and the OTLP trace and metric exporters with dynamic `import()`.
    - It starts the SDK only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set and the packages are installed.
    - Otherwise the facade is a no-op, so no module needs an installed package to load, and CI without `npm ci` still runs every test.
    - Tests inject an in-memory recorder into the facade.
  - Span: each reservation request creates a server span `reservations <METHOD> <route template>`, with attributes:
    - `http.request.method`, `http.route`, `http.response.status_code`;
    - `reservations.outcome`: `created|read|changed|cancelled|refused|bad_request|not_found|unauthenticated|forbidden|error`. `refused` means a 400 `VALIDATION_FAILED`; `bad_request` means a 405, 413, 415 or 400 `MALFORMED_JSON`;
    - `reservations.error_code` on any error;
    - `reservations.rule` for `refused`.
  - Metrics: counter `reservations.requests` (by route, outcome, rule) and histogram `reservations.request.duration` (ms, by route).
  - Authentication: `src/auth/authenticate.js` increments `accel.auth.failures`, by route group (`reservations|tasks|health|other`), on every 401 and 403.
  - Logs: one structured JSON log line per request on stdout, with the trace id, route template, status and outcome.
  - Never recorded: the API key, `keyId`, `principalId`/`ownerId`, `reservationId`, party size, date or time.
- **TDD-11 (serves NFR-3; supports REQ-1 to REQ-10) Deployment.**
  - The reservation routes ship in the existing accel-api image (`Dockerfile`, `publish-image.yml`).
  - The release roll that deploys the image lives outside this repository. This design asks it to run blue-green with one instance per colour:
    1. start the new colour with the key registry mounted at `ACCEL_API_KEYS_FILE`;
    2. check `GET /healthz` with a `health`-scope key, and run a synthetic `POST`/`GET`/`DELETE /reservations` with a dedicated release-check guest key;
    3. switch traffic, keeping the old colour for rollback.
  - The store is in memory (Q3), so every release and every rollback starts with no reservations. Canary is not used, because two live instances would each hold different reservations.
  - `package.json` gains the OpenTelemetry packages as `optionalDependencies`, with a `package-lock.json`. The image build installs them and carries the key CLI: `COPY package-lock.json ./`, `RUN npm ci --omit=dev`, `COPY scripts ./scripts`. Base image, `PORT`, `EXPOSE` and `CMD` are unchanged.
  - The key registry file sits on a volume mounted into every running instance (both colours), so a key change reaches every instance (TDD-13).
- **TDD-12 (serves NFR-1, NFR-7; supports REQ-10) Tasks API 2.0.0 and scopes on every route (Q2, ADR-003).**
  - `openapi/openapi.yaml` moves to version 2.0.0, a breaking change because callers without a key are now refused:
    - `components.securitySchemes.apiKey` (`type: apiKey`, `in: header`, `name: X-API-Key`), with global `security: [{apiKey: []}]`;
    - `401` and `403` responses on `/healthz`, `GET /tasks`, `POST /tasks`;
    - `400` on `POST /tasks` for a malformed JSON body. The JSON parse is guarded, so the process no longer stops (Brownfield assessment); all other Tasks behaviour is unchanged;
    - the paths and the `Task` schema are unchanged.
  - `contractVersion()` in `src/tasks.js` returns `2.0.0`. `/healthz` therefore reports `contract: "2.0.0"`, and the protected `test/intent.test.js` passes unchanged.
  - The expected value in `test/unit.test.js` becomes `2.0.0`.
  - Scopes are a least-privilege choice of this design, not part of Q2 or NI-1 (NFR-7, model-proposed). They are checked after authentication; an authenticated key without the scope gets 403 `FORBIDDEN`:
    - `/healthz` needs `health`;
    - `GET /tasks` and `POST /tasks` need `tasks`;
    - reservation paths need `reservations`;
    - `OPTIONS` on other paths needs any valid key.
  - `deploy/IDENTITY.md` gains the line that `/healthz` needs an `X-API-Key` with the `health` scope.
  - The `openapi/reservations.yaml` document declares the same `apiKey` scheme.
- **TDD-13 (serves REQ-10, NFR-1, NFR-6, NFR-7) API key management (Q1, ADR-004).**
  - Registry: a JSON file named by `ACCEL_API_KEYS_FILE`, an array of entries with these fields:
    - `keyId`;
    - `secretHash`: hex SHA-256 of the secret;
    - `principalId`: an opaque guest id, a UUID assigned at issue, for guest keys;
    - `scopes`;
    - `status`: `active|revoked`;
    - `createdAt`.
  - `src/auth/registry.js` loads the file into a `Map` keyed by `keyId` at start-up and reloads it on `SIGHUP`. A reload that fails validation keeps the previous registry and logs an error.
  - The process refuses to start if the file is missing or invalid, so no route ever runs unauthenticated.
  - CLI `scripts/api-keys.js`, shipped in the image and run by operators against the registry file:
    - `issue --scopes <list> [--principal <id>]` prints the full key once and appends the hashed entry, generating a UUID `principalId` when it is omitted;
    - `revoke --key-id <id>` marks the entry `revoked`;
    - `list` prints entries without hashes.
    - Each command writes a temporary file and renames it over the registry, so a reader never sees a half-written file.
  - Keys are `ak.<keyId>.<secret>`, with a 12-character base64url `keyId` (9 random bytes) and a 43-character base64url secret (32 random bytes from `crypto.randomBytes`). The `.` separator is never part of either.
  - The registry file lives on a volume mounted into every running instance. It is readable by the service user and writable only by operators, and it holds hashes, no secrets.
  - Procedure for any key change: run the CLI, then send `SIGHUP` to every running instance, including both colours during a release. The change applies on each instance at its reload.
  - No HTTP management routes (staff and other systems are out of scope).

## Component contracts
- Cruise Dinner Reservations API (new; `POST /reservations`, `GET|PATCH|DELETE /reservations/{reservationId}`, `apiKey` security scheme on every operation) — 1.0.0 — OpenAPI 3.0.3 document `openapi/reservations.yaml` — guest mobile app
- Reservation schema (new; `reservationId` uuid, `partySize` integer 1–6, `date` `YYYY-MM-DD`, `time` `HH:MM` local time, all required) — 1.0.0 — `components.schemas.Reservation` in `openapi/reservations.yaml` — guest mobile app
- ReservationCreate schema (new; `partySize`, `date`, `time` all required, `additionalProperties: false`) — 1.0.0 — `components.schemas.ReservationCreate` in `openapi/reservations.yaml` — guest mobile app
- ReservationChange schema (new; `partySize`, `date`, `time` optional, `minProperties: 1`, `additionalProperties: false`) — 1.0.0 — `components.schemas.ReservationChange` in `openapi/reservations.yaml` — guest mobile app
- Error schema (new; `error.code`, `error.message`, `error.details[]` of `field` and `rule`, enums as in TDD-9) — 1.0.0 — `components.schemas.Error` in `openapi/reservations.yaml` — guest mobile app
- Accel Tasks API (changed from 1.0.0, breaking: API key required, 401/403 added, 400 for malformed `POST /tasks` body; paths and `Task` schema unchanged) — 2.0.0 — OpenAPI document `openapi/openapi.yaml` — existing Tasks API callers, health probes, the release roll
- API key credential (new; header `X-API-Key: ak.<keyId>.<secret>`, scopes `reservations`, `tasks`, `health`, produced by `scripts/api-keys.js`) — 1.0.0 — `apiKey` security scheme in `openapi/reservations.yaml` and `openapi/openapi.yaml` — guest mobile app, Tasks API callers, health probes
- API key registry file (new; entry fields as in TDD-13, produced by `scripts/api-keys.js`) — 1.0.0 — JSON file at `ACCEL_API_KEYS_FILE` — `src/auth/registry.js`
- ReservationStore interface (new, internal) — 1.0.0 — `src/reservations/store.js` — `src/reservations/routes.js`
- createAppServer({ keys, store }) export (new, internal) — 1.0.0 — `src/server.js` — tests, entry point
- reservationsContractVersion() export (new, internal; returns `info.version` of `openapi/reservations.yaml`) — 1.0.0 — `src/reservations/routes.js` — contract test
- Reservations telemetry (new; span name, attributes and metrics `reservations.requests`, `reservations.request.duration` of TDD-10) — 1.0.0 — OTLP export from `src/reservations/telemetry.js` — operations dashboards and alerts
- Authentication telemetry (new; metric `accel.auth.failures` by route group) — 1.0.0 — OTLP export from `src/auth/authenticate.js` — operations dashboards and alerts
- Runtime configuration (new; `ACCEL_API_KEYS_FILE` required, `OTEL_EXPORTER_OTLP_ENDPOINT` optional, `OTEL_SERVICE_NAME` optional with default `accel-api`) — 1.0.0 — environment variables of the accel-api container — the release roll

## Dependency impact
- **`src/server.js`** (accel-api, unversioned module) — changed:
  - exports `createAppServer({ keys, store })` and listens only as the entry point;
  - imports `src/otel.js`;
  - authenticates every request and checks scopes;
  - dispatches reservation paths before the `OPTIONS` branch.
  - After authentication, `/healthz`, `/tasks`, `OPTIONS` and the 404 fallback keep their response bodies and status codes.
- **`openapi/openapi.yaml`** — Accel Tasks API 1.0.0 → 2.0.0 (TDD-12). Every existing caller must send a key with the `tasks` or `health` scope.
  - Browser clients of the Tasks API stop working: CORS preflight requests carry no credentials and are refused with 401. No browser consumer is known.
- **`src/tasks.js`** — `contractVersion()` 1.0.0 → 2.0.0. Task behaviour is unchanged. In `src/server.js`, `POST /tasks` now answers 400 for malformed JSON instead of stopping the process.
- **`test/unit.test.js`** — the expected contract version changes to `2.0.0`.
- **`test/intent.test.js`** (protected) — unchanged, and still passes.
- **`README.md`** — not edited. Its note on the planned Tasks change ("bump contract to 1.1.0") becomes out of date once Tasks is 2.0.0 (see Risks).
- **`deploy/IDENTITY.md`** — gains the `health`-scope key requirement for `/healthz`.
- **`package.json`** (gh-cc-test-api 1.0.0) — gains `optionalDependencies`, with versions pinned in a new `package-lock.json`:
  - `@opentelemetry/api`
  - `@opentelemetry/sdk-node`
  - `@opentelemetry/exporter-trace-otlp-http`
  - `@opentelemetry/exporter-metrics-otlp-http`
  - The `test` script is unchanged.
- **`Dockerfile`** — gains `COPY package-lock.json ./`, `RUN npm ci --omit=dev` and `COPY scripts ./scripts`. Base image, `PORT`, `EXPOSE` and `CMD` are unchanged. Needs the solution architect's agreement.
- **`.github/workflows/*.yml`** — unchanged. CI runs without installing packages (TDD-10).
- **New files:**
  - `scripts/api-keys.js`
  - `src/auth/authenticate.js`, `src/auth/registry.js`
  - `src/reservations/*`, `src/otel.js`
  - `openapi/reservations.yaml`
- **Shared data:** none existing. The reservations store and key registry are new and process-local.
- **Image `aicp-demo-api` in ACR:** the same image now carries both APIs and needs `ACCEL_API_KEYS_FILE` to start.

## Non-functional requirements
- NFR-1 (security — authentication, satisfied by TDD-5, TDD-6, TDD-12 and TDD-13, source nfr-input.md NI-1 "All API routes must be authenticated"; the architect's answer to Q2 extends it to the existing routes)
  - Every request to accel-api, on every path and with every method, is rejected with 401 unless it carries an active API key. This includes `/healthz`, `/tasks`, `OPTIONS`, reservation paths and unknown paths.
  - Rejection happens before the body is read or any store is touched.
  - A guest reaches only reservations whose `ownerId` equals their key's `principalId` (TDD-6).
- NFR-2 (observability, satisfied by TDD-10, model-proposed)
  - Every reservation request produces an OpenTelemetry server span, increments `reservations.requests` and records `reservations.request.duration`, with outcome, error code and refusal rule as attributes.
  - Authentication failures are counted.
  - Export is over OTLP when configured and the packages are installed.
- NFR-3 (deployment, satisfied by TDD-11, model-proposed)
  - Releases are blue-green, with one instance per colour, a keyed health check and a synthetic reservation check before traffic switches. The previous colour is kept for rollback.
  - Reservations do not carry across a release or rollback; the architect accepted in-memory storage under Q3.
- NFR-4 (security — input handling, satisfied by TDD-7 and TDD-9, model-proposed; relates to review rubric SEC-01 in `docs/reviews/security.md`)
  - Reservation request bodies are capped at 16 KiB and must be JSON objects matching the schema, with no unknown fields.
  - No input reaches an interpreter or a query.
  - A malformed or oversized reservation request never stops the process.
- NFR-5 (data handling, satisfied by TDD-6, TDD-8, TDD-9 and TDD-10, model-proposed)
  - A reservation stores only `reservationId`, `ownerId`, `partySize`, `date`, `time`.
  - Responses never include `ownerId`, and they send `Cache-Control: no-store`.
  - Logs and telemetry never include the API key, `keyId`, `principalId`, `reservationId`, party size, date or time.
  - A cancelled reservation is deleted, not retained (OQ-6).
  - Retention rules beyond that are open (OQ-9, product owner).
- NFR-6 (performance, satisfied by TDD-8 and TDD-13, model-proposed)
  - Each reservation operation and each key check does constant work, whatever the number of stored reservations or keys (lookup by key, no scan).
  - No latency or throughput target is set: neither the owner (OQ-9) nor the architect gave one.
- NFR-7 (security — credential handling and least privilege, satisfied by TDD-5, TDD-12 and TDD-13, model-proposed)
  - Scopes limit each key to its route group (`reservations`, `tasks`, `health`).
  - API key secrets carry 256 bits of randomness.
  - Only the SHA-256 hash of the secret is stored, and the comparison is in constant time.
  - The full key is shown once, at issue.
  - A key can be revoked and takes effect on `SIGHUP` without a restart, so in-memory reservations are kept.

## Security
- **Authentication:**
  - An API key on every request to every route (TDD-5, TDD-12, ADR-004), verified against hashed entries in constant time.
  - The process does not start without a valid key registry, so no route can run open.
  - Browser preflight is refused, by NI-1.
- **Authorization:**
  - Scopes per route group (`reservations`, `tasks`, `health`).
  - Owner-only access to a reservation by `principalId` (TDD-6).
  - Another guest's reservation answers 404 exactly like a missing one, so identifiers cannot be probed for existence. Reservation identifiers are random UUIDs (TDD-4).
- **Data handling:**
  - A minimal record, and no credentials or reservation data in logs or telemetry (NFR-5).
  - The only identity datum is the opaque `principalId`.
- **Secrets:**
  - API keys are secrets held by their callers. The service stores only hashes.
  - The registry file sits on a mounted volume and is never committed (GOV-02). It is readable by the service user, writable only by operators, and holds no secrets.
  - Probe and release-check keys are held by the release roll's secret store.
  - Test keys are generated in process per run.
- **What an attacker must not be able to do:**
  - call any route without an active key;
  - use a guest key on `/tasks` or a tasks key on reservations;
  - read, change or cancel another guest's reservation;
  - recover a key from the registry file or from logs;
  - crash the service with a malformed or oversized reservation request;
  - learn whether a given `reservationId` exists.
- **Residual risk:** an API key is a long-lived bearer secret held on the guest's device. It has no expiry, and a leaked key works until it is revoked (see Risks).

## Operations
- **Deployment:**
  - Blue-green through the release roll outside this repository (TDD-11).
  - Before the first release:
    - mount `ACCEL_API_KEYS_FILE`;
    - issue a `health`-scope key for probes and a release-check guest key;
    - give every existing `/tasks` caller a `tasks`-scope key.
  - Without the registry file, the new colour fails to start and the switch does not happen.
- **Observability:**
  - Spans, metrics and structured logs as in TDD-10.
  - Suggested alerts:
    - 5xx share of `reservations.requests` above 1% over 5 minutes;
    - a surge in `accel.auth.failures` (a revoked or mistyped key, or key guessing).
- **Rollback:** switch traffic back to the previous colour. Reservations made since the switch are lost, because the store is in memory (Q3). The Tasks API 2.0.0 change rolls back with the image.
- **Runbook impact:** new entries for:
  - issuing a key (`scripts/api-keys.js issue`, then deliver the key to the guest or caller);
  - revoking a key (`revoke`, then `kill -HUP` on every running instance, both colours during a release);
  - "401 for every caller" (registry file not mounted or invalid; check the start-up and reload logs);
  - "service fails to start" (missing `ACCEL_API_KEYS_FILE`);
  - "reservations vanished" (a restart, crash or release with the in-memory store).
- **What on-call sees when it fails:**
  - a process exit and a failed health check on start-up misconfiguration;
  - an `accel.auth.failures` surge on key problems;
  - 500 with outcome `error` on unexpected failures, with the trace id in the log line.

## Protected contracts and files
- `openapi/openapi.yaml` Accel Tasks API — changes only as TDD-12 says (2.0.0: security scheme, 401/403). Paths and the `Task` schema may not change — ask solution_architect.
- `src/tasks.js` — only `contractVersion()` changes, to `2.0.0`. Task behaviour may not change — ask solution_architect.
- `GET /healthz` response body (`ok`, `service: "accel-api"`, `contract`, `repo`, `sha`) — only its authentication changes. The body shape may not change — ask solution_architect.
- `GET /tasks`, `POST /tasks` and `OPTIONS` on non-reservation paths in `src/server.js` — only authentication and scope checks are added — ask solution_architect.
- `test/intent.test.js` — protected suite per `.aicp/protected-tests.json`, not edited — ask qe (turan.ates@integrisgroup.com).
- `.github/workflows/*.yml` — CI and image definitions, not edited — ask qe (turan.ates@integrisgroup.com).
- `Dockerfile` base image, `PORT`, `EXPOSE`, `CMD` — the image start contract used by the release roll — ask solution_architect.
- `openapi/reservations.yaml`, once released at 1.0.0 — the new published contract for the mobile app; later changes follow semantic versioning — ask solution_architect.
- API key format and registry file format (1.0.0) — keys already issued depend on them — ask solution_architect.

## Test strategy
Common harness: `node:test`, with `createAppServer({ keys, store })` on an ephemeral port and an in-process registry holding guest keys A and B (scope `reservations`), a `tasks` key and a `health` key.

- REQ-1 → integration:
  - POST 4 guests at 19:00 returns 201 with a UUID `reservationId`, partySize 4, the date and `19:00` (AC-1.1);
  - two creates give different ids (AC-1.2).
- REQ-2 → unit on `validateCreate` and `applyChange`: 6 accepted, 7 refused with `PARTY_SIZE_RULE`. Integration:
  - AC-2.1;
  - AC-2.2, where the injected store holds no new record;
  - AC-2.3, where a PATCH to 7 is refused and GET still shows 4.
- REQ-3 → unit: 1 accepted, 0 and -1 refused with `PARTY_SIZE_RULE`. Integration: AC-3.1, AC-3.2.
- REQ-4 → unit boundaries: 16:59, 17:00, 21:59, 22:00 (refused under the OQ-2 reading), 22:30. Unit format checks: an impossible date such as `2026-02-30` and a time such as `24:00` → `INVALID_FIELD`. Integration:
  - AC-4.1, AC-4.2, AC-4.3;
  - AC-4.4, where a PATCH to 23:00 is refused and GET still shows 19:00.
- REQ-5 → unit and integration; nothing is saved in either case:
  - AC-5.1: no `partySize` → `MISSING_FIELD` on `partySize`;
  - AC-5.2: no `date` or no `time` → `MISSING_FIELD` on that field.
- REQ-6 → integration AC-6.1: create 2 at 18:00; GET by id shows 2, the date and 18:00, with no `ownerId`.
- REQ-7 → integration AC-7.1, AC-7.2, AC-7.3: PATCH both items, only size, only time. The id is unchanged, and the unchanged item keeps its value. Unit tests cover `EMPTY_CHANGE`, `UNKNOWN_FIELD` and `null` values.
- REQ-8 → integration AC-8.1: DELETE returns 204, then GET returns 404.
- REQ-9 → integration:
  - AC-9.1: GET on an unknown id → 404;
  - AC-9.2: PATCH on an unknown id with a valid body → 404, store unchanged;
  - AC-9.3: a second DELETE → 404.
- REQ-10 → integration with guest keys A and B:
  - AC-10.1: B's GET of A's reservation → 404 with no reservation fields;
  - AC-10.2: B's PATCH and DELETE → 404, and A's GET shows unchanged values.
- NFR-1 → integration across every route: `/healthz`, `GET /tasks`, `POST /tasks`, `OPTIONS /`, `OPTIONS /reservations`, each reservation operation and an unknown path.
  - Each is called with no key, a malformed key, an unknown `keyId`, a wrong secret and a revoked key → 401, with the store untouched.
  - Unit: a key whose `keyId` or secret contains `_` or `-` parses correctly, and a key with a wrong part count or length → 401.
  - The right scope → the existing responses: `/healthz` body shape and `contract: "2.0.0"`; the tasks list and create as before.
  - Unit: start-up refusal without the registry.
  - Contract test: `openapi/openapi.yaml` is version 2.0.0, and both `openapi/openapi.yaml` and `openapi/reservations.yaml` declare the `apiKey` scheme globally.
  - Integration: `POST /tasks` with malformed JSON and a `tasks` key → 400, and the server still answers afterwards.
- NFR-2 → integration with an in-memory recorder injected into the telemetry facade: one span per request with the listed attributes; counter, histogram and `accel.auth.failures` recorded. Unit: `src/otel.js` falls back to no-op when the packages are absent.
- NFR-3 → release-roll check in the development environment: the keyed health check and the synthetic reservation check run before the switch. The procedure is owned by the tech lead (Dominic.Rooijackers@integrisgroup.com) and lives outside this repository, so no test in this repository proves it.
- NFR-4 → integration: a 17 KiB body → 413; malformed JSON → 400 `MALFORMED_JSON`; wrong content type → 415; an unknown field → 400 `UNKNOWN_FIELD`. The server still answers afterwards. The TDD-9 order of checks is tested too: a PATCH on an unknown id with malformed JSON → 400, and a `tasks` key on `OPTIONS /reservations` → 403.
- NFR-5 → integration: responses never contain `ownerId` and carry `Cache-Control: no-store`. Captured log lines and telemetry attributes contain none of the key, `keyId`, `principalId`, `reservationId`, party size, date or time.
- NFR-6 → code review against PERF-01 (`docs/reviews/performance.md`): store and registry operations are keyed `Map` accesses, with no iteration per request.
- NFR-7 → integration: a key with the wrong scope → 403 on each route group. Unit on `scripts/api-keys.js` and `src/auth/registry.js`:
  - an issued key verifies;
  - the registry file contains no secret;
  - a revoked key is refused after reload with no restart, and a stored reservation survives the reload;
  - an invalid file on reload keeps the previous registry.
- Contract → a test that the `openapi/reservations.yaml` `info.version` equals `reservationsContractVersion()`. `test/intent.test.js` passes unchanged, and `test/unit.test.js` passes with the expected version `2.0.0`.

## Risks and areas of concern
- **Key distribution to guests:** ADR-004 says how keys are issued, stored and revoked, but not how each guest's mobile app receives its key. That needs the product owner (onboarding) and the solution architect (channel). Until then, keys are issued by operators and delivered out of band.
- **API keys as guest credentials:** a key is long-lived and device-held, with no expiry or rotation flow. A leaked key works until it is revoked. Acceptable as "initially" (Q1); an identity provider should replace it later (a future ADR supersedes ADR-004).
- **Tasks API 2.0.0 is breaking (Q2):**
  - Every existing `/tasks` caller and every health probe must be given a key before release.
  - Browser clients of the Tasks API stop working, because preflight is refused.
  - The planned Tasks 1.1.0 change in `README.md` would become 2.1.0. That is for its owner to update; this design does not edit the README.
- **In-memory storage (Q3):** reservations are lost on every restart, crash, release and rollback, and only one instance can run. Guests will see "not found" for reservations they made before such an event. The architect accepted this; the product owner may not expect it.
- **Q4 open with the qe (turan.ates@integrisgroup.com):** the design needs no CI change (TDD-10). Without an install step, CI does not exercise the real OpenTelemetry adapter; only the image does.
- **Shared process:** an unexpected crash in either API stops both and empties the reservations. The known `POST /tasks` crash is guarded by TDD-12; that guard touches the Tasks code beyond NI-1, for the architect to confirm at G2 (GOV-01).
- **Unbounded memory:** nothing caps reservations per guest or in total (OQ-7 leaves this open), so memory grows with use until a restart. Acceptable only while volumes stay small; OQ-7 sits with the product owner.
- **Local time (Q5):** "local time" is read as the ship's local wall-clock time. If the mobile app sends device time that differs from ship time, the opening-hours check is applied to the wrong clock.
- **Model-proposed NFRs:** NFR-2 to NFR-7 come from neither the owner nor the architect. The architect accepts, changes or drops each at G2. The heaviest are:
  - NFR-2 (TDD-10): optional OpenTelemetry packages and a Dockerfile change;
  - NFR-3 (TDD-11): asks the release roll outside this repository to run blue-green;
  - NFR-7: the scopes in TDD-12.

## Exceptions
None. Following the architect's answer to Q2, every route is authenticated (NFR-1, TDD-12). The exception requested in the previous draft is withdrawn.

## Decisions (ADRs)
- ADR-003 (adr/ADR-003-reservations-in-accel-api-all-routes-authenticated.md, Proposed): the reservation API lives in accel-api with its own contract, `openapi/reservations.yaml` 1.0.0, and the Tasks API moves to 2.0.0 so that every route is authenticated. Shapes TDD-1, TDD-2, TDD-12. Supersedes ADR-001.
- ADR-004 (adr/ADR-004-api-key-authentication.md, Proposed): API keys, managed by accel-api with hashed storage and scopes, identify every caller, and a guest key's `principalId` owns the reservation. Shapes TDD-5, TDD-6, TDD-12, TDD-13. Supersedes ADR-002.
- ADR-001 (adr/ADR-001-reservations-contract-in-accel-api.md, Superseded by ADR-003).
- ADR-002 (adr/ADR-002-guest-identity-bearer-jwt.md, Superseded by ADR-004).

## Revision notes
- Revision 3, 2026-12-03, after the supervisor's check (US034 AC1): "Component contracts" now lists each interface on one line as `- name — version — where it lives — consumers`. The Reservations schemas are split into one line each, and telemetry into reservations and authentication lines. No contract, version or design item changed.
- Revision 2, 2026-12-03, after the architect's answers to Q1–Q5 (Tarcisio Tangerina Gambin). TDD-1 to TDD-11 keep their numbers.
  - Q1 "use an API key management initially for the users":
    - TDD-5 is rewritten from bearer JWT to API keys;
    - TDD-6 now uses `principalId`;
    - TDD-13 is added for key management;
    - NFR-7 is added;
    - ADR-004 supersedes ADR-002;
    - `jose` is no longer a dependency.
  - Q2 "Change the contract to be compatible with the guidelines":
    - TDD-12 is added (Tasks API 2.0.0, scopes on every route);
    - ADR-003 supersedes ADR-001;
    - the brownfield blocker is resolved;
    - the NI-1 exception is withdrawn.
  - Q3 "keep on memory storage": TDD-8 and TDD-11 state the accepted loss of reservations on restart and release, with a single instance; the persistence question is closed.
  - Q4 "I'm not the QE": still open with the qe named in `project.md` (turan.ates@integrisgroup.com). TDD-10 now loads OpenTelemetry optionally, so CI needs no change. OpenTelemetry moves to `optionalDependencies`.
  - Q5 "use always local time": TDD-3 confirmed as the ship's local wall-clock time.
- The second spec-review round's findings are carried over:
  - authentication before route matching;
  - `Cache-Control: no-store` in TDD-9;
  - `createAppServer` takes its configuration as arguments;
  - the telemetry outcome and error-code attributes are complete;
  - `reservationsContractVersion()` is listed as a contract.
- Review round 3 fixes:
  - the key format is now `ak.<keyId>.<secret>`, with a strict parse rule (the `_` separator clashed with base64url);
  - qe and tech-lead owners are taken from `project.md`;
  - each NFR's satisfying TDD items now name it back;
  - the `POST /tasks` malformed-JSON guard moves into TDD-12 (previously an accepted limitation);
  - the CLI is shipped in the image, with a shared registry volume and a `SIGHUP` procedure across both colours;
  - scopes are attributed to NFR-7, not to Q2;
  - the README edit is dropped;
  - tests are added for date validity, check order, the key parse and the reservations security scheme;
  - the unbounded-memory risk is added.
