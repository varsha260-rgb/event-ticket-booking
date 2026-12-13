
# Admit One: Event Ticket Booking System

A full-stack event ticket booking app built using Test-Driven Development (TDD). Users can register, browse and search upcoming events, book tickets and cancel bookings. Admins manage events and capacity.

## Tech Stack

| Layer | Stack |
|---|---|
| API | Node.js, TypeScript, Express 5, JWT Authentication, Zod Validation |
| Database | SQLite using better-sqlite3 (persistent on-disk database) |
| Frontend | React 19, Vite, Tailwind CSS 4, React Router |
| Tests | Jest, Supertest (API), Vitest, Testing Library (UI) |

## Features

### Authentication
- User registration and login with JWT authentication.
- Passwords hashed using bcrypt.
- Clients cannot choose their own roles.

### Events
- Admin create, update and delete events.
- Browse upcoming events.
- Search by name, venue, category, date range and price range.
- Admins can add seats to existing events.

### Booking
- Select ticket quantities and book events.
- Available seats decrease after successful bookings.
- Total price is snapshotted at booking time.
- Prevents bookings when seats are insufficient.
- Prevents booking events that have already started.

### Booking Management
- View personal booking history.
- Cancel bookings before the event starts.
- Only booking owners can cancel their bookings.
- Cancelled tickets are returned to available seat counts.
- Prevents repeated cancellation.

### Frontend
- Responsive user interface.
- Tear-off ticket-style event cards.
- Search and category filters.
- Advanced event filters.
- Booking dialog with live total calculation.
- Admin event management interface.

## Project Structure

```text
event-ticket-booking/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── validation.ts
│   │   ├── errors.ts
│   │   └── app.ts
│   ├── tests/
│   └── package.json
├── frontend/
│   ├── src/
│   └── package.json
├── docs/
│   ├── test-report.md
│   └── screenshots/
├── prompts/
└── README.md
```

## Backend Architecture

The backend follows a layered architecture:

**Routes → Services → SQLite**

- `routes/` – Handles HTTP requests and responses.
- `services/` – Contains business logic and database operations.
- `validation.ts` – Contains Zod validation schemas.
- `errors.ts` – Defines the typed AppError class.
- `app.ts` – Application composition root using `createApp(db, config)`.

The database is passed as a dependency, making the API easier to test using temporary databases.

## Getting Started

### Prerequisites

- Node.js 20 or later.
- npm.
- Git.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd event-ticket-booking
```

### 2. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
npm run seed
npm run dev
```

Backend server:

`http://localhost:4000`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend application:

`http://localhost:5173`

### 4. Demo Accounts

The seed script creates the following demo accounts:

| Role | Email | Password |
|---|---|---|
| Admin | admin@example.com | Admin@12345 |
| User | user@example.com | User@12345 |

Admin credentials can be overridden using `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

**Security:** Configure a strong `JWT_SECRET` outside development. The server refuses to start in production without one. Never commit actual secrets to the repository.

### 5. Production Build

```bash
cd frontend
npm run build
```

Set `VITE_API_URL` to the backend API origin and configure `CORS_ORIGIN` on the API.

## Database

The application uses SQLite through `better-sqlite3`.

- Persistent on-disk database.
- Database file: `backend/data/app.db`.
- Transaction-based booking and cancellation.
- Guarded database updates to prevent overselling.
- Ticket prices stored in integer cents to avoid floating-point calculation errors.

## API Documentation

All routes except registration and login require JWT authentication.

Include the following header:

```http
Authorization: Bearer <token>
```

### Authentication Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a new user |
| POST | `/api/auth/login` | Public | Authenticate a user |

### Event Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/events` | User | List upcoming events |
| GET | `/api/events/search` | User | Search events |
| POST | `/api/events` | Admin | Create an event |
| PUT | `/api/events/:id` | Admin | Update an event |
| DELETE | `/api/events/:id` | Admin | Delete an event |
| POST | `/api/events/:id/add-seats` | Admin | Add seats |

### Booking Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/events/:id/book` | User | Book tickets |
| GET | `/api/bookings/me` | User | View personal bookings |
| POST | `/api/bookings/:id/cancel` | Owner | Cancel a booking |

### Event Search Parameters

| Parameter | Description |
|---|---|
| name | Search by event name |
| venue | Search by venue |
| category | Filter by category |
| from | Start date |
| to | End date |
| minPrice | Minimum price |
| maxPrice | Maximum price |

All parameters are optional and combined using AND conditions. Upcoming events are returned by default unless `from` includes an earlier date.

### Request Examples

**Register:**

```json
{
  "name": "John",
  "email": "john@example.com",
  "password": "Password@123"
}
```

**Create Event:**

```json
{
  "code": "EVT001",
  "name": "Tech Conference",
  "venue": "Chennai",
  "category": "Technology",
  "dateTime": "2026-12-25T10:00:00.000Z",
  "price": 500,
  "seatsAvailable": 100
}
```

**Book Tickets:**

```json
{
  "tickets": 2
}
```

**Add Seats:**

```json
{
  "seats": 20
}
```

## Business Rules and Status Codes

### Unique Event Codes
- Event codes are stored in uppercase.
- Duplicate codes return `409 EVENT_CODE_TAKEN`.

### Ticket Quantity
- Ticket count must be a whole number greater than or equal to one.
- Invalid quantities return `400 VALIDATION_ERROR`.
- Insufficient seats return `409 INSUFFICIENT_SEATS`.
- Rejected bookings never change available seats.

### Event Date
- Events that have already started cannot be booked.
- Returns `409 EVENT_STARTED`.

### Booking Records

Each booking contains:

| Field | Description |
|---|---|
| user | User who made the booking |
| event | Booked event |
| tickets | Number of tickets |
| totalPrice | Price snapshot multiplied by tickets |
| bookedAt | Booking timestamp |
| status | confirmed / cancelled |

### Cancellation
- Only the booking owner can cancel.
- Unauthorized cancellation returns `403`.
- Cancellation is allowed only before the event starts.
- Repeated cancellation returns `409 ALREADY_CANCELLED`.
- Seats are returned within the same database transaction.

### Event Deletion
- Events with confirmed bookings cannot be deleted.
- Deletion attempts return `409`.

### Preventing Ticket Overselling

Seats are reserved using a guarded SQL update inside a transaction:

```sql
UPDATE events
SET seats_available = seats_available - ?
WHERE id = ?
AND seats_available >= ?;
```

This ensures that bookings cannot exceed available ticket capacity.

### Error Handling

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Validation error |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 409 | Business rule conflict |
| 500 | Internal server error |

Errors follow a consistent response structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Error description",
    "details": {}
  }
}
```

## Testing

The project uses Jest and Supertest for backend testing and Vitest and Testing Library for frontend testing.

### Backend Tests

```bash
cd backend
npm test
```

For coverage:

```bash
npm run test:coverage
```

### Frontend Tests

```bash
cd frontend
npm test
```

### Test Report

| Suite | Tests | Result |
|---|---:|---|
| Backend (auth, events, search, booking, cancellation) | 89 | All Passing |
| Frontend (formatting, EventCard, BookModal) | 15 | All Passing |
| **Total** | **104** | **All Passing** |

Backend statement coverage: Approximately 98%.

Full test output is available in `docs/test-report.md`.

## Test-Driven Development (TDD) Workflow

The project follows the Red → Green → Refactor methodology.

1. **Red:** Write a test that initially fails.
2. **Green:** Implement the minimum functionality required to pass the test.
3. **Refactor:** Improve the code while keeping all tests passing.

The workflow was applied across the following development slices:

1. Authentication.
2. Event creation and management.
3. Event search and filtering.
4. Ticket booking.
5. Seat management.
6. Booking cancellation.
7. My Bookings.
8. Frontend EventCard component.
9. Frontend BookModal component.

The development history can be reviewed using:

```bash
git log --oneline
```

The commit history follows the test-first approach, with test, feature implementation and refactoring commits.

## Screenshots

Screenshots of the running application can be added to `docs/screenshots/`.

Planned screenshots:

- Login and registration.
- Upcoming events page.
- Event search and filters.
- Ticket booking dialog.
- My Bookings page.
- Admin dashboard.

Add screenshots using:

```markdown
![Login Page](docs/screenshots/login.png)

![Events Page](docs/screenshots/events.png)

![Booking Dialog](docs/screenshots/booking.png)

![Admin Dashboard](docs/screenshots/admin.png)
```

## My AI Usage

**Tools Used:** AI-assisted development tools.

### How I Used AI

- Used AI assistance to understand project requirements and plan the development workflow.
- Took guidance in designing the backend architecture, database schema, REST API endpoints, and frontend structure.
- Used AI assistance while writing test cases, implementing features, identifying errors, and debugging technical issues.
- Reviewed the generated code, tested the application, and made necessary corrections to improve functionality and reliability.
- Used AI guidance to understand and follow the Red → Green → Refactor approach throughout the project.

### Reflection

AI assistance helped speed up development and made it easier to explore unfamiliar technologies and resolve technical issues. Reviewing the generated code, understanding the implementation, testing functionality, and verifying business rules were important parts of the development process.

This project provided practical exposure to full-stack development, API integration, database management, authentication, application architecture, and test-driven development. It also highlighted the importance of validating generated code and understanding the implementation rather than relying only on automated assistance.

### Development Records

Project-related development notes and AI-assisted interaction records are maintained in the `prompts/` directory.

## Future Enhancements

- Integration with online payment gateways.
- QR-code-based digital event tickets.
- Email notifications for booking confirmations.
- Event reviews and ratings.
- Admin analytics and reporting.
- Cloud deployment and production hosting.
- Improved event recommendations.
- Downloadable booking confirmations.

## License

This project is licensed under the MIT License.

See the `LICENSE` file for more information.
