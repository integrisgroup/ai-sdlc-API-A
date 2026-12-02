# Requirements: Guest dinner reservation API for the ship restaurant

## Problem and outcome
Guests on the ship have no API they can use to ask for a dinner reservation. The only API in this project today is the task inbox (`/tasks`, `/healthz`, contract `openapi/openapi.yaml` 1.0.0), which has nothing to do with dining. The desired outcome is that a guest, using the guest app on their phone, can request a dinner reservation at the ship's main dining room through a new API. The request is checked against the dining rules below. If a table is free, the reservation is confirmed and recorded straight away. Either way, the guest gets a response they can act on. This release covers only that one API for requesting a reservation.

## Business rules
- BR-1 Reservations can be requested only for the ship's main dining room. The ship has several restaurants, but the others are not part of this API.
- BR-2 Guests submit requests through the guest app on their phone.
- BR-3 Dinner hours are 5 to 10, read as 17:00 to 22:00 (see A3 under Open questions). A requested dinner time must fall within dinner hours.
- BR-4 A guest can book only during their cruise, read as "the dinner date must be one of the guest's cruise dates" (see A4).
- BR-5 There is no limit on how far in advance a guest can book, within BR-4.
- BR-6 The largest party size is 6.
- BR-7 A guest may hold only one dinner reservation per night.
- BR-8 There is no fee to reserve.
- BR-9 A request is confirmed straight away if a table is free. No restaurant staff approval step is involved, and no request is left "pending".

## Functional requirements
- REQ-1 A guest can submit a dinner reservation request for the main dining room from the guest app, giving the dinner date, the dinner time and the party size. The response is always either "confirmed" or "declined", never "pending".
- REQ-2 When a table is free in the main dining room for the party size at the requested date and time, and the request follows all the business rules, the reservation is confirmed immediately. The response shows that it is confirmed, with the date, time, party size and a reservation reference.
- REQ-3 A confirmed reservation is recorded. It then counts toward the guest's one-reservation-per-night limit (BR-7) and toward table availability for later requests.
- REQ-4 A request for a time outside dinner hours (BR-3) is declined, and the response tells the guest the reason is that the time is outside dinner hours.
- REQ-5 A request for a date that is not one of the guest's cruise dates (BR-4) is declined, and the response tells the guest the reason is that the date is not during their cruise.
- REQ-6 A request for a party larger than 6 (BR-6), or smaller than 1 (see A6), is declined, and the response tells the guest the reason is that the party size is not allowed.
- REQ-7 A request from a guest who already holds a dinner reservation for that night (BR-7) is declined, and the response tells the guest the reason is that they already have a dinner reservation that night.
- REQ-8 When no table is free for the party size at the requested date and time, the request is declined, and the response tells the guest the reason is that no table is available at that time (see A2).
- REQ-9 A request that is missing the date, the time or the party size is declined, and the response tells the guest which detail is missing (see A5).
- REQ-10 A declined request creates no reservation.

The exact wording of each reason shown to the guest is left to design.

## Non-functional needs
None stated. The owner has not given any needs for response time, availability or guest data yet (see A12).

## Business acceptance criteria
- AC-1.1 Given a guest on the cruise using the guest app When they submit a request for the main dining room with a date during their cruise, a time of 19:00 and a party size of 4 Then the response's status is either "confirmed" or "declined", and never "pending".
- AC-2.1 Given a table for 4 is free in the main dining room at 19:00 on a date during the guest's cruise and the guest has no dinner reservation that night When the guest requests 19:00 for 4 on that date Then the response shows "confirmed" with that date, 19:00, party size 4 and a reservation reference.
- AC-3.1 Given guest G's request for 19:00 on 12 March has just been confirmed When guest G requests 20:00 on 12 March, with a table free at 20:00 Then the request is declined because they already have a dinner reservation that night.
- AC-3.2 Given the main dining room had exactly one free table for 4 at 19:00 on 12 March and guest G's request took it When guest H requests a table for 4 at 19:00 on 12 March Then guest H's request is declined because no table is available at that time.
- AC-4.1 Given a guest on the cruise When they request a dinner time of 16:30 Then the request is declined with the reason that the time is outside dinner hours.
- AC-4.2 Given a guest on the cruise When they request a dinner time of 22:30 Then the request is declined with the reason that the time is outside dinner hours.
- AC-4.3 Given a guest on the cruise with a free table and no reservation that night When they request a dinner time of 17:00 Then the request is confirmed.
- AC-5.1 Given a guest whose cruise dates are 10 to 17 March When they request dinner on 18 March Then the request is declined with the reason that the date is not during their cruise.
- AC-5.2 Given a guest whose cruise dates are 10 to 17 March When they request dinner on 9 March Then the request is declined with the reason that the date is not during their cruise.
- AC-5.3 Given a guest whose cruise dates are 10 to 17 March, with a table free on 17 March at 19:00 and no reservation that night When on 10 March they request dinner on 17 March at 19:00 Then the request is confirmed (no advance limit).
- AC-6.1 Given a guest on the cruise When they request a table for a party of 7 Then the request is declined with the reason that the party size is not allowed.
- AC-6.2 Given a guest on the cruise with a free table for 6 and no reservation that night When they request a table for a party of 6 Then the request is confirmed.
- AC-6.3 Given a guest on the cruise When they request a table for a party of 0 Then the request is declined with the reason that the party size is not allowed.
- AC-7.1 Given a guest holds a confirmed dinner reservation on 12 March When they request another dinner reservation on 12 March at a different time Then the request is declined with the reason that they already have a dinner reservation that night.
- AC-7.2 Given a guest holds a confirmed dinner reservation on 12 March, with a table free on 13 March and no reservation that night When they request dinner on 13 March Then the request is confirmed.
- AC-8.1 Given no table for 4 is free at 19:00 on 12 March When a guest with no reservation on 12 March requests a table for 4 at 19:00 on 12 March, within their cruise Then the request is declined with the reason that no table is available at that time.
- AC-9.1 Given a guest on the cruise When they submit a request with no party size Then the request is declined and the reason names the party size as missing.
- AC-9.2 Given a guest on the cruise When they submit a request with no date Then the request is declined and the reason names the date as missing.
- AC-9.3 Given a guest on the cruise When they submit a request with no time Then the request is declined and the reason names the time as missing.
- AC-10.1 Given a guest's request for a party of 7 at 19:00 on 12 March was declined When the same guest then requests a party of 4 at 19:00 on 12 March, with a table free Then the request is confirmed, because the declined request created no reservation.

## Out of scope
- Viewing, changing or cancelling a reservation. The owner said "just this single API".
- Reservations at any restaurant other than the main dining room.
- A restaurant staff approval step, and any staff-facing tools.
- Waitlists and offering other times when no table is free (see A2).
- Fees and payment (BR-8: there is no fee).
- Channels other than the guest app on the guest's phone.
- Changes to the existing task inbox endpoints (`/tasks`, `/healthz`).

## Open questions
- A1 How does the API know which guest is asking, and what their cruise dates are? Assumption: the guest app passes on the identity of the signed-in guest, and that guest's cruise dates can be looked up from it. (non-blocking) — owner: product_owner confirms; solution_architect settles where the guest identity and cruise dates come from.
- A2 Q3's answer (immediate confirmation) did not say what happens when no table is free. Assumption: the request is declined with a reason, with no waitlist and no other times offered (REQ-8). This follows the owner's "just this single API". (non-blocking) — owner: product_owner confirms.
- A3 "Dinner hours are 5-10" is read as 5 pm to 10 pm (17:00 to 22:00), ship's local time; AC-4.1 and AC-4.3 depend on this pm reading. Whether 22:00 itself, or an earlier last-seating time, can be booked is not confirmed, so there is no AC for the 22:00 boundary yet. (non-blocking) — owner: product_owner confirms.
- A4 "Book only during their cruise" is read as "the dinner date must be one of the guest's cruise dates". It could also mean a guest may make a booking only while on board, which would rule out booking before boarding. That case is not covered by any AC. (non-blocking) — owner: product_owner confirms.
- A5 The answer to Q2 did not list the request details. Assumption: date, time and party size are required and nothing else is collected. Dietary needs, accessibility needs, occasion and notes are not collected in this release. (non-blocking) — owner: product_owner confirms.
- A6 The smallest party size is assumed to be 1 (REQ-6, AC-6.3). (non-blocking) — owner: product_owner confirms.
- A7 "One dinner reservation per guest per night" is assumed to apply to the guest who makes the request. Whether the other people in that guest's party are also counted is not decided. (non-blocking) — owner: product_owner confirms.
- A8 Can a guest request a time on the current day that has already passed? No requirement covers this yet. (non-blocking) — owner: product_owner.
- A9 Can a guest book only fixed seatings or time slots (for example every 15 or 30 minutes), or any time within dinner hours? (non-blocking) — owner: product_owner.
- A10 Table availability (REQ-2, REQ-8) depends on facts not yet known: how many tables the main dining room has and their sizes, how long a reservation holds a table, and whether an existing ship system already holds tables or reservations that this API must use. (non-blocking) — owner: solution_architect, with product_owner for capacity figures.
- A11 How will the owner measure success? (non-blocking) — owner: product_owner.
- A12 Does the owner have non-functional needs, such as how fast a guest must get an answer, required availability, or guest data that must never be shown or kept? (non-blocking) — owner: product_owner.

## Technical clarifications for design
No answers from the solution architect or tech lead yet. Points for design, not requirements:
- The existing API in `src/server.js` has no caller authentication. Its CORS allows GET and OPTIONS only, and `src/tasks.js` keeps data in memory, so it is lost on restart. The current code supports neither recording reservations (REQ-3) nor identifying the guest (A1).
- Whether the reservation API is added to this repository and contract (`openapi/openapi.yaml` 1.0.0) or built as a separate service is still to be settled with the architect (see intent, Classification).

## Grill log
| # | Question | Asked of | Answer | Answered by |
|---|---|---|---|---|
| 1 | Q1: Who sends reservation requests (guest app, kiosk or cabin TV, website, crew on a guest's behalf), and how is the guest identified? | product_owner | Guest app on their phone. (How the guest is identified was not answered; see A1.) | Josh Clements |
| 2 | Q2: One restaurant or several, and what details must or may a request carry? | product_owner | Several restaurants; this is for the main dining room. (Request details were not answered; see A5.) | Josh Clements |
| 3 | Q3: (a) Confirmed straight away if a table is free, or (b) pending until staff accept? And what happens if no table is free? | product_owner | (a). (The no-table case was not answered; see A2.) | Josh Clements |
| 4 | Q4: Booking rules: dinner hours, booking window, maximum party size, reservations per night, fees? | product_owner | Dinner hours are 5-10. Book only during their cruise. No advance time limit. Max party size is 6. Only 1 dinner reservation per guest per night. No fee. | Josh Clements |
| 5 | Q5: Should guests also view, change or cancel reservations in this release? | product_owner | The rest is out of scope; just this single API. | Josh Clements |
