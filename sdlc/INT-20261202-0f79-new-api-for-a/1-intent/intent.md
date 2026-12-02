# Intent: Guest dinner reservation API for the ship restaurant

## Problem
A guest on the ship has no API through which to ask for a dinner reservation at the ship's restaurant. Today the only API in this project is a task inbox (`/tasks`, `/healthz`), which has nothing to do with dining. Without a reservation API, guests cannot request a dinner reservation through any channel built on this API.

## Desired outcome
A guest can request a dinner reservation at the restaurant on the ship through a new API. The request is accepted and recorded, and the guest gets a response they can act on. The owner has not yet said how success will be measured; see Open questions.

## Users and systems affected
- Users / personas: the guest (the person requesting the dinner reservation). Restaurant staff and any app or channel that calls the API are not named by the owner.
- Business processes: dinner reservation for the restaurant on the ship (the request step as described by the owner).
- Existing systems or repositories named by the owner: none named by the owner. The only repository present is the existing `ai-sdlc-API-A` task inbox API with OpenAPI contract `openapi/openapi.yaml` at 1.0.0; the supervisor binds the intent to the repositories in project.md.
- Accountable owner: jclements@integrisgroup.com (product owner per project.md; the request itself gave no name)

## Classification
brownfield. This is the project's own classification in project.md, and the new API would be added to the existing `ai-sdlc-API-A` API and its OpenAPI contract. It is to be settled with the architect whether the reservation API belongs in this repository or is a separate service.

## Constraints
None stated.

## Decisions already made
- The capability is an API.
- It is for a guest to request a dinner reservation.
- The restaurant is the one on the ship.

## Out of scope
Not stated.

## Open questions
- Who calls the API: a guest-facing app, a website, a kiosk, or staff on the guest's behalf?
- How is the guest identified (for example cabin or stateroom number, booking reference, name)?
- Which details does a request carry (date, time or seating, party size, dietary or accessibility needs, special occasion)?
- Is there one restaurant on the ship or several (for example a main dining room and specialty restaurants)?
- Is a request confirmed immediately, or is it only a request that staff approve later?
- Should the guest also be able to view, change or cancel a request? The owner only mentioned requesting.
- What happens when no table is available (reject, waitlist, offer another time)?
- Are there rules on who may reserve or when (for example cruise dates, dining times, fees, limits per guest)?
- Is there an existing system that holds the restaurant's tables or reservations, which this API must use or integrate with?
- How will we know the outcome is achieved (the owner's success measure)?

## Glossary
- **Guest** — a person travelling on the ship who wants to dine at the ship's restaurant.
- **Ship** — the vessel on which the guest is travelling and where the restaurant is located.
- **Restaurant** — the dining venue on the ship at which the dinner reservation is requested.
- **Dinner reservation** — a booking for a guest to dine at the restaurant at dinner time.
- **Request (a reservation)** — the guest's ask for a dinner reservation; whether a request equals a confirmed booking is not yet decided.
- **API** — the programmatic interface through which the guest's request is submitted, as opposed to a screen or a phone call.
