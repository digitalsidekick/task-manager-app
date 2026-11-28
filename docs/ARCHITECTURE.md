# Personal Task Manager — Architecture Plan

## 1. Reference

- **PRD:** [Personal Task Manager Web App PRD](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/TASKMANGER/pages/66140)
- **Architecture page:** [Personal Task Manager Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/TASKMANGER/pages/491521)
- **Status:** Approved architecture baseline
- **Scope:** Private, single-user task management web application with offline-first behavior and synchronization.

## 2. Goals and principles

The system prioritizes fast local interactions, reliable offline use, simple operation, privacy, and a path to future multi-user support without a rewrite.

1. The browser is an offline-capable client, not merely a thin server UI.
2. PostgreSQL is the authoritative server-side source of truth.
3. Every write is owner-scoped, auditable, and idempotent where synchronization is involved.
4. Optimistic local updates provide immediate UX; synchronization is observable.
5. API, database, and UI components are modular and independently testable.
6. Security and accessibility are defaults.

## 3. Technology stack

### Frontend

React with TypeScript, Vite, React Router, TanStack Query, Dexie over IndexedDB, and Workbox/service worker. Vitest and Testing Library cover unit/component tests; Playwright covers end-to-end tests. The UI uses accessible responsive layouts for desktop, tablet, and mobile.

### Backend

Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2 async ORM with asyncpg, PostgreSQL 16+, and Alembic migrations. Argon2id hashes passwords. Secure cookie-based sessions are used instead of tokens in localStorage. pytest, pytest-asyncio, httpx, Ruff, and mypy support quality checks.

### Operations

Docker multi-stage images, GitHub Actions, HTTPS ingress, structured JSON logs, health endpoints, metrics, error monitoring, and managed PostgreSQL backups with restore verification. Redis is optional for later distributed rate limiting and job queues; an MVP may use a database-backed outbox/job pattern.

## 4. Repository structure

```text
.
├── app/
│   ├── main.py
│   ├── api/              # routers and dependency wiring
│   ├── core/             # settings, security, logging
│   ├── db/               # engine, session, migration integration
│   ├── models/           # SQLAlchemy models
│   ├── schemas/          # Pydantic request/response models
│   ├── services/         # task, sync, export, auth services
│   └── jobs/             # reminders, exports, cleanup/outbox workers
├── frontend/
│   ├── src/              # components, features, pages, db, sync, lib
│   └── public/
├── tests/                # unit, integration, and e2e tests
├── alembic/
├── docs/
├── infra/
├── requirements.txt
├── Dockerfile
└── .github/workflows/ci.yml
```

## 5. Domain and database schema

All primary keys are UUIDs. User-owned tables include `owner_id`; every service query scopes by authenticated owner. Timestamps are UTC `timestamptz`; the client stores a user timezone for display and recurrence calculations.

### users

`id`, normalized unique `email`, `password_hash`, `timezone`, `created_at`, `updated_at`, `deleted_at`.

### sessions

`id`, `user_id`, `token_hash`, `expires_at`, `created_at`, `last_seen_at`, `revoked_at`, `user_agent`, `ip_hash`. Store only a hash of the session token.

### projects

`id`, `owner_id`, `name`, `description`, `color`, `created_at`, `updated_at`, `archived_at`, `deleted_at`. Enforce unique active project names per owner.

### tags

`id`, `owner_id`, `name`, `color`, `created_at`, `updated_at`, `deleted_at`. Enforce unique active tag names per owner.

### tasks

`id`, `owner_id`, `project_id` nullable, `parent_task_id` nullable, `title`, `description`, `status` (`TODO`, `IN_PROGRESS`, `BLOCKED`, `DONE`), `priority` nullable, `due_at`, `due_timezone`, `completed_at`, `archived_at`, `recurrence_rule_id` nullable, `created_at`, `updated_at`, `deleted_at`, `version`.

Indexes: `(owner_id, updated_at)`, `(owner_id, due_at)`, `(owner_id, status)`, `(owner_id, deleted_at)`, plus project and parent foreign keys. Use PostgreSQL full-text search over title and description; add trigram indexes only after measurement.

### task_tags and subtasks

`task_tags` has `task_id`, `tag_id`, and `created_at`, with a composite primary key. Subtasks use tasks with `parent_task_id` and `position`, avoiding duplicate lifecycle logic; enforce a maximum nesting depth in the service layer.

### recurrence_rules

`id`, `owner_id`, `frequency`, `interval`, `weekdays`, `day_of_month`, `until_at`, `timezone`, `created_at`, `updated_at`, `deleted_at`. Completion creates the next occurrence transactionally and never duplicates an occurrence for one source completion.

### reminders

`id`, `owner_id`, `task_id`, `remind_at`, `channel`, `delivered_at`, `dedupe_key`, `created_at`, `cancelled_at`. The dedupe key is unique per owner.

### sync_changes

`sequence` (monotonic bigint), `owner_id`, `entity_type`, `entity_id`, `operation`, `entity_version`, `changed_at`, `payload`. Clients pull changes after a cursor; retention is documented and tombstones remain until safe to remove.

### export_jobs

`id`, `owner_id`, `format`, `status`, `requested_at`, `completed_at`, `expires_at`, `error_code`, and an object-storage reference if exports become asynchronous. Small MVP exports may stream with bounded limits.

Use soft deletion for normal task operations. Hard deletion is a separately authorized account operation after export and confirmation. Foreign keys use restrictive or soft-delete-safe behavior.

## 6. API design

REST JSON endpoints are versioned under `/api/v1`:

- `/auth/register`, `/auth/login`, `/auth/logout`, `/auth/sessions`, `/auth/me`
- `/tasks` and `/tasks/{id}` for CRUD, archive/restore, complete, and filtered pagination
- `/projects` and `/tags`
- `/sync/push` and `/sync/pull?cursor=...`
- `/exports` for JSON/CSV export
- `/account` for deletion and privacy controls
- `/health/live` and `/health/ready`

List endpoints use cursor pagination and accept combined project, tag, status, priority, completion, due-range, and full-text filters. Responses include stable IDs, timestamps, versions, and deletion tombstones. Use idempotency keys for retried mutations and ETags/`If-Match` where useful. Return consistent problem-detail errors.

## 7. Offline and synchronization

1. The service worker caches the versioned app shell. Dexie stores local tasks, projections, and outbound operations.
2. A mutation is written locally and rendered optimistically in the same transaction as an outbound operation.
3. When online, the coordinator pushes queued operations in order with idempotency keys and exponential backoff.
4. The client pulls changes using a cursor and applies them transactionally, preserving tombstones during retention.
5. Initial conflicts use latest-change-wins based on server-normalized `updated_at`/version. The UI records a warning when a local edit is superseded.
6. Failed operations remain visible and retryable; synchronization state and recovery actions are clear.
7. Refreshes, duplicate requests, and multiple tabs are safe; use a browser lock or leader election for the active sync worker.
8. Notifications are deduplicated by reminder `dedupe_key`; browser notification permission is optional.

## 8. Security and privacy

Enforce TLS and HSTS. Use Argon2id, secure expiring HttpOnly/Secure/SameSite cookies, CSRF protection for cookie-authenticated writes, strict CORS, CSP, X-Content-Type-Options, Referrer-Policy, and frame protections. Escape user content, use parameterized queries, rate-limit login/export/deletion, and never log task content or credentials. Scope every query by authenticated owner and test cross-owner access explicitly.

Provide logout-all-sessions, export, deletion, and a privacy notice. Treat GDPR alignment as a design goal, not a certification claim. Encrypt managed storage/backups where supported and use least-privilege service credentials.

## 9. Performance, reliability, and accessibility

Optimistic local actions target under 100 ms; server search targets under 300 ms for 10,000 tasks. Virtualize long lists and use cursor pagination. Use readiness checks, bounded timeouts, safe-operation retries, and exponential backoff. Target 99.5% monthly backend availability. Monitor latency, errors, sync failures, queue depth, and database health; test backup restoration.

Use semantic HTML, keyboard navigation, focus management, visible non-color status indicators, sufficient contrast, reduced-motion support, and screen-reader labels toward WCAG 2.1 AA.

## 10. Testing

Unit-test domain rules, recurrence, conflict resolution, filtering, and security helpers. Integration-test PostgreSQL migrations, owner isolation, transactions, sync idempotency, and exports. Test frontend components for keyboard/accessibility and offline state. Playwright covers login, quick add, lifecycle, filters, offline creation, reconnect/sync, and deletion confirmation.

## 11. CI/CD and deployment

GitHub Actions runs on pull requests and pushes to `main`. It installs pinned dependencies, runs Ruff, mypy, pytest with PostgreSQL, frontend lint/typecheck/build, and security/dependency scans. Main builds produce an immutable Docker image. Deployment is gated on checks, applies backward-compatible Alembic migrations before rollout, performs health checks, and supports rollback. Destructive migrations require a separate reviewed step.

The Docker image uses a multi-stage build, runs as non-root in production, exposes port 8000, and starts FastAPI with a production ASGI server. Secrets are supplied by the deployment platform and never committed. Configure managed PostgreSQL, HTTPS ingress, backups, logging, and alerting.

## 12. Delivery phases

### MVP

Authentication, task/project/tag CRUD, statuses, priorities, due dates, Inbox/Today/Upcoming/Overdue/Completed views, search/filter, subtasks, archive/restore, JSON/CSV export, responsive accessibility, service-worker shell caching, IndexedDB optimistic writes, and cursor-based sync.

### Follow-up

Kanban and calendar views, recurring task UX, browser reminders and durable reminder worker, natural-language quick add, richer backup/restore, operational dashboards, Redis-backed jobs, and advanced conflict history.

### Out of scope

Collaboration, shared projects, comments/mentions/assignments, chat, native mobile apps, third-party integrations, AI planning, attachments, advanced time tracking, and formal compliance certification.

## 13. Open operational decisions

Before production launch, select hosting, domain/email delivery, monitoring, backup retention, data residency, and privacy/legal text. Validate with realistic 100,000-task fixtures and conduct a security review before public exposure.
