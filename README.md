# Admit One: Event Ticket Booking System

A full-stack ticket booking app built as a TDD kata. Users register, browse and search upcoming events, book tickets and cancel bookings. Admins manage events and capacity.

| Layer | Stack |
|---|---|
| API | Node.js, TypeScript, Express 5, JWT auth, Zod validation |
| Database | **SQLite file** via `better-sqlite3` (real on-disk database, not in-memory) |
| Frontend | React 19 (SPA), Vite, Tailwind CSS 4, React Router |
| Tests | Jest + Supertest (API), Vitest + Testing Library (UI) |

## Features

- Register / log in with JWT (bcrypt-hashed passwords; clients can never choose their own role)
- Events: admin create / update / delete, list of upcoming events, search by name, venue, category, date range and price range
- Booking: choose a ticket count, seats decrease, total price is snapshotted at booking time
- Admin: add seats to an event
- My Bookings with cancel (owner only, before the event starts, never twice)
- Frontend: event cards styled as tear-off tickets, search + category pills + advanced filters, booking dialog with live total, admin management UI, responsive layout

## Project layout

```
backend/    Express API (src/), Jest tests (tests/)
frontend/   React SPA (src/)
docs/       test-report.md, screenshots/
prompts/    AI chat history exports (see "My AI Usage")
```

Backend structure: `routes/` (thin HTTP layer) → `services/` (business rules; take the DB as a dependency) → SQLite. `validation.ts` holds all Zod schemas, `errors.ts` the typed `AppError`, `app.ts` is the composition root (`createApp(db, config)`), which is what makes the API easy to test against a throw-away database.

## Getting started

Requires Node.js 20+ (developed on Node 22).

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env        # optional; sensible defaults exist for development
npm run seed                # creates demo accounts + sample events in ./data/app.db
npm run dev                 # http://localhost:4000
```

Demo accounts created by the seed script:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@example.com` | `Admin@12345` |
| User | `user@example.com` | `User@12345` |

(Override the admin with `ADMIN_EMAIL` / `ADMIN_PASSWORD` when seeding. Set a strong `JWT_SECRET` outside development; the server refuses to start in production without one.)

### 2. Frontend

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173 (proxies /api to :4000)
```

For a production build: `npm run build` (set `VITE_API_URL` to your API origin first, and `CORS_ORIGIN` on the API).

### 3. Run the tests

```bash
cd backend  && npm test                 # or: npm run test:coverage
cd frontend && npm test
```

Full output is saved in [`docs/test-report.md`](docs/test-report.md).

## Test report (summary)

| Suite | Tests | Result |
|---|---|---|
| Backend (auth, events, search, booking, cancel) | 89 | all passing, about 98% statement coverage |
| Frontend (formatting, EventCard, BookModal) | 15 | all passing |

## API

All routes except register/login need `Authorization: Bearer <token>`. Errors look like `{ "error": { "code", "message", "details?" } }`.

| Method & path | Who | Notes |
|---|---|---|
| `POST /api/auth/register` | public | `{ name, email, password }` → `201 { token, user }` |
| `POST /api/auth/login` | public | `{ email, password }` → `{ token, user }` |
| `GET /api/events` | user | upcoming events, soonest first |
| `GET /api/events/search` | user | `name, venue, category, from, to, minPrice, maxPrice` (all optional, combined with AND; upcoming only unless `from` is earlier) |
| `POST /api/events` | admin | `{ code, name, venue, category, dateTime, price, seatsAvailable }` |
| `PUT /api/events/:id` | admin | partial update; seats can't be changed here |
| `DELETE /api/events/:id` | admin | `409` if the event has confirmed bookings |
| `POST /api/events/:id/book` | user | `{ tickets }` → `201` booking |
| `POST /api/events/:id/add-seats` | admin | `{ seats }` |
| `GET /api/bookings/me` | user | newest first, includes event details and `canCancel` |
| `POST /api/bookings/:id/cancel` | owner | returns tickets to the event |

### Business rules and status codes

- **Unique event code**: codes are stored upper-case; a duplicate on create or update → `409 EVENT_CODE_TAKEN`.
- **Ticket count**: must be a whole number ≥ 1 → otherwise `400 VALIDATION_ERROR`. More than the seats available → `409 INSUFFICIENT_SEATS`. Seats never change on a rejected request.
- **No past events**: booking an event that has started → `409 EVENT_STARTED`.
- **Booking record**: user, event, tickets, `totalPrice` (price at booking time × tickets, computed in integer cents), `bookedAt`, `status` (`confirmed` / `cancelled`).
- **Cancellation**: owner only (`403` otherwise), only before the event starts (`409 EVENT_STARTED`), never twice (`409 ALREADY_CANCELLED`). Seats are returned in the same transaction.
- **No overselling**: seats are reserved with one guarded `UPDATE … WHERE seats_available >= ?` inside a transaction.

### Assumptions I made

- Admins are created by the seed script (or by setting `role` in the DB). Registration always creates plain users.
- Listing and search return upcoming events only; the admin screen asks for all events by passing an early `from`.
- Events with confirmed bookings can't be deleted (so customers aren't silently left without tickets); cancel the bookings first.
- Admin creation does not force a future date, so historic events can be entered; they simply can't be booked.

## TDD workflow

The backend was built in Red → Green → Refactor slices. `git log --oneline` shows the pattern: a `test(...)` commit that fails, then a `feat(...)` commit that makes it pass, then a `refactor:` commit (shared "has the event started?" logic). Slices: auth → event CRUD → search → booking/add-seats → cancel/my bookings. The key UI components (EventCard, BookModal) followed the same test-first order.

## Screenshots

> TODO: add screenshots of the running app to `docs/screenshots/` and link them here (login, events list with filters, booking dialog, My Bookings, admin).

## My AI Usage

> **TODO: this section must be in your own words.** The factual part below is accurate for how this repository was produced, so edit it to match what *you* actually did, and write the reflection yourself.

**Tools used:** Claude (Anthropic), via the claude.ai chat interface.

**How I used it:**
- Gave Claude the kata brief and asked it to build the whole project: backend, tests, frontend and docs.
- Claude chose the stack (TypeScript / Express / SQLite / React / Tailwind), designed the schema and API, wrote the tests before each implementation slice and ran them to confirm the red → green transitions, then wrote the React UI.
- Claude hit and fixed two tooling problems along the way (ts-jest does not support TypeScript 7, so TS was pinned to 5; a Vitest `beforeEach` that returned a mock was being run as a teardown hook).
- Every commit written with Claude's help carries a `Co-authored-by: Claude <noreply@anthropic.com>` trailer.

**Reflection:** _TODO: write your own. Suggested prompts: What did AI speed up? What did you have to review, correct or decide yourself? What would you have done differently without it? Which parts could you explain line by line in the interview?_

**Chat history:** exported unedited into [`prompts/`](prompts/).

## Deployment (optional)

Not deployed. The frontend is static (`frontend/dist`) and can go on Vercel/Netlify with `VITE_API_URL` set; the API needs a host with a persistent disk for the SQLite file (or swap `db.ts` for PostgreSQL).
