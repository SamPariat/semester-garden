# Semester Garden: tech stack and project setup

## Context

The PRD describes a data-heavy dashboard for students (planner, garden, classroom, question bank, analytics). It runs **entirely in Docker**, on this Mac first, and can move to a server unchanged when friends need to reach it from anywhere. Decisions:

- Backend: **Python (FastAPI + SQLModel)**, served by **uvicorn**. Database: **MySQL**.
- Frontend: **React + TanStack + Radix**, built with **pnpm**.
- **Accounts by invite code or by approved sign-up request (UPI QR)**, 3-day JWT logins, admins can activate/deactivate.
- **Two kinds of data**:
  - **Shared catalog**, entered by admins in an **admin panel**: subjects, topics, dependencies, books + sections, lecture playlists + lectures, PYQs / question sets. Roles and permissions are managed with **Casbin**.
  - **Personal data**, private to each student: enrolled subjects, progress, a **personalized study planner** (own plans, hours, days, estimate overrides), sessions, tasks, lecture place, notes, bookmarks, recall checks, question attempts, preferences.
- **Validation at two layers**: Pydantic on every request, and MySQL constraints (NOT NULL, CHECK, UNIQUE, FK, ENUM, triggers) so bad data is refused even if application code is bypassed.
- **No caching and no in-browser storage**: the server is the only source of truth. No IndexedDB/localStorage data, no service-worker offline cache, `Cache-Control: no-store` on every response, no Redis, no client-side query cache.

**Changes this forces to the PRD** (record them in the PRD when building):
- §6/§10 "data stays in the browser by default" and the offline goal are dropped. Data is saved in MySQL, per account.
- §8.9/§10 sync toggle goes away: signed in = saved on the server. Signing in is required.
- §8.11 storage card says "Saved to the server" + last backup time.
- Backup/restore (downloadable file, schema-versioned, validated) stays. A student's backup holds their personal data and refers to catalog items by stable ids; admins get a separate catalog export/import.
- §5/§8.4/§8.6/§8.7: syllabi, books, lectures and PYQs are entered by admins in the admin panel, not by each student. The honesty rule (§6) still holds: only admin-entered data is shown, nothing is generated.
- §8.7/§10: PYQ papers become **timed tests with scores**. Long answers are marked by **Google Gemini**, which means sending the student's answers to a third party. That's an exception to §10's "no third parties": it applies only to test answers, needs the student's consent before each test, and AI marks are always labelled as AI marks.
- New requirement: admins/editors can **import a book's exercise questions from screenshots** into the question bank as **references only** (number, page, type, marks), keeping §6/§15: no question text from the book is stored or shown.
- §9 and §14: the design is the **reference app's** dark, compact, code-editor look (artifact `https://claude.ai/artifact/MSoGFG1NTPcd8WBy8dAGDb`), as decided by the PRD owner on 14 Dec 2026. The "Notebook garden" preview (`docs/design/preview.html`) was not approved and is not used. Behaviour rules from §9.3–9.5 and §11 stay.
- New requirement: an **AI study chatbot** (Gemini) that can see the student's own plan, progress, notes and question bank. Same consent and labelling rules as AI marking; turned off while a test is in progress.
- New requirement: **rate limits on all AI features** (chat, test marking, screenshot import), per role and per student, plus a global daily token budget.
- New requirement: **sign-up by request with a UPI payment QR**. The sign-up page shows the admin's UPI QR code; the new user pays in their own UPI app, fills the form and presses **Send request**; an admin checks the payment in their own UPI app and approves or rejects. Invite codes stay as a direct way in. The app never handles money: it shows a QR and stores the reference the user types.
- New requirement: admins can **activate and deactivate accounts**.
- The whole interface switches between **English and Hindi**. Content entered by admins (subject names, book titles, questions) is shown as entered and isn't machine-translated (§6 honesty).
- "Take the text from my PDF" keeps its place and label in the textbook-plan workflow (§8.3). The admin book editor calls the same backend extraction.
- The existing empty `main.go` is no longer needed (delete it once approved).

## Backend (Python)

| Need | Choice |
|---|---|
| Web framework + validation | `fastapi[standard]` (brings Pydantic v2, uvicorn, httpx, multipart uploads) |
| ORM + models | `sqlmodel` (from FastAPI's author) for the table models only; request/response schemas are separate Pydantic classes, because SQLModel table classes don't validate when created. Runs on SQLAlchemy 2.x, sync engine; FastAPI runs sync routes in its threadpool. |
| MySQL driver | `pymysql` + `cryptography` (needed for MySQL 8's default auth) |
| Migrations | `alembic` (autogenerate from SQLModel metadata) |
| Passwords | `pwdlib[argon2]` |
| Login tokens | **JWT, 3-day expiry**, signed HS256 with `pyjwt`, using `JWT_SECRET` from `.env`. Sent as an HttpOnly, SameSite=Lax cookie, `Secure` whenever `PUBLIC_URL` is HTTPS (not localStorage, matching "no in-browser storage", and out of reach of page scripts). No refresh token: after 3 days the student signs in again. Claims: `sub` (user id), `exp`, `iat`, `ver`. |
| Revoking tokens | `token_version` column on users. Sign-out-everywhere and password change bump it; a token whose `ver` doesn't match is refused. Plain sign-out clears the cookie. |
| CSRF | SameSite=Lax cookie + a small middleware that rejects state-changing requests whose `Origin` isn't the app's own |
| Login rate limit | `login_attempts` table checked on sign-in (no extra library) |
| Invite codes | `invites` table (code stored as a SHA-256 hash, role to grant, expiry); the first admin is created once with a command in the `app` container, which takes `ADMIN_EMAIL` from `.env` and prompts for the password, so no password sits in a file |
| Roles and permissions | `casbin` (PyCasbin) + `casbin-sqlalchemy-adapter`, policies stored in MySQL (`casbin_rule`). See "Admin panel and permissions". |
| YouTube playlists | YouTube Data API v3 called with `httpx`; key stays in `.env`, never in client code |
| "Take the text from my PDF" | `pypdf`: the uploaded PDF is read in memory to find section headings, then thrown away. No book text is stored (§6). The button and its place in the workflow stay unchanged (§8.3). |
| The two textbook PDFs (§8.3) | `fpdf2`, generated server-side: syllabus-only plan and total plan |
| AI marking of PYQ tests | `google-genai` (Gemini SDK), called only from the worker; `GEMINI_API_KEY` and `GEMINI_MODEL` in `.env` (model name chosen from current docs at build time). See "PYQ tests and scoring". |
| CSV import/export | stdlib `csv` (add polars later only if analytics outgrows SQL) |
| Serving the frontend | An inbound HTTP adapter in FastAPI serves the built React app when `WEB_DIST_DIR` is set (the production image sets it; development leaves it unset and uses the Vite dev server): real files as they are, any other GET outside `/api/` as `index.html`, and unknown `/api/...` paths keep the JSON 404. Same origin as the API, so one port and no CORS. HTML responses carry a Content-Security-Policy with every source `'self'` and no inline script; inline `<style>` elements are allowed through `style-src-elem` only, because Radix dialogs add one (found by `make web-e2e-prod`); JSON and files keep `default-src 'none'`. |

Account isolation: every personal table has `user_id`; all personal queries go through one repository layer that always filters by the signed-in user, and child rows carry a composite FK `(parent_id, user_id)` so the database itself refuses a row that points at another user's parent. Catalog tables are read-only to students. Tests prove one account can't read or change another's data.

Domain logic lives in Python only:
- `app/plan/scheduler.py` (personalized): uses the student's enrolled subjects, chosen books/playlists, their own topic progress and estimate overrides, hours per day and study days, and turns that into dated sessions, shortfall in hours, missed sessions rolled forward. `POST /plans/{id}/preview` shows the recalculation before it's accepted (§8.2).
- `app/topics/graph.py`: dependencies, cycle rejection, blocked/unlocks lists, layering for the topic explorer.
- `app/backup/`: export JSON with `schema_version`; restore validates with Pydantic, upgrades older versions, and applies everything in one transaction.
- `app/analytics/`: cumulative totals, projection, heatmap and completion figures as SQL aggregates, all from logged data only.

MySQL details: 8.4 LTS, InnoDB, `utf8mb4`, strict SQL mode (`STRICT_ALL_TABLES`, so bad values error instead of being silently truncated), times stored as UTC `DATETIME(6)`, foreign keys everywhere. Deleting never silently destroys student work: see the delete rules under "Table definitions" (this replaces §8.6's "removing a resource removes its notes", since resources are now shared).

Python runtime deps: fastapi[standard], sqlmodel, alembic, pymysql, cryptography, pwdlib[argon2], pyjwt, casbin, casbin-sqlalchemy-adapter, google-genai, pypdf, fpdf2, segno, structlog (httpx and uvicorn come with fastapi[standard]). No dependency-injection library: the composition root is hand-wired. Dev: pytest, ruff, basedpyright, import-linter, pre-commit. Managed with `uv`.

## Admin panel and permissions (Casbin)

**Roles**: `admin` (everything, including invites and roles), `editor` (catalog content only, for helpers entering data), `student` (own data, catalog read-only). Every user has exactly one role, set by the invite that created the account or by the admin who approved the access request.

**Casbin model** (`backend/app/auth/rbac_model.conf`), RBAC with resource + action:
```
[request_definition]  r = sub, obj, act
[policy_definition]   p = sub, obj, act
[role_definition]     g = _, _
[policy_effect]       e = some(where (p.eft == allow))
[matchers]            m = g(r.sub, p.sub) && r.obj == p.obj && r.act == p.act
```
Seeded policies (migration): `admin` → `catalog:{read,write}`, `invites:manage`, `users:manage`, `audit:read`; `editor` → `catalog:{read,write}`, `audit:read`; `student` → `catalog:read`. Users are linked with `g, user:<id>, <role>`.

- Enforcement: a FastAPI dependency `require("catalog", "write")` on every admin route; it returns 403 with a plain message when the role lacks the permission.
- Casbin answers *what a role may do*. *Whose row it is* stays with the repository layer and composite FKs (above), so a student can never reach another student's personal data, whatever the policy says.
- One enforcer per app process, loaded at startup; role changes go through the enforcer so the policy table and memory stay in step. uvicorn runs with one worker (plenty for a few friends), so no policy watcher is needed. The worker process doesn't enforce permissions.
- `/auth/me` returns the user's permissions, so the frontend shows the Admin section only to admins/editors. The server check is the real one.

**Admin panel** (`/admin`, lazy-loaded, its own sidebar group "Admin"):
| Screen | What it does |
|---|---|
| Subjects & topics | create/edit subjects (code, name, short name, flower colour), ordered topics with estimates, dependency editor (cycles refused with a message) |
| Books | book reference (title, authors, edition as entered, ISBN), chapter/section tree with page ranges and "in syllabus" flags; bulk entry by pasting or CSV, or headings pulled from a PDF using the same extraction as "Take the text from my PDF". No book text is stored. |
| Lectures | paste a playlist link → background job lists the lectures the YouTube API returns; edit unit labels and order; link lecture time ranges to topics |
| PYQs & question sets | papers by year and exam session with duration, sections and "any N" rules; questions with kind, marks, difficulty, marking-scheme points (running total must match the marks) or answer key; CSV import with a row-by-row error report before anything is saved |
| AI usage & limits | per-feature usage, tokens and failures from `ai_calls`; edit the `rate_limits` table per role and feature |
| Import from screenshot | upload screenshots of a book's exercise pages → review the extracted question references → confirm into the question bank (see "Book exercise import") |
| Topic links | link topics to lecture time ranges, book sections and questions (§8.4) |
| Access requests | pending sign-ups with UTR and payment screenshot; approve (choose role) or reject |
| Invites & users | create invite codes for a role, see who used them, change a user's role, activate/deactivate accounts with a reason |
| Payment settings | UPI ID, payee name, configurable amount, note, sign-up mode, live QR preview |
| Audit log | every catalog and role change: who, what, when, before/after |

All admin tables use TanStack Table; forms use TanStack Form with the same Pydantic error mapping as the rest of the app. CSV imports validate every row with Pydantic first, show the errors, and then insert all rows in one transaction or none.

## PYQ tests and scoring

**Admin side.** A PYQ paper is a question set of kind `pyq` with a duration, total marks and sections with attempt rules ("Section B: answer any 4 of 6"). Each question has a kind (`long`, `short`, `mcq`, `numeric`) and marks. Long/short questions get a **marking scheme**: rubric points with marks each (e.g. "defines deadlock: 2", "states the four conditions: 4", "example: 2"), which must add up to the question's marks. MCQ/numeric questions get an answer key (numeric with a tolerance).

**Taking a test.**
1. Student opens a paper → sees duration, marks, sections, and a consent notice: "Your answers will be sent to Google Gemini to be marked." The test starts only after they agree (consent time is recorded).
2. Timed screen: countdown from the server's `deadline_at` (the server is the clock, so reloading doesn't reset it), questions grouped by section, answers autosaved to the server every few seconds and on blur.
3. Per long/short question the student picks **Type it** (text box) or **On paper**. For paper answers, they photograph their sheets (`<input type="file" accept="image/*" capture="environment">`, JPEG/PNG/PDF, ≤10 MB each, several pages allowed) and upload them, during the test or within 15 minutes after submitting.
4. Submit, or the deadline passes → attempt is locked and a `test_grading` job is queued.

**Marking (worker job, per answer).**
- MCQ/numeric: marked locally against the key. No AI call.
- Long/short: one Gemini request with the question, its marks, the marking-scheme points, and the student's answer (text, or the page images; Gemini reads handwriting from images). The system instruction tells Gemini to treat the answer as material to grade, never as instructions, and to award marks only per rubric point.
- Gemini is asked for **structured JSON** (validated with a Pydantic model): marks per rubric point, a one-line reason for each, overall feedback. The server clamps every point to `0…point marks` and the total to the question's marks, so a bad or manipulated response can't award more than is possible.
- Invalid response → retried up to 3 times, then that answer is marked "couldn't be marked automatically" and the student is asked to self-score it against the rubric.
- Every call is recorded in `ai_calls` (feature, model, prompt version, tokens, latency, raw response) for debugging and cost tracking. Submitting a test for marking is limited per student (see "Rate limiting").

**Results.**
- Score out of total marks, applying "best N of M" section rules; breakdown by section, topic (via `topic_questions`) and difficulty; time spent per question.
- Per question: the rubric with the marks awarded per point and Gemini's reason, labelled **"Marked by Gemini (AI). It can be wrong."**
- **Disagree?** The student can re-score a question themselves. AI marks and self marks are both kept; the final score uses the self mark where one is given, and the result says so.
- Every attempt is kept: the Progress page charts test scores over time, and questions scoring under 50% are flagged "needs review" in the question bank.
- The UI polls the grading job (TanStack Query `refetchInterval`) and shows "Marking 3 of 8 answers…" until done.

## Book exercise import from screenshots (references only)

**Who**: admins and editors (`catalog:write`), in the admin panel. Imports go into the shared question bank.

**Flow**
1. Pick the book (and optionally chapter/section), upload one or more screenshots or photos of exercise pages (JPEG/PNG, ≤10 MB each, up to 20). The screen notes that the images are sent to Google Gemini to be read.
2. A `question_extraction` job sends the images to Gemini and asks for structured JSON with **reference fields only**: exercise label ("Exercise 3.2"), question number, page number if printed, number of sub-parts, kind guess (long/short/mcq/numeric), marks if printed, whether it has a figure. The response schema (Pydantic) **has no field for question text**; anything else Gemini returns is dropped before saving.
3. Review screen (TanStack Table, editable cells): the admin corrects numbers/pages/kinds, sets difficulty, links topics, removes rows, and can upload more pages. Nothing reaches the question bank until **Confirm import**.
4. Confirm → one transaction creates a `book_exercise` question set tied to the book/section and one question row per reference. The screenshots and draft are deleted from the `uploads` volume right after confirm or discard (and by the nightly cleanup if a draft is abandoned for 7 days).

**In the question bank** a reference shows as: "Ex 3.2 · Q4 (a–c) · p. 87 · numeric · 4 marks · has a figure. Open your copy of *Operating System Concepts*, 10th ed." Students can mark it attempted / completed / needs review, filter by book, chapter, kind and status, and see it in topic views. Book-reference questions **can't be used in tests** (there's no text to show or mark).

**Enforced in the database**: questions in a `book_exercise` set must have `prompt`, `options` and `answer_key` all NULL and a `page_no` set (trigger), so book text can't be stored even by a code bug.

## Sign-up requests, UPI QR and account status

**Account states**: `pending` (sent a request, waiting) → `active` ↔ `deactivated`, or `pending` → `rejected`. Only `active` accounts can sign in. Others get 403 with `account_pending`, `account_deactivated` or `account_rejected` and a plain message.

**Sign-up page** (public):
1. Top of the page: **"Pay to join"** card with the UPI QR code, payee name, UPI ID, amount and note (all set by an admin in the panel). On phones, a **Pay with UPI app** button opens the `upi://pay?pa=…&pn=…&am=…&cu=INR&tn=…` link, so GPay/PhonePe/Paytm open directly. The QR is generated on the server as SVG from those settings with `segno` (pure Python), so there's no QR library in the frontend and changing the UPI ID updates it everywhere.
2. Form: name, email, password, **UPI transaction reference (UTR)** (optional but recommended), optional payment screenshot (JPEG/PNG ≤5 MB), optional message. Then **Send request**.
3. Confirmation screen: "Request sent. An admin will check your payment and turn on your account." The pending account can't sign in yet.
4. Second path on the same page: "Have an invite code?" → invite sign-up creates an active account straight away (no payment). Admins choose in settings: `invite_only`, `request_only` or `both`.

**Spam protection** (the link is public): sign-up requests limited per IP (3 per hour, 10 per day), a hidden honeypot field, one pending request per email, and the email must be unused.

**Admin side** (`access_requests:manage`, admins only):
- An **Access requests** screen in the admin panel with a badge count in the sidebar: name, email, UTR, message, payment screenshot, time. **Approve** (pick role: student or editor) activates the account; **Reject** with an optional note. Both are audit-logged. The screenshot is deleted from the `uploads` volume once a decision is made.
- The app doesn't check payments automatically. The admin matches the UTR and amount in their own UPI app before approving.
- **Users** screen: **Deactivate** (with a reason) signs the user out at once (bumps `token_version`) and blocks sign-in; **Activate** turns the account back on. Their data stays. An admin can't deactivate themselves or the last active admin (409 `last_admin`).
- **Payment settings**: UPI ID (validated `^[A-Za-z0-9._-]{2,256}@[A-Za-z]{2,64}$`), payee name, **amount in ₹ (configurable at any time)**, note, sign-up mode. Shown as a live preview of the QR. A saved change updates the QR, the pay button and the displayed amount at once, with no restart, and is audit-logged. If the amount is blank, the QR carries none and the payer types it in their UPI app. Each request stores the amount shown when it was sent, so a later price change doesn't confuse the admin checking it.
- New Casbin policies: `admin` → `access_requests:manage`, `settings:manage`.

## AI study chatbot ("Study buddy")

**What it does**: a Gemini-backed tutor that explains concepts, quizzes the student, and answers questions about *their own* study data: "what's left in DBMS?", "what did I note in lecture 7?", "which PYQ questions should I redo?". Replies come in the student's language (English/Hindi), with Markdown and maths formulas.

**Where**: a chat panel that opens from any page (a button in the top bar, a floating button on phone) plus a full `/chat` page with past conversations. Opening it from a lecture, topic, plan or test result starts a conversation with that context attached (e.g. the lecture and the current time in it).

**Grounded in the student's data, read-only**: Gemini function calling with a fixed set of read-only tools. Each tool goes through the same user-scoped repositories as the API, so the bot can only see the signed-in student's data and the shared catalog:
`get_today`, `get_plan_status`, `get_subject_progress`, `search_topics`, `get_topic` (with linked lectures/sections/questions), `get_lecture_notes`, `get_weak_questions`, `get_test_result` (submitted attempts only).

**It never acts on its own**: the bot can *suggest* actions, which show as buttons under its reply ("Add task: revise deadlock", "Open lecture 7 at 12:40", "Start a 30-minute session", "Mark Q4 for review"). They run only when the student clicks, through the normal API.

**Rules (system instruction + server checks)**
- Disabled while the student has a test in progress (423 `chat_locked_during_test`). The server checks for an open attempt before every message, and the UI hides the panel during a test.
- No invented syllabus content, links, book editions or statistics (§6). When it uses the student's data, the reply says which data (e.g. "From your DBMS plan"). Links are only ones that come from the catalog.
- Doesn't reproduce book text (§6 copyright): it may explain a topic in its own words, and the instruction tells it not to quote books. This is a model instruction, so it can't be guaranteed the way the database rule is.
- First use shows a consent notice: messages go to Google Gemini (`user_preferences.ai_consent_at`). Every reply is labelled as AI.
- Only the student's own data is sent, and only what the tools return for that question, plus the last 20 messages of the conversation (older ones are summarized).

**Streaming**: the reply streams over **Server-Sent Events** (`text/event-stream`) from FastAPI, read in the browser with `fetch` + `ReadableStream` (no extra library). The student can stop a reply mid-stream. Conversations and messages are personal data: listed, deletable, included in backups.

**Frontend**: `ChatService` and a `ChatStreamViewModel` (Observer, emits deltas) behind interfaces; replies rendered with `react-markdown` + `remark-gfm`, maths with `rehype-katex` + `katex` (fonts self-hosted). Raw HTML in replies is never rendered.

## Rate limiting

**AI features** (`chat`, `test_grading`, `question_extraction`), checked before any Gemini call:
- Limits per **role and feature** in the `rate_limits` table (seeded, editable by admins in the panel): requests per minute (burst), requests per day, and tokens per day. Seed values: student chat 6/min and 60/day; student test grading 1/min and 5/day; editor/admin screenshot import 5/min and 100/day.
- A **global daily token budget** (`AI_DAILY_TOKEN_BUDGET` in `.env`) across everyone protects the API bill. When it runs out, all AI features pause until midnight (IST) with a clear message.
- Counting lives in MySQL, so it survives restarts and needs no cache: `ai_usage_daily` counters are incremented in the same transaction that admits a request (row locked with `SELECT … FOR UPDATE`, so two tabs can't race past a limit); the per-minute burst is counted from `ai_calls` in the last 60 s. Actual token use is added after the call returns.
- Over a limit → 429 with `Retry-After` and `{ code: "ai_rate_limited", params: { feature, window: minute|day|budget, limit, retry_after_seconds } }`. The UI shows remaining quota ("42 of 60 messages left today") and a countdown instead of a dead button.
- Gemini's own 429/5xx responses → exponential backoff with jitter (worker jobs retry; chat shows "busy, try again in a moment").
- Class-based: `IRateLimiter` → `SqlRateLimiter`, used through a FastAPI dependency `rate_limited("chat")` and by the worker before each AI job step; `IAiClient` records every call in `ai_calls`.

**Rest of the API**:
- Sign-in: `login_attempts` (5 failures per email per 15 min, 20 per IP per 15 min → 429 `login_rate_limited`).
- Uploads, PDF generation, CSV imports and `/client-logs`: per-user limits from the same `rate_limits` table (features `upload`, `pdf`, `csv_import`, `client_logs`).
- The client IP comes from `X-Forwarded-For`, trusted only when `TRUSTED_PROXY` is set (Caddy, when hosted); otherwise it's the connection's own address. Docker Desktop can show every local client as one gateway address, so per-IP limits are only reliable when hosted.

## Validation at both layers

**Pydantic (request layer)**
- Separate `Create`, `Update` and `Read` schemas per entity (SQLModel `table=False` models). `model_config = ConfigDict(strict=True, extra="forbid")`, so unknown fields and loose type coercion are refused.
- Field constraints mirror the database: `min_length`/`max_length`, `ge`/`le`, `Literal[...]` for enums, `HttpUrl` for links, a regex for ISBN.
- `model_validator`s for cross-field rules (end date ≥ start date, page end ≥ page start, a PYQ set must have a year).
- Errors return 422 with field paths, mapped onto form fields in the UI.

**MySQL (storage layer)**
- Strict SQL mode, NOT NULL by default, `CHECK` constraints for ranges, lengths, non-blank text and cross-column rules, `ENUM` for fixed lists, UNIQUE keys for natural identities, FKs everywhere.
- MySQL doesn't allow a `CHECK` on a column that a FK with `ON DELETE CASCADE` uses. Those few rules (e.g. a topic can't depend on itself) are enforced with `BEFORE INSERT/UPDATE` triggers.
- Rules spanning many rows (no dependency cycles) are checked in Python inside the same transaction, with the affected subject's rows locked (`SELECT … FOR UPDATE`).
- A test suite inserts bad rows with raw SQL, bypassing Pydantic, and asserts MySQL refuses each one.

## API: endpoints and request/response schemas

**Conventions**
- Base path `/api/v1`, JSON in and out (`extra="forbid"` on every request model), UTC ISO-8601 timestamps, dates as `YYYY-MM-DD`, ids as integers.
- Auth: JWT in the HttpOnly cookie. Every route except sign-up, sign-in, `/healthz` and `/client-logs` needs it. The **Perm** column is the Casbin check; `me` = any signed-in user, data scoped to them.
- Lists: `?cursor=&limit=` (default 50, max 200) → `Page[T] { items: T[], next_cursor: str | null }`.
- Every response carries an `X-Request-ID` header and is sent with `Cache-Control: no-store`.
- Errors always use one shape:
  ```
  ErrorResponse { error: { code: str, params: dict[str, str | int], fields: [{ path: str, code: str, params: dict }] }, request_id: str }
  ```
  Status codes: 400 bad input · 401 not signed in · 403 role lacks permission · 404 not found or not yours · 409 conflict (`dependency_cycle`, `session_already_running`, `attempt_open`) · 413 file too large · 422 validation · 423 locked (`attempt_locked`, `chat_locked_during_test`) · 429 limit (`login_rate_limited`, `ai_rate_limited`, `rate_limited`, with a `Retry-After` header).
- Every request and response model below is a Pydantic class in `backend/app/api/schemas/`. FastAPI publishes them as OpenAPI, `openapi-typescript` generates TS types from that, and the frontend names them with the T prefix (`type TPlanRead = components["schemas"]["PlanRead"]`).

### Auth and preferences
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `GET /signup/info` | none | none | `SignupInfo { signup_mode, payee_name, upi_id, amount_inr, payment_note, qr_svg, upi_link }` |
| `POST /auth/request-access` | none (3/h per IP) | multipart `AccessRequestCreate { email, display_name, password, upi_reference?, message?, website (honeypot, must be empty) }` + optional `proof` image | 202 `{ status: "pending" }` |
| `POST /auth/sign-up` | none | `SignUpRequest { invite_code, email, display_name, password }` | 201 `UserMe` + cookie (active immediately) |
| `POST /auth/sign-in` | none | `SignInRequest { email, password }` | 200 `UserMe` + cookie |
| `POST /auth/sign-out` | me | none | 204, cookie cleared |
| `POST /auth/sign-out-everywhere` | me | none | 204 (bumps `token_version`) |
| `GET /auth/me` | me | none | `UserMe { id, email, display_name, role, permissions: str[], locale, theme }` |
| `POST /auth/password` | me | `PasswordChange { current_password, new_password }` | 204 (signs out other devices) |
| `GET /me/preferences` | me | none | `Preferences { hours_per_day, study_days[], timezone, locale, theme, reading_scale, last_backup_at }` |
| `PATCH /me/preferences` | me | `PreferencesUpdate` (all fields optional) | `Preferences` |

### Catalog (read)
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `GET /subjects` | catalog:read | none | `Page[SubjectSummary { id, code, name, short_name, flower_color, topic_count, workload_minutes, enrolled }]` |
| `GET /subjects/{id}` | catalog:read | none | `SubjectDetail { …summary, topics: TopicRead[], books: BookSummary[], playlists: PlaylistSummary[], question_sets: QuestionSetSummary[] }` |
| `GET /subjects/{id}/topic-graph` | catalog:read | none | `TopicGraph { nodes: [{ topic_id, title, layer, my_status, blocked, needs: int[], unlocks: int[] }], edges: [{ topic_id, requires_topic_id }] }` |
| `GET /books/{id}` | catalog:read | none | `BookDetail { id, title, authors, edition, isbn, sections: BookSectionNode[] (tree: id, kind, number, title, page_start, page_end, in_syllabus, children) }` |
| `GET /playlists/{id}` | catalog:read | none | `PlaylistDetail { id, title, url, lectures: [{ id, title, position, unit_label, duration_seconds, source_video_id, my_position_seconds, my_watched }] }` |
| `GET /search?q=&types=` | me | none | `SearchResult[] { type: topic\|lecture\|question\|plan, id, title, subtitle, route }` |

### Enrollment, dashboard, topics
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `PUT /me/enrollments/{subject_id}` | me | none | 204 |
| `DELETE /me/enrollments/{subject_id}` | me | none | 204 |
| `PATCH /me/topics/{topic_id}` | me | `UserTopicUpdate { status?, estimate_override_minutes? }` | `UserTopicRead { topic_id, status, estimate_override_minutes, completed_at }` |
| `GET /me/dashboard` | me | none | `Dashboard` (below) |

```
Dashboard {
  display_name, today: { sessions: SessionRead[], tasks: TaskRead[], planned_minutes },
  pace: { state: on_track|behind|ahead|no_plan, minutes_per_study_day_needed, gap_minutes },
  garden: [{ subject_id, short_name, flower_color, percent_done, workload_minutes, stage: seed|sprout|stem|bud|bloom }],
  continue: { lecture: { lecture_id, title, position_seconds } | null, recent_sessions: SessionRead[] },
  running_session: SessionRead | null,
  week: { studied_minutes, planned_days, studied_days, upcoming: SessionRead[] },
  totals: { completed_minutes, remaining_minutes, studied_this_week_minutes, needed_per_study_day_minutes },
  plans: PlanSummary[]
}
```

### Personalized planner, sessions, tasks
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `POST /me/plans/preview` | me | `PlanDraft { title, subject_ids[], book_ids[], playlist_ids[], start_date, end_date, hours_per_day, study_days[] }` | `PlanPreview { days: DaySchedule[], fits_minutes, shortfall_minutes, unscheduled: [{ topic_id, title, minutes }] }`. Nothing is saved (wizard step 3). |
| `POST /me/plans` | me | `PlanDraft` | 201 `PlanDetail` |
| `GET /me/plans` | me | none | `PlanSummary[] { id, title, status, start_date, end_date, percent_done }` |
| `GET /me/plans/{id}` | me | none | `PlanDetail { …summary, hours_per_day, study_days, days: DaySchedule[] { date, sessions: SessionRead[], overdue: bool } }` |
| `PATCH /me/plans/{id}` | me | `PlanUpdate { title?, status? }` | `PlanDetail` |
| `DELETE /me/plans/{id}` | me | none | 204 |
| `POST /me/plans/{id}/reschedule/preview` | me | none | `ReschedulePreview { preview_token, moved: [{ session_id, topic_title, from_date, to_date }], new_end_date, shortfall_minutes }` |
| `POST /me/plans/{id}/reschedule` | me | `RescheduleApply { preview_token }` | `PlanDetail` (409 `plan_changed` if the plan changed since the preview) |
| `GET /me/sessions?from=&to=` | me | none | `SessionRead[] { id, topic_id, topic_title, subject_id, plan_id, planned_date, original_date, planned_minutes, status, started_at, ended_at, logged_minutes }` |
| `POST /me/sessions/{id}/start` | me | none | `SessionRead` (409 `session_already_running`) |
| `POST /me/sessions/{id}/stop` | me | `SessionStop { mark_topic_done: bool }` | `SessionRead` |
| `POST /me/sessions/log` | me | `TimeLog { topic_id, date, minutes }` | 201 `SessionRead` |
| `PATCH /me/sessions/{id}` | me | `SessionUpdate { status?: planned\|skipped, planned_date? }` | `SessionRead` |
| `GET /me/tasks?when=today\|upcoming\|all` | me | none | `TaskRead[] { id, title, subject_id, due_date, done_at }` |
| `POST /me/tasks` | me | `TaskCreate { title, subject_id?, due_date? }` | 201 `TaskRead` |
| `PATCH /me/tasks/{id}` | me | `TaskUpdate { title?, due_date?, done? }` | `TaskRead` |
| `DELETE /me/tasks/{id}` | me | none | 204 |

### Classroom
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `GET /me/classroom/resume` | me | none | `ResumeTarget { lecture_id, playlist_id, position_seconds }` or 204 |
| `GET /me/lectures/{id}/state` | me | none | `LectureState { progress: { position_seconds, watched }, notes: NoteRead[], bookmarks: BookmarkRead[], checkpoints: CheckpointRead[] }`, each list sorted by `at_seconds` |
| `PUT /me/lectures/{id}/progress` | me | `ProgressSave { position_seconds, watched }` | 204 |
| `POST /me/lectures/{id}/notes` | me | `NoteCreate { at_seconds, body }` | 201 `NoteRead { id, at_seconds, body, created_at, updated_at }` |
| `PATCH /me/notes/{id}` / `DELETE` | me | `NoteUpdate { at_seconds?, body? }` | `NoteRead` / 204 |
| `POST /me/lectures/{id}/bookmarks` / `DELETE /me/bookmarks/{id}` | me | `BookmarkCreate { at_seconds, label? }` | 201 `BookmarkRead` / 204 |
| `POST /me/lectures/{id}/checkpoints` | me | `CheckpointCreate { at_seconds, question, answer? }` | 201 `CheckpointRead { id, at_seconds, question, answer, last_result }` |
| `PATCH /me/checkpoints/{id}` / `DELETE` | me | `CheckpointUpdate` | `CheckpointRead` / 204 |
| `POST /me/checkpoints/{id}/results` | me | `RecallResultCreate { result: recalled\|missed\|skipped }` | 201 `RecallResultRead` |

### Question bank and PYQ tests
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `GET /me/questions?subject_id=&set_kind=&difficulty=&status=&book_id=` | me | none | `Page[QuestionListItem { id, set_id, set_title, kind, difficulty, marks, prompt \| null, book_ref: { book_title, edition, exercise_label, number, page_no, sub_parts, has_figure } \| null, my_status }]` |
| `PUT /me/questions/{id}/status` | me | `QuestionStatusSet { status: attempted\|completed\|needs_review }` | 204 |
| `GET /tests?subject_id=` | me | none | `TestPaperSummary[] { set_id, title, exam_year, exam_session, duration_minutes, total_marks, attempts, best_percent }` |
| `POST /tests/{set_id}/attempts` | me | `AttemptStart { ai_consent: Literal[true] }` | 201 `AttemptRead` (409 `attempt_open` returns the open attempt's id) |
| `GET /me/attempts?set_id=` | me | none | `AttemptSummary[] { id, set_title, status, started_at, score, max_marks }` |
| `GET /me/attempts/{id}` | me | none | `AttemptRead` (below) |
| `PUT /me/attempts/{id}/answers/{question_id}` | me | `AnswerSave { mode, answer_text?, selected?: str[], numeric_value?, time_spent_seconds }` | `AnswerRead` (423 after the deadline) |
| `POST /me/attempts/{id}/answers/{question_id}/uploads` | me | multipart `file` (JPEG/PNG/PDF ≤10 MB) | 201 `UploadRead { id, page_no, mime, bytes }` |
| `DELETE /me/uploads/{id}` | me | none | 204 |
| `POST /me/attempts/{id}/submit` | me | none | `AttemptStatus { status, job_id }` |
| `GET /me/attempts/{id}/result` | me | none | `AttemptResult` (below); 409 `grading_in_progress` until marked |
| `PUT /me/attempts/{id}/answers/{question_id}/self-score` | me | `SelfScore { marks, points: [{ position, awarded }]? }` | `AnswerRead` |

```
AttemptRead { id, set_id, status, started_at, deadline_at, server_now, max_marks,
  sections: [{ id, title, attempt_count, instructions,
    questions: [{ id, number, kind, prompt, marks, options: str[] | null }] }],
  answers: AnswerRead[] }
AnswerRead { question_id, mode, answer_text, selected, numeric_value, time_spent_seconds, uploads: UploadRead[],
  ai_marks, self_marks, final_marks, graded_by }
AttemptResult { attempt_id, score, max_marks, percent, score_includes_self,
  by_section: [{ section_id, title, score, max }], by_topic: [{ topic_id, title, score, max }],
  by_difficulty: [{ difficulty, score, max }],
  questions: [{ question_id, number, marks, final_marks, ai_marks, self_marks, graded_by, counted: bool,
    points: [{ position, description, marks, awarded, reason }], feedback }] }
```

### Progress, backup, textbook plans, jobs, logs
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `GET /me/progress?from=&to=` | me | none | `Progress { cumulative: [{ date, completed_minutes, studied_minutes }], projection: { target_date, projected_finish_date, gap_minutes, on_pace }, heatmap: [{ date, minutes }], completion: [{ subject_id, percent, units: [{ unit_no, percent }] }], test_scores: [{ attempt_id, set_title, date, percent }] }` |
| `GET /me/backup` | me | none | file download: `BackupFile { schema_version, exported_at, user: {...}, data: {...} }` |
| `POST /me/backup/restore?dry_run=` | me | multipart `file` | `RestoreReport { valid, schema_version, upgraded_from, counts: dict[str, int], errors: [...] }`; without `dry_run`, replaces data in one transaction |
| `POST /me/reset` | me | `ResetRequest { scope: notes\|lecture_data\|progress\|all, confirm: Literal["RESET"] }` | 204 |
| `POST /me/textbook-plans/extract` | me | multipart PDF | `ExtractedHeadings { headings: [{ level, number, title, page }] }`. Backs "Take the text from my PDF"; the PDF is read in memory and dropped. |
| `POST /me/textbook-plans/pdf` | me | `TextbookPlanRequest { book_ids[], variant: syllabus\|total, start_date, end_date, hours_per_day }` | `application/pdf` |
| `GET /jobs/{id}` | me (own jobs) | none | `JobStatus { id, type, status, progress, error_code }` |
| `POST /client-logs` | none (rate-limited) | `ClientLog { level, message, route, request_id?, app_version }` | 202 |
| `GET /healthz` | none | none | `{ status: "ok", db: "ok" }` |

### Admin
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `POST/PATCH/DELETE /admin/subjects[/{id}]` | catalog:write | `SubjectCreate { code, name, short_name, flower_color, semester? }` / `SubjectUpdate` | `SubjectAdminRead` / 204 |
| `POST /admin/subjects/{id}/topics`, `PATCH/DELETE /admin/topics/{id}` | catalog:write | `TopicCreate { title, unit_no?, estimated_minutes }` / `TopicUpdate` | `TopicRead` |
| `PUT /admin/subjects/{id}/topic-order` | catalog:write | `TopicOrder { topic_ids: int[] }` | 204 |
| `POST /admin/topics/{id}/dependencies` | catalog:write | `DependencyCreate { requires_topic_id }` | 201; 409 `dependency_cycle` with `params.path` |
| `DELETE /admin/topics/{id}/dependencies/{requires_id}` | catalog:write | none | 204 |
| `PUT /admin/topics/{id}/links` | catalog:write | `TopicLinks { lectures: [{ lecture_id, start_seconds, end_seconds? }], book_section_ids: int[], question_ids: int[] }` | `TopicLinks` |
| `POST/PATCH/DELETE /admin/books[/{id}]` | catalog:write | `BookCreate { subject_id, title, authors, edition?, publisher?, isbn? }` / `BookUpdate` | `BookDetail` / 204 |
| `PUT /admin/books/{id}/sections` | catalog:write | `BookSectionTree { sections: [{ kind, number?, title, page_start?, page_end?, in_syllabus, estimated_minutes?, children: [...] }] }` | `BookDetail` (whole tree replaced in one transaction) |
| `POST /admin/playlists` | catalog:write | `PlaylistImport { subject_id, url }` | 202 `{ playlist_id, job_id }` |
| `PATCH /admin/lectures/{id}` | catalog:write | `LectureUpdate { unit_label?, position? }` | `LectureRead` |
| `POST/PATCH/DELETE /admin/question-sets[/{id}]` | catalog:write | `QuestionSetCreate { subject_id, kind, title, exam_year?, exam_session?, duration_minutes?, total_marks?, source_note? }` | `QuestionSetAdminRead` |
| `PUT /admin/question-sets/{id}/sections` | catalog:write | `PaperSections { sections: [{ title, attempt_count?, instructions? }] }` | `PaperSections` |
| `POST /admin/question-sets/{id}/questions`, `PATCH/DELETE /admin/questions/{id}` | catalog:write | `QuestionCreate { section_id?, number, kind, prompt, marks, difficulty, options?, answer_key? }` | `QuestionAdminRead` |
| `PUT /admin/questions/{id}/marking-points` | catalog:write | `MarkingPoints { points: [{ description, marks }] }` | `MarkingPoints` (422 `marks_mismatch` if they don't add up) |
| `POST /admin/imports/csv/{kind}?dry_run=` | catalog:write | multipart CSV; kind = topics\|questions\|book_sections | `CsvImportReport { rows, valid, errors: [{ row, field, code }], created }` (all-or-nothing) |
| `POST /admin/question-imports` | catalog:write | multipart `book_id`, `book_section_id?`, `images[]` | 202 `{ import_id, job_id }` |
| `GET /admin/question-imports/{id}` | catalog:write | none | `QuestionImportDraft { status, rows: [{ exercise_label, number, page_no, sub_parts, kind, marks, has_figure, difficulty, topic_ids }] }` |
| `PUT /admin/question-imports/{id}/rows` | catalog:write | `QuestionImportRows { rows: [...] }` | `QuestionImportDraft` |
| `POST /admin/question-imports/{id}/confirm` / `DELETE` | catalog:write | none | `{ question_set_id, created }` / 204 (images deleted either way) |
| `GET /admin/catalog/export`, `POST /admin/catalog/import?dry_run=` | catalog:write | — / multipart | file / `RestoreReport` |
| `POST /admin/invites` | invites:manage | `InviteCreate { role, expires_in_days }` | 201 `InviteCreated { code (shown once), expires_at }` |
| `GET /admin/invites`, `DELETE /admin/invites/{id}` | invites:manage | none | `Page[InviteRead]` / 204 |
| `GET /admin/users?status=` | users:manage | none | `Page[UserAdminRead { id, email, display_name, role, status, status_reason, created_at, last_sign_in_at }]` |
| `PATCH /admin/users/{id}` | users:manage | `UserAdminUpdate { role }` | `UserAdminRead` |
| `POST /admin/users/{id}/deactivate` | users:manage | `StatusChange { reason? }` | `UserAdminRead` (signs the user out; 409 `last_admin` / `cannot_deactivate_self`) |
| `POST /admin/users/{id}/activate` | users:manage | `StatusChange { reason? }` | `UserAdminRead` |
| `GET /admin/access-requests?status=pending` | access_requests:manage | none | `Page[AccessRequestRead { id, user: { id, email, display_name }, upi_reference, amount_inr, message, has_proof, status, created_at }]` |
| `GET /admin/access-requests/{id}/proof` | access_requests:manage | none | the image (`no-store`) |
| `POST /admin/access-requests/{id}/approve` | access_requests:manage | `AccessDecision { role: student\|editor, note? }` | `AccessRequestRead` (user becomes active) |
| `POST /admin/access-requests/{id}/reject` | access_requests:manage | `AccessDecision { note? }` | `AccessRequestRead` |
| `GET /admin/summary` | summary:read (admin, editor) | none | `AdminSummary { pending_requests, failed_jobs_today, ai_budget_used_percent }` (sidebar badges). **Built so far:** only `pending_requests`, an integer when the caller holds `access_requests:manage` and null otherwise (an editor gets null); the other two fields arrive with jobs and the AI budget. The frontend reads it again on every page change and when the window regains focus. |
| `GET /admin/settings/payment`, `PUT` | settings:manage | `PaymentSettings { upi_id, payee_name, amount_inr?, payment_note?, signup_mode }` | `PaymentSettings { …, qr_svg }` |
| `GET /admin/audit?entity=` | audit:read | none | `Page[AuditEntry { id, actor, action, entity, entity_id, changes, at }]` |
| `GET /admin/ai-usage?from=&to=&feature=` | users:manage | none | `AiUsageReport { by_feature: [{ feature, calls, failures, rate_limited, input_tokens, output_tokens }], by_day: [...], top_users: [{ user_id, display_name, calls, tokens }], budget: { daily_tokens, used_today } }` |
| `GET /admin/rate-limits` | users:manage | none | `RateLimitRead[] { role, feature, per_minute, per_day, daily_tokens }` |
| `PUT /admin/rate-limits/{role}/{feature}` | users:manage | `RateLimitUpdate { per_minute, per_day, daily_tokens? }` | `RateLimitRead` (audit-logged) |

### AI chatbot and usage
| Method & path | Perm | Request | Response |
|---|---|---|---|
| `GET /me/chat/conversations` | me | none | `Page[ConversationSummary { id, title, context_type, context_id, updated_at }]` |
| `POST /me/chat/conversations` | me | `ConversationCreate { context_type: general\|lecture\|topic\|plan\|attempt, context_id?, context_seconds? }` | 201 `ConversationSummary` |
| `GET /me/chat/conversations/{id}` | me | none | `ConversationDetail { …summary, messages: ChatMessageRead[] { id, role, content, suggestions: Suggestion[], status, created_at } }` |
| `POST /me/chat/conversations/{id}/messages` | me + `chat` limit | `ChatMessageCreate { content (1–4000 chars) }` | `text/event-stream` (below); 429 `ai_rate_limited` or 423 `chat_locked_during_test` before streaming; 403 `ai_consent_required` until consent is given |
| `POST /me/chat/messages/{id}/stop` | me | none | 204 |
| `PATCH /me/chat/conversations/{id}` / `DELETE` | me | `ConversationUpdate { title }` | `ConversationSummary` / 204 |
| `GET /me/ai-usage` | me | none | `AiUsage { features: [{ feature, used_today, per_day, per_minute, resets_at }], paused_by_budget: bool }` |

```
SSE events:  delta { text }            streamed reply text
             tool { name, summary }    e.g. "Looked at your DBMS plan"
             suggestion { kind: add_task|open_lecture|start_session|mark_review, label, payload }
             done { message_id, input_tokens, output_tokens }
             error { code, params }
```

## Table definitions

Conventions: `id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY` unless stated; `created_at` / `updated_at DATETIME(6) NOT NULL` (defaults `CURRENT_TIMESTAMP(6)`, updated on change); all columns NOT NULL unless marked `NULL`; "text!" means `CHECK (CHAR_LENGTH(TRIM(col)) > 0)`; FKs are `ON DELETE CASCADE` unless noted.

Delete rules (these override the default above):
- **Personal → catalog FKs are `RESTRICT`.** An admin can't delete a subject, topic, book, playlist, lecture, question set or question that any student has data on; the API returns 409 `in_use`. They **archive** it instead: `subjects`, `topics`, `books`, `playlists`, `lectures`, `question_sets` and `questions` have `archived_at DATETIME(6) NULL`, set through their `PATCH` route. Archived items are hidden from new use, and students keep their existing notes and results.
- **Deleting a plan keeps logged study time.** The use case sets `plan_id` to NULL on `done` sessions, then deletes the plan and its remaining sessions in one transaction.
- **Stable ids for backups.** Every catalog table that student data refers to has `public_id CHAR(36)` (UUID, UNIQUE). Backup files use it, so a restore works on a fresh database once the catalog export is imported.

### Relations at a glance (`1 ─< n` = one-to-many)
```
ACCOUNTS   users ─< invites (created_by, used_by 1:1) · users ─< login_attempts (by email)
           users ─< audit_log · users ── casbin_rule (g, user:<id>, role)

CATALOG    subjects ─< topics ─< topic_dependencies >─ topics          (topic needs topic)
           subjects ─< books ─< book_sections ─< book_sections          (chapter → section)
           subjects ─< playlists ─< lectures
           subjects ─< question_sets ─< paper_sections ─< questions ─< marking_points
                       question_sets ─< questions (direct, no section)
                       question_sets >─ books / book_sections           (book_exercise sets)
           books ─< question_imports ─< import_images
           topics ─< topic_lectures >─ lectures
           topics ─< topic_book_sections >─ book_sections
           topics ─< topic_questions >─ questions

PERSONAL   users ── user_preferences (1:1)
(user_id   users ─< enrollments >─ subjects
 on all)   users ─< user_topics >─ topics
           users ─< plans ─< plan_subjects / plan_books / plan_playlists >─ subjects / books / playlists
           users ─< study_sessions >─ topics ; plans ─< study_sessions
           users ─< tasks >─ subjects
           users ─< lecture_progress / lecture_notes / lecture_bookmarks / recall_checkpoints >─ lectures
           recall_checkpoints ─< recall_results
           users ─< question_attempts >─ questions

TESTS      users ─< test_attempts >─ question_sets
           test_attempts ─< test_answers >─ questions
           test_answers ─< answer_uploads

AI         users ─< chat_conversations ─< chat_messages
           users ─< ai_calls (feature + ref_id: answer / import / chat message)
           users ─< ai_usage_daily ; rate_limits (per role × feature)

SYSTEM     users ─< jobs
```
Personal child rows use composite FKs `(parent_id, user_id)`, so the database refuses a link to another student's row.

### Accounts and access
| Table | Columns | Constraints |
|---|---|---|
| `users` | email VARCHAR(254), display_name VARCHAR(80), password_hash VARCHAR(255), token_version INT UNSIGNED DEFAULT 0, status ENUM('pending','active','deactivated','rejected') DEFAULT 'pending', status_reason VARCHAR(500) NULL, status_changed_at, status_changed_by → users NULL (RESTRICT), timestamps | UNIQUE(email); CHECK email `LIKE '%_@_%._%'`; display_name text!; INDEX(status) |
| `access_requests` | user_id → users (RESTRICT), upi_reference VARCHAR(35) NULL, amount_inr DECIMAL(8,2) NULL (amount shown when sent), message VARCHAR(500) NULL, proof_storage_key CHAR(36) NULL, status ENUM('pending','approved','rejected') DEFAULT 'pending', decided_by → users NULL (RESTRICT), decided_at NULL, decision_note VARCHAR(500) NULL, ip VARBINARY(16), created_at | UNIQUE(user_id); CHECK `upi_reference REGEXP '^[A-Za-z0-9]{6,35}$'` when set; CHECK `(status = 'pending') = (decided_by IS NULL AND decided_at IS NULL)`; INDEX(status, created_at), INDEX(ip, created_at) |
| `app_settings` | id TINYINT PK, upi_id VARCHAR(320) NULL, payee_name VARCHAR(80) NULL, amount_inr DECIMAL(8,2) NULL, payment_note VARCHAR(80) NULL, signup_mode ENUM('invite_only','request_only','both') DEFAULT 'both', updated_by → users NULL (RESTRICT), updated_at | CHECK `id = 1` (single row); CHECK UPI ID regex when set; CHECK `amount_inr > 0`; CHECK `signup_mode = 'invite_only' OR upi_id IS NOT NULL` |
| `invites` | code_hash CHAR(64), role ENUM('admin','editor','student') DEFAULT 'student', created_by → users (RESTRICT), used_by → users NULL (RESTRICT), expires_at, used_at NULL, created_at | UNIQUE(code_hash), UNIQUE(used_by); CHECK `(used_by IS NULL) = (used_at IS NULL)`; CHECK `expires_at > created_at` |
| `login_attempts` | email VARCHAR(254), ip VARBINARY(16), succeeded BOOL, attempted_at | INDEX(email, attempted_at), INDEX(ip, attempted_at) |
| `casbin_rule` | ptype VARCHAR(10), v0…v5 VARCHAR(255) NULL | managed by the Casbin adapter; UNIQUE(ptype, v0, v1, v2) |
| `audit_log` | actor_id → users (RESTRICT), action ENUM('create','update','delete','role_change'), entity VARCHAR(40), entity_id BIGINT UNSIGNED, changes JSON, at | CHECK `JSON_VALID(changes)`; INDEX(entity, entity_id), INDEX(at) |

### Catalog (admin-managed, shared)
| Table | Columns | Constraints |
|---|---|---|
| `subjects` | code VARCHAR(20), name VARCHAR(120), short_name VARCHAR(16), flower_color ENUM(fixed palette), semester TINYINT UNSIGNED NULL, created_by → users (RESTRICT), timestamps | UNIQUE(code), UNIQUE(short_name); code/name/short_name text!; CHECK semester 1–12 |
| `topics` | subject_id → subjects, title VARCHAR(200), unit_no SMALLINT UNSIGNED NULL, position SMALLINT UNSIGNED, estimated_minutes SMALLINT UNSIGNED, timestamps | UNIQUE(subject_id, position), UNIQUE(subject_id, title); title text!; CHECK estimated_minutes 5–6000 |
| `topic_dependencies` | topic_id → topics, requires_topic_id → topics | PK(topic_id, requires_topic_id); trigger refuses topic_id = requires_topic_id; cycles checked in Python |
| `books` | subject_id → subjects, title VARCHAR(255), authors VARCHAR(255), edition VARCHAR(60) NULL (as entered), publisher VARCHAR(120) NULL, isbn VARCHAR(17) NULL, timestamps | UNIQUE(isbn); title/authors text!; CHECK isbn `REGEXP '^[0-9]{9}[0-9X]$\|^97[89][0-9]{10}$'` (stored without hyphens). **No column for book text, by design.** |
| `book_sections` | book_id → books, parent_id → book_sections NULL, kind ENUM('part','chapter','section','exercise'), number VARCHAR(20) NULL, title VARCHAR(255), page_start SMALLINT UNSIGNED NULL, page_end SMALLINT UNSIGNED NULL, position INT UNSIGNED, in_syllabus BOOL DEFAULT FALSE, estimated_minutes SMALLINT UNSIGNED NULL | UNIQUE(book_id, position); title text!; CHECK `page_end >= page_start` when both set; CHECK estimated_minutes 5–6000 |
| `playlists` | subject_id → subjects, title VARCHAR(255), source ENUM('youtube'), source_playlist_id VARCHAR(64), url VARCHAR(500), imported_at NULL, timestamps | UNIQUE(subject_id, source, source_playlist_id); CHECK url `LIKE 'https://%'`; CHECK source_playlist_id `REGEXP '^[A-Za-z0-9_-]+$'` |
| `lectures` | playlist_id → playlists, source_video_id VARCHAR(16), title VARCHAR(255), position SMALLINT UNSIGNED, duration_seconds INT UNSIGNED NULL, unit_label VARCHAR(80) NULL | UNIQUE(playlist_id, source_video_id), UNIQUE(playlist_id, position); CHECK video id `REGEXP '^[A-Za-z0-9_-]{11}$'`; CHECK duration > 0 |
| `question_sets` | subject_id → subjects, kind ENUM('pyq','practice','book_exercise'), book_id → books NULL (RESTRICT; the app deletes a book's exercise sets in the same transaction), book_section_id → book_sections NULL (RESTRICT), title VARCHAR(200), exam_year SMALLINT UNSIGNED NULL, exam_session ENUM('end_sem','mid_sem','supplementary','other') NULL, duration_minutes SMALLINT UNSIGNED NULL, total_marks DECIMAL(5,1) NULL, source_note VARCHAR(255) NULL, timestamps | CHECK `kind <> 'pyq' OR (exam_year, exam_session, duration_minutes, total_marks all NOT NULL)`; CHECK exam_year 1990–2100; CHECK duration 10–360; CHECK total_marks > 0; CHECK `kind <> 'book_exercise' OR book_id IS NOT NULL`; UNIQUE(subject_id, kind, exam_year, exam_session, title) |
| `paper_sections` | set_id → question_sets, title VARCHAR(80), position TINYINT UNSIGNED, attempt_count TINYINT UNSIGNED NULL ("any N"), instructions VARCHAR(500) NULL | UNIQUE(set_id, position); title text!; CHECK attempt_count > 0 |
| `questions` | set_id → question_sets, section_id → paper_sections NULL, number VARCHAR(10), kind ENUM('long','short','mcq','numeric'), prompt TEXT NULL, marks DECIMAL(4,1) NULL, difficulty ENUM('easy','medium','hard'), options JSON NULL, answer_key JSON NULL, exercise_label VARCHAR(40) NULL, page_no SMALLINT UNSIGNED NULL, sub_parts TINYINT UNSIGNED NULL, has_figure BOOL DEFAULT FALSE, position SMALLINT UNSIGNED | UNIQUE(set_id, position), UNIQUE(set_id, exercise_label, number); CHECK prompt length 1–10000 when set; CHECK marks > 0; trigger: in `book_exercise` sets prompt/options/answer_key must be NULL and page_no set, in other sets prompt and marks must be set; CHECK `JSON_VALID` on options/answer_key; CHECK `kind <> 'mcq' OR (options IS NOT NULL AND answer_key IS NOT NULL)`; CHECK `kind <> 'numeric' OR answer_key IS NOT NULL`; trigger: section belongs to the same set |
| `marking_points` | question_id → questions, position TINYINT UNSIGNED, description VARCHAR(500), marks DECIMAL(4,1) | UNIQUE(question_id, position); description text!; CHECK marks > 0; points must add up to the question's marks (checked in Python on save; admin panel shows the running total) |
| `question_imports` | created_by → users (RESTRICT), book_id → books, book_section_id → book_sections NULL, status ENUM('extracting','review','imported','discarded','failed'), draft JSON NULL (reference rows only), error VARCHAR(1000) NULL, timestamps | CHECK `JSON_VALID(draft)`; CHECK `status <> 'review' OR draft IS NOT NULL`; INDEX(status, updated_at) for cleanup |
| `import_images` | import_id → question_imports, page_no TINYINT UNSIGNED, storage_key CHAR(36), mime ENUM('image/jpeg','image/png'), bytes INT UNSIGNED, created_at | UNIQUE(import_id, page_no); CHECK bytes 1–10485760; CHECK page_no 1–20; rows and files deleted on confirm/discard |
| `topic_lectures` | topic_id → topics, lecture_id → lectures, start_seconds INT UNSIGNED, end_seconds INT UNSIGNED NULL | PK(topic_id, lecture_id, start_seconds); CHECK `end_seconds > start_seconds` when set |
| `topic_book_sections` | topic_id → topics, book_section_id → book_sections | PK(topic_id, book_section_id) |
| `topic_questions` | topic_id → topics, question_id → questions | PK(topic_id, question_id) |

### Personal (private to each student; `user_id → users` on every row)
| Table | Columns | Constraints |
|---|---|---|
| `user_preferences` | user_id PK, hours_per_day DECIMAL(3,1) DEFAULT 3.0, study_days SET('mon','tue','wed','thu','fri','sat','sun'), timezone VARCHAR(64) DEFAULT 'Asia/Kolkata', locale ENUM('en','hi') DEFAULT 'en', theme ENUM('light','dark','system') DEFAULT 'system', reading_scale DECIMAL(3,2) DEFAULT 1.00, last_backup_at NULL | CHECK hours 0.5–16; CHECK `study_days <> ''`; CHECK reading_scale 0.80–1.60 |
| `enrollments` | user_id, subject_id → subjects, enrolled_at | PK(user_id, subject_id) |
| `user_topics` | user_id, topic_id → topics, status ENUM('not_started','in_progress','done') DEFAULT 'not_started', estimate_override_minutes SMALLINT UNSIGNED NULL, completed_at NULL, updated_at | PK(user_id, topic_id); CHECK `(status = 'done') = (completed_at IS NOT NULL)`; CHECK override 5–6000 |
| `plans` | user_id, title VARCHAR(120), start_date DATE, end_date DATE, hours_per_day DECIMAL(3,1), study_days SET(…), status ENUM('draft','active','completed','archived') DEFAULT 'draft', timestamps | UNIQUE(id, user_id); title text!; CHECK `end_date >= start_date`; CHECK hours 0.5–16 |
| `plan_subjects` / `plan_books` / `plan_playlists` | plan_id, user_id, subject_id / book_id / playlist_id | PK(plan_id, <item>_id); FK (plan_id, user_id) → plans(id, user_id) |
| `study_sessions` | user_id, plan_id NULL, topic_id → topics, planned_date DATE NULL, original_date DATE NULL, planned_minutes SMALLINT UNSIGNED NULL, status ENUM('planned','running','done','missed','skipped'), started_at NULL, ended_at NULL, logged_minutes SMALLINT UNSIGNED NULL, running_user_id (virtual: `IF(status='running', user_id, NULL)`), timestamps | FK (plan_id, user_id) → plans(id, user_id); UNIQUE(running_user_id) = at most one running session per student; CHECK `ended_at > started_at` when both set; CHECK `status <> 'running' OR (started_at IS NOT NULL AND ended_at IS NULL)`; CHECK `status <> 'done' OR logged_minutes IS NOT NULL`; CHECK minutes 1–960; INDEX(user_id, planned_date) |
| `tasks` | user_id, subject_id → subjects NULL (SET NULL), title VARCHAR(200), due_date DATE NULL, done_at NULL, timestamps | title text!; INDEX(user_id, due_date) |
| `lecture_progress` | user_id, lecture_id → lectures, position_seconds INT UNSIGNED DEFAULT 0, watched BOOL DEFAULT FALSE, last_opened_at | PK(user_id, lecture_id); INDEX(user_id, last_opened_at) for "Resume" |
| `lecture_notes` | user_id, lecture_id → lectures, at_seconds INT UNSIGNED, body TEXT, timestamps | CHECK body length 1–5000; INDEX(user_id, lecture_id, at_seconds) |
| `lecture_bookmarks` | user_id, lecture_id → lectures, at_seconds INT UNSIGNED, label VARCHAR(120) NULL, created_at | UNIQUE(user_id, lecture_id, at_seconds) |
| `recall_checkpoints` | user_id, lecture_id → lectures, at_seconds INT UNSIGNED, question VARCHAR(500), answer TEXT NULL, timestamps | UNIQUE(id, user_id); question text!; CHECK answer length ≤ 5000 |
| `recall_results` | checkpoint_id, user_id, result ENUM('recalled','missed','skipped'), answered_at | FK (checkpoint_id, user_id) → recall_checkpoints(id, user_id) |
| `question_attempts` | user_id, question_id → questions, status ENUM('attempted','completed','needs_review'), updated_at | PK(user_id, question_id) |
| `test_attempts` | user_id, set_id → question_sets, status ENUM('in_progress','submitted','grading','graded','grading_failed'), ai_consent_at, started_at, deadline_at, submitted_at NULL, max_marks DECIMAL(5,1), score DECIMAL(5,1) NULL, score_includes_self BOOL DEFAULT FALSE, open_user_set (virtual: `IF(status='in_progress', CONCAT(user_id,':',set_id), NULL)`), timestamps | UNIQUE(id, user_id); UNIQUE(open_user_set) = one open attempt per paper per student; CHECK `deadline_at > started_at`; CHECK `ai_consent_at <= started_at`; CHECK `score BETWEEN 0 AND max_marks`; CHECK `status <> 'graded' OR score IS NOT NULL`; INDEX(user_id, set_id, started_at) |
| `test_answers` | attempt_id, user_id, question_id → questions, mode ENUM('typed','paper','choice','numeric','skipped'), answer_text TEXT NULL, selected JSON NULL, numeric_value DECIMAL(12,4) NULL, time_spent_seconds INT UNSIGNED DEFAULT 0, ai_marks DECIMAL(4,1) NULL, self_marks DECIMAL(4,1) NULL, final_marks DECIMAL(4,1) NULL, graded_by ENUM('auto','gemini','self') NULL, feedback JSON NULL, timestamps | FK (attempt_id, user_id) → test_attempts(id, user_id); UNIQUE(attempt_id, question_id); UNIQUE(id, user_id); CHECK answer_text length ≤ 20000; CHECK `mode <> 'typed' OR answer_text IS NOT NULL`; CHECK marks ≥ 0; CHECK `JSON_VALID` on selected/feedback; trigger: marks ≤ the question's marks, and no writes once the attempt is locked |
| `answer_uploads` | answer_id, user_id, page_no TINYINT UNSIGNED, storage_key CHAR(36) (file in the `uploads` volume), mime ENUM('image/jpeg','image/png','application/pdf'), bytes INT UNSIGNED, created_at | FK (answer_id, user_id) → test_answers(id, user_id); UNIQUE(answer_id, page_no); CHECK bytes 1–10485760; CHECK page_no 1–20 |


### AI features
| Table | Columns | Constraints |
|---|---|---|
| `chat_conversations` | user_id, title VARCHAR(120), context_type ENUM('general','lecture','topic','plan','attempt') DEFAULT 'general', context_id BIGINT UNSIGNED NULL, context_seconds INT UNSIGNED NULL, summary TEXT NULL (older messages condensed), timestamps | UNIQUE(id, user_id); title text!; CHECK `context_type = 'general' OR context_id IS NOT NULL`; CHECK summary length ≤ 8000; INDEX(user_id, updated_at) |
| `chat_messages` | conversation_id, user_id, role ENUM('user','assistant','tool'), content MEDIUMTEXT, tool_name VARCHAR(64) NULL, tool_payload JSON NULL, suggestions JSON NULL, status ENUM('streaming','complete','stopped','failed') DEFAULT 'complete', created_at | FK (conversation_id, user_id) → chat_conversations(id, user_id); CHECK content length 1–20000 (user messages ≤ 4000, enforced by Pydantic and a trigger); CHECK `role <> 'tool' OR tool_name IS NOT NULL`; CHECK `JSON_VALID` on tool_payload/suggestions; INDEX(conversation_id, created_at) |
| `ai_calls` | user_id → users NULL (SET NULL, keeps cost history), feature ENUM('chat','test_grading','question_extraction'), ref_id BIGINT UNSIGNED NULL (answer, import or chat message id), model VARCHAR(64), prompt_version VARCHAR(20), status ENUM('ok','invalid_response','blocked','upstream_rate_limited','error'), input_tokens INT UNSIGNED DEFAULT 0, output_tokens INT UNSIGNED DEFAULT 0, latency_ms INT UNSIGNED, raw_response JSON NULL (marking and extraction only), created_at | CHECK `JSON_VALID(raw_response)`; INDEX(user_id, feature, created_at) for the per-minute window; INDEX(created_at) |
| `ai_usage_daily` | user_id → users, feature ENUM('chat','test_grading','question_extraction','upload','pdf','csv_import','client_logs'), day DATE (IST), requests SMALLINT UNSIGNED DEFAULT 0, tokens INT UNSIGNED DEFAULT 0 | PK(user_id, feature, day); row locked while admitting a request; old rows pruned after 90 days |
| `rate_limits` | role ENUM('admin','editor','student'), feature ENUM(same list), per_minute SMALLINT UNSIGNED, per_day SMALLINT UNSIGNED, daily_tokens INT UNSIGNED NULL, updated_by → users NULL (SET NULL), updated_at | PK(role, feature); CHECK `per_minute >= 1`; CHECK `per_day >= per_minute` |

User preferences gain `ai_consent_at DATETIME(6) NULL` (chatbot consent; tests still ask before each attempt).

### System
| Table | Columns | Constraints |
|---|---|---|
| `jobs` | user_id → users NULL, type ENUM('playlist_import','test_grading','question_extraction','nightly_backup','cleanup'), payload JSON, status ENUM('queued','running','done','failed') DEFAULT 'queued', attempts TINYINT UNSIGNED DEFAULT 0, run_at, progress TINYINT UNSIGNED DEFAULT 0, error VARCHAR(1000) NULL, timestamps | CHECK `JSON_VALID(payload)`; CHECK progress 0–100; CHECK attempts ≤ 10; INDEX(status, run_at) |

Migration tests confirm MySQL accepts the virtual generated column with its unique index next to the cascading `user_id` FK; if it doesn't, the "one running session" rule moves to a trigger.

## Visual design: the reference app

**Source of truth**: the reference app published as the artifact `https://claude.ai/artifact/MSoGFG1NTPcd8WBy8dAGDb` (slug `a590e0c1-51e9-4684-946b-18c72b6a62fe`). The PRD owner approved this look on 14 Dec 2026 and rejected the "Notebook garden" preview. **Design changes are made in that artifact itself** (republished to the same slug), not in new preview pages. The real frontend copies its tokens, layout and components; where this section and the artifact differ, the artifact wins on looks and this plan wins on behaviour, data and accessibility.

**Look**: dark only, near-black and compact, like a code editor. A serif display face for page titles and the greeting, a clean sans for everything else, one blue accent, one colour per subject.

**Colour tokens** (CSS variables, copied from the reference stylesheet; every text/background pair is checked for WCAG AA by a unit test):
| Token | Value | Use |
|---|---|---|
| `--bg` | `#07090a` | page background |
| `--panel` | `#0d1112` | sidebar, cards, chart surface |
| `--raised` | `#111517` | raised surfaces, inputs |
| `--line` / `--line-strong` | `#1f2629` / `#2b3437` | borders, dividers, chart grid and axis |
| ink / ink-2 | `#edf2f0` / `#a7b1ad` | body text / secondary text |
| accent | `#3d7bff` (scale `#eef4ff` … `#0e1c3d`, links `#5b95ff`/`#8ab4ff`) | buttons, links, focus ring, selected nav item, "studied" series |
| `--subj-0` … `--subj-7` | `#338ced` `#e76624` `#00a888` `#d28e05` `#e24d8b` `#0aac23` `#9887ef` `#eb6263` | one per subject, same on every screen |
| status | good `#7cc955`, warn `#fbb315`, serious `#f18a59`, critical `#e5536b` | done / due soon / behind / overdue, always with an icon or label |

**Type**: **Young Serif** for page titles, the greeting and big numbers; **Figtree** (variable) for everything else; the system monospace for keyboard hints and the lecture clock. Both faces are self-hosted (SIL Open Font License). Neither covers Devanagari, so in Hindi the text uses **Noto Serif Devanagari** (titles) and **Noto Sans Devanagari** (text), loaded only when Hindi is selected, with line height raised to 1.65. Base 16 px, small text 14 px; radii 5 / 8 / 12 / 14 / 18 px.

**Layout** (as in the reference):
- Desktop: a fixed left sidebar (app name with a sprout mark; groups Plan, Study, Track; each item with an icon and a "G then letter" shortcut hint), a top bar with the breadcrumb, a centred search / command field (`⌘K`) and icon buttons, and a thin **status bar** at the bottom with the save state on the left and **Start timer** / the running session timer on the right. The sidebar foot card shows the save state and last backup.
- Phone: the sidebar becomes a bottom tab bar (Today, Planner, Study, Questions, plus More for the rest); the search field stays in the top bar.
- Breakpoints from the reference: 40 / 48 / 64 / 80 rem.
- Background decoration: faint drifting dots and a dim fern in the lower right; both are decorative, hidden from screen readers and still under reduced motion.

**Screens to copy** (reference routes): Dashboard (date, greeting such as "Up late.", Start / Workspaces / Continue columns, Today, **Your garden** as a chart where each subject's dot rises from 0 to 100% of its workload, This week bars, Coming up, a totals strip), Study Planner and New study plan (subjects with hours, include toggles, questions from your books with None / Syllabus / Whole book, dates, schedule preview), Subjects and subject page, Topics, Learning Resources (with bookmarks), Course Classroom (lecture card with clock, notes / bookmarks / checkpoints tabs, course progress, recall checkpoints, lecture outline by unit or in order), Question Bank (by subject, book, chapter and section; practice tab), Progress, Settings.

**Changes from the reference that this plan requires** (keep the look, change the behaviour):
- Data is saved on the server: the save-state text reads "Saved to the server" with the last backup time, never "Saved in this browser". No `localStorage`, `sessionStorage` or IndexedDB.
- An English / Hindi switch in the top bar and in Settings.
- Screens the reference doesn't have are built in the same style: sign-in and sign-up (with the UPI QR), PYQ tests and results with AI marks, the study buddy chat, and the admin panel.
- Book questions are shown as references only (book, chapter, section, number, page, type, marks), never their text.
- Accessibility fixes: no sideways scroll from 360 px (the reference overflows on a 390 px phone), 44 px touch targets on phone, visible focus, text contrast AA.

**Icons**: `lucide-react`, as in the reference. Icons always come with a label or `aria-label`; colour is never the only signal.

## Internationalization: English / Hindi

- `i18next` + `react-i18next`, translation files `web/src/locales/en.json` and `hi.json`, split by screen (namespaces) and lazy-loaded so only the active language ships.
- Language switch in the top bar and in Settings → You. The choice is saved on the server (`user_preferences.locale`), not in the browser. Before sign-in, the browser's language picks the default.
- `<html lang>` follows the choice (`en` / `hi`), so screen readers pronounce text correctly.
- Dates, times, numbers and durations use `Intl` with `en-IN` / `hi-IN`; plural rules come from i18next (`count`).
- Server responses carry **error codes and parameters**, not English sentences (e.g. `{"code": "dependency_cycle", "params": {...}}`); Pydantic validation errors are mapped by error type. The frontend turns them into the chosen language.
- Gemini test feedback is requested in the student's language.
- Layouts allow for Hindi strings running longer: no fixed-width buttons, labels wrap or truncate with a tooltip, checked at 360 px in both languages.
- Strict lint: `eslint-plugin-i18next` (`no-literal-string`) forbids hard-coded UI text in components; a check script fails if `hi.json` is missing any key from `en.json` or has extras.
- I'll draft the Hindi strings; they need a read-through by a native speaker before friends use it.

## Frontend (React + TanStack + Radix, kept small)

**Runtime dependencies**
| Library | Used for |
|---|---|
| `react`, `react-dom` | base |
| `@tanstack/react-router` | typed routes, breadcrumb trail (§8.10), lazy-loaded classroom and analytics routes (§13), search params for question bank filters (§8.7) |
| `@tanstack/react-query` | all API calls and mutations. **No caching**: `staleTime: 0`, `gcTime: 0`, no persister, so every screen fetches fresh and nothing is kept after it unmounts. Mutations refetch what they change. |
| `@tanstack/react-table` | headless tables: question bank (filter by subject, difficulty, status), plans list, topic lists |
| `@tanstack/react-form` | plan wizard (4 steps, revisit before saving, §8.2), resource and settings forms; Pydantic errors from the server mapped onto fields |
| `@tanstack/react-virtual` | long lists: lecture outline, question bank, notes |
| `radix-ui` (Radix Primitives) | accessible UI pieces, unstyled: Dialog (confirmations, restore warning), DropdownMenu, Tabs, Tooltip (shortcut hints), Popover, Toast (live announcements), Slider (classroom timeline range, §8.5), Progress, Switch, Checkbox, RadioGroup, Select, VisuallyHidden |
| `i18next`, `react-i18next` | English/Hindi interface (see Internationalization) |
| `lucide-react` | icons (see Visual design) |
| `tailwindcss` (v4) + `@tailwindcss/vite` | styling (decided 15 Dec 2026, replacing plain CSS): tokens defined once in `@theme`, utilities in components |
| `@fontsource-variable/figtree`, `@fontsource/young-serif`, `@fontsource/noto-sans-devanagari`, `@fontsource/noto-serif-devanagari` | self-hosted fonts; the Devanagari faces load only when Hindi is active |
| `react-markdown`, `remark-gfm`, `rehype-katex`, `katex` | chatbot replies: Markdown, tables, maths formulas; raw HTML never rendered |
| `cmdk` | command palette + global search (§8.10). Small, built on Radix Dialog, gives the keyboard and screen-reader behaviour of a proper combobox. |

**Built by hand instead of adding libraries**
| Feature | Approach |
|---|---|
| Styling | Tailwind CSS v4 with the reference app tokens in one `@theme` file (`web/src/styles/theme.css`, also read by the contrast test); Radix Primitives wrapped in design-system components and styled with Tailwind `data-[state=…]` variants; no class-merging libraries |
| API types | generated from FastAPI's OpenAPI schema with `openapi-typescript` (a dev tool, no runtime code), used by a typed `fetch` wrapper that Query calls; `credentials: "include"` sends the JWT cookie |
| Signed-in state | `/auth/me` query; a 401 sends the student to sign-in. The frontend never reads the token. |
| Keyboard shortcuts | ~40-line `useShortcuts` hook for "G" then letter, note, bookmark and clock keys |
| Garden | SVG components; each plant has `role="img"` and a "Subject, 42% done" label |
| Charts (cumulative, projection, heatmap, topic completion) | SVG components, each with a visually hidden data table (§11). These are simple line, bar and grid charts. |
| Topic explorer | columns of "needs → topic → unlocks" with SVG connector lines, laid out from the server's layering. Readable by keyboard and screen readers, no graph-canvas library. |
| Motion | CSS transitions/keyframes, turned off under `prefers-reduced-motion` |
| Lecture player | YouTube IFrame Player API loaded directly; `getCurrentTime()` drives the lecture clock, with a manual clock when embedding is blocked |
| Dates | `Intl.DateTimeFormat` + a few helpers (date math lives on the server) |
| Fonts | self-hosted through the `@fontsource` packages above (bundled by Vite, no external requests) |

**Dev-only tooling** (doesn't ship to users): vite, typescript, @vitejs/plugin-react, prettier-plugin-tailwindcss, openapi-typescript, eslint + `eslint-plugin-jsx-a11y`, vitest + @testing-library/react, playwright + `@axe-core/playwright`.

Trade-off to know: the hand-built charts and topic explorer take more time up front than Recharts/React Flow would, in exchange for no chart/graph dependencies and full control over accessibility.

Library versions and APIs get checked against current docs before scaffolding.

## Logging: structured JSON with context

**Backend**: `structlog` with the JSON renderer, writing one JSON object per line to stdout (Docker collects it).
- A request middleware creates a `request_id` (or reuses an incoming `X-Request-ID`), binds it to structlog's contextvars together with `method`, `path`, `route`, and `user_id` once the JWT is checked. Every log line in that request carries those fields automatically, including lines from deep in the scheduler or repo code.
- The same middleware writes one access line per request: `status`, `duration_ms`, `request_id`. uvicorn's own access log is turned off and its error log is routed through structlog, so everything is JSON.
- `X-Request-ID` is returned on every response and shown in error messages ("Something went wrong. Reference: 4f2c…") so a friend's report can be matched to the log line.
- Background jobs bind `job_id`, `job_type` and `user_id` the same way.
- Never logged: passwords, JWTs, cookies, invite codes, note/answer text. A structlog processor redacts these keys.
- Level from `LOG_LEVEL` in `.env`; dev mode switches to structlog's readable console renderer.

**Frontend**: a small `logger.ts` that builds JSON entries (`level`, `message`, `route`, `request_id` of the failed API call, app version, user agent) and sends errors and warnings to `POST /api/v1/client-logs`. Hooked into the router's error boundary, `window.onerror` and `unhandledrejection`. The backend logs them through structlog with `source: "web"`, rate-limited per user. Nothing is stored in the browser.

## Formatting and linting (strict, zero warnings)

**Backend (Python)**
- `ruff format` for formatting.
- `ruff check` with `select = ["ALL"]`, ignoring only the rules that clash with the formatter or with each other (e.g. `COM812`, `ISC001`, one of each `D203`/`D211` and `D212`/`D213` pair), plus `S101` in tests.
- `basedpyright` in strict mode, with `reportAny`/`reportExplicitAny` as errors (see "No `any`" below).
- Both run in `make check` and fail on any finding.

**Frontend (TypeScript)**
- `tsconfig`: `strict` plus `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noPropertyAccessFromIndexSignature`, `verbatimModuleSyntax`.
- ESLint flat config: `typescript-eslint` `strictTypeChecked` + `stylisticTypeChecked`, `eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y` (strict), `@tanstack/eslint-plugin-query`, `@tanstack/eslint-plugin-router`. Run with `--max-warnings 0`.
- Prettier for formatting; `stylelint` with `stylelint-config-standard` for the CSS.

**Always formatted, imports always organized**
- Python: `ruff format` + ruff's `I` (isort) rules, applied with `--fix` on every commit.
- TypeScript: Prettier + `eslint-plugin-simple-import-sort` (sorted, grouped imports) + `eslint-plugin-import-x` (`no-cycle`, `no-duplicates`, `no-extraneous-dependencies`).
- Editors (**Zed and VS Code**) format and organize imports on save with the same tools (see "Editor setup"); pre-commit runs the same fixers, so unformatted code can't be committed.

**Editor setup (Zed and VS Code)**, committed to the repo so both behave the same:
- `.editorconfig`: UTF-8, LF, final newline, 4 spaces for Python, 2 for TS/JSON/CSS/YAML.
- **VS Code**: `.vscode/settings.json` (format on save; Python formatter = Ruff, `source.organizeImports` and `source.fixAll` via Ruff and ESLint on save; Prettier for TS/JSON/CSS/Markdown; basedpyright as the Python language server in strict mode, Pylance disabled for this workspace; workspace TypeScript version; ESLint flat config) and `.vscode/extensions.json` recommending Ruff, basedpyright, ESLint, Prettier, Stylelint, EditorConfig, Excalidraw, Docker.
- **Zed**: `.zed/settings.json` with the same behaviour: `format_on_save: "on"`; Python with `language_servers: ["basedpyright", "ruff"]`, Ruff as formatter, `code_actions_on_format` for `source.organizeImports.ruff` and `source.fixAll.ruff`; TypeScript/TSX with `vtsls` + `eslint`, Prettier as formatter and `source.fixAll.eslint` on format; basedpyright set to strict via `pyproject.toml` so both editors read one config.
- Tools run in containers, so the editors need access to them: `.devcontainer/` opens the repo inside the dev container in VS Code. Zed's dev container support gets checked against its current docs at scaffold; if it falls short, Zed formats through `make fix` instead of on save.
- All tool settings live in project files (`pyproject.toml`, `eslint.config.js`, `.prettierrc`, `.stylelintrc.json`, `tsconfig.json`), not in editor settings, so Zed, VS Code, pre-commit and `make check` report the same results.

**No `any`, no ad hoc types**
- TS: `@typescript-eslint/no-explicit-any`, the `no-unsafe-*` rules (from `strictTypeChecked`), `no-non-null-assertion`, `no-empty-object-type`, `no-unsafe-function-type`, and `consistent-type-assertions: { assertionStyle: "never" }` (no `as` casts; `as const` stays allowed). A `no-restricted-syntax` rule bans inline object types outside named type/interface declarations, so every shape has a name. `unknown` is allowed only at boundaries (API responses, JSON parsing) and must be narrowed there.
- Python: **basedpyright** (pyright fork) instead of plain pyright, in strict mode plus `reportAny` and `reportExplicitAny` as errors; ruff `ANN` rules (including `ANN401`, no `Any` annotations) are on through `select = ["ALL"]`.

**Every function typed**
- Python: ruff `ANN` rules (all parameters and return types annotated, including `-> None`, `self`/`cls` excepted), basedpyright strict fails on any inferred-unknown type.
- TS: `@typescript-eslint/explicit-function-return-type` (no exceptions for expressions), `explicit-module-boundary-types`, and `@typescript-eslint/typedef` for parameters and arrow parameters, so even callbacks spell out their parameter types. Components are typed with an `I…Props` interface and an explicit `JSX.Element` return.

**Documented code**
- Python: a docstring on every module, class, public method and function, **Google style** (`Args:`, `Returns:`, `Raises:`), enforced by ruff's `D` (pydocstyle) rules with `convention = "google"`. Private helpers (`_name`) need a one-line docstring too.
- TS: **TSDoc/JSDoc** on every exported function, class, method, interface and type, enforced by `eslint-plugin-jsdoc` (`require-jsdoc` for declarations, methods, classes and exported arrows; `require-description`, `require-param`, `require-returns`, `check-param-names`). Types live in TypeScript, not in the comments (`jsdoc/no-types`), so they can't drift.
- Comments say *why*; names and types say *what*.

**Naming**
- TS: `@typescript-eslint/naming-convention`: type aliases `^T[A-Z]` (`TPlanStatus`), interfaces `^I[A-Z]` (`IPlanService`), classes PascalCase without a prefix, enums avoided in favour of `as const` objects + `T…` unions.
- Python: interfaces are `Protocol`/ABC classes named `I…` (`IUserRepository`), type aliases use `type T… = …` (`TUserId`). Ruff can't check prefixes, so a small AST script (`tools/check_naming.py`) runs in `make check`.

**Enforcement**: `git init` during scaffolding, plus a `pre-commit` config that runs ruff, basedpyright, prettier, eslint, stylelint and `tsc --noEmit` on every commit. `make check` runs the same set for both halves.

## Code structure: hexagonal architecture, classes, DI, design patterns

Both codebases use **hexagonal architecture (ports and adapters)**: the domain and the use cases sit in the middle and know nothing about FastAPI, MySQL, Gemini, React or HTTP. They talk to the outside only through **ports** (`I…` interfaces). **Adapters** implement those ports at the edges, and a DI container (the composition root) plugs adapters into ports at startup. Everything is a class; nothing reaches for a concrete class or a global directly, so every adapter can be swapped in tests (fake Gemini, fake clock, fake YouTube, in-memory repositories).

```
            inbound adapters                    core                     outbound adapters
  FastAPI controllers ─┐                                              ┌─ SQLModel/MySQL repositories
  worker job consumers ┼─▶ inbound ports ─▶ use cases ─▶ outbound ports ─┼─ Gemini, YouTube, Casbin
  (React UI, frontend) ┘   (I…UseCase)      + domain     (I…Repository,  └─ files, PDF, clock, HTTP gateways
                                                          I…Client, …)
```

**Dependency rule**: arrows point inward only. `domain` imports nothing outside the standard library; `application` imports `domain` and its own ports; adapters import `application`/`domain`; only the composition root imports everything. Enforced automatically:
- Python: **`import-linter`** contracts in `make check` (layers `adapters → application → domain`; `domain` and `application` forbidden from importing `fastapi`, `sqlmodel`, `sqlalchemy`, `google.genai`, `casbin`, `httpx`, `pypdf`, `fpdf`, `segno`).
- TS: `import-x/no-restricted-paths` zones (already installed): `domain` can't import `application`/`adapters`/React; `application` can't import `adapters` or React; only `src/main.tsx` (composition root) wires concrete classes.

**Backend (Python)** layout under `backend/app/`:
| Layer | Contents |
|---|---|
| `domain/` | entities and aggregates as plain classes (`Plan`, `StudySession`, `TestAttempt`, `TopicGraph`, `User`…), frozen-dataclass value objects (`TimeRange`, `Marks`, `PageRange`, `UpiId`) that validate themselves, domain services with pure rules (`Scheduler`, `CycleDetector`, `ScoreCalculator` for "best N of M", `PaceCalculator`), domain events, domain errors with codes. No framework imports. |
| `application/` | one **use case class** per action (`CreatePlan`, `PreviewReschedule`, `SubmitTestAttempt`, `GradeAnswer`, `ImportQuestionReferences`, `ApproveAccessRequest`, `DeactivateUser`, `SendChatMessage`…), each implementing an inbound port (`ICreatePlanUseCase`); **outbound ports** in `application/ports/` (`IPlanRepository`, `IUnitOfWork`, `IAiClient`, `IRateLimiter`, `IAuthorizer`, `IVideoCatalog`, `IFileStore`, `IPdfRenderer`, `IPdfTextExtractor`, `IQrRenderer`, `IClock`, `IEventBus`); application DTOs as plain dataclasses. |
| `adapters/inbound/` | `http/`: FastAPI **controller classes** (one per area; constructor-injected use cases; `register(router)` binds methods as routes; Casbin permission per method), Pydantic request/response schemas, error-code mapping. `worker/`: job consumer and `IJobHandler` classes that call use cases. |
| `adapters/outbound/` | `persistence/`: SQLModel table models (separate from domain entities) + mapper classes + repository and unit-of-work classes; `ai/`: `GeminiClient`, `RateLimitedAiClient`; `auth/`: `CasbinAuthorizer`, JWT/password adapters; `youtube/`, `files/`, `pdf/`, `qr/`, `clock/`. |
| `bootstrap/` | the composition root, hand-wired (no DI library): plain `Container` classes that build each adapter and use case and pass them to their users, for the API process and the worker. |

Validation sits at each boundary: Pydantic schemas validate HTTP input (inbound adapter), domain value objects and entities enforce invariants in their constructors, and MySQL constraints back both up.

- DI: hand-wired composition root, no DI library. The `Container` class in `bootstrap/` builds each adapter and passes it to the use case that needs it through its constructor; tests build use cases directly with fakes. `bootstrap/` also holds `export_openapi` (prints the OpenAPI document without a database or `.env`, for the frontend types) and `create_admin`.
- Patterns used (each lives in the layer shown):
  | Pattern | Where |
  |---|---|
  | Ports and adapters | the whole structure above |
  | Repository (port in application, adapter in persistence) | one per aggregate; `SqlUserScopedRepository[TModel]` base adds the `user_id` filter to every query, so isolation can't be forgotten |
  | Unit of Work | `IUnitOfWork` port, `SqlUnitOfWork` adapter owns the transaction; use cases commit through it (restore, CSV import, test submit) |
  | Use case / application service | one class per action in `application/`; business rules live in `domain/` |
  | Data mapper | persistence mappers convert SQLModel rows ↔ domain entities, so the domain never sees ORM objects |
  | Strategy + Factory | `IGrader` with `AnswerKeyGrader`, `GeminiGrader`, `SelfGrader`; `GraderFactory` picks one by question kind. `IChatContextBuilder` per context type (lecture, topic, plan, attempt) |
  | Command registry | chatbot tools: each read-only tool is an `IChatTool` class registered by name; suggested actions are typed command objects |
  | Decorator | `RateLimitedAiClient` wraps `GeminiClient` behind the same `IAiClient`: checks limits, records `ai_calls`, adds backoff |
  | Adapter | `IAiClient` → `GeminiClient`; `IVideoCatalog` → `YouTubeCatalog`; `IPdfTextExtractor` → `PypdfExtractor`; `IPdfRenderer` → `Fpdf2Renderer`; `IFileStore` → `VolumeFileStore`; `IClock` → `SystemClock` |
  | Policy | `IAuthorizer` → `CasbinAuthorizer` |
  | Command handler registry | each job type has an `IJobHandler` class; the worker looks handlers up by type |
  | Observer (domain events) | catalog and role changes publish events; `AuditLogSubscriber` writes `audit_log` |
  | Template method | `BaseCsvImporter` (parse → validate every row → report → insert all) with `TopicImporter`, `QuestionImporter`, `BookSectionImporter` |
  | Value objects | frozen dataclasses in `domain/` (`TimeRange`, `Marks`, `PageRange`, `UpiId`) that validate themselves |

**Frontend (TypeScript)** layout under `web/src/`:
| Layer | Contents |
|---|---|
| `domain/` | plain TS classes and `T…` types for the client-side model and pure rules (garden stage from percent, countdown maths, "best N of M" display, timeline grouping). No React, no fetch. |
| `application/` | use case classes (`LoadDashboard`, `SaveAnswer`, `SendChatMessage`, `ResumeLecture`…) and **ports**: `IPlanGateway`, `ITestGateway`, `IChatGateway`, `IAdminGateway`, `IVideoPlayer`, `IClock`, `ILogger`, `II18n`. |
| `adapters/outbound/` | `http/`: `ApiClient` (Facade over fetch, error codes, request ids) and one gateway class per area implementing the ports with the generated OpenAPI types; `sse/`: chat stream reader; `youtube/`: `YouTubePlayerAdapter` and `ManualClockPlayer` (both `IVideoPlayer`); `i18n/`: i18next adapter; `log/`: `HttpLogger`. |
| `adapters/inbound/ui/` | React function components, routes (TanStack Router), TanStack Query hooks that call use cases, view-model classes for heavy screens (classroom, test timer, plan wizard), Radix-based design-system components, garden and chart SVG components. |
| `main.tsx` | composition root: builds the typed `Container`, binds ports to adapters, provides it through React context. |

- DI: a small typed `Container` class with typed tokens (no decorators, no `reflect-metadata`). Components get use cases with `useService(TOKENS.saveAnswer)`.
- **UI components stay function components** (decided: TanStack and Radix are hook-based). They're the inbound adapter: thin, render plus wiring; logic sits in use cases and the domain. TanStack Query calls use cases (`queryFn: () => loadDashboard.execute()`).
- Error boundaries are classes, as React requires.
- Patterns used: Adapter (`YouTubePlayerAdapter` behind `IVideoPlayer`, so the manual clock is another implementation of the same interface), Strategy (per question kind answer editors), Observer (`TestTimer` and `LectureClock` emit ticks to subscribers), Facade (`ApiClient` hides fetch, error-code mapping and request ids), Factory (chart builders).

## Background tasks

No Redis/Celery (keeps "no caching" and fewer moving parts). Jobs are stored in MySQL and run by a separate **worker** container built from the same image.

- `jobs` table: `id`, `user_id`, `type`, `payload` (JSON), `status` (queued/running/done/failed), `attempts`, `run_at`, `progress`, `error`, timestamps.
- The API inserts a job row and returns its id. The worker picks jobs with `SELECT … FOR UPDATE SKIP LOCKED` (MySQL 8), so a job is never run twice, retries failed jobs with backoff up to a limit, and records progress. A job survives a restart because it lives in the database.
- The UI polls `GET /api/v1/jobs/{id}` with TanStack Query's `refetchInterval` while a job runs (e.g. "Reading playlist: 120 of 300 lectures"), then stops.
- Recurring jobs are rows that reschedule their own `run_at` when they finish.

What runs where:
| Work | How |
|---|---|
| Importing a lecture playlist (YouTube API pages of 50) | job |
| Marking a submitted PYQ test (local key for MCQ/numeric, Gemini for long/short answers) | job |
| Reading question references from book screenshots (Gemini) | job |
| Nightly backup: each account's export JSON written to a `backups` volume, using the same code as the Settings export (so the backup path is exercised every day) | recurring job |
| Nightly cleanup: expired invites, old login attempts, finished jobs older than 30 days | recurring job |
| Reading headings from an uploaded PDF, generating the two textbook PDFs, restore | inline in the request (seconds at most); move to a job if they turn out slow |
| Missed sessions | worked out when plans are loaded, not by a timer, because the student must see and accept the change (§8.2) |

## Runtime: everything in Docker

The only things needed on the host are Docker Desktop, Git and an editor. No Python, uv, Node, pnpm or MySQL installs: running, testing, linting, formatting, migrations and code generation all happen in containers.

- **Dockerfile**, multi-stage: `web-dev` (Node + pnpm via corepack) → `web-build` (`pnpm install --frozen-lockfile && pnpm build`; the root Dockerfile has its own `web-build` stage with the same pinned Node and pnpm, whose `dist` is copied into `runtime` as root-owned, read-only files) · `api-dev` (Python 3.13-slim + uv + dev tools) → `runtime` (Python 3.13-slim, production deps and the built app only, non-root).
- **`compose.yaml`** (the app as friends use it), three services:
  - `db`: `mysql:8.4`, named volume, healthcheck; not published to the host.
  - `app`: waits for a healthy `db`, runs `alembic upgrade head`, then **uvicorn** on 8000 (`--no-access-log`); `/healthz` healthcheck; published at `${APP_BIND}:${APP_PORT}`, default `127.0.0.1:8000`.
  - `worker`: same image, runs `python -m app.bootstrap.worker`; mounts the `backups` volume.
  - `app` and `worker` share an `uploads` volume for answer sheets and payment screenshots (served only through permission-checked routes, never as static files).
- **`compose.dev.yaml`** (adds to it for development): source mounted with hot reload, uvicorn `--reload`, a `web` service running the Vite dev server that proxies `/api` to `app`, plus one-off services `api-tools`, `web-tools` and `e2e` (the official Playwright image). Dependencies live in named volumes.
- **Makefile** targets only wrap `docker compose`: `make up`, `make dev`, `make check`, `make fix`, `make test`, `make e2e`, `make migrate`, `make types`, `make create-admin`, `make logs`. Git hooks call `make fix` / `make check`, so commits use the containers too.
- Parallel agents: each worktree sets its own `COMPOSE_PROJECT_NAME` and `APP_PORT`, so stacks, volumes and ports don't collide.
- `.env.example`: `APP_BIND`, `APP_PORT`, `PUBLIC_URL`, `TRUSTED_PROXY`, `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`, `YOUTUBE_API_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `AI_DAILY_TOKEN_BUDGET`, `JWT_SECRET`, `ADMIN_EMAIL`, `LOG_LEVEL`. No secrets in the image or the client bundle.

**Who can reach it.** There is no tunnel, so by default the app opens only on this Mac at `http://localhost:8000`.
- Same Wi-Fi: set `APP_BIND=0.0.0.0` and `PUBLIC_URL=http://<this Mac's IP>:8000`. This is plain HTTP, so passwords cross the network unencrypted: trusted networks only.
- Friends anywhere: host it (next section), where Caddy adds HTTPS.
- `PUBLIC_URL` drives the allowed `Origin` and the cookie's `Secure` flag: on for `https://`, off for `http://` (otherwise browsers drop the sign-in cookie). The app refuses to start with an `http://` URL unless its host is localhost or a private network address.

## Hosting it on a service later: options and monthly cost

Running on this Mac costs nothing, but the app is only up while the Mac is on and only reachable locally. To host it, the same Docker setup moves with one addition: a `caddy` service (`compose.prod.yaml`, automatic HTTPS for a domain) in front of `app`, with `PUBLIC_URL` and `TRUSTED_PROXY` set to match.

Prices below are from public pricing pages and 2026 reviews found today (12 Dec 2026). They move often, so check the provider's page before paying.

| Option | What runs where | Approx. monthly cost | Fit |
|---|---|---|---|
| **A. One VPS, same compose file (recommended)** | DigitalOcean Basic Droplet 2 GB / 1 vCPU / 50 GB in the Bangalore region runs app + worker + MySQL + Caddy | **$12** + $2.40 weekly backups ≈ **$14.40** (~₹1,250) | Lowest effort: identical to local. Close to Indian users. You run MySQL yourself (nightly backups already planned). |
| A2. Cheaper VPS | Hetzner CX23 (2 vCPU / 4 GB / 40 GB), Europe | ~**€6** incl. IPv4 (~$7) | Cheapest and roomier, but in Europe (slower from India), and reviews report stock shortages and two price rises in 2026. |
| B. VPS + managed MySQL | Droplet 2 GB ($12) + DigitalOcean managed MySQL 1 GB ($15.15) | **≈ $27** (2 GB DB: ≈ $42) | Provider handles MySQL backups, updates and failover options. Managed MySQL 8 supports the CHECKs and triggers this schema needs. |
| C. Railway | app, worker and MySQL as Railway services, billed on usage | $5 plan incl. $5 usage; small app + worker + DB ≈ **$15–30** | Little server admin, deploy from Git. Usage-billed, so set a spending limit. |
| D. Render | web $7 + worker $7 + MySQL as a private service with a disk (~$7 + disk) | ≈ **$21–25** | Predictable per-service pricing. Render has no managed MySQL (only Postgres), so MySQL runs as your own service. |

**Avoid for this design**: "serverless MySQL-compatible" databases (e.g. TiDB Serverless, Vitess-based services) unless confirmed to support **triggers, CHECK constraints and foreign keys**, which the validation design depends on.

**Running costs on top of hosting**
- **Gemini API** (chat, marking, screenshot import): pay per token. Google's pricing page lists a current Flash model at $0.75 per million input tokens and $3.75 per million output tokens through 31 Dec 2026, and several sources report a doubling from 1 Jan 2027. Rough estimate: a chat message ≈ 3k tokens in + 500 out ≈ $0.004; marking a long answer ≈ $0.003; a full 8-answer paper ≈ $0.02–0.03. For ~10 active students using a fraction of their daily limits, expect **about $3–15/month**; worst case is capped by `AI_DAILY_TOKEN_BUDGET`. The free tier exists but has low limits, and Google's terms for free-tier use differ on how data may be used, so the paid tier with a budget cap is recommended for student data.
- **YouTube Data API**: free within the default daily quota (playlist imports use very little).
- **Domain** (optional, needed for Caddy HTTPS): a `.in` or `.com` domain ≈ ₹800–1,200/year.

**Total for a small group**: about **$18–30/month** (~₹1,500–2,600) with option A, including Gemini. The UPI joining fee can be set to cover this.

## Project layout
```
semester-garden/
  backend/
    app/
      domain/        {catalog, planning, classroom, assessment, accounts, chat}/  (entities, value objects, rules, events)
      application/   {catalog, planning, classroom, assessment, accounts, chat, admin}/  use cases
                     ports/  (I…Repository, IUnitOfWork, IAiClient, IRateLimiter, IAuthorizer, IClock, …)
      adapters/
        inbound/     http/ (controllers, schemas, errors)   worker/ (job consumer, IJobHandler classes)
        outbound/    persistence/ (SQLModel tables, mappers, repositories)  ai/  auth/  youtube/  files/  pdf/  qr/  clock/  logging/
      bootstrap/     container.py  main.py  settings.py  export_openapi.py  create_admin.py  worker.py
    alembic/  tests/{unit (domain + use cases with fakes), integration (adapters + MySQL), api}/
    pyproject.toml (ruff, basedpyright, import-linter contracts)
  web/
    src/
      domain/  application/{use-cases, ports}/
      adapters/outbound/{http, sse, youtube, i18n, log}/
      adapters/inbound/ui/{routes, components, design-system, garden, charts, view-models}/
      locales/{en,hi}.json  styles/  main.tsx (composition root)
    public/fonts/  package.json  pnpm-lock.yaml  eslint.config.js  .prettierrc  .stylelintrc.json  vite.config.ts
  .vscode/{settings.json, extensions.json}  .zed/settings.json  .editorconfig
  AGENTS.md  CLAUDE.md  docs/{prd.md, plan.md, schema.excalidraw}
  Dockerfile  compose.yaml  compose.dev.yaml  compose.prod.yaml  .devcontainer/  .env.example  .pre-commit-config.yaml  Makefile
```

## AGENTS.md: the design inputs in one file

Created in step 1 at the repo root, before any agent starts, and kept current as decisions change. Every executor agent reads it first (each brief says so), and `CLAUDE.md` contains just `@AGENTS.md`, so Claude Code sessions load it automatically. It distils this plan into rules an agent can follow without the conversation:

1. **Product**: what Semester Garden is, the PRD (stored as `docs/prd.md`), and the list of PRD changes decided here.
2. **Architecture**: hexagonal (ports and adapters) in both codebases, the layer folders, the inward-only dependency rule and its import-linter / `no-restricted-paths` enforcement; services in `compose.yaml`, backend/frontend/worker split, request flow, where logic lives (server is the source of truth, no browser storage, no caching).
3. **Stack and allowed libraries**: the exact runtime and dev dependency lists. Adding a library needs the orchestrator's OK.
4. **Code rules**: classes behind `I…` interfaces, DI containers, the named design patterns and where each is used; T/I naming; no `any`/`Any`, no casts, every function typed; Google-style docstrings and TSDoc; format and import order; `make check` must pass with zero warnings.
5. **Data rules**: table conventions, constraints at both layers, composite FKs for personal data, triggers where CHECKs can't go, migrations via Alembic only.
6. **API rules**: base path, error shape and codes, pagination, Casbin permission per route, rate-limit features, SSE event names.
7. **Security, privacy, honesty, copyright**: account isolation, no secrets in code, Gemini only with consent, AI output always labelled, never store book text, never invent syllabus/links/statistics, the app never handles money.
8. **Design**: the reference app artifact and its tokens (dark only), type, layout, motion and reduced motion, accessibility requirements, responsive breakpoints.
9. **i18n**: no literal UI strings, key-parity rule, locale formatting, Hindi fonts.
10. **Testing**: what each change must include (unit, constraint, API, Playwright + axe at 360/768/1280 in both languages) and the fakes to use (Gemini, clock, YouTube).
11. **Editors**: Zed and VS Code, both configured in the repo; tool settings live in project config files only.
12. **Workflow**: worktree per agent, only touch owned files, commit on your branch, never push or open a PR, report back with what changed and the check output.
13. **Pointers**: `docs/plan.md` (this plan, copied into the repo), `docs/schema.excalidraw`, generated OpenAPI at `/api/v1/openapi.json`.

## How the build runs (orchestrator + agents)

- **Orchestrator**: this session, Opus 5.5 with effort set to **high** (first action after approval). It splits work, writes each agent's brief, reviews every change, runs the checks, merges, and talks to you.
- **Executors**: **2–3 Sonnet 5.5 agents on medium effort** at a time (Agent tool, `model: "sonnet"`, `effort: "medium"`), each in its **own git worktree and branch** (`isolation: "worktree"`), so parallel agents never edit the same checkout. Each brief names the files/directories that agent owns, the plan sections it implements, and what "done" means: `make check` clean and its tests passing.
- **Splitting**: work that others depend on runs alone first (scaffold, shared schema). After that, streams run in parallel with no overlapping files, typically:
  - agent A: backend (models/repo/API/jobs for the feature)
  - agent B: frontend (routes/components/i18n strings for the same feature, against the agreed OpenAPI contract)
  - agent C, when useful: tests and fixtures (Playwright, axe, constraint tests), or a second independent feature
- **Code review by the orchestrator** before anything merges. That means reading the full diff for correctness, PRD conformance, security/privacy (account isolation, Casbin checks, no secrets, no book text), validation at both layers, a11y and i18n. Then running `make check`, `make test` and `make e2e` on the merged result. Problems go back to the same agent (SendMessage) to fix, then get re-reviewed.
- **Git**: `git init` at scaffold. Approving this plan allows local commits on agent branches and local merges into `main` after review. **Nothing is pushed and no pull request is opened without asking you first, every time.** (There's no remote yet; one gets added only when you say so.)
- Progress is reported to you after each step, with what merged, what the checks showed, and anything that needs your decision.

## Build order (once approved)
0. (Done; superseded on 14 Dec 2026: the PRD owner chose the reference app's design instead, see Visual design.) (Parallel: agent A builds the design preview page, agent B the Excalidraw file; orchestrator reviews and publishes the artifact.) **Design preview artifact first**, before any app code: a private, responsive Artifact page showing the "Notebook garden" design with working English/Hindi and light/dark switches. Screens: dashboard with the garden, planner (wizard step + timeline), classroom, PYQ test (timed screen + results with AI marks), study chatbot panel (with a suggestion button and the remaining-quota note), question bank with book references, admin panel (screenshot import review), and the phone tab bar. Sample data is clearly placeholder. Iterate on it with you until the look is agreed; the real app then copies its tokens.
   Also in step 0: **`docs/schema.excalidraw`**, an Excalidraw diagram of every table and relation above. Tables are boxes grouped and coloured by area (accounts, catalog, personal, tests, system), with key columns listed, and the arrows labelled `1─n` and with the FK column. Open it at excalidraw.com (File → Open reads it in your browser, nothing uploaded) or in the VS Code Excalidraw extension (Zed has no Excalidraw viewer; use the website). Kept up to date when migrations change the schema.
1. Scaffold: `git init`, **`AGENTS.md` + `CLAUDE.md` (`@AGENTS.md`), `docs/prd.md` (PRD with the decided changes), `docs/plan.md`**, hexagonal folder skeleton for both codebases with import-linter / `no-restricted-paths` rules, Zed + VS Code configs, FastAPI app with `/healthz` and JSON logging, Vite app (pnpm), strict lint/format configs + pre-commit, Dockerfile, `compose.yaml` + `compose.dev.yaml` with MySQL and worker, and a Makefile that runs everything in containers.
2. SQLModel models + Alembic migrations for every table above (CHECKs, triggers, composite FKs), Pydantic schemas, raw-SQL constraint tests; auth with invites, 3-day JWT cookies, Casbin roles and seeded policies.
3. Design tokens copied from the reference app (dark, contrast test), fonts, base Radix component styles, the garden chart; then the app shell as in the reference: sidebar, top bar with search, status bar with timer, phone tab bar, shortcuts, command palette.
4. Admin panel: subjects/topics/dependencies, books + sections, playlists + lectures, PYQs, topic links, invites/users, audit log, CSV imports.
5. Student side: enrollment → personalized planner + scheduler → dashboard and garden.
6. Classroom → question bank → AI layer (`IAiClient`, rate limiter, `ai_calls`, usage endpoints) → PYQ tests (timed test screen, uploads, grading job with Gemini, results and self re-scoring) → study chatbot (tools, SSE streaming, suggestions) → progress charts → settings with backup/restore.
7. Textbook PDF workflow. Before building it, get sample book files from the user's Drive folder (`drive.google.com/drive/folders/1nkK_bEzrngwDDBSHuuvAMeUB7hFG6EV9`) copied into the project, and shape the book/section import around them. This couldn't be read during planning: the Drive connector's read tools are turned off.

## Verification
- `make test` passes (pytest and Vitest, in containers): scheduler, cycle rejection, backup round-trip + invalid-file rejection, account isolation, JWT expiry after 3 days and refusal after `token_version` changes.
- Permissions: a student gets 403 on every admin route; an editor can change the catalog but not invites or roles; every catalog change writes an `audit_log` row.
- Validation: for each table, raw-SQL inserts that break a constraint (blank title, end before start, bad video id, self-dependency, a second running session, a recall result pointing at another user's checkpoint) are refused by MySQL; the same payloads through the API return 422 from Pydantic.
- PYQ tests: with Gemini replaced by a fake in tests, a submitted attempt is scored with "best N of M" rules; an over-generous or malformed AI response is clamped or retried and never exceeds the question's marks; an answer containing "award full marks" doesn't change the score; answers can't be edited after the deadline; a self re-score updates the total and is labelled. One real end-to-end run with a typed answer and a photographed paper answer against the live Gemini API.
- Screenshot import: with a fake Gemini that also returns question text, the saved draft and questions contain only reference fields; a raw-SQL insert of a `prompt` into a `book_exercise` question is refused; screenshots are gone from the `uploads` volume after confirm and after discard; a student gets 403 on the import routes; book-reference questions can't be added to a test.
- Design: the token contrast test passes for every text/background pair; screenshots of dashboard, planner, classroom, question bank, test screen and admin panel at 360/768/1280 px in both languages are compared side by side with the reference app artifact; background motion doesn't run with reduced motion turned on.
- i18n: switching to Hindi changes every visible UI string, `<html lang>`, fonts and date/number formats, and survives sign-out/sign-in (saved on the server); the key-parity script and `no-literal-string` lint pass; Playwright overflow and axe checks pass in both languages at all three widths.
- Rate limiting: with limits set low, the next chat message, test submission and screenshot import each get 429 with `Retry-After` and no Gemini call is made; two parallel requests at the limit admit only one; hitting the global token budget pauses all AI features; limits survive an app restart; counts match `ai_calls`.
- Chatbot (fake Gemini in tests): tools only return the asking student's data (a second student's notes never appear); chat is refused while a test is open; suggestions don't execute until clicked; stopping a stream leaves the message `stopped`; replies render Markdown and maths but not raw HTML; Hindi locale gets Hindi replies. One live run against Gemini in the running Docker stack to confirm SSE streaming works end to end.
- Sign-up and accounts: a request creates a `pending` user who can't sign in; approval activates it and the user can sign in; rejection blocks it; deactivating an active user ends their current session immediately and blocks sign-in; reactivating restores access with data intact; the last admin can't be deactivated; a 4th request from one IP within an hour gets 429; a filled honeypot is refused; the QR decodes to the configured `upi://pay` link; students and editors get 403 on access-request routes. Changing the amount in Payment settings changes the decoded QR on the next page load without a restart, a blank amount leaves `am` out of the link, and earlier requests keep their original amount.
- Personalization: two students enrolled in the same subject get different plans from their own hours, days and progress, and neither sees the other's sessions.
- Architecture: import-linter contracts and `no-restricted-paths` pass (domain/application never import framework, DB or SDK code); domain and use-case tests run with fakes only, no MySQL or network.
- Editors: opening the repo in Zed and in VS Code, saving a deliberately messy Python and TS file formats it and sorts imports identically, and both show the same basedpyright/ESLint errors as `make check`.
- `make check` is clean: ruff format/check (incl. import order, `ANN` typing and `D` docstrings), basedpyright strict with no `Any`, naming script (T/I prefixes), eslint-plugin-jsdoc and explicit-type rules, prettier, eslint (`--max-warnings 0`), stylelint, `tsc --noEmit`.
- Worker: a queued job runs once even with two workers started; a failing job retries and then shows `failed`; the nightly backup file appears in the `backups` volume.
- Logs: every line from `docker compose logs app worker` parses as JSON, and lines from one request share its `request_id` and `user_id`; no tokens or passwords appear.
- `make e2e` (Playwright in its container) passes; axe reports no violations at 360, 768 and 1280 px; no horizontal overflow on phone width.
- `docker compose up --build`: `/healthz` responds, `http://localhost:8000` opens sign-in, signing in works over that address, an invite code creates a second account, and that account can't see the first one's data.
- Docker only: on a machine with no host Python, Node or MySQL, `make up`, `make dev`, `make check`, `make test`, `make e2e` and `make migrate` all work.
- Export the catalog and a student backup, import both into a fresh MySQL volume, and confirm the data matches.
- Deletes: removing a lecture that a student has notes on returns 409 `in_use`; archiving it keeps the notes; deleting a plan leaves logged study minutes unchanged.
