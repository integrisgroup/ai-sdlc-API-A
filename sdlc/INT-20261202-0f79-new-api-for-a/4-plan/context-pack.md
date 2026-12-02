# Context pack for the plan stage of INT-20261202-0f79

Built from the approved artifacts by the supervisor. Ids are stable; cite them, never renumber them.

## requirement
- REQ-1: A guest can submit a dinner reservation request for the main dining room from the guest app, giving the dinner
- REQ-2: When a table is free in the main dining room for the party size at the requested date and time, and the reques
- REQ-3: A confirmed reservation is recorded. It then counts toward the guest's one-reservation-per-night limit (BR-7) 
- REQ-4: A request for a time outside dinner hours (BR-3) is declined, and the response tells the guest the reason is t
- REQ-5: A request for a date that is not one of the guest's cruise dates (BR-4) is declined, and the response tells th
- REQ-6: A request for a party larger than 6 (BR-6), or smaller than 1 (see A6), is declined, and the response tells th
- REQ-7: A request from a guest who already holds a dinner reservation for that night (BR-7) is declined, and the respo
- REQ-8: When no table is free for the party size at the requested date and time, the request is declined, and the resp
- REQ-9: A request that is missing the date, the time or the party size is declined, and the response tells the guest w
- REQ-10: A declined request creates no reservation.

## business rule
- BR-1: Reservations can be requested only for the ship's main dining room. The ship has several restaurants, but the 
- BR-2: Guests submit requests through the guest app on their phone.
- BR-3: Dinner hours are 5 to 10, read as 17:00 to 22:00 (see A3 under Open questions). A requested dinner time must f
- BR-4: A guest can book only during their cruise, read as "the dinner date must be one of the guest's cruise dates" (
- BR-5: There is no limit on how far in advance a guest can book, within BR-4.
- BR-6: The largest party size is 6.
- BR-7: A guest may hold only one dinner reservation per night.
- BR-8: There is no fee to reserve.
- BR-9: A request is confirmed straight away if a table is free. No restaurant staff approval step is involved, and no

## design item
- TDD-1: (serves REQ-1, REQ-2, REQ-10) New operation `POST /dining/reservations` in the existing service, routed from ` (serves REQ-1, serves REQ-10, serves REQ-2)
- TDD-2: (serves REQ-4, REQ-6, REQ-9) Pure rule functions in a new `src/reservation-rules.js`, evaluated in this fixed  (serves REQ-4, serves REQ-5, serves REQ-6, serves REQ-9)
- TDD-3: (serves REQ-5) Cruise-dates lookup behind a port `getCruiseDates(guestId) → { firstDate, lastDate }` in a new  (serves REQ-5)
- TDD-4: (serves REQ-7, REQ-3) One-reservation-per-night check: decline with `already_reserved_that_night` when the sto (serves REQ-3, serves REQ-7)
- TDD-5: (serves REQ-2, REQ-8) Table availability against the main dining room inventory set by the architect (D-Q3): (serves REQ-2, serves REQ-8)
- TDD-6: (serves REQ-3, REQ-10, REQ-2) Reservation store port in a new `src/reservation-store.js`: (serves REQ-10, serves REQ-2, serves REQ-3)
- TDD-7: (serves REQ-1, REQ-5, REQ-7; supplies the guest identity of requirements A1 that the cruise-dates and one-per- (serves REQ-1, serves REQ-5, serves REQ-7)
- TDD-8: (serves REQ-1, REQ-2, REQ-4, REQ-5, REQ-6, REQ-7, REQ-8, REQ-9) Contract changes to `openapi/openapi.yaml`: (serves REQ-1, serves REQ-2, serves REQ-4, serves REQ-5, serves REQ-6, serves REQ-7, serves REQ-8, serves REQ-9)
- TDD-9: (serves NFR-3) OpenTelemetry:
- TDD-10: (serves NFR-4, NFR-8) Deployment of the existing image (`publish-image.yml`, triggered on `main`, → ACR `aicp-
- TDD-11: (serves REQ-1, REQ-9) Request handling for the new route: (serves REQ-1, serves REQ-9)
- TDD-12: (serves REQ-3, REQ-5, REQ-2, REQ-8, REQ-7) SQLite schema, migrations and development seed. A new `src/db.js` o (serves REQ-2, serves REQ-3, serves REQ-5, serves REQ-7, serves REQ-8)

## nfr
- NFR-1: (security, satisfied by TDD-7, TDD-11, source NI-1 / nfr-input.md) `POST /dining/reservations` rejects any req (satisfied_by TDD-11, satisfied_by TDD-7)
- NFR-2: (stack, satisfied by TDD-1 to TDD-12, source GR-1 / guardrails.md) All new code is JavaScript on Node.js; SQLi (satisfied_by TDD-1, satisfied_by TDD-12)
- NFR-3: (observability, satisfied by TDD-9) (model-proposed) Every reservation request emits an OpenTelemetry server s (satisfied_by TDD-9)
- NFR-4: (deployment, satisfied by TDD-10) (model-proposed) Production deploys blue-green: one traffic switch after the (satisfied_by TDD-10)
- NFR-5: (security, satisfied by TDD-7, TDD-12, TDD-6) (model-proposed) A guest can only book as themselves: `guestId`  (satisfied_by TDD-12, satisfied_by TDD-6, satisfied_by TDD-7)
- NFR-6: (data handling, satisfied by TDD-6, TDD-9, TDD-12) (model-proposed) A reservation record holds only `reference (satisfied_by TDD-12, satisfied_by TDD-6, satisfied_by TDD-9)
- NFR-7: (performance, satisfied by TDD-6, TDD-11, TDD-12) (model-proposed) Server-side p95 under 500 ms for `POST /din (satisfied_by TDD-11, satisfied_by TDD-12, satisfied_by TDD-6)
- NFR-8: (data handling, satisfied by TDD-6, TDD-10, TDD-12) (model-proposed) Confirmed reservations survive a process  (satisfied_by TDD-10, satisfied_by TDD-12, satisfied_by TDD-6)

## decision record
- ADR-001: adr/ADR-001-reservations-in-existing-service.md, Proposed): add the reservation API to the existing `accel-api (shapes TDD-1, shapes TDD-10)
- ADR-002: adr/ADR-002-per-guest-api-keys.md, Proposed): authenticate with one API key per guest, stored hashed, and take (shapes TDD-10, shapes TDD-7)

## Episodic memory (what people said and decided)
- requirements Q Q1 asked "Who will send reservation requests to this API: a guest app on their phone, a cabin TV or " → Josh Clements: guest app on their phone
- requirements Q Q2 asked "Is there one restaurant on the ship or several, such as a main dining room plus specialty " → Josh Clements: several. This is for the main dining room
- requirements Q Q3 asked "When a guest sends a request, what answer should they get back? (a) The table is confirmed" → Josh Clements: a
- requirements Q Q4 asked "What booking rules apply? For example: which dinner hours or seatings can be booked; how f" → Josh Clements: dinner hours are 5-10. book only during their cruise. no advance time limit. max party size is 6. only 1 dinner reservat
- requirements Q Q5 asked "You only asked for guests to request a reservation. In this first release, should guests a" → Josh Clements: rest is out of scope -- just this single API
- design Q D-Q1 asked "Which identity provider and token does the guest app present? Please give the issuer, the " → Tarcisio Tangerina Gambin: adopt an API key strategy. For development, use mocked data stored on sqlite.
- design Q D-Q2 asked "Which system of record supplies a guest's cruise dates (first and last date) from their gu" → Tarcisio Tangerina Gambin: don't have the API contracts yet. For now, we will work with recommended mocked data in development using sqlite.
- design Q D-Q3 asked "How many tables of each size (seats) does the main dining room have for guest-app bookings" → Tarcisio Tangerina Gambin: 50 tables for 4, and 20 tables for 8. Must hold for 60 minutes.
- design Q D-Q4 asked "Which durable data store is approved for reservation records? guardrails.md names only Nod" → Tarcisio Tangerina Gambin: use sqlite for development.
- design Q D-Q5 asked "Can an 'npm ci' step, with a committed package-lock.json, be added before 'npm test' in .g" → Tarcisio Tangerina Gambin: yes
- G0 approve by Josh Clements on v1
- G1 approve by Josh Clements on v1
- G2 approve by Tarcisio Tangerina Gambin on v1
- earlier on this project, INT-20261130-c1d2 G2 was withdrawd by Tarcisio Tangerina Gambin: not required anymore
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: the artifacts have not been created on github yet. Submit them again.
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: Github link is not working. Commit and push it again.
