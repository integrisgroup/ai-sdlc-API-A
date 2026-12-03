# Requirements: Dinner reservation API for the cruise ship restaurant

## Problem and outcome
A guest on the cruise ship has no API-based way to request a dinner reservation at the ship's restaurant (INT-20261203-909a). The product owner wants a new API, used by guests through a mobile app, through which a guest can create, view, change and cancel a dinner reservation. A reservation is booked at once and holds the number of guests and the time of the reservation. It worked when a reservation can be created, retrieved, updated and deleted end to end through the API, and reservations that break the party-size or opening-hours rules are refused.

## Business rules
- BR-1 The largest party for one reservation is 6 people. (Owner, grill #4)
- BR-2 The dining room is open "5-10" (the owner's words). A reservation time must fall within opening hours. This document reads "5-10" as 17:00 to 22:00, an assumption the owner confirms under OQ-2. (Owner, grill #4)
- BR-3 A reservation is booked at once when it is made. The restaurant has no confirm or decline step. (Owner, grill #2)
- BR-4 A reservation holds the number of guests (party size) and the time of the reservation. (Owner, grill #3.) That the time means a date plus a time of day, and that both items are required, are assumptions under OQ-4.
- BR-5 BR-1 and BR-2 apply when a reservation is changed as well as when it is created. This is an assumption the owner confirms under OQ-5.

## Functional requirements
- REQ-1 A guest can create a dinner reservation through the API by giving the party size and the reservation time (date and time of day). The reservation is booked at once (BR-3). The API returns it with an identifier, different from that of every other reservation, which the guest uses for every later operation on it.
- REQ-2 The API refuses to create or change a reservation whose party size is more than 6 (BR-1, BR-5). The refusal names the party-size rule, and nothing is saved or changed.
- REQ-3 The API refuses to create or change a reservation whose party size is less than 1. The refusal names the party-size rule, and nothing is saved or changed. (Assumption OQ-3.)
- REQ-4 The API refuses to create or change a reservation whose time is outside the dining room's opening hours (BR-2, BR-5). The refusal names the opening-hours rule, and nothing is saved or changed.
- REQ-5 The API refuses to create a reservation when the party size or the reservation time is missing. The refusal names the missing item, and nothing is saved. (BR-4; assumption OQ-4.)
- REQ-6 A guest can retrieve a reservation they made by its identifier and see its party size and reservation time.
- REQ-7 A guest can change the party size, the reservation time, or both on a reservation they made. An item the guest does not change keeps its value, the reservation keeps its identifier, and the change is subject to REQ-2, REQ-3 and REQ-4.
- REQ-8 A guest can cancel (delete) a reservation they made. After that, the reservation can no longer be retrieved, changed or cancelled. (Assumption OQ-6.)
- REQ-9 When a guest retrieves, changes or cancels a reservation that does not exist or has been cancelled, the API answers that the reservation was not found.
- REQ-10 A guest can retrieve, change or cancel only reservations they made themselves. Another guest's reservation is neither shown nor changed. (Assumption OQ-1.)

## Non-functional needs
None stated. The owner has not been asked yet; see OQ-9.

## Business acceptance criteria
- AC-1.1 Given a guest using the mobile app When they create a reservation for 4 guests at 19:00 on a given date Then the reservation is booked, and the API returns it with an identifier, party size 4, and that date and 19:00.
- AC-1.2 Given a guest has created one reservation When they create a second reservation Then the second reservation's identifier is different from the first.
- AC-2.1 Given a guest creating a reservation When the party size is 6 Then the reservation is booked.
- AC-2.2 Given a guest creating a reservation When the party size is 7 Then the API refuses it with an answer that names the party-size rule, and no reservation is saved.
- AC-2.3 Given a booked reservation for 4 guests When the guest changes the party size to 7 Then the API refuses the change, and the reservation still shows 4 guests.
- AC-3.1 Given a guest creating a reservation When the party size is 1 Then the reservation is booked.
- AC-3.2 Given a guest creating a reservation When the party size is 0 Then the API refuses it with an answer that names the party-size rule, and no reservation is saved.
- AC-4.1 Given a guest creating a reservation When the time is 17:00 on a given date Then the reservation is booked.
- AC-4.2 Given a guest creating a reservation When the time is 16:30 on a given date Then the API refuses it with an answer that names the opening-hours rule, and no reservation is saved.
- AC-4.3 Given a guest creating a reservation When the time is 22:30 on a given date Then the API refuses it with an answer that names the opening-hours rule, and no reservation is saved.
- AC-4.4 Given a booked reservation at 19:00 When the guest changes the time to 23:00 on the same date Then the API refuses the change, and the reservation still shows 19:00.
- AC-5.1 Given a guest creating a reservation When the party size is missing Then the API refuses it with an answer that names the party size as missing, and no reservation is saved.
- AC-5.2 Given a guest creating a reservation When the reservation time is missing Then the API refuses it with an answer that names the time as missing, and no reservation is saved.
- AC-6.1 Given a guest made a reservation for 2 guests at 18:00 on a given date When they retrieve it by its identifier Then they see party size 2, that date and 18:00.
- AC-7.1 Given a booked reservation for 2 guests at 18:00 When the guest changes it to 5 guests at 20:00 on the same date Then the change is saved, and retrieving it by the same identifier shows 5 guests at 20:00.
- AC-7.2 Given a booked reservation for 2 guests at 18:00 When the guest changes only the party size to 3 Then retrieving it shows 3 guests at 18:00.
- AC-7.3 Given a booked reservation for 2 guests at 18:00 When the guest changes only the time to 20:30 on the same date Then retrieving it shows 2 guests at 20:30.
- AC-8.1 Given a booked reservation When the guest cancels it Then the API confirms the cancellation, and retrieving it afterwards answers "not found".
- AC-9.1 Given no reservation exists with a given identifier When a guest retrieves it Then the API answers "not found".
- AC-9.2 Given no reservation exists with a given identifier When a guest tries to change it Then the API answers "not found", and nothing is saved.
- AC-9.3 Given a reservation the guest has already cancelled When they try to cancel it again Then the API answers "not found".
- AC-10.1 Given two different guests, A and B, each identified to the API in the way the design decides (OQ-10), and A has made a reservation When B tries to retrieve A's reservation by its identifier Then the API refuses, and B is not shown A's party size or time.
- AC-10.2 Given two different guests, A and B, each identified to the API in the way the design decides (OQ-10), and A has made a reservation When B tries to change or cancel A's reservation Then the API refuses, and A's reservation still exists with its party size and time unchanged.

## Out of scope
- Restaurant staff or other systems using the API. The owner named only guests on a mobile app (grill #1).
- A confirm or decline step by the restaurant, and request statuses such as pending, confirmed or declined. Reservations are booked at once (grill #2).
- Reservation details beyond party size and time, such as dietary needs, allergies, special requests, seating preference or the names of party members. The owner named only party size and time (grill #3).
- Building the guest mobile app itself. This work covers the API the app calls.

## Open questions
- OQ-1 Assumption: a reservation belongs to the guest who made it, and only that guest can see, change or cancel it (REQ-10, AC-10.1, AC-10.2). (non-blocking) — owner: product_owner (Josh Clements) confirms
- OQ-2 Assumption: "open 5-10" means 17:00 to 22:00, so a reservation may start at 17:00 or later and must start before 22:00. Is there a last seating time earlier than 22:00, and is 22:00 itself allowed? Must reservations be on set times (for example on the hour or every 15 minutes)? The ACs avoid the 22:00 boundary until this is answered. (non-blocking) — owner: product_owner (Josh Clements)
- OQ-3 Assumption: a party has at least 1 person, so a party size of 0 or less is refused (REQ-3, AC-3.2). (non-blocking) — owner: product_owner (Josh Clements) confirms
- OQ-4 Assumption: "time of reservation" means a date plus a time of day, and both party size and time are required when creating a reservation (BR-4, REQ-5). (non-blocking) — owner: product_owner (Josh Clements) confirms
- OQ-5 Assumption: the party-size and opening-hours rules also apply when a reservation is changed (BR-5, AC-2.3, AC-4.4). (non-blocking) — owner: product_owner (Josh Clements) confirms
- OQ-6 Assumption: cancelling (delete) removes the reservation from the guest's view, so it then answers "not found" (REQ-8, AC-8.1, AC-9.3). Whether the restaurant keeps a record of cancelled reservations is not decided. (non-blocking) — owner: product_owner (Josh Clements) confirms
- OQ-7 Assumption: no other booking rules apply in this increment, such as total dining-room capacity, a limit per guest or cabin, a cut-off before dinner for changes or cancellations, refusing a time already passed, or limiting dates to the guest's voyage. The owner named only BR-1 and BR-2. (non-blocking) — owner: product_owner (Josh Clements) confirms
- OQ-8 Should a guest also be able to list all their own reservations, rather than only retrieve one by its identifier? No requirement is written for this until the owner answers. (non-blocking) — owner: product_owner (Josh Clements)
- OQ-9 Non-functional needs have not been gathered, for example guest details that must never be shown, how long reservations are kept, how quickly the app should get an answer, and availability during the voyage. (non-blocking) — owner: product_owner (Josh Clements)
- OQ-10 Is "brand new API" a separate service or repository, or new endpoints in the existing accel-api (`src/server.js`, `openapi/openapi.yaml` "Accel Tasks API" v1.0.0)? How is the guest identified to the API (for example cabin or booking number, or an existing guest identity system)? In which time zone are reservation times given? Grill #5 went to the product owner, who said they are not the architect. REQ-10 sets the business behaviour: a guest acts only on their own reservations, and another guest is refused. How a guest is identified, which AC-10.1 and AC-10.2 depend on, is the design's choice. It must be settled at design (G2); it does not hold G1 because the behaviour is defined here and only the mechanism waits. (non-blocking) — owner: solution_architect

## Technical clarifications for design
- None received yet. Grill #5 was answered by Josh Clements with "I'm not the architect" and stays open as OQ-10 for the solution architect.
- Repository context, not an architect's answer: the attached repository today holds only the task inbox API. That is `src/server.js` (Node `http`; routes `/healthz`, `GET /tasks`, `POST /tasks`), `src/tasks.js` (in-memory store) and `openapi/openapi.yaml` v1.0.0. It has nothing about guests, cabins or reservations.

## Grill log
| # | Question | Asked of | Answer | Answered by |
|---|---|---|---|---|
| 1 | Who uses this API, and who may do what (guest only, or staff as well)? Can a guest see only their own requests? | product_owner | "guests on a mobile app" (ownership not answered; see OQ-1) | Josh Clements |
| 2 | Is a reservation booked at once, or confirmed or declined by the restaurant? Does delete cancel and keep a record, or remove completely? | product_owner | "booked at once" (delete not answered; see OQ-6) | Josh Clements |
| 3 | What must a reservation request hold? One restaurant or several? Should it record the ship or voyage? | product_owner | "number of guests & time of reservation" (restaurants and voyage not answered; the owner's "dining room" in #4 is read as one) | Josh Clements |
| 4 | What booking rules apply (party size, allowed times, voyage dates, per-guest limits, capacity, cut-off)? | product_owner | "largest party is 6 people. dining room open 5-10" | Josh Clements |
| 5 | Separate service or new endpoints in the existing accel-api? Is there an existing guest identity system? | solution_architect | "I'm not the architect" (still open; see OQ-10) | Josh Clements |
