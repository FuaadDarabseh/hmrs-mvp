# Home Maintenance Request System (HMRS) - MVP

Implementation starter for Maintenance Master #5, Section S1, Software Engineering (901341), Stage 3. It follows the team's Stage 1 and Stage 2 scope: three roles, five functional requirements, a 3-tier structure, and four relational tables.

## Included

- `src/public/`: responsive Arabic/English MVP interface.
- `src/routes/`: HTTP API and role checks.
- `src/services/`: business rules and validation.
- `src/data/`: MySQL repository queries.
- `database/schema.sql`: four-table MySQL schema and service seed data.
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

- Homeowner: search and page through active services, create and track requests, edit/cancel only while Pending, and rate a Closed request once.
- Admin: manage services, view all requests, assign a Technician to a Pending request, and view status/rating summaries.
- Technician: view only assigned requests, move Assigned to In Progress, then In Progress to Closed.
- A used service is deactivated instead of physically deleted, preserving request history.
- A request's `technician_id` references a user; the business layer verifies that the user has Technician role before assignment.

## API map

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Health check |
| POST | `/api/login` | Public | Sign in with email and password |
| POST | `/api/logout` | Signed in | End session |
| GET | `/api/services` | Public | List active services (admin sees inactive too) |
| POST / PUT / DELETE | `/api/services` | Admin | Create, update, delete/deactivate service |
| GET | `/api/requests` | Signed in | List own, assigned, or all requests by role |
| POST | `/api/requests` | Homeowner | Submit a request |
| PATCH | `/api/requests/:id` | Role-specific | Edit/cancel, advance status, or assign |
| POST | `/api/requests/:id/rating` | Homeowner | Rate a Closed request once |
| GET | `/api/reports` | Admin | Counts by status and average rating |

## Notes before submission

- Text could not be extracted from the supplied Stage 3 PDFs in this environment. This implementation follows the Stage 3 requirements pasted into the chat and the team's Stage 1 and Stage 2 scope. Compare the final checklist against the course handout before Moodle submission.
- This is a course MVP. The default Express session store is in-memory; replace it before a real deployment. Configure a long random `SESSION_SECRET`, HTTPS, and production-grade session storage for deployment.
- Keep `.env` private. Add the instructor `dromali123-lang` as a GitHub collaborator if the team's repository is private, and submit the repository link plus test evidence PDF on Moodle.
- Commit work under each member's own account and record each member's actual contribution; do not fabricate contribution history.
