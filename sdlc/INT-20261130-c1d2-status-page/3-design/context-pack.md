# Context pack for the design stage of INT-20261130-c1d2

Built from the approved artifacts by the supervisor. Ids are stable; cite them, never renumber them.

## intent
- INT-20261130-c1d2: Intent: API status endpoint

## requirement
- REQ-1: The existing `GET /healthz` route serves as the status endpoint. No new status route is created.
- REQ-2: When the API is running and its in-memory data store answers a trivial read, the status endpoint answers with 
- REQ-3: When the API is running but its in-memory data store cannot be read, or the trivial read fails, the status end
- REQ-4: When a caller sends the status endpoint a request it does not support (a method such as POST, PUT or DELETE in
- REQ-5: Until the future sign-in feature is built, the status endpoint answers any caller, including one who presents 

## acceptance
- AC-1.1: Given the API is running When a caller sends a single `GET /healthz` Then the response is the health answer it (accepts REQ-1)
- AC-2.1: Given the API is running and a trivial read of its in-memory data store succeeds When a caller sends `GET /hea (accepts REQ-2)
- AC-3.1: Given the API is running and a trivial read of its in-memory data store fails When a caller sends `GET /health (accepts REQ-3)
- AC-3.2: Given a call to `GET /healthz` answered 5xx because the read failed, and the read succeeds again When a caller (accepts REQ-3)
- AC-4.1: Given the API is running When a caller sends `POST /healthz`, `PUT /healthz` or `DELETE /healthz` Then the res (accepts REQ-4)
- AC-5.1: Given the API is running and its data store answers When a caller with no credentials sends `GET /healthz` The (accepts REQ-5)

## business rule
- BR-1: The status endpoint reports the API's health through the HTTP status class: 2xx is ok, 5xx is a server error, 
- BR-2: One call to the status endpoint is enough to tell whether the API is up or down at the moment of the call. The
- BR-3: The existing status route is reused. Because it already exists, no new endpoint is built (grill log row 1).
- BR-4: "Healthy" means at least that the API can reach its data store. A trivial query (the owner's "SELECT 1") is en
- BR-5: When the data store cannot be reached, the endpoint answers with a 5xx response (grill log row 3).
- BR-6: The intended audience is any signed-in user, with no role restriction (intent; grill log row 4). Sign-in itsel
- BR-7: This work delivers the endpoint only. A visual status page or web app may be added on top of it later (intent,

## Episodic memory (what people said and decided)
- intent Q Q1 asked "What should the status page report? For example: (a) whether the API/service is up or heal" → Tarcisio Tangerina Gambin: if the API is healthy. HTTP 2xx means ok, other than that 5xx for server errors and 4xx bad requests
- intent Q Q2 asked "Who is the page for: end users or customers of the API, internal staff or ops, or API inte" → Tarcisio Tangerina Gambin: API Integrators/ developers. Signed users only.
- intent Q Q3 asked "What problem today should this solve? For instance, users can't tell whether the API is do" → Tarcisio Tangerina Gambin: Monitor the API's health. Today, if an integration goes down, there's no easy way to check if the API (backend) per se i
- intent Q Q4 asked "Is the status page a visual web page that people open in a browser, or a machine-readable " → Tarcisio Tangerina Gambin: a status endpoint is more than enough. We can plug a webapp there later on
- intent Q Q5 asked "Are there any dates, regulatory or customer commitments, must-use or must-not-use items, o" → Tarcisio Tangerina Gambin: no
- requirements Q Q1 asked "The API already has a /healthz route. It needs no sign-in, always answers 200, and shows t" → Tarcisio Tangerina Gambin: if it exists, doesn't need to be build
- requirements Q Q2 asked "Should the status endpoint only confirm that the API answers, or also check its parts? Tod" → Tarcisio Tangerina Gambin: ensure database connectivity at least. A "SELECT 1" from any existing table is enough.
- requirements Q Q3 asked "If a part is failing, should the endpoint return 5xx, and should the response say which pa" → Tarcisio Tangerina Gambin: 5xx is the expected HTTP error code
- requirements Q Q4 asked "'Signed users only': may any signed-in caller use the status endpoint, or only a certain r" → Tarcisio Tangerina Gambin: any signed user
- requirements Q Q5 asked "The API has no sign-in on any route today (src/server.js), but project.md says all API rou" → Tarcisio Tangerina Gambin: to be implemented as a future feature. An API Key per integrator would address it initially.
- requirements Q Q6 asked "Should the API key per integrator ship with this work, so that /healthz refuses callers wh" → Tarcisio Tangerina Gambin: open to anyone until the sign in is built
- requirements Q Q7 asked "The API has no database today: its data is held in memory, and there is no table for 'SELE" → Tarcisio Tangerina Gambin: query the in memory DB
- requirements Q Q8 asked "Is there a database outside this repository (for example a deployed instance) that the API" → Tarcisio Tangerina Gambin: no
- G0 reject by Tarcisio Tangerina Gambin on v1: Github link is not working. Commit and push it again.
- G0 reject by Tarcisio Tangerina Gambin on v2: the artifacts have not been created on github yet. Submit them again.
- G0 approve by Tarcisio Tangerina Gambin on v3
- G1 approve by Tarcisio Tangerina Gambin on v1
