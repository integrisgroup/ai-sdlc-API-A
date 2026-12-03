# Context pack for the design stage of INT-20261203-909a

Built from the approved artifacts by the supervisor. Ids are stable; cite them, never renumber them.

## intent
- INT-20261203-909a: Intent: Dinner reservation API for the cruise ship restaurant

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

## acceptance
- AC-1.1: Given a guest using the mobile app When they create a reservation for 4 guests at 19:00 on a given date Then t (accepts REQ-1)
- AC-1.2: Given a guest has created one reservation When they create a second reservation Then the second reservation's  (accepts REQ-1)
- AC-2.1: Given a guest creating a reservation When the party size is 6 Then the reservation is booked. (accepts REQ-2)
- AC-2.2: Given a guest creating a reservation When the party size is 7 Then the API refuses it with an answer that name (accepts REQ-2)
- AC-2.3: Given a booked reservation for 4 guests When the guest changes the party size to 7 Then the API refuses the ch (accepts REQ-2)
- AC-3.1: Given a guest creating a reservation When the party size is 1 Then the reservation is booked. (accepts REQ-3)
- AC-3.2: Given a guest creating a reservation When the party size is 0 Then the API refuses it with an answer that name (accepts REQ-3)
- AC-4.1: Given a guest creating a reservation When the time is 17:00 on a given date Then the reservation is booked. (accepts REQ-4)
- AC-4.2: Given a guest creating a reservation When the time is 16:30 on a given date Then the API refuses it with an an (accepts REQ-4)
- AC-4.3: Given a guest creating a reservation When the time is 22:30 on a given date Then the API refuses it with an an (accepts REQ-4)
- AC-4.4: Given a booked reservation at 19:00 When the guest changes the time to 23:00 on the same date Then the API ref (accepts REQ-4)
- AC-5.1: Given a guest creating a reservation When the party size is missing Then the API refuses it with an answer tha (accepts REQ-5)
- AC-5.2: Given a guest creating a reservation When the reservation time is missing Then the API refuses it with an answ (accepts REQ-5)
- AC-6.1: Given a guest made a reservation for 2 guests at 18:00 on a given date When they retrieve it by its identifier (accepts REQ-6)
- AC-7.1: Given a booked reservation for 2 guests at 18:00 When the guest changes it to 5 guests at 20:00 on the same da (accepts REQ-7)
- AC-7.2: Given a booked reservation for 2 guests at 18:00 When the guest changes only the party size to 3 Then retrievi (accepts REQ-7)
- AC-7.3: Given a booked reservation for 2 guests at 18:00 When the guest changes only the time to 20:30 on the same dat (accepts REQ-7)
- AC-8.1: Given a booked reservation When the guest cancels it Then the API confirms the cancellation, and retrieving it (accepts REQ-8)
- AC-9.1: Given no reservation exists with a given identifier When a guest retrieves it Then the API answers "not found" (accepts REQ-9)
- AC-9.2: Given no reservation exists with a given identifier When a guest tries to change it Then the API answers "not  (accepts REQ-9)
- AC-9.3: Given a reservation the guest has already cancelled When they try to cancel it again Then the API answers "not (accepts REQ-9)
- AC-10.1: Given two different guests, A and B, each identified to the API in the way the design decides (OQ-10), and A h (accepts REQ-10)
- AC-10.2: Given two different guests, A and B, each identified to the API in the way the design decides (OQ-10), and A h (accepts REQ-10)

## business rule
- BR-1: The largest party for one reservation is 6 people. (Owner, grill #4)
- BR-2: The dining room is open "5-10" (the owner's words). A reservation time must fall within opening hours. This do
- BR-3: A reservation is booked at once when it is made. The restaurant has no confirm or decline step. (Owner, grill 
- BR-4: A reservation holds the number of guests (party size) and the time of the reservation. (Owner, grill #3.) That
- BR-5: BR-1 and BR-2 apply when a reservation is changed as well as when it is created. This is an assumption the own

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
- earlier on this project, INT-20261202-0f79 G3-QE was withdrawd by Turan Ates: canceled
- earlier on this project, INT-20261130-c1d2 G2 was withdrawd by Tarcisio Tangerina Gambin: not required anymore
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: the artifacts have not been created on github yet. Submit them again.
- earlier on this project, INT-20261130-c1d2 G0 was rejectd by Tarcisio Tangerina Gambin: Github link is not working. Commit and push it again.
