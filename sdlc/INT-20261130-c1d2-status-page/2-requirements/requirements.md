# Requirements: API status endpoint

## Problem and outcome
When an integration stops working, API integrators and developers have no easy way to tell whether the API (the backend itself) is up. Today they test the parts by hand (network, database connectivity, credentials) or replay users' activity from the logs, and both take a long time. The outcome: an integrator or developer can tell "API up or down" with one call to a status endpoint. The HTTP status class carries the answer: 2xx means ok, 5xx means a server error, 4xx means a bad request.

## Business rules
- BR-1 The status endpoint reports the API's health through the HTTP status class: 2xx is ok, 5xx is a server error, 4xx is a bad request (intent, decisions already made).
- BR-2 One call to the status endpoint is enough to tell whether the API is up or down at the moment of the call. The caller does not need to test parts by hand or replay logs (intent, desired outcome).
- BR-3 The existing status route is reused. Because it already exists, no new endpoint is built (grill log row 1).
- BR-4 "Healthy" means at least that the API can reach its data store. A trivial query (the owner's "SELECT 1") is enough to prove it. For the in-memory store, a trivial read (for example reading the task list) plays that role. The data store to check is the API's existing in-memory store; there is no other database (grill log rows 2, 7 and 8).
- BR-5 When the data store cannot be reached, the endpoint answers with a 5xx response (grill log row 3).
- BR-6 The intended audience is any signed-in user, with no role restriction (intent; grill log row 4). Sign-in itself is a future feature, initially an API key per integrator (grill log row 5). Until it is built, the status endpoint is open to anyone (grill log row 6).
- BR-7 This work delivers the endpoint only. A visual status page or web app may be added on top of it later (intent, decisions already made).

## Functional requirements
- REQ-1 The existing `GET /healthz` route serves as the status endpoint. No new status route is created.
- REQ-2 When the API is running and its in-memory data store answers a trivial read, the status endpoint answers with a 2xx response.
- REQ-3 When the API is running but its in-memory data store cannot be read, or the trivial read fails, the status endpoint answers with a 5xx response.
- REQ-4 When a caller sends the status endpoint a request it does not support (a method such as POST, PUT or DELETE in place of GET), the endpoint answers with a 4xx response.
- REQ-5 Until the future sign-in feature is built, the status endpoint answers any caller, including one who presents no credentials.

## Non-functional needs
None stated. The owner was asked about a response-time target and about data that must never be shown (grill log row 1), and answered neither. Both are listed under open questions.

## Business acceptance criteria
- AC-1.1 Given the API is running When a caller sends a single `GET /healthz` Then the response is the health answer itself, not a redirect (3xx) to another route, and no other route is needed.
- AC-2.1 Given the API is running and a trivial read of its in-memory data store succeeds When a caller sends `GET /healthz` Then the response status is in the 2xx class.
- AC-3.1 Given the API is running and a trivial read of its in-memory data store fails When a caller sends `GET /healthz` Then the response status is in the 5xx class.
- AC-3.2 Given a call to `GET /healthz` answered 5xx because the read failed, and the read succeeds again When a caller sends `GET /healthz` Then the response status is in the 2xx class.
- AC-4.1 Given the API is running When a caller sends `POST /healthz`, `PUT /healthz` or `DELETE /healthz` Then the response status is in the 4xx class.
- AC-5.1 Given the API is running and its data store answers When a caller with no credentials sends `GET /healthz` Then the response status is in the 2xx class.

## Out of scope
- A visual status web page or web app (intent: it can be added on the endpoint later).
- Sign-in for the status endpoint, including an API key per integrator. The owner placed it in a future feature (grill log rows 5 and 6).
- Adding or connecting to a database outside the API's in-memory store (grill log rows 7 and 8).
- Health checks of parts other than the data store (network, credentials, outside services). The owner asked for data-store connectivity "at least" and named nothing else.
- Reporting on the integrations that call the API. The endpoint covers the API only.

## Open questions
- Assumption: REQ-4 uses "a method other than GET" as the concrete case of BR-1's "4xx is a bad request". Today the catch-all in `src/server.js` already answers `POST /healthz` with 404. (non-blocking) — confirms: product_owner
- Assumption: AC-3.2 (the endpoint recovers to 2xx once the data store is back) follows from BR-2, "up or down at the moment of the call". (non-blocking) — confirms: product_owner
- When the data store cannot be read, should the response also say which part failed? The owner confirmed 5xx (grill log row 3) but did not say. Until then, REQ-3 requires only the 5xx status. (non-blocking) — owner: product_owner
- Is there a response-time target, and is there anything the endpoint must never show? Today `/healthz` shows the service name, the repository name and the git commit, and it will be open to anyone (REQ-5). (non-blocking) — owner: product_owner
- How will the owner judge success, for example less time spent on manual checks or log replay? The intent gives no target. (non-blocking) — owner: product_owner
- Do callers need to tell "status endpoint unreachable" apart from "API down"? When the API process is down, no HTTP response comes back at all. (non-blocking) — owner: product_owner

## Technical clarifications for design
Answers from the solution architect, and facts from the attached repository (commit 85eb13a). Recorded for design; these are not requirements.
- Solution architect (grill log row 5): sign-in is a future feature. An API key per integrator would cover it at first.
- Solution architect (grill log row 8): there is no database outside this repository. The in-memory store in `src/tasks.js` (an array of tasks) is the "database" to check.
- `src/server.js` lines 19 to 31: `GET /healthz` always returns 200 with `{ ok, service, repo, contract, sha }`, needs no sign-in, and sends open CORS headers. `openapi/openapi.yaml` (contract 1.0.0) documents only a 200 response for `/healthz`. Adding a 5xx response is a contract change.
- `src/server.js` currently answers `POST /healthz` with 404 (its catch-all). It answers every `OPTIONS` request with 204 for CORS preflight, which is why REQ-4 names POST, PUT and DELETE rather than "every method other than GET".
- No route in `src/server.js` has authentication. `project.md` nfr_input says "All API routes must be authenticated". The owner chose to leave `/healthz` open until sign-in is built (grill log row 6). Design has to reconcile the two with the architect.
- Test environment realism in `project.md` is "fakes". AC-3.1 and AC-3.2 need a way to make the in-memory store fail on purpose in tests.
- `test/intent.test.js` is protected (`.aicp/protected-tests.json`) and checks that the OpenAPI version matches `contractVersion()` in `src/tasks.js`. A contract bump has to change both together.

## Grill log
| # | Question | Asked of | Answer | Answered by |
|---|---|---|---|---|
| 1 | The API already has a `/healthz` route. It needs no sign-in, always answers 200, and shows the service name, repository name and git commit. Should the new status endpoint replace it (making it sign-in only, which changes it for anyone calling it today) or be a new route next to it? And is there anything it must never show, or a response time it must meet? | product_owner | "if it exists, doesn't need to be build". The questions about never-shown data and response time were not answered. | Tarcisio Tangerina Gambin |
| 2 | Should the endpoint only confirm that the API answers, or also check its parts? Today the API keeps its data in memory and has no database or outside connections. If parts should be checked, which ones? | product_owner | "ensure database connectivity at least. A 'SELECT 1' from any existing table is enough." | Tarcisio Tangerina Gambin |
| 3 | If a part is failing, should the endpoint return 5xx, and should the response say which part failed? Should a caller who is not signed in get a 4xx (for example "unauthorised")? | product_owner | "5xx is the expected HTTP error code". Whether to name the failing part was not answered. | Tarcisio Tangerina Gambin |
| 4 | "Signed users only": may any signed-in caller use the endpoint, or only a certain role (for example integrators)? | product_owner | "any signed user" | Tarcisio Tangerina Gambin |
| 5 | The API has no sign-in on any route today (`src/server.js`), but `project.md` says all routes must be authenticated. Which sign-in mechanism will integrators use for the status endpoint, and does it exist anywhere yet? | solution_architect | "to be implemented as a future feature. An API Key per integrator would address it initially." | Tarcisio Tangerina Gambin |
| 6 | Should the API key per integrator ship with this work, so that `/healthz` refuses callers who are not signed in? Or should `/healthz` stay open until the future sign-in feature? | product_owner | "open to anyone until the sign in is built" | Tarcisio Tangerina Gambin |
| 7 | The API has no database today: data is held in memory, and there is no table for "SELECT 1" to query. Should this work add a database, or should the check wait until the API has one? | product_owner | "query the in memory DB" | Tarcisio Tangerina Gambin |
| 8 | Is there a database outside this repository that the API is meant to connect to? If so, which engine is it and which table should the query use? | solution_architect | "no" | Tarcisio Tangerina Gambin |

## Revision notes
Round 3, rebuilt from intent.md v3 and the answers to Q1 to Q8. No REQ was renumbered.
- After a critic review: AC-1.1 was made falsifiable (no redirect), the duplicate failure criteria were merged (the old AC-3.3 is now AC-3.2), AC-4.1 now covers PUT and DELETE as well as POST, and BR-4 now says what a "trivial read" is for the in-memory store.
- REQ-2, REQ-3 and AC-2.1 to AC-3.2 now check the API's in-memory data store, following Q7 and Q8.
- REQ-5 changed from "only signed-in callers" to "open to any caller until the future sign-in feature is built", following Q6. AC-5.1 now expects a 2xx answer for a caller with no credentials, and "signed-in" was dropped from the other acceptance criteria.
- Sign-in and any outside database were added to out of scope.
- Both blocking open questions from round 2 are resolved. Every remaining open question is non-blocking.
