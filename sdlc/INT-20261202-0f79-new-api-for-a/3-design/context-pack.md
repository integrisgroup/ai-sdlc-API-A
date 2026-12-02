# Context pack for the design stage of INT-20261202-0f79

Built from the approved artifacts by the supervisor. Ids are stable; cite them, never renumber them.

## intent
- INT-20261202-0f79: Intent: Guest dinner reservation API for the ship restaurant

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

## acceptance
- AC-1.1: Given a guest on the cruise using the guest app When they submit a request for the main dining room with a dat (accepts REQ-1)
- AC-2.1: Given a table for 4 is free in the main dining room at 19:00 on a date during the guest's cruise and the guest (accepts REQ-2)
- AC-3.1: Given guest G's request for 19:00 on 12 March has just been confirmed When guest G requests 20:00 on 12 March, (accepts REQ-3)
- AC-3.2: Given the main dining room had exactly one free table for 4 at 19:00 on 12 March and guest G's request took it (accepts REQ-3)
- AC-4.1: Given a guest on the cruise When they request a dinner time of 16:30 Then the request is declined with the rea (accepts REQ-4)
- AC-4.2: Given a guest on the cruise When they request a dinner time of 22:30 Then the request is declined with the rea (accepts REQ-4)
- AC-4.3: Given a guest on the cruise with a free table and no reservation that night When they request a dinner time of (accepts REQ-4)
- AC-5.1: Given a guest whose cruise dates are 10 to 17 March When they request dinner on 18 March Then the request is d (accepts REQ-5)
- AC-5.2: Given a guest whose cruise dates are 10 to 17 March When they request dinner on 9 March Then the request is de (accepts REQ-5)
- AC-5.3: Given a guest whose cruise dates are 10 to 17 March, with a table free on 17 March at 19:00 and no reservation (accepts REQ-5)
- AC-6.1: Given a guest on the cruise When they request a table for a party of 7 Then the request is declined with the r (accepts REQ-6)
- AC-6.2: Given a guest on the cruise with a free table for 6 and no reservation that night When they request a table fo (accepts REQ-6)
- AC-6.3: Given a guest on the cruise When they request a table for a party of 0 Then the request is declined with the r (accepts REQ-6)
- AC-7.1: Given a guest holds a confirmed dinner reservation on 12 March When they request another dinner reservation on (accepts REQ-7)
- AC-7.2: Given a guest holds a confirmed dinner reservation on 12 March, with a table free on 13 March and no reservati (accepts REQ-7)
- AC-8.1: Given no table for 4 is free at 19:00 on 12 March When a guest with no reservation on 12 March requests a tabl (accepts REQ-8)
- AC-9.1: Given a guest on the cruise When they submit a request with no party size Then the request is declined and the (accepts REQ-9)
- AC-9.2: Given a guest on the cruise When they submit a request with no date Then the request is declined and the reaso (accepts REQ-9)
- AC-9.3: Given a guest on the cruise When they submit a request with no time Then the request is declined and the reaso (accepts REQ-9)
- AC-10.1: Given a guest's request for a party of 7 at 19:00 on 12 March was declined When the same guest then requests a (accepts REQ-10)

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
- earlier on this project, INT-20261130-c1d2 G2 was withdrawd by Tarcisio Tangerina Gambin: not required anymore
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: the artifacts have not been created on github yet. Submit them again.
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: Github link is not working. Commit and push it again.
