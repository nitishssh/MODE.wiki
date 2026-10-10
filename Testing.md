# Testing

## Running

```sh
npm test            # tsx --test tests/*.test.ts
npm run typecheck
npm run check       # typecheck + test + build (what CI runs)
```

Tests use **Node's built-in `node:test`** and `node:assert/strict`, run through `tsx`. There is no Jest or Vitest.

CI (`.github/workflows/ci.yml`) runs `npm ci`, typecheck, test and build on Node 24 for pushes to `main` and `codex/**` and for every PR.

## Two styles of test

### Domain-level: fast, in memory

```ts
const { db, clock } = memoryDatabase();          // ":memory:" with a controllable clock
try {
  const admin = actorFor(db, DEMO.admin);        // logs in a seeded account
  clock.now = new Date(clock.now.getTime() + SESSION_TTL_MS);
  assert.equal(db.getActor(token), null);
} finally { db.close(); }
```

### Route-level: real handlers

```ts
await withRouteDatabase(async () => {           // temp SQLITE_PATH + frozen MODE_DEMO_NOW
  const cookie = await loginCookie(DEMO.organizer);
  const res = await POST(apiRequest("/api/members", { body: { name, email }, cookie }));
  assert.equal(res.status, 201);
});
```

Route handlers are imported straight from `src/app/api/**/route.ts` and called with a standard `Request`. No server is started.

## Helpers (`tests/helpers.ts`)

| Helper | Use |
|---|---|
| `DEMO` | Seeded emails: `admin`, `organizer`, `treasurer`, `volunteer`, `member` (asha) |
| `FIXED_NOW` | `2026-10-10T08:00:00.000Z` |
| `memoryDatabase()` | `{ db, clock }`; set `clock.now` to move time |
| `actorFor(db, email, pw?)` | Log in and return the `Actor` |
| `withRouteDatabase(fn)` | Points the global `getDatabase()` at a temp file, freezes the clock, then restores the env and deletes the file |
| `apiRequest(path, {method, body, rawBody, cookie, origin, authorization})` | Builds a `Request`. `origin` defaults to `http://localhost:3000`; pass `null` to omit it, as a native client would |
| `loginCookie(email)` | Logs in through the real route and returns `mode_session=…` |
| `cookieFrom(response)` | Pulls the session cookie from `Set-Cookie` |
| `routeParams({id})` | The `{ params: Promise }` shape that dynamic routes expect |

## What's covered

**`database.test.ts`**: input normalization; unpaid default; case-insensitive duplicates; invalid input adds nothing; persistence after reopen without re-seeding (7 seeded members); `balancePaise = 185000` equals the sum of rows; expired members and past events excluded when the clock moves to 2028.

**`auth.test.ts`**: role-matrix rows; register, me, login and logout over HTTP (weak password is 400 on the `password` field, duplicate is 409, forged cookie is 401, same message for unknown and wrong password, cross-site login is 403, logout clears the cookie); TTL boundary; revocation; `setRole` rules and audit; a promoted member's new role after re-login; club isolation; dashboard redaction per role; role route 401/403/400/200; native bearer login; bearer selects identity over the cookie; bearer writes skip the origin check but keep permissions; logout revokes only the selected session; invalid `Authorization` never falls back to the cookie on any route; expired or revoked bearer with a valid cookie is 401.

**`member-route.test.ts`**: member API status codes for each role and input; mutation guard uses the `Host` header; forwarded headers ignored; malformed `Host` values rejected.

## Rules for new tests

- **Module owners write their own contract and failure tests.** Done needs meaningful tests for business rules *and* failure cases.
- Use the injected clock, not real time or `setTimeout`.
- Seeded counts matter. `SEEDED_MEMBERS = 7` (3 starter + 4 officers). Update it if a migration seeds more.
- Every money-moving phase **must add its `source_type` to `tests/ledger-reconciliation.test.ts`** (planned in #2).
- Planned: `tests/journey.test.ts` runs the full semester on a fresh database (#15).
- Concurrency-sensitive features (last seat, last hoodie) need a test showing the conditional write refuses the second buyer.
