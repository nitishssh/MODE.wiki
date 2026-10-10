# Architecture

## Big picture

```text
 ┌──────────────────────────────┐        ┌───────────────────────────────────────────┐
 │ Clients                      │        │ Next.js server (Node 24, runtime=nodejs)  │
 │                              │  HTTP  │                                           │
 │ today:   src/app/page.tsx    │ ─────► │ src/app/api/**/route.ts   (thin handlers) │
 │          (same-origin web)   │ cookie │        │  route() wrapper → errors → JSON  │
 │                              │        │        ▼                                  │
 │ planned: client/ Expo app    │ bearer │ src/lib/auth/*   who is calling? allowed? │
 │          iOS / Android / web │ ─────► │        ▼                                  │
 │          Windows (PWA)       │        │ src/lib/modules/*  domain logic (sync)    │
 └──────────────────────────────┘        │        ▼                                  │
                                         │ src/lib/db/core.ts  transaction()          │
                                         │        ▼                                  │
                                         │ node:sqlite DatabaseSync → .data/*.sqlite │
                                         └───────────────────────────────────────────┘
```

The backend is the Next.js **route handlers** under `src/app/api`. The single page at `src/app/page.tsx` is a starter preview that the plan retires in favour of an Expo Router app in `client/`, with the web build served by the same Next host at `/`.

## Layers

### 1. Route handlers (`src/app/api/**/route.ts`)

Each handler is a few lines:

1. `export const runtime = "nodejs"` and `dynamic = "force-dynamic"`, because SQLite needs Node and nothing may be cached.
2. Wrap the body in `route(context, handler)` from `src/lib/http.ts`.
3. Call `requireActor(request, db, { permission, mutation })` or `optionalActor(...)`.
4. Parse the body with `readJson(request, zodSchema)`.
5. Call a domain function on `getDatabase()` and return `json(...)`.

Handlers hold no business rules.

### 2. HTTP helpers (`src/lib/http.ts`)

- `json(data, init)` always sets `Cache-Control: no-store`.
- `readJson(request, schema)` turns bad JSON or Zod failures into a `ValidationError` with per-field `details`.
- `route()` catches everything. A `DomainError` becomes `{error, code, details?}` with its status. Anything else is logged and returns a generic 500, so stack traces and file paths never reach the client.

### 3. Errors (`src/lib/errors.ts`)

Domain errors carry their own HTTP status:

| Class | Status | `code` |
|---|---|---|
| `ValidationError` | 400 | `validation_failed` |
| `UnauthorizedError` | 401 | `unauthenticated` |
| `ForbiddenError` | 403 | `forbidden` |
| `NotFoundError` | 404 | `not_found` |
| `ConflictError` | 409 | `conflict` or custom |
| `DuplicateMemberError` | 409 | `duplicate_member` |

Domain code throws these. It never builds a `Response`.

### 4. Auth (`src/lib/auth/`)

- `session.ts`: token generation, SHA-256 hashing, reading the token from a request, cookie strings.
- `password.ts`: scrypt hash and verify.
- `permissions.ts`: roles, permissions and the role matrix.
- `authorize.ts`: `requireActor` and `optionalActor`.
- `../mutation-guard.ts`: same-origin check for cookie writes.

See [[Authentication and Sessions]] and [[Security Model]].

### 5. Domain modules (`src/lib/modules/`)

Each module is a factory `createXModule(ctx)` that returns plain functions bound to a shared `DbContext`:

- `identity.ts`: members, register, login, logout, `getActor`, roles, passwords, audit trail, clubs.
- `dashboard.ts`: the club overview, with fields redacted by permission.

Future tickets add modules here (membership, events, merch, announcements, tasks, treasury). Each one scopes queries by `actor.clubId`.

### 6. Database (`src/lib/database.ts`, `src/lib/db/`)

- `openClubDatabase(filename, { now })` opens SQLite, sets pragmas (`foreign_keys = ON`, `busy_timeout = 5000`, WAL for files), runs migrations, builds modules and returns one object that spreads all module functions plus `health()` and `close()`.
- `getDatabase()` caches one connection on `globalThis`, so Next dev reloads don't open new handles. It reopens if `SQLITE_PATH` changes, which tests rely on.
- `db/core.ts` provides `transaction()`, constraint-error helpers, row converters and club-date helpers.
- `db/migrations.ts` holds the versioned schema and seeds.

See [[Database and Migrations]].

## Key design decisions

| Decision | Why |
|---|---|
| Native `node:sqlite`, synchronous | Zero setup for a hackathon. Synchronous calls with **no `await` inside a transaction** make `BEGIN IMMEDIATE` a real serialization point for capacity and stock checks. |
| Money as integer paise | No floating-point rounding. Display divides by 100. |
| Injected clock (`now`) | Tests control time. `MODE_DEMO_NOW` freezes it for demos. |
| Club calendar is Asia/Kolkata | `clubDate()` adds +05:30 before taking the date, so "expires today" means an IST day. |
| One club per member, queries scoped by `clubId` | Multi-club safety from day one, even though the starter runs one club. |
| Contracts in one file (`src/lib/contracts.ts`) | One source of truth. The Expo client will get a synced copy with a CI drift check. |
| Permissions, not role names, drive the UI | `SessionUser.permissions` lets the matrix change without screen changes. |
| Ledger as the spine (planned) | Every money-moving module posts with `postLedgerEntry()` in the same transaction, and a reconciliation test enforces it. See [[MVP Design and Roadmap]]. |

## Request lifecycle example: `POST /api/members`

1. `route("member creation", …)` wraps the call.
2. `requireActor(request, db, { permission: "members:create", mutation: true })`
   - `readSessionToken` picks the bearer token if `Authorization` is present, otherwise the `mode_session` cookie.
   - `db.getActor(token)` hashes it, joins `sessions` and `members`, and rejects revoked or expired sessions → 401 if none.
   - Cookie request plus `mutation` → `assertSameOrigin` → 403 if cross-origin.
   - `assertPermission` → 403 if the role lacks `members:create`.
3. `readJson(request, createMemberSchema)` → 400 on bad input.
4. `db.createMember(input, { clubId: actor.clubId })` validates again at the store boundary and inserts. A UNIQUE violation becomes `DuplicateMemberError` (409).
5. `db.recordAudit(actor, "member.created", "member", id)`.
6. `json({ member }, { status: 201 })`.

## Deployment notes

- SQLite needs a **persistent disk and a single writable instance**. A serverless or ephemeral filesystem is not durable storage.
- The planned hosted demo (#14) is one Node instance with a mounted volume, plus `npm run start:lan` for the phone demo.
