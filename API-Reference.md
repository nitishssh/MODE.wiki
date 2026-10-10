# API reference

Types are authoritative in `src/lib/contracts.ts`. `docs/API.md` in the repo is the contract document. This page is a working summary.

## Conventions

- Base URL: `http://127.0.0.1:3000`. All routes run on Node and return JSON with `Cache-Control: no-store`.
- Money fields ending in `Paise` are **integer paise** (₹1 = 100).
- Timestamps are ISO UTC. `expiresOn` is a club calendar day (Asia/Kolkata), `YYYY-MM-DD`.
- Request bodies are **strict**: unknown fields are a 400.
- Error shape:

```json
{ "error": "Please check the submitted fields.", "code": "validation_failed",
  "details": [{ "field": "email", "message": "Enter a valid email address." }] }
```

No stack traces or file paths are ever returned. Unexpected errors return `{ "error": "Something went wrong. Please try again." }` with status 500.

- **Auth:** the `mode_session` cookie, or `Authorization: Bearer <token>` (branch `codex/p0-native-auth`). See [[Authentication and Sessions]].
- **Same-origin:** cookie-authenticated POST/PATCH/DELETE, plus login and register, need `Origin` (when sent) to equal the request host, and `Sec-Fetch-Site` must not be `cross-site`. See [[Security Model]].

## Auth

### `POST /api/auth/register` (public)

```json
{ "name": "Demo Student", "email": "student@example.com", "password": "at least 8 characters" }
```

- **201** `AuthResponse` plus `Set-Cookie`
- 400 invalid · 403 cross-origin · 409 duplicate email

### `POST /api/auth/login` (public)

```json
{ "email": "student@example.com", "password": "..." }
```

- **200** `AuthResponse` plus `Set-Cookie`. Revokes the session the request already carried.
- 400 · 401 wrong email *or* password (same message) · 403 cross-origin

### `POST /api/auth/logout`

- **200** `{ "ok": true }` plus a cleared cookie. A cookie logout is idempotent.
- 401 invalid bearer · 403 cross-origin cookie request

### `GET /api/auth/me` (signed in)

- **200** `{ "user": SessionUser }` · 401

## Members

### `GET /api/members` (`members:read`)

- **200** `{ "members": Member[] }`, scoped to the caller's club, newest first · 401 · 403

### `POST /api/members` (`members:create`)

```json
{ "name": "Test Student", "email": "test@example.com" }
```

- Name is trimmed, 2–120 chars. Email is trimmed, valid, lowercased, ≤ 254 chars, unique case-insensitively.
- **201** `{ "member": Member }`: `duesStatus:"unpaid"`, `expiresOn:null`, `role:"member"`, no login. Audited as `member.created`.
- 400 invalid or malformed JSON · 401 · 403 · 409 duplicate

Creating a member does **not** record a payment, activate benefits or grant a login.

### `PATCH /api/members/{id}/role` (`roles:manage`)

```json
{ "role": "treasurer" }
```

- **200** `{ "member": Member }`. Audited `member.role_changed {from,to}`.
- 400 unknown role · 401 · 403 · 404 not in your club · 409 changing your own role

## Starter reads

### `GET /api/health` (public)

- **200** `{ "status": "ok", "database": "sqlite", "schemaVersion": 2 }`
- 503 `{ "status": "error", "error": "Database is unavailable." }`

### `GET /api/dashboard` (public; more detail when signed in)

- **200** `Dashboard` · 401 invalid bearer · 500

`metrics.activeMembers` counts `duesStatus === "paid"` with `expiresOn >= today`. `upcomingEvents` counts `startsAt >= now`.

## Types

```ts
type Role = "member" | "volunteer" | "organizer" | "treasurer" | "admin";

interface Member { id; name; email; joinedAt; expiresOn: string | null; duesStatus: "paid" | "unpaid"; role: Role }
interface Event { id; title; startsAt; venue; capacity; registered; memberPricePaise; guestPricePaise }
interface Announcement { id; title; body; publishedAt }
interface Product { id; name; pricePaise; stock }
interface Task { id; title; assignee; status: "todo" | "in_progress" | "done" }
interface Transaction { id; description; kind: "income" | "expense"; amountPaise; occurredAt }

interface Dashboard {
  club: { name; description };
  metrics: { members; activeMembers; upcomingEvents; balancePaise };
  members: Member[]; events: Event[]; announcements: Announcement[];
  products: Product[]; tasks: Task[]; transactions: Transaction[];
  access: { members: boolean; finance: boolean };
}

interface SessionUser { id; name; email; role: Role; clubId; permissions: string[] }
interface AuthResponse { user: SessionUser; expiresAt: string; token: string }
```

## Status code cheat sheet

| Code | Meaning in MODE |
|---|---|
| 200 / 201 | OK / created |
| 400 | Bad JSON, failed validation, unknown field or role |
| 401 | No valid selected session (including a bad bearer) |
| 403 | Signed in but not permitted, or a cross-origin cookie write |
| 404 | Record not in the caller's club |
| 409 | Duplicate email, or changing your own role |
| 500 | Unexpected; logged on the server as `MODE <context> failed` |
| 503 | Health check: database unavailable |

## Planned endpoints

Owned by tickets #4–#9 and shaped by [[MVP Design and Roadmap]]: dues recording and reminders, bookings, holds, confirmation and the door-scan endpoint, merch orders, announcements with outbox, tasks, expense claims with receipts, and treasurer CSV. Each guards itself with the permission already reserved in [[Roles and Permissions]].
