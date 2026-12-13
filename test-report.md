# Test report

Generated on 2026-12-12 06:30 UTC with `npm run test:coverage` (backend) and `npm test` (frontend).

## Backend (Jest + Supertest, real SQLite file per test)

```
PASS tests/cancel.test.ts
  Cancelling bookings & viewing my bookings
    POST /api/bookings/:id/cancel
      ✓ cancels the owner's booking and returns the tickets to the event (101 ms)
      ✓ forbids cancelling someone else's booking and changes nothing (52 ms)
      ✓ even an admin cannot cancel another user's booking (46 ms)
      ✓ cannot cancel the same booking twice and only restores seats once (33 ms)
      ✓ cannot cancel once the event has started (24 ms)
      ✓ 404s for an unknown booking, 400s for a bad id and 401s without a token (28 ms)
      ✓ lets freed seats be booked by someone else (36 ms)
      ✓ allows deleting an event once its bookings are cancelled (27 ms)
    GET /api/bookings/me
      ✓ returns only the caller's bookings, newest first, with event details (40 ms)
      ✓ flags cancelled and already-started bookings as not cancellable (31 ms)
      ✓ returns an empty list for a user with no bookings and requires auth (22 ms)

PASS tests/booking.test.ts
  Booking tickets
    POST /api/events/:id/book
      ✓ books tickets, stores the booking and reduces seats (123 ms)
      ✓ stores the user, event, tickets, total, time and status in the database (21 ms)
      ✓ keeps the price paid at booking time even if the event price changes later (24 ms)
      ✓ allows booking every remaining seat, then reports the event as sold out (24 ms)
      ✓ rejects more tickets than seats available and leaves seats unchanged (17 ms)
      ✓ rejects tickets that are zero with 400 and leaves seats unchanged (15 ms)
      ✓ rejects tickets that are negative with 400 and leaves seats unchanged (15 ms)
      ✓ rejects tickets that are fractional with 400 and leaves seats unchanged (21 ms)
      ✓ rejects tickets that are a string with 400 and leaves seats unchanged (22 ms)
      ✓ rejects tickets that are missing with 400 and leaves seats unchanged (15 ms)
      ✓ rejects tickets that are null with 400 and leaves seats unchanged (16 ms)
      ✓ cannot be booked once the event has started (18 ms)
      ✓ 404s for an unknown event and 401s without a token (22 ms)
      ✓ never oversells across multiple bookings (26 ms)
    POST /api/events/:id/add-seats
      ✓ lets an admin add seats (16 ms)
      ✓ makes a sold-out event bookable again (17 ms)
      ✓ forbids non-admins (13 ms)
      ✓ rejects seats = 0 with 400 (19 ms)
      ✓ rejects seats = -5 with 400 (15 ms)
      ✓ rejects seats = 2.5 with 400 (16 ms)
      ✓ rejects seats = "10" with 400 (13 ms)
      ✓ rejects seats = undefined with 400 (14 ms)
      ✓ 404s for an unknown event (16 ms)
    deleting events that have bookings
      ✓ refuses to delete an event with confirmed bookings (409) (23 ms)

PASS tests/search.test.ts
  GET /api/events/search
    ✓ requires authentication (56 ms)
    ✓ returns all upcoming events when no filters are given (22 ms)
    ✓ matches name case-insensitively and partially (27 ms)
    ✓ matches venue partially (23 ms)
    ✓ filters by category (case-insensitive, exact) (25 ms)
    ✓ filters by date range (inclusive) (119 ms)
    ✓ treats date-only bounds as whole days (23 ms)
    ✓ filters by price range (inclusive), including free events (36 ms)
    ✓ combines filters with AND (22 ms)
    ✓ ignores empty query values (as sent by blank form fields) (37 ms)
    ✓ hides events that already started unless the range asks for them (31 ms)
    ✓ treats % and _ in search text literally, not as wildcards (28 ms)
    ✓ returns an empty array when nothing matches (26 ms)
    ✓ rejects minPrice above maxPrice with 400 (19 ms)
    ✓ rejects non-numeric price with 400 (25 ms)
    ✓ rejects invalid date with 400 (25 ms)
    ✓ rejects from after to with 400 (20 ms)

PASS tests/events.test.ts
  Events (CRUD)
    POST /api/events
      ✓ lets an admin create an event (47 ms)
      ✓ forbids regular users (403) and anonymous callers (401) (16 ms)
      ✓ normalises the code to upper case and the category to lower case (14 ms)
      ✓ rejects a duplicate event code with 409 and a clear message (21 ms)
      ✓ rejects missing name with 400 (13 ms)
      ✓ rejects blank venue with 400 (22 ms)
      ✓ rejects negative price with 400 (12 ms)
      ✓ rejects price with 3 decimals with 400 (21 ms)
      ✓ rejects invalid date with 400 (13 ms)
      ✓ rejects negative seats with 400 (13 ms)
      ✓ rejects fractional seats with 400 (19 ms)
      ✓ rejects missing code with 400 (12 ms)
    GET /api/events
      ✓ lists only upcoming events, soonest first (21 ms)
      ✓ returns an empty array when nothing is scheduled (12 ms)
    PUT /api/events/:id
      ✓ lets an admin update event details (19 ms)
      ✓ allows re-saving an event with its own code (15 ms)
      ✓ rejects changing the code to one used by another event (409) (18 ms)
      ✓ refuses to change seats through PUT (add-seats exists for that) (19 ms)
      ✓ validates fields, 404s on unknown ids and forbids non-admins (24 ms)
      ✓ rejects a non-numeric id with 400 (13 ms)
    DELETE /api/events/:id
      ✓ lets an admin delete an event (17 ms)
      ✓ 404s for unknown ids and forbids non-admins (21 ms)

PASS tests/auth.test.ts
  Authentication
    ✓ returns 404 JSON for unknown routes and 400 for malformed JSON (7 ms)
    POST /api/auth/register
      ✓ creates a user and returns a token without leaking the password (140 ms)
      ✓ stores only a hash of the password (9 ms)
      ✓ never lets a client choose its own role (7 ms)
      ✓ rejects a duplicate email (case-insensitive) with 409 (9 ms)
      ✓ rejects missing name with 400 (6 ms)
      ✓ rejects invalid email with 400 (5 ms)
      ✓ rejects short password with 400 (7 ms)
      ✓ rejects empty body with 400 (5 ms)
    POST /api/auth/login
      ✓ returns a token for valid credentials (12 ms)
      ✓ rejects a wrong password with 401 (11 ms)
      ✓ gives the same 401 for an unknown email (no user enumeration) (6 ms)
    token protection
      ✓ rejects requests without a token (5 ms)
      ✓ rejects a malformed or forged token (11 ms)
      ✓ accepts a valid token (9 ms)

--------------------|---------|----------|---------|---------|-------------------
File                | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
--------------------|---------|----------|---------|---------|-------------------
All files           |   98.09 |    91.17 |    98.7 |   98.52 |                   
 src                |   99.04 |    86.48 |   96.42 |   98.86 |                   
  app.ts            |   96.15 |    83.33 |      50 |   96.15 | 30                
  db.ts             |     100 |      100 |     100 |     100 |                   
  errors.ts         |     100 |       75 |     100 |     100 | 21                
  time.ts           |     100 |        0 |     100 |     100 | 5                 
  validation.ts     |     100 |     92.3 |     100 |     100 | 6,13              
 src/middleware     |    93.1 |    91.66 |     100 |    91.3 |                   
  auth.ts           |     100 |      100 |     100 |     100 |                   
  errorHandler.ts   |   85.71 |       75 |     100 |   83.33 | 18-19             
 src/routes         |     100 |      100 |     100 |     100 |                   
  auth.ts           |     100 |      100 |     100 |     100 |                   
  bookings.ts       |     100 |      100 |     100 |     100 |                   
  events.ts         |     100 |      100 |     100 |     100 |                   
 src/services       |   97.84 |    94.33 |     100 |   99.15 |                   
  authService.ts    |   96.66 |       90 |     100 |     100 | 65                
  bookingService.ts |   97.61 |    95.23 |     100 |     100 | 135               
  eventService.ts   |    98.5 |    95.45 |     100 |   98.27 | 157               
--------------------|---------|----------|---------|---------|-------------------

=============================== Coverage summary ===============================
Statements   : 98.09% ( 309/315 )
Branches     : 91.17% ( 93/102 )
Functions    : 98.7% ( 76/77 )
Lines        : 98.52% ( 268/272 )
================================================================================
Test Suites: 5 passed, 5 total
Tests:       89 passed, 89 total
Snapshots:   0 total
Time:        5.084 s
Ran all test suites.
```

## Frontend (Vitest + Testing Library)

```

 RUN  v5.1.2 /home/claude/event-ticket-booking/frontend

 ✓ src/components/BookModal.test.tsx > <BookModal /> > starts at one ticket and updates the total as the count changes 152ms
 ✓ src/components/BookModal.test.tsx > <BookModal /> > does not allow more tickets than seats available or fewer than one 44ms
 ✓ src/components/BookModal.test.tsx > <BookModal /> > books the chosen number of tickets and reports success 52ms
 ✓ src/components/BookModal.test.tsx > <BookModal /> > shows the server's message when booking fails 33ms
 ✓ src/components/EventCard.test.tsx > <EventCard /> > shows the event details 103ms
 ✓ src/components/EventCard.test.tsx > <EventCard /> > lets the user start booking when seats remain and the event is upcoming 36ms
 ✓ src/components/EventCard.test.tsx > <EventCard /> > disables booking when the event is sold out 6ms
 ✓ src/components/EventCard.test.tsx > <EventCard /> > disables booking when the event has already started 5ms
 ✓ src/components/EventCard.test.tsx > <EventCard /> > warns when only a few seats are left 7ms
 ✓ src/components/EventCard.test.tsx > <EventCard /> > shows Free for zero-priced events 3ms
 ✓ src/lib/format.test.ts > format helpers > shows Free for zero and drops .00 for whole amounts 16ms
 ✓ src/lib/format.test.ts > format helpers > detects events that have started 0ms
 ✓ src/lib/format.test.ts > format helpers > round-trips datetime-local values through ISO 0ms
 ✓ src/lib/format.test.ts > format helpers > builds start/end-of-day bounds for date filters 1ms
 ✓ src/lib/format.test.ts > format helpers > describes seat availability 0ms

 Test Files  3 passed (3)
      Tests  15 passed (15)
   Start at  06:30:17
   Duration  3.45s (environment 63%, tests 16%, setup 12%, import 6%, worker 3%, transform 1%)

    Isolate  3 workers spawned · ~753ms startup each (spawn + environment, per file)
             at least ~1.51s faster with isolate: false — reuses workers across files instead of one per file

```
