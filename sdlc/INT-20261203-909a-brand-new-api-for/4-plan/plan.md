# Plan: Dinner reservation API for the cruise ship restaurant

Intent INT-20261203-909a. Design: `../3-design/spec.md` version 1 (TDD-1 to TDD-13, NFR-1 to NFR-7), approved at G2 by Tarcisio Tangerina Gambin. Requirements version 1 (REQ-1 to REQ-10, BR-1 to BR-5). One repository: `integrisgroup/ai-sdlc-API-A` (branch from `develop`, gitflow).

Rules for every story (the task contract):
- Done means `npm run test` (the project's verify command, `node --test test/*.test.js`) exits 0, with the story's TC-n.k cases present and passing, and `test/intent.test.js` passing unchanged. Exceptions, named in the test plan: the code-review parts of TC-3.7, TC-4.5 and TC-6.4 are checked by the QE owner at review (G4) against PERF-01 and SEC-01; TC-11.5 runs in the release roll outside this repository. Every other TC is automated under `npm run test`.
- Outcome: US-2, US-5, US-6, US-8 and US-9 deliver the intent's measurable outcome (a reservation created, retrieved, changed and cancelled end to end; party-size and opening-hours breaches refused). US-1, US-3, US-4, US-7, US-10 and US-11 deliver NI-1 and NFR-1 to NFR-7 and move no product outcome by themselves.
- CI runs `npm test` with no `npm ci` (spec, Brownfield assessment), so no test and no module in `src/` may need an installed package to load. Tests read the OpenAPI files as text (regex or line scanning), with no YAML library.
- Never in any story's write scope: `test/intent.test.js` (protected, `.aicp/protected-tests.json`), `.github/**`, `README.md`, `tests/intent/**`, `sdlc/**`, `.claude/**`. The `/healthz` body shape, the Tasks paths and the `Task` schema are protected contracts (spec, "Protected contracts and files"); ask the solution_architect before changing them.
- Owners from `project.md`: delivery owner Dominic.Rooijackers@integrisgroup.com (dev_lead); QE owner turan.ates@integrisgroup.com (qe).
- Test dates use a fixed future date, 2027-03-15, unless a case says otherwise. Times are the ship's local wall-clock time (TDD-3, Q5).

## Backlog

### Epic E-1: Every accel-api route is authenticated (NI-1, Q1, Q2)

#### Feature F-1: Published contracts
- US-1 Publish the Tasks API 2.0.0 contract — As an existing Tasks API caller I want the Tasks contract to declare the API-key requirement as a new major version so that I know my calls must carry a key with the right scope before the change ships.
  - implements: TDD-12; REQ-10; NFR-1, NFR-7
  - repo: integrisgroup/ai-sdlc-API-A — touches: `openapi/openapi.yaml`, `src/tasks.js`, `test/unit.test.js`, `deploy/IDENTITY.md`, `test/tasks-contract.test.js`
  - depends_on: —
  - estimate: 2
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: solution_architect — budget_usd: 2 — max_turns: 30
  - notes: Only the changes TDD-12 lists. Paths and the `Task` schema stay as they are; in `src/tasks.js` only `contractVersion()` changes. `info.version` must stay the first `version:` line in the file, because the protected `test/intent.test.js` reads the first match. Do not edit `test/intent.test.js` or `README.md` (its 1.1.0 note is left to its owner, spec Risks). The enforcement this contract describes lands in US-7 on the same feature branch; do not release before US-7.
  - US-1.AC-1 Given `openapi/openapi.yaml` When it is read Then `info.version` is `2.0.0`, `contractVersion()` returns `'2.0.0'`, and `test/intent.test.js` passes unchanged.
  - US-1.AC-2 Given `openapi/openapi.yaml` When it is read Then `components.securitySchemes.apiKey` is `type: apiKey`, `in: header`, `name: X-API-Key`, and a top-level `security: [{apiKey: []}]` applies to every operation.
  - US-1.AC-3 Given `GET /healthz`, `GET /tasks` and `POST /tasks` in the contract When their responses are read Then each lists `401` and `403`, `POST /tasks` also lists `400` for a malformed JSON body, the only paths are `/healthz` and `/tasks`, and the `Task` schema still requires `id`, `title`, `status` with `status` enum `open`, `archived`.
  - US-1.AC-4 Given `deploy/IDENTITY.md` When it is read Then it states that `GET /healthz` needs an `X-API-Key` header carrying a key with the `health` scope.

#### Feature F-2: API key management
- US-3 API key registry and key CLI — As an operator I want to issue, list and revoke API keys that the service stores only as hashes so that every caller can be given a revocable, least-privilege key and the service never holds a secret.
  - implements: TDD-13, TDD-5; REQ-10; NFR-1, NFR-6, NFR-7
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/auth/registry.js`, `scripts/api-keys.js`, `test/auth-registry.test.js`, `test/api-keys-cli.test.js`
  - depends_on: —
  - estimate: 5
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 4 — max_turns: 60
  - notes: `node:crypto`, `node:fs` only. The key format and the registry file format are protected contracts at 1.0.0 (spec). `src/auth/registry.js` exports, for later stories and the test harness: `loadRegistry(path)` (throws on a missing or invalid file) returning a registry with `get(keyId)` and `reload()`; `createRegistry(entries)` (in-memory, for tests); `issueKey({ scopes, principalId })` returning `{ key, entry }`; `hashSecret(secret)` (hex SHA-256). The CLI works on the file named by `ACCEL_API_KEYS_FILE` and creates it as an empty array when it does not exist (needed to issue the first key). Do not wire `SIGHUP` here; the entry point does it in US-7. Tests write registry files only under `os.tmpdir()`.
  - US-3.AC-1 Given `ACCEL_API_KEYS_FILE` names a file that does not exist When `node scripts/api-keys.js issue --scopes reservations` runs Then it prints exactly one key matching `^ak\.[A-Za-z0-9_-]{12}\.[A-Za-z0-9_-]{43}$`, and the file holds one entry with `keyId`, `secretHash` (64 hex characters, the SHA-256 of the printed secret), a UUID `principalId`, `scopes: ["reservations"]`, `status: "active"` and `createdAt`, and the printed secret appears nowhere in the file.
  - US-3.AC-2 Given a registry file When `issue --scopes tasks --principal p-123` runs Then the new entry's `principalId` is `p-123` and its scopes are `["tasks"]`.
  - US-3.AC-3 Given an issued key When `revoke --key-id <keyId>` runs Then that entry's `status` is `revoked` and the others are unchanged; and When `list` runs Then it prints every entry without `secretHash`.
  - US-3.AC-4 Given any CLI command that writes When it finishes Then the registry file parses as a JSON array and no temporary file is left beside it (write to a temporary file, then rename).
  - US-3.AC-5 Given a path When `loadRegistry` meets a missing file, a file that is not JSON, or an entry with a missing field or a `status` other than `active|revoked` Then it throws.
  - US-3.AC-6 Given a loaded registry When the file changes (a key revoked) and `reload()` is called Then `get` reflects the change; and When `reload()` meets an invalid file Then the previous entries are kept and an error is logged.
  - US-3.AC-7 Given a registry When a `keyId` is looked up Then it is a `Map` lookup with no iteration over the entries (code review against PERF-01, `docs/reviews/performance.md`).

- US-4 Authentication and scope checks — As the service owner I want every request's API key verified against the registry and the caller's scope checked for the route group so that no route answers an unauthenticated or out-of-scope caller.
  - implements: TDD-5, TDD-12; REQ-10; NFR-1, NFR-7
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/auth/authenticate.js`, `test/auth-authenticate.test.js`
  - depends_on: US-3
  - estimate: 3
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 3 — max_turns: 40
  - notes: Exports `authenticate(req, registry)` → `{ principalId, scopes }` or `null`; `sendUnauthenticated(res)`; `sendForbidden(res)`; `hasScope(principal, scope)`; `requiredScope(method, pathname)` → `'health' | 'tasks' | 'reservations' | null` (null = any valid key). It never reads the request body. For reservation paths the 403 is sent by the routes after the template match (TDD-9 order, US-8), not by the server. Does not touch `src/server.js` (US-7).
  - US-4.AC-1 Given a registry holding an active key When `authenticate` gets a request whose `X-API-Key` is that key Then it returns that entry's `principalId` and `scopes`.
  - US-4.AC-2 Given a request with no key, a key with two or four `.`-parts, a prefix other than `ak`, a `keyId` not 12 characters, a secret not 43 characters, an unknown `keyId`, a wrong secret, or a revoked key When `authenticate` runs Then it returns `null`; and `sendUnauthenticated` writes 401 with `WWW-Authenticate: ApiKey realm="accel-api"`, `Content-Type: application/json` and the body `{"error":{"code":"UNAUTHENTICATED","message":…}}`, byte-identical in every case.
  - US-4.AC-3 Given keys whose `keyId` and secret contain `_` and `-` When they are verified Then they authenticate.
  - US-4.AC-4 Given a method and path When `requiredScope` runs Then `GET /healthz` → `health`, `GET|POST /tasks` → `tasks`, `/reservations` and `/reservations/...` → `reservations`, and `OPTIONS` on any other path or any other path → `null`; and `sendForbidden` writes 403 with the JSON body code `FORBIDDEN`.
  - US-4.AC-5 Given a valid `keyId` with a wrong secret of the right length When it is verified Then `authenticate` returns `null`, and the comparison is SHA-256 of the secret against `secretHash` with `crypto.timingSafeEqual` (code review).

#### Feature F-3: Authenticated server
- US-7 Server bootstrap and authentication on every route — As the service owner I want accel-api to start only with a valid key registry and to authenticate every request on every path before anything else so that no route runs open.
  - implements: TDD-2, TDD-5, TDD-12, TDD-13; REQ-10; NFR-1, NFR-7
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/server.js`, `test/helpers/app.js`, `test/server-auth.test.js`
  - depends_on: US-1, US-3, US-4, US-6
  - estimate: 5
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 5 — max_turns: 60
  - notes: Protected: after authentication and scope, `/healthz` (including its `repo` value and CORS headers), `GET /tasks`, `POST /tasks`, `OPTIONS` and the 404 fallback answer exactly as at `cbe8356`; the only Tasks change is the guarded `JSON.parse` (TDD-12). The entry point (run as `node src/server.js`) loads the registry from `ACCEL_API_KEYS_FILE`, creates the store with `createMemoryStore()` (US-6), wires `process.on('SIGHUP', () => registry.reload())` and listens on `PORT`. No reservation dispatch yet (US-8). The server applies `requiredScope` only to non-reservation paths: for `/reservations` and `/reservations/...` the scope check belongs to the routes after the template match (TDD-9 order), so a `tasks` key on `/reservations/abc/extra` must end in 404, not 403 (proved in US-8.AC-6). `test/helpers/app.js` is the shared harness later stories use without editing: `startApp({ store } = {})` → `{ baseUrl, keys: { guestA, guestB, tasks, health, revoked }, registry, store, close() }`, guest A and B with `reservations` scope and different `principalId`s, server on port 0. `src/server.js` is touched again by US-8 and US-10, in that order.
  - US-7.AC-1 Given `src/server.js` When it is imported Then nothing listens, and `createAppServer({ keys, store })` returns an un-started `http.Server`.
  - US-7.AC-2 Given `node src/server.js` When `ACCEL_API_KEYS_FILE` is unset, names a missing file or an invalid file Then the process exits with a non-zero code without listening; and Given a valid file Then it listens on `PORT`.
  - US-7.AC-3 Given `GET /healthz`, `GET /tasks`, `POST /tasks` (with body `{"title":"x"}`), `OPTIONS /`, `OPTIONS /tasks` and `GET /unknown` When each is called with no key, a malformed key, an unknown `keyId`, a wrong secret and a revoked key Then each answers 401 with `WWW-Authenticate: ApiKey realm="accel-api"` and the same body, and `listTasks()` is unchanged.
  - US-7.AC-4 Given an authenticated key without the route's scope When a guest key calls `/healthz`, `GET /tasks` or `POST /tasks`, a `tasks` key calls `/healthz`, or a `health` key calls `GET /tasks` Then each answers 403 `FORBIDDEN`.
  - US-7.AC-5 Given the right scope When a `health` key calls `/healthz` Then 200 with keys `ok`, `service: "accel-api"`, `repo`, `contract: "2.0.0"`, `sha`; When a `tasks` key lists and creates tasks Then 200 with the list and 201 with the task; When any valid key calls `OPTIONS /` Then 204 with the existing CORS headers; When any valid key calls `GET /unknown` Then 404 `not found`.
  - US-7.AC-6 Given a `tasks` key When `POST /tasks` carries malformed JSON Then 400, and a following `GET /healthz` with a `health` key answers 200.
  - US-7.AC-7 Given a running server with a file-backed registry When a key is revoked in the file and `registry.reload()` runs Then that key gets 401 with no restart.

### Epic E-2: Guest dinner reservations

#### Feature F-4: Reservations contract
- US-2 Publish the Cruise Dinner Reservations API 1.0.0 contract — As a developer of the guest mobile app I want a published OpenAPI contract for reservations so that the app is built against stable request, response and error shapes.
  - implements: TDD-1, TDD-2, TDD-3, TDD-9, TDD-12; REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9; NFR-1, NFR-4
  - repo: integrisgroup/ai-sdlc-API-A — touches: `openapi/reservations.yaml`, `test/reservations-contract.test.js`
  - depends_on: —
  - estimate: 3
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: solution_architect — budget_usd: 3 — max_turns: 40
  - notes: Shapes exactly as "Component contracts" and TDD-9 in the spec; once released at 1.0.0 the document is a protected contract. No list operation (OQ-8 undecided). Does not touch `openapi/openapi.yaml` (US-1). `reservationsContractVersion()` is added in US-8.
  - US-2.AC-1 Given `openapi/reservations.yaml` When it is read Then it is OpenAPI 3.0.3, `info.title` "Cruise Dinner Reservations API", `info.version` `1.0.0`, with the same `apiKey` scheme as US-1.AC-2 and a top-level `security: [{apiKey: []}]`.
  - US-2.AC-2 Given the paths When they are read Then the only operations are `POST /reservations` (201 with a `Location` header), `GET /reservations/{reservationId}` (200), `PATCH /reservations/{reservationId}` (200) and `DELETE /reservations/{reservationId}` (204, no body).
  - US-2.AC-3 Given `components.schemas` When they are read Then `Reservation` requires `reservationId` (uuid), `partySize` (integer 1–6), `date` (`YYYY-MM-DD`), `time` (`HH:MM`, described as the ship's local wall-clock time with no offset) and has no `ownerId`; `ReservationCreate` requires `partySize`, `date`, `time` with `additionalProperties: false`; `ReservationChange` has the same three optional with `minProperties: 1` and `additionalProperties: false`.
  - US-2.AC-4 Given the `Error` schema and the operations When they are read Then `error.code` enumerates the nine TDD-9 codes, `error.details[].rule` enumerates the six TDD-9 rules, every operation lists `401` and `403`, `GET|PATCH|DELETE` list `404`, `POST` and `PATCH` list `400`, `413` and `415`, and every error response refers to `Error`.

#### Feature F-5: Reservation domain
- US-5 Reservation validation — As a guest I want a reservation that breaks the party-size or opening-hours rule, or misses an item, to be refused with the rule or the missing item named so that I can correct my request.
  - implements: TDD-7, TDD-3; REQ-2, REQ-3, REQ-4, REQ-5, REQ-7; NFR-4 — business rules BR-1, BR-2, BR-4, BR-5
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservations/validate.js`, `test/reservations-validate.test.js`
  - depends_on: —
  - estimate: 3
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 3 — max_turns: 40
  - notes: Pure functions, no I/O and no store import. Exports `validateCreate(body)` and `applyChange(current, patch)`, each returning `{ ok: true, value }` or `{ ok: false, violations: [{ field, rule }] }`. Opening hours are one constant pair (`17:00 <= time < 22:00`, OQ-2 reading); no slot granularity. If the product owner answers OQ-2 differently, only the constant pair changes.
  - US-5.AC-1 Given a create body with `date` `2027-03-15` and `time` `19:00` When `partySize` is 1 or 6 Then it is valid; When it is 0, -1 or 7 Then the result holds `{field: "partySize", rule: "PARTY_SIZE_RULE"}`.
  - US-5.AC-2 Given a create body with `partySize` 4 When `time` is `17:00` or `21:59` Then it is valid; When it is `16:30`, `16:59`, `22:00`, `22:30` or `23:00` Then the result holds `{field: "time", rule: "OPENING_HOURS_RULE"}`.
  - US-5.AC-3 Given a create body When `partySize`, `date` or `time` is absent Then `MISSING_FIELD` on that field; When `partySize` is `"4"`, `4.5` or `null`, `date` is `2026-02-30` or `15/03/2027`, or `time` is `24:00` or `7pm` Then `INVALID_FIELD` on that field; When it holds any other key Then `UNKNOWN_FIELD` on that key; When the body is not a JSON object (array, `null`, string) Then it is not valid.
  - US-5.AC-4 Given a create body with `partySize` 7 and `time` `23:00` When it is validated Then both `PARTY_SIZE_RULE` and `OPENING_HOURS_RULE` are returned together.
  - US-5.AC-5 Given a current record `{partySize: 2, date: "2027-03-15", time: "18:00"}` When `applyChange` gets `{partySize: 3}` Then the value is 3 guests at 18:00 on the same date; When it gets `{}` Then `EMPTY_CHANGE` on field `body`; When it gets `{reservationId: "x"}` or `{ownerId: "x"}` Then `UNKNOWN_FIELD`; When it gets `{time: null}` Then `INVALID_FIELD`; When it gets `{partySize: 7}` or `{time: "23:00"}` Then `PARTY_SIZE_RULE` or `OPENING_HOURS_RULE`; and the current record is never modified.

- US-6 In-memory reservation store — As a developer of the reservation routes I want a store that keeps a reservation, replaces it whole and removes it for good on cancel so that what a guest retrieves is always what is booked.
  - implements: TDD-8; REQ-1, REQ-6, REQ-7, REQ-8, REQ-9; NFR-5, NFR-6
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservations/store.js`, `test/reservations-store.test.js`
  - depends_on: —
  - estimate: 2
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: tech_lead — budget_usd: 2 — max_turns: 30
  - notes: Exports `createMemoryStore()` implementing the `ReservationStore` interface `create(record)`, `get(reservationId)`, `replace(reservationId, record)`, `remove(reservationId)` (TDD-8). In memory by the architect's decision (Q3); reservations end with the process. Identifiers are assigned by the routes (US-8), not by the store.
  - US-6.AC-1 Given an empty store When a record with `reservationId`, `ownerId`, `partySize`, `date`, `time` and an extra field is created and then read with `get` Then the five fields come back and the extra field is not stored.
  - US-6.AC-2 Given a stored record When `replace` runs with new values Then `get` returns the new values whole; When `remove` runs Then it returns `true` and `get` returns `undefined`; When `remove` runs again Then it returns `false`.
  - US-6.AC-3 Given an unknown `reservationId` When `get`, `replace` or `remove` runs Then `get` returns `undefined`, `replace` returns `false` and stores nothing, and `remove` returns `false`.
  - US-6.AC-4 Given the implementation When it is reviewed Then every operation is a keyed `Map` access with no iteration (PERF-01, `docs/reviews/performance.md`).

#### Feature F-6: Reservation routes
- US-8 Create and retrieve a reservation — As a guest I want to book a dinner reservation for my party at a time and retrieve it by its identifier so that I have a table booked at once and can check its details.
  - implements: TDD-1, TDD-2, TDD-4, TDD-6, TDD-9; REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-9, REQ-10; NFR-1, NFR-4, NFR-5, NFR-7 — business rules BR-1, BR-2, BR-3, BR-4
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservations/routes.js`, `src/server.js`, `test/reservations-create-get.test.js`
  - depends_on: US-2, US-5, US-6, US-7
  - estimate: 5
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 5 — max_turns: 70
  - notes: In `src/server.js` only add the dispatch of `/reservations` and `/reservations/...` to `routes.js` after authentication and before the `OPTIONS` branch (TDD-2); nothing else there changes (US-7's protected behaviours). `routes.js` implements the whole TDD-9 order of checks for every method so that US-9 adds only the PATCH and DELETE handlers. Ids come from `crypto.randomUUID()`. Uses `test/helpers/app.js` without editing it; "nothing saved" is checked with a spy wrapper around the injected store. No CORS headers on reservation paths. Exports `reservationsContractVersion()`.
  - US-8.AC-1 Given guest A When A posts `{"partySize":4,"date":"2027-03-15","time":"19:00"}` Then 201, `Location: /reservations/{reservationId}`, a body with a UUID v4 `reservationId`, `partySize` 4, that date and `19:00`, no `ownerId`, and `Cache-Control: no-store` (AC-1.1).
  - US-8.AC-2 Given guest A has created one reservation When A creates a second Then the identifiers differ (AC-1.2).
  - US-8.AC-3 Given guest A When A posts party size 6, party size 1, or time 17:00 Then each is 201 (AC-2.1, AC-3.1, AC-4.1); When A posts party size 7 or 0, time 16:30 or 22:30, no `partySize`, no `date` or no `time` Then each is 400 with code `VALIDATION_FAILED` and `details` naming the field and rule (`PARTY_SIZE_RULE`, `OPENING_HOURS_RULE` or `MISSING_FIELD`), a `message` naming the rule or missing item, and no store `create` call (AC-2.2, AC-3.2, AC-4.2, AC-4.3, AC-5.1, AC-5.2).
  - US-8.AC-4 Given A made a reservation for 2 at 18:00 When A gets it by id Then 200 with `partySize` 2, the date and `18:00`, no `ownerId`, and `Cache-Control: no-store` (AC-6.1).
  - US-8.AC-5 Given no reservation with a given id When A gets it Then 404 `NOT_FOUND` (AC-9.1); and Given A's reservation When guest B gets it Then 404 with a body byte-identical to the unknown-id body and none of A's fields (AC-10.1).
  - US-8.AC-6 Given the TDD-9 order When a reservation path is called with no key Then 401; `/reservations/abc/extra` with a guest key or a `tasks` key Then 404 each; a `tasks` key on `POST /reservations` or `OPTIONS /reservations` Then 403 each; a guest key on `GET /reservations` or `OPTIONS /reservations` Then 405 with `Allow: POST` each; `Content-Type: text/plain` Then 415; a 17 KiB body Then 413; malformed JSON Then 400 with code `MALFORMED_JSON`; an unknown field Then 400 with code `VALIDATION_FAILED` and rule `UNKNOWN_FIELD`; and afterwards a valid create still answers 201.
  - US-8.AC-7 Given an injected store whose `get` throws When A gets a reservation Then 500 `INTERNAL` and the next request is answered.
  - US-8.AC-8 Given `openapi/reservations.yaml` When `reservationsContractVersion()` is called Then it equals the document's `info.version` (`1.0.0`).
  - US-8.AC-9 Given a stored reservation and a file-backed registry When another key is revoked and `registry.reload()` runs Then the reservation is still returned by GET (no restart, reservations kept, NFR-7).

- US-9 Change and cancel a reservation — As a guest I want to change the party size or time of my reservation, or cancel it, so that my booking follows my plans while the restaurant's rules still hold.
  - implements: TDD-2, TDD-6, TDD-7, TDD-8, TDD-9; REQ-2, REQ-3, REQ-4, REQ-7, REQ-8, REQ-9, REQ-10; NFR-1, NFR-4, NFR-5 — business rules BR-1, BR-2, BR-5
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/reservations/routes.js`, `test/reservations-change-cancel.test.js`
  - depends_on: US-8
  - estimate: 5
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 5 — max_turns: 70
  - notes: Starts after US-8 has merged (same file). Does not touch `src/server.js` or `test/helpers/app.js`. Validation runs before any `replace`/`remove`, so a refused change changes nothing (TDD-7).
  - US-9.AC-1 Given A's reservation for 2 at 18:00 When A patches `{"partySize":5,"time":"20:00"}`, or only `{"partySize":3}`, or only `{"time":"20:30"}` Then each is 200 with the updated reservation and the same id, and GET shows 5 at 20:00, 3 at 18:00, or 2 at 20:30 respectively (AC-7.1, AC-7.2, AC-7.3).
  - US-9.AC-2 Given A's reservation for 4 at 19:00 When A patches `partySize` 7 or 0 Then 400 with code `VALIDATION_FAILED` and rule `PARTY_SIZE_RULE`, and GET still shows 4 (AC-2.3); When A patches `time` `23:00` Then 400 with code `VALIDATION_FAILED` and rule `OPENING_HOURS_RULE`, and GET still shows 19:00 (AC-4.4).
  - US-9.AC-3 Given A's reservation When A patches `{}`, `{"reservationId":"x"}` or `{"time":null}` Then 400 with code `VALIDATION_FAILED` and rule `EMPTY_CHANGE`, `UNKNOWN_FIELD` or `INVALID_FIELD`, and the reservation is unchanged.
  - US-9.AC-4 Given A's reservation When A deletes it Then 204 with no body; and then GET, PATCH with a valid body and a second DELETE each answer 404 (AC-8.1, AC-9.3).
  - US-9.AC-5 Given no reservation with a given id When A patches it with a valid body Then 404 and no store `replace` call (AC-9.2).
  - US-9.AC-6 Given A's reservation When guest B patches or deletes it Then 404 with the same body as an unknown id, and A's GET shows the original values (AC-10.2).
  - US-9.AC-7 Given the TDD-9 order When a PATCH on an unknown id carries malformed JSON Then 400 `MALFORMED_JSON`; a PATCH with `Content-Type: text/plain` Then 415; a 17 KiB PATCH Then 413; `PUT /reservations/{id}` Then 405 with `Allow` listing `GET`, `PATCH`, `DELETE`; a `tasks` key on DELETE Then 403; and every response carries `Cache-Control: no-store`.

### Epic E-3: Operability

#### Feature F-7: Observability
- US-10 Reservation and authentication telemetry — As on-call I want every reservation request traced, counted and logged, and every authentication failure counted, with no key or guest data recorded, so that I can see failures and key problems without exposing guests.
  - implements: TDD-10; REQ-1, REQ-2, REQ-3, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10; NFR-2, NFR-5
  - repo: integrisgroup/ai-sdlc-API-A — touches: `src/otel.js`, `src/reservations/telemetry.js`, `src/reservations/routes.js`, `src/auth/authenticate.js`, `src/server.js`, `test/telemetry.test.js`
  - depends_on: US-7, US-9
  - estimate: 5
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 3 — escalation_role: tech_lead — budget_usd: 5 — max_turns: 70
  - notes: Starts after US-9 has merged (shares `routes.js`, `authenticate.js`, `src/server.js`). In `src/server.js` add `import './otel.js'` as the first import, and start and end the reservation telemetry for requests on reservation paths that end before dispatch (the 401 from authentication), so those get their span with outcome `unauthenticated`; no status, header or body changes. In `routes.js` and `authenticate.js` only add telemetry calls, no behaviour change. OpenTelemetry packages are loaded with dynamic `import()` and only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set; adding them to `package.json` is US-11. The facade exposes a test hook to inject an in-memory recorder; `accel.auth.failures` goes through the same recorder. The open qe question Q4 (CI install step) does not block this story.
  - US-10.AC-1 Given the OpenTelemetry packages are not installed and `OTEL_EXPORTER_OTLP_ENDPOINT` is unset When `src/server.js` is imported and the full test suite runs Then nothing throws and the facade is a no-op.
  - US-10.AC-2 Given an injected recorder When guest A creates a reservation Then one span `reservations POST /reservations` is recorded with `http.request.method` `POST`, `http.route` `/reservations`, `http.response.status_code` 201 and `reservations.outcome` `created`, `reservations.requests` is incremented by route, outcome and rule, and `reservations.request.duration` records one value for the route.
  - US-10.AC-3 Given an injected recorder When requests end in GET 200, PATCH 200, DELETE 204, 400 `VALIDATION_FAILED`, 415, 413, 405, 400 `MALFORMED_JSON`, 404, 401, 403 and 500 Then the outcome is `read`, `changed`, `cancelled`, `refused` (with `reservations.rule` and `reservations.error_code`), `bad_request` (four cases), `not_found`, `unauthenticated`, `forbidden` and `error` respectively, each error with `reservations.error_code`.
  - US-10.AC-4 Given an injected recorder When 401s and 403s occur on reservation, tasks, health and unknown paths Then `accel.auth.failures` is incremented once each with route group `reservations`, `tasks`, `health` or `other`.
  - US-10.AC-5 Given captured stdout When a reservation request completes Then exactly one JSON line is written for it with the trace id, route template, status and outcome.
  - US-10.AC-6 Given distinctive test values (date `2027-11-23`, time `18:47`) When the captured log lines and recorded attributes are searched Then none contains the API key, its `keyId`, the `principalId`, the `reservationId`, the date or the time, and no attribute or log field carries the party size.

#### Feature F-8: Image and release
- US-11 Image, dependencies and operations documents — As the release owner I want the image to carry the key CLI and the optional OpenTelemetry packages, and the key and release procedures written down, so that a blue-green release can start, check, switch and roll back the service.
  - implements: TDD-11, TDD-13; REQ-1, REQ-10; NFR-3, NFR-2
  - repo: integrisgroup/ai-sdlc-API-A — touches: `Dockerfile`, `package.json`, `package-lock.json`, `docs/runbooks/accel-api-keys.md`, `docs/release/reservations-blue-green.md`, `test/image-definition.test.js`
  - depends_on: US-3, US-10
  - estimate: 3
  - owner: Dominic.Rooijackers@integrisgroup.com — qe_owner: turan.ates@integrisgroup.com — repair_limit: 2 — escalation_role: solution_architect — budget_usd: 3 — max_turns: 40
  - required_outputs: `package-lock.json` with the four OpenTelemetry packages pinned
  - notes: Dockerfile base image, `PORT`, `EXPOSE` and `CMD` are a protected start contract (spec): change nothing but the three added lines. `.github/workflows/*.yml` and `README.md` are not edited. The release roll itself lives outside this repository (`deploy/RELEASE_TIP.txt`): `docs/release/reservations-blue-green.md` is the written request to it, and the NFR-3 check runs there, owned by the tech lead. Generating `package-lock.json` needs npm registry access in the coding environment; without it the story blocks and escalates rather than hand-writing a lock file.
  - US-11.AC-1 Given `Dockerfile` When it is read Then `FROM node:22-slim`, `ENV PORT=8080`, `EXPOSE 8080` and `CMD ["node", "src/server.js"]` are unchanged, and it contains `COPY package-lock.json ./`, `RUN npm ci --omit=dev` and `COPY scripts ./scripts`.
  - US-11.AC-2 Given `package.json` When it is read Then `optionalDependencies` holds `@opentelemetry/api`, `@opentelemetry/sdk-node`, `@opentelemetry/exporter-trace-otlp-http` and `@opentelemetry/exporter-metrics-otlp-http` at exact versions, there is no `dependencies` field, `scripts.test` is unchanged, and `package-lock.json` exists with the same four packages at the same versions.
  - US-11.AC-3 Given `docs/runbooks/accel-api-keys.md` When it is read Then it has entries for issuing a key, revoking a key (then `kill -HUP` on every running instance, both colours during a release), "401 for every caller", "service fails to start" and "reservations vanished".
  - US-11.AC-4 Given `docs/release/reservations-blue-green.md` When it is read Then it asks the release roll for blue-green with one instance per colour: mount `ACCEL_API_KEYS_FILE`; check `/healthz` with a `health` key; run a synthetic `POST`/`GET`/`DELETE /reservations` with a release-check guest key; switch; keep the old colour for rollback; no canary; reservations lost on every release and rollback; and, before the first release, keys for every `/tasks` caller and probe.

## Test plan
All cases run under `npm run test` (`node:test`), with no installed packages. Integration cases use `test/helpers/app.js` (US-7): `createAppServer` on port 0 with an in-process registry.

- TC-1.1 (US-1, proves TDD-12 / NFR-1) — level: contract — data: `openapi/openapi.yaml`, `src/tasks.js` — expected: `info.version` is `2.0.0` and is the first `version:` line; `contractVersion()` is `'2.0.0'`; `test/intent.test.js` passes unchanged.
- TC-1.2 (US-1, proves TDD-12 / NFR-1, NFR-7) — level: contract — data: `openapi/openapi.yaml` — expected: `apiKey` scheme (`type: apiKey`, `in: header`, `name: X-API-Key`) and top-level `security` with `apiKey`.
- TC-1.3 (US-1, proves TDD-12 / REQ-10) — level: contract — data: `openapi/openapi.yaml` — expected: 401 and 403 on `/healthz`, `GET /tasks`, `POST /tasks`; 400 on `POST /tasks`; paths are only `/healthz` and `/tasks`; `Task` requires `id`, `title`, `status`, enum `open`, `archived`.
- TC-1.4 (US-1, proves TDD-12) — level: unit — data: `test/unit.test.js` — expected: asserts `contractVersion()` equals `'2.0.0'` and passes.
- TC-1.5 (US-1, proves TDD-12) — level: unit — data: `deploy/IDENTITY.md` — expected: the text names `X-API-Key` and the `health` scope for `/healthz`.
- TC-2.1 (US-2, proves TDD-1, TDD-12 / NFR-1) — level: contract — data: `openapi/reservations.yaml` — expected: `openapi: 3.0.3`, title "Cruise Dinner Reservations API", `info.version` `1.0.0`, `apiKey` scheme and top-level `security`.
- TC-2.2 (US-2, proves TDD-2 / REQ-1, REQ-6, REQ-7, REQ-8) — level: contract — data: `openapi/reservations.yaml` paths — expected: exactly POST `/reservations` (201 + `Location`), GET, PATCH, DELETE `/reservations/{reservationId}` (200, 200, 204); no list operation.
- TC-2.3 (US-2, proves TDD-3, TDD-7 / REQ-2, REQ-3, REQ-4, REQ-5) — level: contract — data: `components.schemas` — expected: `Reservation`, `ReservationCreate`, `ReservationChange` as in US-2.AC-3; `Reservation` has no `ownerId`.
- TC-2.4 (US-2, proves TDD-9 / REQ-9, NFR-4) — level: contract — data: `Error` schema and responses — expected: nine codes, six rules, response codes per operation as in US-2.AC-4.
- TC-3.1 (US-3, proves TDD-13 / NFR-7) — level: integration — data: `node scripts/api-keys.js issue --scopes reservations` against a temp `ACCEL_API_KEYS_FILE` that does not exist — expected: one printed key matching the format; one entry with all six fields, a UUID `principalId`, `secretHash` = SHA-256 of the secret; secret absent from the file.
- TC-3.2 (US-3, proves TDD-13 / REQ-10) — level: integration — data: `issue --scopes tasks --principal p-123` — expected: `principalId` `p-123`, scopes `["tasks"]`.
- TC-3.3 (US-3, proves TDD-13 / NFR-7) — level: integration — data: `revoke --key-id <id>`, then `list` — expected: status `revoked`, others unchanged; `list` output has no `secretHash`.
- TC-3.4 (US-3, proves TDD-13) — level: integration — data: three CLI writes in a temp directory — expected: the file parses as a JSON array after each; no other file left in the directory.
- TC-3.5 (US-3, proves TDD-13 / NFR-1) — level: unit — data: `loadRegistry` on a missing path, `not json`, an entry without `secretHash`, an entry with `status: "paused"` — expected: each throws.
- TC-3.6 (US-3, proves TDD-13 / NFR-7) — level: unit — data: loaded registry; file rewritten with a key revoked; then rewritten with invalid JSON — expected: after the first `reload()` the key's status is `revoked`; after the second the previous entries are kept and an error is logged.
- TC-3.7 (US-3, proves TDD-13 / NFR-6) — level: unit — data: `issueKey` with scopes `["health"]`; `createRegistry([entry])` — expected: `get(keyId)` returns the entry; `hashSecret(secret)` equals `secretHash`; code review confirms `Map` lookup (PERF-01).
- TC-4.1 (US-4, proves TDD-5 / REQ-10, NFR-1) — level: unit — data: registry with an active guest key; request with that key — expected: `{ principalId, scopes: ["reservations"] }`.
- TC-4.2 (US-4, proves TDD-5 / NFR-1) — level: unit — data: no header; `ak.a.b`; `ak.<12>.<43>.x`; `xx.<12>.<43>`; 11-character `keyId`; 42-character secret; unknown `keyId`; wrong secret; revoked key — expected: `null` for each; `sendUnauthenticated` output identical each time with 401, `WWW-Authenticate: ApiKey realm="accel-api"`, JSON code `UNAUTHENTICATED`.
- TC-4.3 (US-4, proves TDD-5) — level: unit — data: keys with `_` and `-` in `keyId` and secret — expected: authenticated.
- TC-4.4 (US-4, proves TDD-12 / NFR-7) — level: unit — data: `requiredScope` for `GET /healthz`, `GET /tasks`, `POST /tasks`, `GET /reservations/x`, `OPTIONS /reservations`, `OPTIONS /`, `OPTIONS /tasks`, `GET /other` — expected: `health`, `tasks`, `tasks`, `reservations`, `reservations`, `null`, `null`, `null`; `sendForbidden` writes 403 `FORBIDDEN`.
- TC-4.5 (US-4, proves TDD-5 / NFR-7) — level: unit — data: a valid `keyId` with a 43-character secret that differs from the issued one only in its last character — expected: `null`; at review (G4), the QE owner confirms SHA-256 plus `crypto.timingSafeEqual` (SEC-01, `docs/reviews/security.md`).
- TC-5.1 (US-5, proves TDD-7 / REQ-2, REQ-3) — level: unit — data: `partySize` 1, 6 / 0, -1, 7 with a valid date and time — expected: valid / `PARTY_SIZE_RULE` on `partySize`.
- TC-5.2 (US-5, proves TDD-3, TDD-7 / REQ-4) — level: unit — data: `time` 17:00, 21:59 / 16:30, 16:59, 22:00, 22:30, 23:00 — expected: valid / `OPENING_HOURS_RULE` on `time`.
- TC-5.3 (US-5, proves TDD-7 / REQ-5) — level: unit — data: bodies each without `partySize`, `date`, `time` — expected: `MISSING_FIELD` on the absent field.
- TC-5.4 (US-5, proves TDD-3, TDD-7 / NFR-4) — level: unit — data: `partySize` `"4"`, `4.5`, `null`; `date` `2026-02-30`, `15/03/2027`; `time` `24:00`, `7pm`; extra key `note`; body `[]`, `null`, `"x"` — expected: `INVALID_FIELD` on the field; `UNKNOWN_FIELD` on `note`; non-object bodies not valid.
- TC-5.5 (US-5, proves TDD-7 / REQ-2, REQ-4) — level: unit — data: `partySize` 7, `time` 23:00 — expected: both violations in one result.
- TC-5.6 (US-5, proves TDD-7 / REQ-7, REQ-2, REQ-3, REQ-4) — level: unit — data: current 2 at 18:00; patches `{partySize:3}`, `{}`, `{reservationId:"x"}`, `{ownerId:"x"}`, `{time:null}`, `{partySize:7}`, `{partySize:0}`, `{time:"23:00"}` — expected: 3 at 18:00; `EMPTY_CHANGE` on `body`; `UNKNOWN_FIELD`; `UNKNOWN_FIELD`; `INVALID_FIELD`; `PARTY_SIZE_RULE`; `PARTY_SIZE_RULE`; `OPENING_HOURS_RULE`; the current object is deep-equal to its original after every call.
- TC-6.1 (US-6, proves TDD-8 / REQ-1, REQ-6, NFR-5) — level: unit — data: record with the five fields plus `note` — expected: `get` returns the five fields only.
- TC-6.2 (US-6, proves TDD-8 / REQ-7, REQ-8, REQ-9) — level: unit — data: create, `replace`, `remove`, `remove` — expected: new values whole; `true` then `get` `undefined`; second `remove` `false`.
- TC-6.3 (US-6, proves TDD-8 / REQ-9) — level: unit — data: unknown id — expected: `get` `undefined`, `replace` `false` with nothing stored, `remove` `false`.
- TC-6.4 (US-6, proves TDD-8 / NFR-6) — level: unit — data: code review of `src/reservations/store.js` against PERF-01 — expected: keyed `Map` access only, no iteration per operation.
- TC-7.1 (US-7, proves TDD-2) — level: unit — data: `import('../src/server.js')` — expected: no listening socket; `createAppServer` returns an `http.Server` with `listening === false`.
- TC-7.2 (US-7, proves TDD-13 / NFR-1) — level: integration — data: spawn `node src/server.js` with `ACCEL_API_KEYS_FILE` unset, missing, and invalid; then with a valid temp file and a free test `PORT` — expected: non-zero exit without listening in the first three; listening in the last.
- TC-7.3 (US-7, proves TDD-5, TDD-12 / NFR-1, REQ-10) — level: integration — data: six routes × five bad-key cases (US-7.AC-3) — expected: 401, `WWW-Authenticate`, identical body; `listTasks()` length unchanged after `POST /tasks`.
- TC-7.4 (US-7, proves TDD-12 / NFR-7) — level: integration — data: guest key on `/healthz`, `GET /tasks`, `POST /tasks`; `tasks` key on `/healthz`; `health` key on `GET /tasks` — expected: 403 `FORBIDDEN` each.
- TC-7.5 (US-7, proves TDD-2, TDD-12) — level: integration — data: right-scope keys on `/healthz`, `GET /tasks`, `POST /tasks {"title":"x"}`, `OPTIONS /`, `GET /unknown` — expected: 200 with the five health keys and `contract: "2.0.0"`; 200 list; 201 task; 204 with the CORS headers of `cbe8356`; 404 `not found`.
- TC-7.6 (US-7, proves TDD-12 / NFR-1) — level: integration — data: `POST /tasks` body `{bad` with a `tasks` key, then `GET /healthz` — expected: 400, then 200.
- TC-7.7 (US-7, proves TDD-13 / NFR-7) — level: integration — data: file-backed registry; revoke the `tasks` key in the file; `registry.reload()` — expected: `GET /tasks` with it answers 401; the server was not restarted.
- TC-8.1 (US-8, proves TDD-2, TDD-4 / REQ-1) — level: integration — data: guest A posts 4, `2027-03-15`, `19:00` — expected: 201, `Location`, UUID v4 id, values echoed, no `ownerId`, `Cache-Control: no-store`, no CORS headers.
- TC-8.2 (US-8, proves TDD-4 / REQ-1) — level: integration — data: two creates by A — expected: different ids.
- TC-8.3 (US-8, proves TDD-9 / REQ-2, REQ-3, REQ-4) — level: integration — data: creates with party 6, 1, time 17:00; party 7, 0, time 16:30, 22:30 — expected: 201 ×3; 400 code `VALIDATION_FAILED` with `PARTY_SIZE_RULE` or `OPENING_HOURS_RULE` in `details` and a message naming the rule; store spy shows no `create` for refusals.
- TC-8.4 (US-8, proves TDD-9 / REQ-5) — level: integration — data: creates without `partySize`, without `date`, without `time` — expected: 400 code `VALIDATION_FAILED`, rule `MISSING_FIELD` on that field; no `create` call.
- TC-8.5 (US-8, proves TDD-2, TDD-6 / REQ-6, NFR-5) — level: integration — data: A creates 2 at 18:00, then GETs it — expected: 200, 2, the date, `18:00`, no `ownerId`, `Cache-Control: no-store`.
- TC-8.6 (US-8, proves TDD-6, TDD-9 / REQ-9, REQ-10) — level: integration — data: GET a random UUID; B GETs A's id — expected: 404 `NOT_FOUND` both, byte-identical bodies, no reservation fields.
- TC-8.7 (US-8, proves TDD-9, TDD-2 / NFR-4, NFR-1) — level: integration — data: the cases of US-8.AC-6 — expected: 401; 404, 404; 403, 403; 405 `Allow: POST`, 405 `Allow: POST`; 415; 413; 400 code `MALFORMED_JSON`; 400 code `VALIDATION_FAILED` with rule `UNKNOWN_FIELD`; then a valid create answers 201.
- TC-8.8 (US-8, proves TDD-9 / NFR-4) — level: integration — data: injected store whose `get` throws — expected: 500 `INTERNAL`; next request answered.
- TC-8.9 (US-8, proves TDD-1) — level: contract — data: `openapi/reservations.yaml`, `reservationsContractVersion()` — expected: equal, `1.0.0`.
- TC-8.10 (US-8, proves TDD-2 / NFR-7) — level: integration — data: A creates; the `tasks` key is revoked in the file; `registry.reload()`; A GETs — expected: 200 with the reservation.
- TC-9.1 (US-9, proves TDD-7, TDD-8 / REQ-7) — level: integration — data: A's 2 at 18:00; PATCH both, only size, only time (three fresh reservations) — expected: 200, same id; GET shows 5 at 20:00, 3 at 18:00, 2 at 20:30.
- TC-9.2 (US-9, proves TDD-7 / REQ-2, REQ-3, REQ-4) — level: integration — data: A's 4 at 19:00; PATCH `partySize` 7, 0; PATCH `time` 23:00 — expected: 400 code `VALIDATION_FAILED` with rule `PARTY_SIZE_RULE`, `PARTY_SIZE_RULE`, `OPENING_HOURS_RULE`; GET still 4 at 19:00.
- TC-9.3 (US-9, proves TDD-7 / REQ-7, NFR-4) — level: integration — data: PATCH `{}`, `{"reservationId":"x"}`, `{"time":null}` — expected: 400 code `VALIDATION_FAILED` with rule `EMPTY_CHANGE`, `UNKNOWN_FIELD`, `INVALID_FIELD`; reservation unchanged.
- TC-9.4 (US-9, proves TDD-2, TDD-8 / REQ-8, REQ-9) — level: integration — data: A DELETEs, then GET, PATCH, DELETE — expected: 204 empty body; then 404 ×3.
- TC-9.5 (US-9, proves TDD-9 / REQ-9) — level: integration — data: PATCH a random UUID with `{"partySize":3}` — expected: 404; store spy shows no `replace`.
- TC-9.6 (US-9, proves TDD-6 / REQ-10, NFR-1) — level: integration — data: B PATCHes `{"partySize":5}` and DELETEs A's id — expected: 404 with the unknown-id body; A's GET shows the original values.
- TC-9.7 (US-9, proves TDD-9 / NFR-4, NFR-5) — level: integration — data: PATCH unknown id with `{bad`; PATCH `text/plain`; PATCH 17 KiB; PUT; `tasks` key DELETE — expected: 400 `MALFORMED_JSON`, 415, 413, 405 with `Allow` holding GET, PATCH, DELETE, 403; `Cache-Control: no-store` on all.
- TC-10.1 (US-10, proves TDD-10 / NFR-2) — level: unit — data: `src/otel.js` imported with no packages and no `OTEL_EXPORTER_OTLP_ENDPOINT` — expected: no throw; facade calls are no-ops.
- TC-10.2 (US-10, proves TDD-10 / NFR-2, REQ-1) — level: integration — data: recorder injected; A creates — expected: one span `reservations POST /reservations` with the four attributes; counter +1; one duration value.
- TC-10.3 (US-10, proves TDD-10 / NFR-2, REQ-2, REQ-6, REQ-7, REQ-8, REQ-9, REQ-10) — level: integration — data: the twelve outcomes of US-10.AC-3 — expected: the mapped `reservations.outcome`, `reservations.error_code` on errors, `reservations.rule` on `refused`.
- TC-10.4 (US-10, proves TDD-10 / NFR-2, NFR-1) — level: integration — data: 401 on `/reservations`, `/tasks`, `/healthz`, `/other`; 403 on each scoped group — expected: `accel.auth.failures` with groups `reservations`, `tasks`, `health`, `other`, one increment per response.
- TC-10.5 (US-10, proves TDD-10 / NFR-2) — level: integration — data: stdout captured during one create — expected: exactly one JSON line with trace id, route template, status, outcome.
- TC-10.6 (US-10, proves TDD-10 / NFR-5) — level: integration — data: create, get, patch, delete with date `2027-11-23`, time `18:47`; captured logs and attributes — expected: none contains the key, `keyId`, `principalId`, `reservationId`, `2027-11-23` or `18:47`; no field or attribute carries the party size.
- TC-11.1 (US-11, proves TDD-11 / NFR-3) — level: unit — data: `Dockerfile` text — expected: the four protected lines unchanged; the three new lines present.
- TC-11.2 (US-11, proves TDD-11 / NFR-2) — level: unit — data: `package.json`, `package-lock.json` — expected: four `optionalDependencies` at exact versions, no `dependencies`, `scripts.test` is `node --test test/*.test.js`, lock file has the same versions.
- TC-11.3 (US-11, proves TDD-13, TDD-11 / NFR-3, REQ-10) — level: unit — data: `docs/runbooks/accel-api-keys.md` — expected: headings or entries for issue, revoke with `kill -HUP` on every instance, "401 for every caller", "service fails to start", "reservations vanished".
- TC-11.4 (US-11, proves TDD-11 / NFR-3, REQ-1) — level: unit — data: `docs/release/reservations-blue-green.md` — expected: names `ACCEL_API_KEYS_FILE`, the `health`-scope check, the synthetic `POST`/`GET`/`DELETE /reservations`, the switch, rollback to the old colour, no canary and the loss of reservations on release and rollback.
- TC-11.5 (US-11, proves TDD-11 / NFR-3) — level: e2e — data: the release roll in the development environment (outside this repository) — expected: the keyed health check and the synthetic reservation check pass before the traffic switch. Run and owned by the tech lead (Dominic.Rooijackers@integrisgroup.com); not part of `npm run test`.

## Order
1. US-1 (Tasks 2.0.0 contract first)
2. US-2 (Reservations 1.0.0 contract)
3. US-3 (key registry and CLI; no dependency, may run beside US-1 and US-2)
4. US-4 (authentication module, after US-3)
5. US-5 (validation; independent, may run beside US-3 and US-4)
6. US-6 (store; independent)
7. US-7 (server bootstrap and authentication on every route; first story on `src/server.js`)
8. US-8 (create and retrieve; second story on `src/server.js`, first on `routes.js`)
9. US-9 (change and cancel; after US-8 has merged, same `routes.js`)
10. US-10 (telemetry; after US-9, third story on `src/server.js`, `routes.js`, `authenticate.js`)
11. US-11 (image, dependencies and documents; last)

Shared files, and why the order prevents conflicts: `src/server.js` is touched by US-7 → US-8 → US-10; `src/reservations/routes.js` by US-8 → US-9 → US-10; `src/auth/authenticate.js` by US-4 → US-10. Each later story starts only after the earlier one has merged. No other file is touched by two stories. The release ships only after US-11, so the Tasks 2.0.0 contract (US-1) is never released without its enforcement (US-7).

## Coverage
- REQ-1 → US-2, US-6, US-8, US-10, US-11
- REQ-2 → US-2, US-5, US-8, US-9, US-10
- REQ-3 → US-2, US-5, US-8, US-9, US-10
- REQ-4 → US-2, US-5, US-8, US-9, US-10
- REQ-5 → US-2, US-5, US-8, US-10
- REQ-6 → US-2, US-6, US-8, US-10
- REQ-7 → US-2, US-5, US-6, US-9, US-10
- REQ-8 → US-2, US-6, US-9, US-10
- REQ-9 → US-2, US-6, US-8, US-9, US-10
- REQ-10 → US-1, US-3, US-4, US-7, US-8, US-9, US-10, US-11
- NFR-1 → US-1, US-2, US-3, US-4, US-7, US-8, US-9
- NFR-2 → US-10, US-11
- NFR-3 → US-11 (TC-11.5 runs in the release roll outside this repository)
- NFR-4 → US-2, US-5, US-8, US-9
- NFR-5 → US-6, US-8, US-9, US-10
- NFR-6 → US-3, US-6
- NFR-7 → US-1, US-3, US-4, US-7, US-8
- TDD-1 → US-2, US-8; TDD-2 → US-2, US-7, US-8, US-9; TDD-3 → US-2, US-5; TDD-4 → US-8; TDD-5 → US-3, US-4, US-7; TDD-6 → US-8, US-9; TDD-7 → US-5, US-9; TDD-8 → US-6, US-9; TDD-9 → US-2, US-8, US-9; TDD-10 → US-10; TDD-11 → US-11; TDD-12 → US-1, US-2, US-4, US-7; TDD-13 → US-3, US-7, US-11
- BR-1 → US-5, US-8, US-9; BR-2 → US-5, US-8, US-9; BR-3 → US-8 (booked at once: 201 at create, no status field); BR-4 → US-5, US-8; BR-5 → US-5, US-9
- Open items that do not block a story: OQ-2 (opening-hours boundary and slots; one constant in US-5), OQ-8 (no list route), OQ-9 and OQ-7 (no retention, capacity or per-guest limits), Q4 (CI install step, with the qe; TDD-10 needs no CI change), guest key distribution (spec Risks; operators deliver keys out of band, US-11 runbook).
