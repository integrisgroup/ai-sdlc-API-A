# Intent: API status endpoint

## Problem
When an integration stops working, API integrators and developers have no easy way to tell whether the API (the backend itself) is up and running. Today they must test the components by hand (network, database connectivity, credentials and so on) or replay users' activity by pulling requests from the logs. Both are very time-consuming.

## Desired outcome
An API integrator or developer can check whether the API is healthy with a single call to a status endpoint, without manual component testing or log replay. The endpoint reports the API's health through the HTTP status class: 2xx means ok, 5xx means a server error, 4xx means a bad request. We will know it works when an integrator can tell "API up or down" from that one call.

## Users and systems affected
- Users / personas: API integrators and developers. Signed-in (authenticated) users only.
- Business processes: monitoring and troubleshooting of integrations that depend on the API.
- Existing systems or repositories named by the owner: none named by the owner (the supervisor binds the intent to integrisgroup/ai-sdlc-API-A, role api, from project.md).
- Accountable owner: Tarcisio Tangerina Gambin

## Classification
brownfield. The intent adds to the existing API in integrisgroup/ai-sdlc-API-A, which matches the classification in project.md. No different classification has been raised with the architect.

## Constraints
None stated.

## Decisions already made
- The deliverable is a status endpoint on the API. The owner said that is "more than enough" and a web app can be plugged on it later.
- The audience is API integrators and developers, signed-in users only.
- The health signal is read through HTTP status classes: 2xx is ok, 5xx is a server error, 4xx is a bad request.

## Out of scope
- A visual status web page or web app now. The owner said it can be plugged on the endpoint later.
- No other exclusions stated by the owner.

## Open questions
- Does the endpoint only show that the API answers, or should it also report on the health of its parts (for example network, database connectivity, credentials)? The owner's answers described only HTTP status classes.
- When a part is failing (for example the database cannot be reached), which of 2xx, 4xx or 5xx should the endpoint return? Not stated.
- What does "signed users only" mean for who may call it: any authenticated caller, or only a certain role of integrator? Not stated.
- Is there a need to tell whether the endpoint itself is reachable when the API is down? Not discussed.
- How will the owner judge success, for example less time spent on manual checks or log replay? No target was given.

## Glossary
- **Status endpoint** — an API route that tells a caller whether the API is healthy; in the owner's words, "more than enough", with a web app to be plugged on it later.
- **API (backend)** — the service itself, apart from the integrations that call it; its health is what the owner wants to monitor.
- **API integrator / developer** — a person who connects another system to the API or builds against it; the users of the status endpoint.
- **Signed users** — users who are signed in (authenticated); only they may use the status endpoint.
- **Healthy / ok** — an HTTP 2xx response.
- **Server error** — an HTTP 5xx response.
- **Bad request** — an HTTP 4xx response.
- **Integration** — another system that calls the API. When one goes down, the integrator needs to find out whether the API is at fault.

## Revision notes
Version 3, rewritten from the original request ("status page") and the owner's answers Q1 to Q5. Version 2 was rejected with "the artifacts have not been created on github yet. Submit them again." That is about publishing, not content, so the substance is unchanged. This stage has no shell access and cannot commit or push; the supervisor must publish this file to GitHub.
