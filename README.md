# Home Maintenance Request System (HMRS) - MVP

Small CRUD MVP for Maintenance Master #5, Section S1, Software Engineering (901341), Stage 3. It follows the team's approved database design with a simple 3-tier structure and three relational tables.

## Included

- `src/public/`: responsive Arabic/English MVP interface.
- `src/routes/`: HTTP API and role checks.
- `src/services/`: business rules and validation.
- `src/data/`: MySQL repository queries.
- `database/schema.sql`: three-table MySQL schema and service seed data.
- `database/seed.js`: securely hashed local demo accounts.
- `tests/`: built-in Node test runner coverage for core business rules.

## Requirements

- Node.js LTS and npm.
- MySQL Server 8.0 or compatible MySQL release.

## Run on Windows

1. Open PowerShell in this folder and install the project packages:

   ```powershell
   nvm use 20.20.2
   npm install
   ```

   If Node.js is already active, you can skip the `nvm use` command.

2. Copy `.env.example` to `.env`, then set the MySQL username and password for your own computer.
3. Start MySQL Server. In MySQL Workbench, open `database/schema.sql` and run the whole script.
4. Create the demo accounts with hashed passwords:

   ```powershell
   npm run seed
   ```

5. Run the unit tests and start the server:

   ```powershell
   npm test
   npm start
   ```

6. Open `http://localhost:3000`.

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Homeowner | `homeowner@hmrs.test` | `Homeowner123!` |
| Technician | `tech@hmrs.test` | `Technician123!` |
| Technician | `tech2@hmrs.test` | `Technician123!` |
| Admin | `admin@hmrs.test` | `Admin123!` |

These are local classroom demo credentials. Do not deploy or publish them unchanged.

## MVP behavior

- Homeowner: view services, create requests, and edit or cancel a request while it is Pending.
- Admin: create, read, update, and delete/deactivate services; view requests and assign a Technician to a Pending request.
- Technician: view only assigned requests, move Assigned to In Progress, then In Progress to Closed.
- A used service is deactivated instead of physically deleted, preserving request history.
- A request's `technician_id` references a user; the business layer verifies that the user has Technician role before assignment.
- Includes a simple service-name search and an admin summary of request counts by status. Pagination and ratings are excluded.

## API map

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Health check |
| POST | `/api/login` | Public | Sign in with email and password |
| POST | `/api/logout` | Signed in | End session |
| GET | `/api/services?search=` | Public | List/filter services by name (admin sees inactive too) |
| POST / PUT / DELETE | `/api/services` | Admin | Create, update, delete/deactivate service |
| GET | `/api/requests` | Signed in | List own, assigned, or all requests by role |
| POST | `/api/requests` | Homeowner | Submit a request |
| PATCH | `/api/requests/:id` | Role-specific | Edit/cancel, advance status, or assign |
| GET | `/api/reports` | Admin | Request counts grouped by status |

## Stage 3 evidence

- `HMRS_Test_Evidence.pdf` in the repository root contains the five required test cases, the current unit-test output, and the team's documented phase roles.
- The current automated suite has four passing unit tests covering request validation, owner-only edits of pending requests, technician status transitions, and service validation.
- The team reports that all five required scenarios (TC-01 through TC-05) were manually run successfully in the local environment. The PDF includes the unit-test output and the manual test checklist.
- The repository root includes `hmrs-mvp.zip` as a downloadable copy containing the project folders and source files. `.env` and `node_modules` are excluded.


*******************NEW******************


# Home Maintenance Request System (HMRS) - MVP

Final release (Stage 4) of the Home Maintenance Request System MVP for Maintenance Master #5, Section S1, Software Engineering (901341), Al al-Bayt University. It is a small CRUD MVP that follows the approved Stage 2 design: a 3-tier structure and four relational tables (`User`, `MaintenanceTypes`, `MaintenanceRequests`, `Rating`).

- Repository: https://github.com/FuaadDarabseh/hmrs-mvp (private; the course instructor `dromali123-lang` is added as a collaborator).

## Included

- `src/public/`: responsive Arabic/English MVP interface.
- `src/routes/`: HTTP API and role checks.
- `src/services/`: business rules and validation.
- `src/data/`: MySQL repository queries.
- `database/schema.sql`: four-table MySQL schema (PK, FK, UNIQUE, and CHECK constraints) and service seed data.
- `database/seed.js`: securely hashed local demo accounts.
- `tests/`: built-in Node test runner coverage for core business rules.
- `HMRS_Test_Evidence.pdf`: test cases, unit-test output, and documented team roles.
- `hmrs-mvp.zip`: downloadable copy of the project folders and source files (`.env` and `node_modules` are excluded).

## Requirements

- Node.js LTS (20.x) and npm.
- MySQL Server 8.0 or a compatible MySQL release.

## Run on Windows

1. Open PowerShell in the project folder and install the packages:

   ```powershell
   nvm use 20.20.2
   npm install
   ```

   If Node.js 20 is already active, skip the `nvm use` command.

2. Copy `.env.example` to `.env`, then set the MySQL username, password, and a long random `SESSION_SECRET` for your own computer.
3. Start MySQL Server. In MySQL Workbench, open `database/schema.sql` and run the whole script.
4. Create the demo accounts with hashed passwords:

   ```powershell
   npm run seed
   ```

5. Run the unit tests and start the server:

   ```powershell
   npm test
   npm start
   ```

6. Open `http://localhost:3000`.

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Homeowner | `homeowner@hmrs.test` | `Homeowner123!` |
| Technician | `tech@hmrs.test` | `Technician123!` |
| Technician | `tech2@hmrs.test` | `Technician123!` |
| Admin | `admin@hmrs.test` | `Admin123!` |

These are local classroom demo credentials and must not be deployed unchanged.

## MVP behavior

- Homeowner: browse and search active services (paged lists), create requests, edit or cancel a request while it is Pending, and rate a Closed request once (1-5 stars with an optional comment).
- Admin: create, read, update, and delete/deactivate services; view requests and assign a Technician to a Pending request.
- Technician: view only assigned requests, move Assigned to In Progress, then In Progress to Closed.
- A used service is deactivated instead of physically deleted, preserving request history.
- A request's `technician_id` references a user; the business layer verifies that the user has the Technician role before assignment.
- Data integrity rules from Stage 2: only Closed requests can be rated, one rating per request, a unique email per user, and a rating score between 1 and 5.
- Includes a service-name search and an admin report of requests by status, with rating summaries.

## Quick user guide

1. **Sign in:** open `http://localhost:3000`, enter your email and password, and press Sign In. Wrong details are rejected with an error message, and each role sees only its own functions.
2. **Homeowner:** search or browse the services, choose a service, describe the problem, and submit. A Pending request can be edited or cancelled from the request list; once it is assigned it can no longer be changed. After a request is Closed, the homeowner can rate it once.
3. **Technician:** open the assigned requests, press the status button to move a request from Assigned to In Progress, then to Closed.
4. **Admin:** add, edit, or delete services (a service that already has requests is deactivated instead of deleted), assign a Technician to a Pending request, and open the report of requests by status and ratings.
5. **Errors:** missing required fields, actions that are not allowed for your role, and status changes that are not allowed are rejected, and a clear message is shown.

## API map

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Health check |
| POST | `/api/login` | Public | Sign in with email and password |
| POST | `/api/logout` | Signed in | End session |
| GET | `/api/services?search=` | Public | List/filter services by name (admin sees inactive too) |
| POST / PUT / DELETE | `/api/services` | Admin | Create, update, delete/deactivate service |
| GET | `/api/requests` | Signed in | List own, assigned, or all requests by role |
| POST | `/api/requests` | Homeowner | Submit a request |
| PATCH | `/api/requests/:id` | Role-specific | Edit/cancel, advance status, or assign |
| GET | `/api/reports` | Admin | Request counts grouped by status |

## Test evidence

- `HMRS_Test_Evidence.pdf` contains the five required test cases (TC-01 to TC-05), the unit-test output, and the manual test checklist.
- The automated suite has four passing unit tests covering request validation, owner-only edits of pending requests, technician status transitions, and service validation.
- The five scenarios TC-01 to TC-05 were run manually in the local environment.
