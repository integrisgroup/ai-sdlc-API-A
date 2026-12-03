# Intent: Dinner reservation API for the cruise ship restaurant

## Problem
A guest on the cruise ship has no API-based way to request a dinner reservation at the ship's restaurant. The product owner wants a new API that supports create, read, update and delete (CRUD) operations for dinner reservation requests made on behalf of a guest.

## Desired outcome
A guest can request a dinner reservation at the restaurant on the cruise ship through a new API, and can view, change and cancel that request through the same API. We will know it worked when a reservation request can be created, retrieved, updated and deleted end to end through the API.

## Users and systems affected
- Users / personas: the guest (requests a dinner reservation). Restaurant staff or other consumers of the API are not named by the owner (see Open questions).
- Business processes: dinner reservation requests at the restaurant on the cruise ship.
- Existing systems or repositories named by the owner: none named by the owner. The supervisor binds the intent to the repositories in project.md; the project's repository today holds a task inbox API (`src/`, `openapi/openapi.yaml` v1.0.0, "Accel Tasks API").
- Accountable owner: the product owner who posted this intent. The request does not give a name; project.md lists jclements@integrisgroup.com as product owner.

## Classification
brownfield (the project default in project.md; the project's repository already holds an API). The owner calls the API "brand new", which may mean a new, separate service rather than a change to the existing one. This is to be settled with the architect (see Open questions).

## Constraints
None stated.

## Decisions already made
- A new API is wanted ("brand new API").
- It covers the CRUD operations (create, read, update, delete).
- It is for a guest to request a dinner reservation at the restaurant on the cruise ship.

## Out of scope
Not stated.

## Open questions
- Does "brand new API" mean a new service or repository, or a new set of endpoints added to the existing API in this project's repository? (to the architect)
- Who calls the API: the guest directly (for example through an app), restaurant staff, or another system? Can staff also read, update or delete a guest's reservation request?
- Is a reservation "request" something that must be confirmed or declined by the restaurant, or is it booked at once? Is a status of the request wanted?
- What does a reservation request hold (for example date, time, party size, seating or dining time, dietary needs, guest identity and cabin)? The owner has named none.
- Does "delete" mean cancelling the request, and are there limits on changing or cancelling it (for example a cut-off time before the dinner)?
- Is there one restaurant or several on the ship, and is the ship or voyage part of the request?
- How is the guest identified and checked (for example by cabin or booking number), and is that already provided by an existing system?
- Are there reservation rules to respect (for example capacity, dining times, a limit per guest or cabin)?

## Glossary
- **Guest** — a passenger on the cruise ship who asks for a dinner reservation.
- **Dinner reservation** — a booking, requested by a guest, for dinner at the restaurant on the cruise ship.
- **Reservation request** — the guest's ask for a dinner reservation; whether it needs the restaurant's confirmation is not yet decided.
- **Restaurant** — the restaurant on the cruise ship where the dinner is requested.
- **API** — the new programmatic interface the owner wants, through which reservation requests are handled.
- **CRUD** — the four operations on a reservation request: create, read, update, delete.
