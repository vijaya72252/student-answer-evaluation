> Originally built by [Vijayendra Kumar Dasari](https://github.com/mikey3110). Copied here with the author's permission.

# Answer Script App

The app is built one phase at a time. Phases 1–27, 29–46 are implemented; Phase 28 is deferred until Phase 27 has been used on real scripts.

## Windows setup

Use PowerShell. These steps replace the macOS requirements, database setup and run sections below.

### 1. Install the tools

```powershell
winget install -e --id EclipseAdoptium.Temurin.25.JDK
winget install -e --id OpenJS.NodeJS.LTS
winget install -e --id PostgreSQL.PostgreSQL.18 --interactive
```

Remember the `postgres` password you choose in the PostgreSQL installer. Maven does not need installing: `mvnw.cmd` downloads it on first use. Open a new PowerShell window afterwards.

### 2. Create the database (once)

`createuser` asks for the new `answer_app` password twice, then for the `postgres` password:

```powershell
$pg = "C:\Program Files\PostgreSQL\18\bin"
& "$pg\createuser.exe" -h localhost -U postgres --pwprompt answer_app
& "$pg\createdb.exe" -h localhost -U postgres --owner=answer_app answer_scripts
```

Or, with Docker Desktop instead of the PostgreSQL installer:

```powershell
docker run -d --name answer-scripts-db -e POSTGRES_USER=answer_app -e POSTGRES_PASSWORD=choose-a-password -e POSTGRES_DB=answer_scripts -p 127.0.0.1:5432:5432 -v answer_scripts_data:/var/lib/postgresql postgres:18
```

### 3. Run

From the project folder:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\run-windows.ps1
```

The script finds Java 25, asks for the database and demo account passwords, and starts the app at <http://localhost:8080>. On later runs add `-SkipFrontend` to skip reinstalling and rebuilding the React app when it has not changed. Set `$env:OPENAI_API_KEY`, `$env:GEMINI_API_KEY` or `$env:ANTHROPIC_API_KEY` first to use AI reading and marking. Press `Ctrl+C` to stop.

If `frontend\node_modules` was copied from another operating system, the build replaces it. Do not copy that folder between machines.

### Tests

The PostgreSQL tests need a database login that can create schemas:

```powershell
$env:PROCESSING_TEST_DB_URL = "jdbc:postgresql://localhost:5432/answer_scripts"
$env:PROCESSING_TEST_DB_USERNAME = "answer_app"
$env:PROCESSING_TEST_DB_PASSWORD = "your-database-password"
.\mvnw.cmd test
```

To open the app from a phone, use the IPv4 address shown by `ipconfig` and allow Java through Windows Defender Firewall on private networks.

## Requirements on macOS

Install Homebrew if it is not already installed:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Install Java 25, PostgreSQL 18, Maven, and Node.js with npm:

```sh
brew install openjdk@25 postgresql@18 maven node
export JAVA_HOME="$(brew --prefix openjdk@25)/libexec/openjdk.jdk/Contents/Home"
export PATH="$JAVA_HOME/bin:$(brew --prefix postgresql@18)/bin:$PATH"
java -version
mvn -version
npm --version
```

## One-time local database setup on macOS

Start PostgreSQL and create the app role and database. `createuser` asks for the database password:

```sh
brew services start postgresql@18
createuser --pwprompt answer_app
createdb --owner=answer_app answer_scripts
```

If `answer_app` already exists, set or change its password with `psql -d postgres`, then enter `\password answer_app` and `\q` at the `psql` prompt. If `answer_scripts` already exists, skip `createdb`.

## Run on macOS

In each new development Terminal window, activate the `local` profile and set the database password and the three demo passwords before the first app startup. Only the `dev` and `local` profiles create demo users. If the users table is empty, the app creates whichever of the accounts `scanner`, `paper_uploader`, and `super_admin` have a supplied password, storing BCrypt hashes. This one-time bootstrap does not run in the default or production profile; restarting with existing users does not change passwords or create duplicates. The `paper_uploader` account has the `EXAM_CONTROLLER` role. Flyway applies database migrations at startup.

`mvn package` runs `npm ci` and `npm run build` before Maven copies resources, so a clean checkout packages the React application in `src/main/resources/static/app`.

```sh
export JAVA_HOME="$(brew --prefix openjdk@25)/libexec/openjdk.jdk/Contents/Home"
export PATH="$JAVA_HOME/bin:$(brew --prefix postgresql@18)/bin:$PATH"
export SPRING_PROFILES_ACTIVE=local
export DB_URL=jdbc:postgresql://localhost:5432/answer_scripts
export DB_USERNAME=answer_app
read -s DB_PASSWORD
export DB_PASSWORD
echo
read -s DEMO_SCANNER_PASSWORD
export DEMO_SCANNER_PASSWORD
echo
read -s DEMO_UPLOADER_PASSWORD
export DEMO_UPLOADER_PASSWORD
echo
read -s DEMO_SUPER_ADMIN_PASSWORD
export DEMO_SUPER_ADMIN_PASSWORD
echo
mvn spring-boot:run
```

Keep this Terminal window open while using the app. Press `Control-C` to stop it.

## Accounts

The Super Admin creates each Branch Examination Controller in Users and assigns one configured branch. A branch controller imports faculty with required `name,email` and optional `designation` CSV columns. The server derives the branch from the signed-in account, generates a unique username from the email local part, and uses the assigned branch as the new profile's primary department. New faculty accounts receive a one-time temporary password and can sign in with either username or email and the same password; they must change the temporary password at first login.

## Current status

Each implemented phase's checks and boundaries are kept in a separate file:

- [Phase 38 checks and boundaries](docs/checks/phase-38.md)
- [Phase 39 checks and boundaries](docs/checks/phase-39.md)
- [Phase 40 checks and boundaries](docs/checks/phase-40.md)
- [Phase 41 checks and boundaries](docs/checks/phase-41.md)
- [Phase 43 checks and boundaries](docs/checks/phase-43.md)
- [Phase 44 checks and boundaries](docs/checks/phase-44.md)

## Endpoint access review

All authenticated access below requires an enabled account. Unlisted routes require authentication by default.

| Page or endpoint | Allowed role(s) | Extra check |
|---|---|---|
| `/`, `/actuator/health`, `/login` | Public | Health reports application and PostgreSQL status. |
| `/csrf` | SCANNER, EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER, SUPER_ADMIN, FACULTY | Requires an authenticated session. |
| `/upload.html`, `GET /api/submissions/open-exams`, `GET /api/submissions/exam-filters`, `POST /api/submissions` | SCANNER | Upload stores the authenticated scanner user ID; open exams and exact exam/paper pairing are rechecked. A successful upload opens student confirmation. |
| `/confirm-student.html`, `/api/submissions/{id}/student-confirmation/**` | SCANNER | Submission lookup and first-page access require the owning scanner; confirmation stores the student, confirmer, time, and acknowledged warnings. |
| `GET /api/submissions`, `/submissions.html`, and `/api/submissions/{id}/pages/{page}/image` | SCANNER | Returns own submissions only; unconfirmed submissions link to confirmation; page lookup checks submission, page, and scanner ownership. |
| `/submissions.html`, `/browse.html`, `/api/submission-browser/**` | SCANNER, EXAM_CONTROLLER, SUPER_ADMIN | Submission browsing accepts `page` (default 0) and `size` (default 50, maximum 200) with server-side limits. Student details and counts follow scanner ownership. Processing stage, job state, and failure reason are returned only to Exam Controllers and Super Admins. |
| `POST /api/submission-browser/submissions/{id}/student-link/**` | EXAM_CONTROLLER | Corrections recheck the roll number and required warnings; every changed link records old/new students, actor, and time. |
| `/app/#/workspace/exams` (`/exams.html` redirects), basic `/api/exams` routes | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Branch controller can create and update exams only in the account's assigned branch; lists, reference data, and subject offerings are branch-filtered. Global Exam Controller retains all-branch access. |
| `/api/exams/{examId}/question-papers` | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Upload checks the exam's branch in the service. |
| `/api/exams/{examId}/choice-rules` | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Branch controller can edit choice rules only for exams in the account's assigned branch; the service checks exam scope. |
| `/api/exams/*/final-marks.csv`, `/api/exams/final-marks/**`, `/api/review-assignments/**` | EXAM_CONTROLLER | Assignments, corrections and final-mark exports remain in the global Exam Controller workflow. |
| `/roll-call.html`, `GET /api/roll-call/exams/{examId}` and `/api/roll-call/exams/{examId}/students/{studentId}` | EXAM_CONTROLLER, SUPER_ADMIN | Exam Controller can review and follow exam-scoped roll-call links; Super Admin is read-only. SCANNER and other roles are refused. Lists are paginated. |
| `/my-reviews.html`, `GET /api/my-reviews` | FACULTY | Lists only the signed-in faculty member's active assignments, without student identity. |
| `/my-review.html`, `GET /api/my-reviews/{submissionId}`, `GET /api/my-reviews/{submissionId}/pages/{page}/image`, `POST /api/my-reviews/{submissionId}/marks`, `POST /api/my-reviews/{submissionId}/marks/batch`, `POST /api/my-reviews/{submissionId}/approve` | FACULTY | Requires an active assignment for the signed-in faculty member. First open snapshots the latest successful marking run. Per-question edits accept an optional reason. Batch submission requires every saved rubric unit, records each change, and finalizes marks using the saved choice rules. Mark edits and approval are refused after finalization. |
| `/review-result.html`, `GET /api/review-results/{submissionId}` | FACULTY, EXAM_CONTROLLER, SUPER_ADMIN | Faculty must own the active assignment. The Exam Controller and Super Admin can read finalized results; only the Exam Controller can correct marks. Results contain no student identity. |
| `POST /api/review-results/{submissionId}/marks` | EXAM_CONTROLLER | Requires approved final marks and a reason; correction updates `final_marks`, recalculates totals, and appends to `mark_changes`. |
| `/question-paper.html`, `/api/question-papers/**` | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Branch controller sees papers only for assigned-branch exams; upload checks branch scope. Paper rows are tied to their exam; no direct PDF download route. |
| `/rubric.html`, `/api/rubrics/**` | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Branch controller lists, views, and edits rubrics only for assigned-branch exams; the service checks exam scope. |
| `/students.html`, `GET /api/students`, `GET /api/students/imports`, `POST /api/students/imports` | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Branch controller sees and imports only the assigned branch; CSV rows for another branch are rejected. Imports never delete students. |
| `GET /api/students/groups`, `GET /api/students/roster`, `PUT /api/students/{id}`, `DELETE /api/students/{id}` | EXAM_CONTROLLER, BRANCH_EXAM_CONTROLLER | Branch scope applies to browsing and changes. Updates check the last change time; deletion is limited to records without submission or correction links. Changes are recorded. |
| `/app/#/workspace/faculty` (`/faculty.html` redirects), `/api/faculty/**` | BRANCH_EXAM_CONTROLLER | Only Branch Examination Controllers can list or import faculty; other roles receive 403. Faculty profiles are restricted to the assigned branch. Imports require `name,email`, accept optional `designation`, and derive branch and primary department from the controller's account. Usernames are generated uniquely; faculty can sign in with username or email and the same password. New accounts receive a one-time temporary password and must change it before using the app. CSV imports are limited to 3 requests per minute per actor. |
| `/branch-submissions.html`, `/api/branch-submissions/**` | BRANCH_EXAM_CONTROLLER | Exam and submission lookups are restricted to the signed-in account's branch; the dashboard shows year → exam, roster counts, missing/unlinked counts and paginated submission/processing statuses. |
| `/app/#/workspace/system` (`/settings.html` redirects), `/api/settings/**`, `/api/admin/**` | SUPER_ADMIN | Provider keys remain in environment configuration. Admin system status reports current JVM values. |
| `/app/#/workspace/users` (`/users.html` redirects), `/api/users/**` | SUPER_ADMIN | Includes the latest 50 user-management audit entries; last enabled Super Admin cannot be disabled. Password resets are limited to 3 requests per minute per actor. |
| `/processing.html`, `GET /api/processing/dashboard`, `GET /api/processing/jobs` | EXAM_CONTROLLER, SUPER_ADMIN | Processing counts, paginated job history, and exam progress; retry capability is shown only to the Exam Controller. |
| `GET /api/transcriptions/jobs/{jobId}` | EXAM_CONTROLLER, SUPER_ADMIN | Read-only job status; SCANNER is refused. |
| `POST /api/processing/jobs/{jobId}/retry` | EXAM_CONTROLLER | Only failed jobs can be retried; each failed job has at most one retry row, and history is retained. |
| `/app/#/workspace/read-mark` for EXAM_CONTROLLER and `/app/#/workspace/saved-results` for SUPER_ADMIN (`/transcription.html` redirects by role), `GET /api/transcriptions/**`, `GET /api/marking/**` | EXAM_CONTROLLER, SUPER_ADMIN | Super Admin is read-only; Exam Controller can review saved results and inputs. |
| `POST /api/transcriptions/submissions/{submissionId}/read`, `POST /api/marking/submissions/{submissionId}/runs`, `POST /api/marking/submissions/{submissionId}/rubric-runs` | EXAM_CONTROLLER | Queues reading or either marking mode; SUPER_ADMIN and SCANNER are refused. |
| `/app/#/change-password` (`/change-password.html` redirects), `POST /api/auth/change-password` | All authenticated roles | Verifies the current password and password rules. |
| `POST /login`, `POST /logout` | Public login; authenticated users may log out | Login accepts username for all roles and email for Faculty accounts. Login is limited to 5 attempts per 15 minutes per client IP. Exceeded limits return HTTP 429 with `Retry-After`. Disabled accounts cannot authenticate; disabled sessions are invalidated on their next request. |

Student roster records are not sent to an AI provider. Reading requests contain the submitted page images and reading instructions; marking requests contain saved answer text, question-paper pages, and (when used) the saved rubric. AI roll-number suggestions are deferred with optional Phase 28.
