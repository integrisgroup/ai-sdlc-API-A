# Context pack for the plan stage of INT-20261203-909a

Built from the approved artifacts by the supervisor. Ids are stable; cite them, never renumber them.

## requirement
- REQ-1: A guest can create a dinner reservation through the API by giving the party size and the reservation time (dat
- REQ-2: The API refuses to create or change a reservation whose party size is more than 6 (BR-1, BR-5). The refusal na
- REQ-3: The API refuses to create or change a reservation whose party size is less than 1. The refusal names the party
- REQ-4: The API refuses to create or change a reservation whose time is outside the dining room's opening hours (BR-2,
- REQ-5: The API refuses to create a reservation when the party size or the reservation time is missing. The refusal na
- REQ-6: A guest can retrieve a reservation they made by its identifier and see its party size and reservation time.
- REQ-7: A guest can change the party size, the reservation time, or both on a reservation they made. An item the guest
- REQ-8: A guest can cancel (delete) a reservation they made. After that, the reservation can no longer be retrieved, c
- REQ-9: When a guest retrieves, changes or cancels a reservation that does not exist or has been cancelled, the API an
- REQ-10: A guest can retrieve, change or cancel only reservations they made themselves. Another guest's reservation is 

## business rule
- BR-1: The largest party for one reservation is 6 people. (Owner, grill #4)
- BR-2: The dining room is open "5-10" (the owner's words). A reservation time must fall within opening hours. This do
- BR-3: A reservation is booked at once when it is made. The restaurant has no confirm or decline step. (Owner, grill 
- BR-4: A reservation holds the number of guests (party size) and the time of the reservation. (Owner, grill #3.) That
- BR-5: BR-1 and BR-2 apply when a reservation is changed as well as when it is created. This is an assumption the own

## design item
- TDD-1: (serves REQ-1, REQ-6, REQ-7, REQ-8) Placement.** (serves REQ-1, serves REQ-6, serves REQ-7, serves REQ-8)
- TDD-2: (serves REQ-1, REQ-6, REQ-7, REQ-8, REQ-9) Routes, dispatch and bootstrap.** (serves REQ-1, serves REQ-6, serves REQ-7, serves REQ-8, serves REQ-9)
- TDD-3: (serves REQ-1, REQ-4, REQ-5, REQ-6, REQ-7) Reservation time representation.** (serves REQ-1, serves REQ-4, serves REQ-5, serves REQ-6, serves REQ-7)
- TDD-4: (serves REQ-1) Identifiers.** (serves REQ-1)
- TDD-5: (serves REQ-10, NFR-1, NFR-7) Authentication by API key on every route.** (serves REQ-10)
- TDD-6: (serves REQ-10, REQ-9, NFR-1, NFR-5) Ownership.** (serves REQ-10, serves REQ-9)
- TDD-7: (serves REQ-2, REQ-3, REQ-4, REQ-5, REQ-7, NFR-4) Validation.** (serves REQ-2, serves REQ-3, serves REQ-4, serves REQ-5, serves REQ-7)
- TDD-8: (serves REQ-1, REQ-6, REQ-7, REQ-8, REQ-9, NFR-5, NFR-6) In-memory store (Q3).** (serves REQ-1, serves REQ-6, serves REQ-7, serves REQ-8, serves REQ-9)
- TDD-9: (serves REQ-2, REQ-3, REQ-4, REQ-5, REQ-9, NFR-4, NFR-5) Request handling and error model.** (serves REQ-2, serves REQ-3, serves REQ-4, serves REQ-5, serves REQ-9)
- TDD-10: (serves NFR-2, NFR-5; supports REQ-1 to REQ-10) Observability with OpenTelemetry built into the code.** (serves REQ-1, serves REQ-10)
- TDD-11: (serves NFR-3; supports REQ-1 to REQ-10) Deployment.** (serves REQ-1, serves REQ-10)
- TDD-12: (serves NFR-1, NFR-7; supports REQ-10) Tasks API 2.0.0 and scopes on every route (Q2, ADR-003).** (serves REQ-10)
- TDD-13: (serves REQ-10, NFR-1, NFR-6, NFR-7) API key management (Q1, ADR-004).** (serves REQ-10)

## nfr
- NFR-1: (security — authentication, satisfied by TDD-5, TDD-6, TDD-12 and TDD-13, source nfr-input.md NI-1 "All API ro (satisfied_by TDD-12, satisfied_by TDD-13, satisfied_by TDD-5, satisfied_by TDD-6)
- NFR-2: (observability, satisfied by TDD-10, model-proposed) (satisfied_by TDD-10)
- NFR-3: (deployment, satisfied by TDD-11, model-proposed) (satisfied_by TDD-11)
- NFR-4: (security — input handling, satisfied by TDD-7 and TDD-9, model-proposed; relates to review rubric SEC-01 in ` (satisfied_by TDD-7, satisfied_by TDD-9)
- NFR-5: (data handling, satisfied by TDD-6, TDD-8, TDD-9 and TDD-10, model-proposed) (satisfied_by TDD-10, satisfied_by TDD-6, satisfied_by TDD-8, satisfied_by TDD-9)
- NFR-6: (performance, satisfied by TDD-8 and TDD-13, model-proposed) (satisfied_by TDD-13, satisfied_by TDD-8)
- NFR-7: (security — credential handling and least privilege, satisfied by TDD-5, TDD-12 and TDD-13, model-proposed) (satisfied_by TDD-12, satisfied_by TDD-13, satisfied_by TDD-5)

## decision record
- ADR-001: adr/ADR-001-reservations-contract-in-accel-api.md, Superseded by ADR-003). (shapes TDD-12)
- ADR-002: adr/ADR-002-guest-identity-bearer-jwt.md, Superseded by ADR-004). (shapes TDD-12, shapes TDD-13)
- ADR-003: adr/ADR-003-reservations-in-accel-api-all-routes-authenticated.md, Proposed): the reservation API lives in acc (shapes TDD-1, shapes TDD-12)
- ADR-004: adr/ADR-004-api-key-authentication.md, Proposed): API keys, managed by accel-api with hashed storage and scope (shapes TDD-12, shapes TDD-13, shapes TDD-5)

## Episodic memory (what people said and decided)
- requirements Q Q1 asked "Who uses this API, and who may do what? For example: only the guest (through an app) creat" → Josh Clements: guests on a mobile app
- requirements Q Q2 asked "Is a reservation request booked at once, or does the restaurant have to confirm or decline" → Josh Clements: booked at once
- requirements Q Q3 asked "What must a reservation request hold, and which items are required? For example: guest nam" → Josh Clements: number of guests & time of reservation
- requirements Q Q4 asked "What booking rules apply? For example: a largest and smallest party size; allowed dinner t" → Josh Clements: largest party is 6 people. dining room open 5-10
- requirements Q Q5 asked "Should 'brand new API' be a separate service or repository, or new endpoints added to the " → Josh Clements: I'm not the architect
- design Q Q1 asked "Which identity provider issues credentials to the guest mobile app? Please give the issuer" → Tarcisio Tangerina Gambin: use an API key management initially for the users
- design Q Q2 asked "Does NI-1 'All API routes must be authenticated' also cover the existing unauthenticated r" → Tarcisio Tangerina Gambin: Change the contract to be compatible with the guidelines
- design Q Q3 asked "Is in-memory reservation storage acceptable for this increment? With it, reservations are " → Tarcisio Tangerina Gambin: keep on memory storage
- design Q Q4 asked "This design adds the first runtime dependencies (jose and, if NFR-2 is kept, @opentelemetr" → Tarcisio Tangerina Gambin: I'm not the QE
- design Q Q5 asked "Should the app send reservation date and time as the ship's local wall-clock time with no " → Tarcisio Tangerina Gambin: use always local time
- G0 approve by Josh Clements on v1
- G1 approve by Josh Clements on v1
- G2 approve by Tarcisio Tangerina Gambin on v1
- earlier on this project, INT-20261202-0f79 G3-QE was withdrawd by Turan Ates: canceled
- earlier on this project, INT-20261130-c1d2 G2 was withdrawd by Tarcisio Tangerina Gambin: not required anymore
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: the artifacts have not been created on github yet. Submit them again.
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: Github link is not working. Commit and push it again.
