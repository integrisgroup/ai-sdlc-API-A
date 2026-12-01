# Technical design: API status endpoint

## Context and constraints
- Guardrail (guardrails.md, cited as GR-1): "Must use NodeJS".
- Architect's NFR input (nfr-input.md, cited as NI-1): "All API routes must be authenticated".
- Both source files hold a single unnumbered line each. The ids GR-1 and NI-1 are assigned by this design, only so that it can cite them.
- Stack today: Node 22 (`.github/workflows/ci.yml`, `Dockerfile` `FROM node:22-slim`), ES modules (`package.json` `"type": "module"`), the built-in `node:http` server, and the built-in `node:test` runner (`npm test` = `node --test test/*.test.js`). There are no runtime dependencies and no lockfile.
- What exists (repository integrisgroup/ai-sdlc-API-A at `48e7dce2ca`):
  - `src/server.js` holds the request handler and calls `server.listen` when the module is imported. `GET /healthz` (lines 19 to 31) always answers 200 with `{ ok, service, repo, contract, sha }` and open CORS headers. `OPTIONS` on any path answers 204 (lines 14 to 18). Every other method or path falls through to a catch-all 404 (lines 48 and 49). No route has authentication.
  - `src/tasks.js` holds the in-memory store: a module-level `tasks` array, `listTasks()`, `createTask()` (ids come from `tasks.length + 1`), and `contractVersion()` returning `'1.0.0'`.
  - `openapi/openapi.yaml` (contract 1.0.0) documents only a 200 response with no body schema for `/healthz`.
  - `test/intent.test.js` is protected (`.aicp/protected-tests.json`) and asserts that the first `version:` in `openapi/openapi.yaml` equals `contractVersion()`. `test/unit.test.js` asserts `contractVersion() === '1.0.0'`.
  - `Dockerfile` copies `package.json`, `src` and `openapi` and runs `node src/server.js` on port 8080. It runs no `npm install`. `.github/workflows/publish-image.yml` builds and pushes the image to ACR, tagged with the commit SHA, on pushes to `main`.
- Test environment realism is "fakes" (root `project.md`). The store failure in AC-3.1 and AC-3.2 must be produced with a fake, in-process.

## Brownfield assessment
- `src/server.js`: no route is authenticated (`/healthz`, `GET /tasks`, `POST /tasks`), but NI-1 says all API routes must be authenticated. — owner: solution_architect — `/healthz`: Exception EX-1. `/tasks`: Exception EX-2, an accepted limitation until the future sign-in feature (an API key per integrator, grill log row 5) ships. This design does not touch `/tasks`.
- `src/server.js` lines 12 to 52: the handler and `server.listen` share one module, and listening starts on import, so the route cannot be tested in-process with a fake store. — owner: tech_lead — resolved by TDD-1.
- `openapi/openapi.yaml` `/healthz`: documents only `200` with no body, while the code returns a JSON body. — owner: solution_architect — resolved by TDD-6.
- `src/server.js` line 25 and `package.json` `name`: the health body reports `repo: 'joshclements518/gh-cc-test-api'`, not this repository (integrisgroup/ai-sdlc-API-A). — owner: product_owner — accepted limitation until the product owner answers the open question on what the endpoint must never show (requirements, open questions). The field stays unchanged in this design. Its callers are unknown, so this design lists the 200 body as protected (see below), and removing or renaming a field would be a breaking contract change that needs the product owner's answer first.
- `src/server.js` line 41: `JSON.parse` of a `POST /tasks` body is not guarded. A malformed body throws inside the `end` listener, which is an uncaught exception that stops the process. The API is then down and `/healthz` gives no answer at all. — owner: tech_lead — accepted limitation until a follow-up intent fixes it. It is outside REQ-1 to REQ-5 (see Risks).
- `Dockerfile`: copies `package.json` but never installs packages, so any runtime dependency would be missing from the image. — owner: tech_lead — resolved by TDD-5.
- `project.md` (root) and `ai-sdlc-API-A/project.md` (nested copy) disagree: the nested copy has different roles, an empty `guardrails`, an empty `nfr_input` and `environment: reference`. — owner: solution_architect — accepted limitation until the architect removes or aligns the nested copy. This design uses the root `project.md` and the supplied `guardrails.md` and `nfr-input.md`.
- `project.md` `acceptance` and `intent_test_file` are commented out. The default Intent Test file is `test_us_{n}.py` (pytest), but the repository is Node only and has no Python toolchain. — owner: qe — accepted limitation until the plan stage, where QE sets `intent_test_file` (for example `us_{n}.test.js`) and an `acceptance` command based on `node --test`.

## Design items
- TDD-1 (serves REQ-1, REQ-5) Move request handling from `src/server.js` into a new module `src/app.js` that exports `createHandler({ probeStore } = {})`. This function returns the `(req, res)` handler, and `probeStore` defaults to the real probe from TDD-2. `src/server.js` stays the entrypoint (the `Dockerfile` `CMD` and `npm start` are unchanged). It only builds `createServer(createHandler())` and listens on `PORT`. Routing, paths, CORS headers and the `/tasks` behaviour move across unchanged. `/healthz` remains the one status route: it answers directly, with no redirect and no new route. Why: tests can start the handler on an ephemeral port with an injected fake probe. Rejected: an environment-variable "fail now" switch in production code (it leaves a fault switch in production), and importing `server.js` in tests (it binds a port on import).
- TDD-2 (serves REQ-2, REQ-3) Add `probeStore(store = tasks)` to `src/tasks.js`. It performs the "SELECT 1" equivalent from BR-4: it checks that `store` is an array, reads `store.length`, and reads `store[0]` when the store is not empty. It returns `true` when all of that completes and `false` when the store is missing, is not an array, or the read throws (the error is caught). It never writes to the store and does not copy or filter the whole list. Why: it is a trivial read of the API's only data store. It costs the same whatever the store size, and the `store` parameter lets a unit test pass a broken fake (for example `null`, or a `Proxy` whose `length` getter throws). Rejected: calling `listTasks()` (it filters the whole array and ties health to a business filter), and a write-then-delete probe (it mutates data, and `createTask` derives ids from `tasks.length`, so a probe write would shift ids).
- TDD-3 (serves REQ-2, REQ-3) The `GET /healthz` handler calls the injected probe on every request, inside `try`/`catch`, and caches no result.
  - Probe returns `true`: 200 with the existing body, unchanged (`{ ok: true, service, repo, contract, sha }`).
  - Probe returns `false` or throws: 503 with the same body shape and `ok: false`. The body carries no error message, stack trace, store contents or name of the failing part. The open question on naming the failing part is not answered, and REQ-3 requires only the 5xx status.
  - Both answers add `cache-control: no-store`, so no cache serves an old answer. This serves BR-2 ("at the moment of the call") and AC-3.2 (recovery to 2xx on the next call). The CORS headers stay as they are today.
  - Rejected: 500 (503 says the service is temporarily unavailable and fits the recovery in AC-3.2), and a different error body shape (consumers would then have to parse two shapes).
- TDD-4 (serves REQ-4, REQ-5) Method handling and access stay as they are today. `POST`, `PUT`, `DELETE` and any other method except `GET` and `OPTIONS` on `/healthz` fall through to the existing catch-all and get 404 (4xx). `OPTIONS` keeps answering 204 for CORS preflight. `/healthz` performs no credential check and ignores any `authorization` header, which is allowed under Exception EX-1 until the sign-in feature ships. A route test pins the 4xx answers so that a later routing change cannot turn them into 2xx. Rejected: 405 with an `Allow: GET, OPTIONS` header (more precise, but it changes today's behaviour and REQ-4 asks only for 4xx; it can be a follow-up).
- TDD-5 (serves REQ-2, REQ-3) OpenTelemetry instrumentation of the health answer, satisfying NFR-1. NFR-1 is model-proposed and is flagged for the architect at G2. If the architect rejects NFR-1, TDD-5 is dropped and no other item changes.
  - Add `@opentelemetry/api` as the API's only runtime dependency, with a committed `package-lock.json`.
  - Add `RUN npm ci --omit=dev` to the `Dockerfile` after `COPY package.json package-lock.json ./`. `CMD`, `PORT` and the other build steps are unchanged.
  - The `/healthz` handler wraps the probe in a span named `healthz.check`, sets the attribute `healthz.store.ok` (boolean), and sets the span status to `ERROR` when the answer is 503. On 503 it also writes one line to stderr: `healthz: store probe failed` plus the error class name, with no message text from the error.
  - No SDK or exporter is registered in this design (no collector is defined in the repository), so the API calls are no-ops until the platform registers one.
  - Rejected: logging only (it does not meet the OpenTelemetry expectation), and bundling the full Node SDK and an exporter now (that is a platform decision with no target collector).
- TDD-6 (serves REQ-1, REQ-2, REQ-3) Contract change in `openapi/openapi.yaml`:
  - `/healthz` `get` documents `200` and `503`, both `application/json` with a new `components.schemas.Health` (`ok` boolean, `service` string, `repo` string, `contract` string, `sha` string; all required), and the header `Cache-Control: no-store`.
  - `info.version` goes from `1.0.0` to `1.1.0` (additive, minor). `contractVersion()` in `src/tasks.js` returns `'1.1.0'` in the same change, so the protected `test/intent.test.js` keeps passing. `test/unit.test.js` line 15 changes to `'1.1.0'` (that file is not protected).
  - The `Health` schema must not add any key named `version`, so that `info.version` stays the first `version:` the protected test's regex matches. A non-protected unit test asserts that the first `version:` match in `openapi/openapi.yaml` is the one under `info`.
  - The change is additive in the schema, but it changes behaviour for callers: an endpoint that always answered 200 can now answer 503, and the `contract` field changes value. The minor bump records this, and it is listed under Dependency impact and Risks.
- TDD-7 (serves REQ-1, REQ-2, REQ-3) Deployment, satisfying NFR-2. NFR-2 is model-proposed and is flagged for the architect at G2.
  - Releases use blue-green on the image that `publish-image.yml` already tags with the commit SHA.
  - The green slot must answer `GET /healthz` with 2xx before traffic switches.
  - Rollback switches traffic back to the previous SHA-tagged image. There is no data migration: the store is in memory and starts again from seed on every start, as today.
  - The deployment target is not defined in this repository. The platform team configures the slot switch and the readiness check against `/healthz` (see Risks).

## Component contracts
- Accel Tasks API, `GET /healthz` (adds `503`, the `Health` schema and `Cache-Control: no-store`) — 1.1.0 (was 1.0.0) — OpenAPI, `openapi/openapi.yaml` — API integrators and developers, monitors probing `/healthz`, the future status web app (BR-7), protected `test/intent.test.js`
- `contractVersion()` runtime contract value — 1.1.0 (was 1.0.0) — `src/tasks.js`, echoed in the `/healthz` body field `contract` — `test/intent.test.js`, `test/unit.test.js`, `/healthz` callers
- `createHandler({ probeStore })` internal module export (new) — 1.0.0 — `src/app.js` — `src/server.js`, tests
- `probeStore(store?) → boolean` internal module export (new) — 1.0.0 — `src/tasks.js` — `src/app.js`, tests
- Telemetry span `healthz.check` with attribute `healthz.store.ok` (new, only if NFR-1 is accepted) — 1.0.0 — OpenTelemetry via `@opentelemetry/api` in `src/app.js` — the OpenTelemetry collector the platform registers

The two internal exports are not published, and each changes in the same commit as its callers. The `GET /healthz` change is additive in the schema, but it is still a behaviour change for any caller that relied on the endpoint always answering 200. Renaming the telemetry span or its attribute is a major change for dashboards.

## Dependency impact
- `src/server.js` (unversioned module): reduced to the entrypoint. The handler moves to `src/app.js` (TDD-1).
- `src/tasks.js` (unversioned module): adds `probeStore`. `contractVersion()` goes from 1.0.0 to 1.1.0 (TDD-2, TDD-6). `listTasks` and `createTask` do not change.
- `openapi/openapi.yaml`: 1.0.0 → 1.1.0, additive (TDD-6). The `/tasks` paths and the `Task` schema do not change.
- `/healthz` callers (external, unknown in number): they may now receive 503, and the `contract` field changes from `"1.0.0"` to `"1.1.0"`. The 200 status and body fields do not change.
- `package.json` (1.0.0): adds the runtime dependency `@opentelemetry/api` (current stable 1.x, pinned in the new `package-lock.json`) and the new test file is picked up by the existing `test` glob (TDD-5). The package version is unchanged.
- `Dockerfile`: adds the `npm ci --omit=dev` step (TDD-5). The image built by `.github/workflows/publish-image.yml` (which itself is unchanged) grows by the API package only.
- `test/unit.test.js`: the contract assertion changes to `'1.1.0'` (TDD-6).
- Shared data: none. The in-memory store is only read, never written, by the probe.

## Non-functional requirements
The requirements state no non-functional needs (no NEED-n), so no NFR serves a NEED.
- NFR-1 (observability, satisfied by TDD-5, model-proposed) Every `GET /healthz` produces an OpenTelemetry span `healthz.check` with `healthz.store.ok`. A 503 sets the span status to `ERROR` and writes one stderr line without the error message.
- NFR-2 (deployment, satisfied by TDD-7, model-proposed) Blue-green release with `GET /healthz` 2xx as the gate for switching traffic. Rollback by switching back to the previous SHA-tagged image, with no data migration.
- NFR-3 (security: authentication, satisfied by TDD-4 under Exceptions EX-1 and EX-2, source nfr-input.md NI-1) All API routes must be authenticated. NFR-3 is **not met** by this design version:
  - `/healthz` stays open, as REQ-5 requires (EX-1).
  - `/tasks` stays open, as it is today (EX-2).
  - No unauthenticated route is added and no authentication check is removed (none exist today); see the design item for methods and access.
- NFR-4 (security: data handling, satisfied by TDD-3, model-proposed) The `/healthz` body never contains error messages, stack traces, store contents or the name of the failing part. Its fields are limited to the five that exist today.
- NFR-5 (performance, satisfied by TDD-2, model-proposed) The probe does no I/O and costs the same whatever the store size, so `/healthz` adds no work that grows with data. No response-time target is set: the product owner did not answer (requirements, open questions).
- NFR-6 (stack, satisfied by TDD-1, TDD-2, TDD-3, TDD-5, source guardrails.md GR-1) Built with Node.js only: Node 22, `node:http`, `node:test`, and `@opentelemetry/api` as the only added package.
- NFR-7 (freshness, satisfied by TDD-3, model-proposed) Each answer reflects the store at the moment of the call. The probe runs per request, no result is cached in process, and `cache-control: no-store` prevents caching downstream.

## Security
- Authentication: `/healthz` is open to anyone, as REQ-5 and grill log row 6 require. This deviates from NI-1 and is listed as Exception EX-1. No credential check is added or removed anywhere.
- Authorization: none. The route is read-only and changes no state. `OPTIONS` keeps its 204 preflight. CORS stays `*` with `GET, OPTIONS`, as today.
- Data handling: the probe reads the store and never writes to it. The 503 body has the same five fields as the 200 body and carries no error detail (NFR-4). The existing fields `repo` and `sha` disclose the repository name and the build commit to anonymous callers. They are kept because the 200 body is protected, and they are flagged to the product owner (Risks).
- Secrets: none added. `AICP_GIT_SHA` is not a secret. The ACR credentials stay in the GitHub secrets used by `publish-image.yml`, which this design does not change.
- An attacker must not be able to: make `/healthz` write to the store; make it return internal error text or task data; or crash the process through `/healthz` (the probe is wrapped in `try`/`catch`, TDD-3). Denial of service through the unguarded `POST /tasks` JSON parse already exists and is outside this design (Brownfield assessment).

## Operations
- Deployment: blue-green, gated on `GET /healthz` 2xx (TDD-7). The image build adds `npm ci --omit=dev` (TDD-5).
- Observability: the span `healthz.check` (`healthz.store.ok`, status `ERROR` on 503) and one stderr line per failed probe. These reach a backend only once the platform registers an OpenTelemetry SDK and exporter.
- Rollback: switch traffic back to the previous SHA-tagged image. There is no schema or data migration. Callers that compare the `contract` field will see `"1.0.0"` again.
- Runbook impact:
  - `/healthz` answers 503: the in-memory store cannot be read, and a restart of the instance re-seeds it.
  - No answer at all: the process or the network is down, which `/healthz` cannot tell apart (requirements, open question).
  - Any orchestrator liveness or readiness probe pointed at `/healthz` will now see 503 when the store probe fails.

## Protected contracts and files
- `test/intent.test.js` — protected Intent Test suite (`.aicp/protected-tests.json`). The contract bump must keep it passing without editing it. — qe.
- `.aicp/protected-tests.json` — the list of protected suites. — qe.
- `.github/workflows/*.yml` (`ci.yml`, `product-ci.yml`, `publish-image.yml`, `always-pass.yml`, `always-fail.yml`) — CI definitions owned by QE (`protected_definitions_owner: qe`). — qe.
- `GET /tasks`, `POST /tasks` and `components.schemas.Task` in `openapi/openapi.yaml` — the existing API contract used by integrators. Behaviour, paths and schema stay as they are. — solution_architect.
- `GET /healthz` 200 answer: status 200 and the field names and types `ok`, `service`, `repo`, `contract`, `sha` — existing callers and monitors may parse them. Only additive changes are allowed. — solution_architect.
- `/healthz` path, `OPTIONS` 204 and the CORS headers — browser callers and the future status web app (BR-7). — solution_architect.
- `Dockerfile` `CMD ["node", "src/server.js"]`, `PORT` and `AICP_GIT_SHA` — the image that `publish-image.yml` builds for the CP release roll (ACC-F11). Only the install step in TDD-5 may be added. — tech_lead.

## Test strategy
The Intent Tests for AC-1.1 to AC-5.1 are written and owned by QE at the plan stage, in a Node test file (see Brownfield assessment, `intent_test_file`). The lines below are the developer-level tests, using `node:test` with `createHandler` on port 0 and fakes.
- REQ-1 → integration: `GET /healthz` on the handler returns a 2xx status with a JSON body and no `location` header (no 3xx), and only `/healthz` is used (AC-1.1).
- REQ-2 → unit: `probeStore()` on the real store returns `true`. Integration: the default handler answers 200 with `ok: true` and `cache-control: no-store` (AC-2.1).
- REQ-3 → unit: `probeStore(null)`, `probeStore({})` and `probeStore(new Proxy([], { get() { throw new Error() } }))` return `false`. Integration: an injected probe that returns `false`, and one that throws, give 503 with `ok: false` and no error text in the body (AC-3.1). A probe that fails once and then succeeds gives 503 and then 200 on two consecutive calls on the same handler (AC-3.2).
- REQ-4 → integration: `POST`, `PUT` and `DELETE` on `/healthz` each answer with a 4xx status (AC-4.1). `PATCH` and `HEAD` also answer 404 today, but REQ-4 does not name them, so they are not asserted. `OPTIONS /healthz` still answers 204 (regression).
- REQ-5 → integration: `GET /healthz` without an `authorization` header answers 2xx, and with an arbitrary one also answers 2xx (AC-5.1).
- NFR-1 → unit: with an in-memory span exporter registered in the test, one `healthz.check` span is recorded per call. `healthz.store.ok` is `true` on 200, and on 503 it is `false` with status `ERROR`.
- NFR-2 → release check: after deployment the green slot answers `GET /healthz` 2xx before the switch. This is checked by the platform release step, not by `npm test`, so no test in this repository proves NFR-2 (see Risks).
- NFR-3 → review: the G2 decision records Exception EX-1, and a code review confirms no auth check was removed (docs/reviews/security.md SEC-02).
- NFR-4 → integration: the 503 body has exactly the five keys and contains neither the thrown error's message nor any task title.
- NFR-5 → unit: `probeStore` on a 100,000-item fake array does not call `filter`, `map` or `slice` (a spy on a fake), and returns `true`.
- NFR-6 → review: `package.json` lists `@opentelemetry/api` as the only dependency, and CI runs on Node 22.
- NFR-7 → covered by the REQ-3 recovery test (AC-3.2) and the `cache-control: no-store` assertion in REQ-2.
- Contract (TDD-6) → the protected `test/intent.test.js` passes with `1.1.0`, and `test/unit.test.js` asserts `'1.1.0'`.

## Risks and areas of concern
Flagged for the solution architect:
- NI-1 against REQ-5: `/healthz` stays unauthenticated, which conflicts with "All API routes must be authenticated". The design asks for Exception EX-1 rather than relax NI-1 silently. `/tasks` is also unauthenticated today, which is pre-existing and not changed here (EX-2). Neither exception has a calendar expiry, because the sign-in feature has no date. The architect sets one at G2.
- NFR-1, NFR-2, NFR-4, NFR-5 and NFR-7 are model-proposed. None of them comes from a NEED, the guardrails or the NFR input. The architect accepts or strikes each one at G2. Striking NFR-1 removes TDD-5, the new dependency and the `Dockerfile` change. Striking NFR-2 removes TDD-7.
- The in-memory probe can fail only when the store module is broken. While the process is up, it will in practice always answer 2xx. It does not detect network, credential or dependency failures (out of scope per requirements), and when the process is down no answer comes at all. Integrators should treat "no answer" as "down".
- The unguarded `JSON.parse` in `POST /tasks` (`src/server.js` line 41) lets one malformed request stop the process. This is the most likely real cause of "API down" today. It is recommended as a follow-up intent.
- Anonymous callers see `repo` and `sha`, and the `repo` value is stale. The product owner has not said what must never be shown. Removing the fields would be a breaking contract change and needs that answer first.
- `/healthz` consumers outside this repository are unknown. Any of them that treated the endpoint as "always 200", or that compares `contract == "1.0.0"`, will see different answers after 1.1.0.
- Adding the first runtime dependency (`@opentelemetry/api`) and an `npm ci` step changes the image build. Without a registered SDK and exporter, the telemetry is a no-op. The platform has to decide where the spans go.
- Blue-green (NFR-2) needs a deployment target that this repository does not define. The platform team owns the slot switch.

## Exceptions
- EX-1 — Deviation from nfr-input.md NI-1 ("All API routes must be authenticated").
  - Scope: `GET /healthz` and its `OPTIONS` preflight only, for this design version.
  - Owner: solution_architect.
  - Expiry: when the future sign-in feature (an API key per integrator, grill log rows 5 and 6) ships. At that point `/healthz` must require sign-in for any signed-in user (BR-6). No calendar date was given by the owner. The architect sets one at G2.
  - Mitigation: the route is read-only and does no I/O, the store is only read, the body is limited to the five existing fields with no error detail (NFR-4), the probe is wrapped in `try`/`catch` so a caller cannot crash the process through it, and every call is traced (NFR-1).
- EX-2 — Pre-existing deviation from nfr-input.md NI-1, carried and not introduced by this design.
  - Scope: `GET /tasks` and `POST /tasks`, unchanged by this design.
  - Owner: solution_architect.
  - Expiry: the same as EX-1, the release of the sign-in feature. The architect sets a calendar date at G2.
  - Mitigation: none added here. This design does not touch the routes, and the sign-in feature covers them.

## Decisions (ADRs)
- None. Each choice here is either settled by the requirements (reuse `/healthz`, 5xx on store failure, open access) or is the obvious one, and it is recorded on its design item with the alternatives rejected.

## Revision notes
Round 2, after the supervisor's checks. No TDD, NFR or EX id was renumbered.
- A nested bullet under NFR-3 began with "TDD-4" but named no REQ. It was reworded. TDD-4 itself serves REQ-4 and REQ-5.
- Component contracts now use exactly `name — version — where it lives — consumers` on each line, with a plain version number in the version field. The explanatory notes moved into a paragraph below the list.
