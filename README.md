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

## Notes before submission

- Keep the code within the approved CRUD scope; the request status changes and technician assignment are simple updates needed by the request workflow.
- This is a course MVP. The default Express session store is in-memory; replace it before a real deployment. Configure a long random `SESSION_SECRET`, HTTPS, and production-grade session storage for deployment.
- Keep `.env` private. Add the instructor `dromali123-lang` as a GitHub collaborator if the team's repository is private, and submit the repository link plus test evidence PDF on Moodle.
- Commit work under each member's own account and record each member's actual contribution; do not fabricate contribution history.

