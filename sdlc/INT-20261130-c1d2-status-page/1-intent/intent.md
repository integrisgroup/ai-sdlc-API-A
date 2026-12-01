# Intent: API status endpoint

## Problem
When an integration stops working, API integrators and developers have no easy way to tell whether the API (the backend itself) is up and running. Today they have to check the components by hand or replay users' activity by pulling requests from the logs. Both take a lot of time.

## Desired outcome
An API integrator or developer can check whether the API is healthy with a single call to a status endpoint, without manual component checks or log replay. The endpoint tells them the API's health, where an HTTP 2xx response means ok, a 5xx means a server error and a 4xx means a bad request. We will know it works when an integrator can tell "API up or down" from that one call.

## Users and systems affected
- Users / personas: API integrators and developers, signed-in (authenticated) users only.
- Business processes: monitoring and troubleshooting of integrations that depend on the API.
- Existing systems or repositories named by the owner: none named by the owner (the supervisor binds the intent to integrisgroup/ai-sdlc-API-A, role api, from project.md)
- Accountable owner: Tarcisio Tangerina Gambin

## Classification
brownfield. The intent adds to the existing API in integrisgroup/ai-sdlc-API-A, which matches the classification in project.md. The architect has not been asked to settle a different one.

## Constraints
None stated.

## Decisions already made
- The deliverable is a status endpoint on the API. A web page is not wanted now.
- The audience is API integrators and developers, signed-in users only (not public).
- The health signal is read through HTTP status classes: 2xx is ok, 5xx is a server error, 4xx is a bad request.

## Out of scope
- A visual status web page or web app. The owner said it can be plugged on top of the endpoint later.
- No other exclusions stated by the owner.

## Open questions
- Does the status endpoint only show that the API answers, or should it also report on the health of its parts (for example network, database connectivity, credentials)? The owner's answer described only HTTP status classes.
- When a part is failing (for example the database cannot be reached), which of the 2xx, 4xx or 5xx classes should the endpoint return? The owner did not say.
- What exactly does "signed users only" mean for who may call it? Any authenticated caller, or only a certain role of integrator? (project.md already says all API routes must be authenticated.)
- Is there a need to tell whether the status endpoint itself is reachable when the API is down, or is that out of reach for now? (Not discussed.)
- How will the owner judge that the endpoint worked, for example fewer manual checks or less time spent on log replay? No target was given.

## Glossary
- **Status endpoint** — an API route that tells a caller whether the API is healthy. The owner said it is "more than enough" and a web app can be plugged on it later.
- **API (backend)** — the service itself, apart from the integrations or users that call it. Its health is what the owner wants to monitor.
- **API integrator / developer** — a person who connects another system to the API or builds against it. They are the users of the status endpoint.
- **Signed users** — users who are signed in (authenticated). Only they may use the status endpoint.
- **Healthy / ok** — in the owner's words, an HTTP 2xx response.
- **Server error** — an HTTP 5xx response.
- **Bad request** — an HTTP 4xx response.
- **Integration** — another system that calls the API. When one goes down, the integrator needs to find out whether the API is at fault.

## Revision notes
Version 2, rewritten from the original request ("status page") and the owner's answers Q1 to Q5. Version 1 was rejected with "Github link is not working. Commit and push it again." That comment concerns the repository link and publishing, not the content, so the substance is unchanged. I removed the description "task inbox API and its OpenAPI contract", which project.md does not state, and the repository is now named only as in project.md. Committing and pushing is not something this stage can do (no shell access); the supervisor must do it.
