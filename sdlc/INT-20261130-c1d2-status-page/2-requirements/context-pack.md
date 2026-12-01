# Context pack for the requirements stage of INT-20261130-c1d2

Built from the approved artifacts by the supervisor. Ids are stable; cite them, never renumber them.

## intent
- INT-20261130-c1d2: Intent: API status endpoint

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
