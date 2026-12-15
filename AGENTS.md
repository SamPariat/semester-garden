# Semester Garden: rules for every agent

Read this first. Details live in `docs/plan.md` (approved plan; read only the sections you need) and `docs/prd.md` (original PRD). Order of authority: the user's latest instruction, this file, the plan, the PRD.

## Product
A study planner for university students: subjects, lectures, books and past papers become a personal, dated plan, and progress shows as a garden. Admins enter the **shared catalog**; each student has **private personal data**. Interface in English and Hindi.

## Architecture
- Server is the only source of truth. No browser storage of data, no caching layer, `Cache-Control: no-store` everywhere.
- `backend/` (FastAPI, Python 3.13) and `web/` (React, TypeScript), one Docker image. MySQL 8.4. A `worker` process runs jobs from the MySQL `jobs` table.
- Hexagonal in both codebases. `domain` imports only the standard library; `application` (use cases and ports) imports `domain`; `adapters` implement ports; only the composition root (`bootstrap/`, `main.tsx`) wires concrete classes. Enforced by import-linter and `import-x/no-restricted-paths`.

## Docker only
- Never install Python, Node, MySQL or packages on the host. Everything runs through `make` targets that wrap `docker compose`.
- In a worktree, set your own `COMPOSE_PROJECT_NAME` and `APP_PORT`. Stop and remove only your own project's containers and volumes.
- No ngrok or other tunnel. The app binds to `127.0.0.1` by default.

## Libraries
- Backend runtime: fastapi[standard], sqlmodel, alembic, pymysql, cryptography, pwdlib[argon2], pyjwt, casbin, casbin-sqlalchemy-adapter, google-genai, pypdf, fpdf2, segno, structlog. Dev: pytest, ruff, basedpyright, import-linter, pre-commit.
- Frontend: the list in the plan's "Frontend" section.
- Add a library only when its feature is being built. Anything not listed needs the orchestrator's OK. Pin exact versions in lockfiles, and check current docs or the installed source instead of trusting memory.

## Code rules
- Classes behind `I…` interfaces, constructor injection, patterns as named in the plan's "Code structure" section. Don't add a layer, pattern or abstraction that nothing uses yet.
- Naming: types `T…`, interfaces `I…` (Python `Protocol`/ABC too).
- No `any`/`Any`, no casts, every parameter and return typed. If a third-party library forces an exception, keep it inside one adapter, as a single-line ignore with the rule name and a reason.
- Google-style docstrings (Python) and TSDoc (TS). Comments say why.
- `make check` passes with zero warnings. Never weaken a rule to get there; report the conflict instead.

## Data rules
- Validate at both layers: Pydantic (`strict`, `extra="forbid"`) and MySQL (NOT NULL, CHECK, UNIQUE, FK, ENUM, triggers).
- Table definitions and delete rules are in the plan's "Table definitions". The delete rules win over the per-table notes.
- MySQL rejects a CHECK on a column whose foreign key has a CASCADE or SET NULL action: use RESTRICT or a trigger. Triggers don't fire for cascaded changes.
- Personal rows always carry `user_id`, repositories always filter by it, and child rows use composite FKs `(parent_id, user_id)`.
- Schema changes only through Alembic. SQLModel table classes don't validate on creation; request and response models are separate Pydantic classes.

## API rules
- Base path `/api/v1`, with the error shape, status codes and pagination from the plan's "API" section. Errors carry codes and parameters, never sentences.
- Every admin route has a Casbin permission. Someone else's row returns 404.

## Security, privacy, honesty
- No secrets in code, images, logs or commits. Never log passwords, tokens, cookies, invite codes, or note and answer text.
- Gemini only with the student's consent; AI output is always labelled.
- Never store book text. Never invent syllabus content, links, editions or statistics; sample data is labelled as sample.
- The app never handles money. It shows a UPI QR (admin-configurable amount) and stores the reference the user types.

## Design and languages
The look is the reference app at `https://claude.ai/artifact/MSoGFG1NTPcd8WBy8dAGDb` (dark, compact, code-editor style); its tokens, type and layout are in the plan's "Visual design". Design changes are made in that artifact, not in new preview pages. The "Notebook garden" preview was rejected: don't use it. Keep the reference's look, but follow this file and the plan for behaviour: data on the server, English and Hindi, references only for book questions. WCAG AA, visible focus, 44 px targets, reduced motion, no sideways scroll from 360 px. No literal UI strings: every key exists in `en.json` and `hi.json`.

## Tests
Unit tests for domain and use cases with fakes; integration tests against real MySQL, including raw SQL that must be refused; API tests for permissions and account isolation. Never call live external services in tests.

## Workflow
- Executor agents run as Sonnet 5.5 on medium effort (Agent tool: `model: "sonnet"`, `effort: "medium"`), each in its own git worktree and branch.
- Work only in your worktree and only on the paths your brief gives you. Commit in stages on your branch.
- Never push, open a PR, merge, or publish anything.
- Report what changed, the real output of the checks, and anything unfinished or uncertain.
