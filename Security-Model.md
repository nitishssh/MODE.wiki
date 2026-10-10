# Security model

What MODE protects against today, how, and what is still open.

## CSRF: same-origin guard

Cookie sessions are sent automatically by browsers, so every **state-changing cookie request** must prove it came from MODE itself. `assertSameOrigin()` in `src/lib/mutation-guard.ts`:

1. Takes the expected origin from the **direct `Host` header** plus the request protocol. Next.js can normalize `request.url` to `localhost` while the browser actually used `127.0.0.1`.
2. **Ignores `Forwarded` and `X-Forwarded-*`**, so a client can't spoof them.
3. Rejects a malformed `Host`: empty, or containing `\ / whitespace @ ? # ,`, or failing to parse (for example `localhost:not-a-port`).
4. Rejects when `Origin` is present and differs, or when `Sec-Fetch-Site: cross-site`.

Where it runs:

- Every `requireActor(..., { mutation: true })` call **when there is no `Authorization` header**.
- Always on `/api/auth/login` and `/api/auth/register`, which stops login CSRF.
- On cookie logout.

A bearer request skips it, but only after the bearer has resolved to a valid session. A bearer is never sent ambiently by a browser.

> Behind a reverse proxy that rewrites `Host`, the guard rejects writes. Configure the proxy to preserve `Host`.

## Session safety

- 256-bit random tokens. Only the SHA-256 hash is stored.
- `HttpOnly` (no JavaScript access), `SameSite=Lax`, `Secure` on HTTPS, `Path=/`.
- A fixed 7-day expiry, plus explicit revocation on logout.
- Login revokes the browser's previous session.
- A present but invalid `Authorization` header **never falls back** to the cookie, so a stale or forged bearer can't ride a valid cookie.

## Passwords

- scrypt with a per-password 16-byte salt and a 64-byte key, compared with `timingSafeEqual`.
- Unknown email and wrong password return the **same** error message.
- Members created by officers have `password_hash = NULL` and cannot log in until an admin sets a password.

## Authorization

- Permission checks run in route guards (`requireActor`) **and** inside domain functions (`setRole`, `setPassword` and `listAudit` call `assertPermission`). Calling the domain function directly can't skip them.
- Every query on members, sessions and audit is scoped by `actor.clubId`. A test shows an admin of another club can't see or change this club's members (they get 404, not 403, so nothing leaks).
- Role changes can't be self-applied and are audited.

## Input validation

- Zod `.strict()` schemas at the API boundary, and **again at the store boundary** (`insertMember` re-parses).
- Emails are trimmed, lowercased and limited to 254 chars. The database also enforces `COLLATE NOCASE UNIQUE`, which wins under concurrency.
- Malformed JSON is a 400, not a 500.

## Data exposure

- Member emails count as personal data and need `members:read`.
- Finance needs `ledger:read`.
- Errors never include stack traces or database paths.
- `Cache-Control: no-store` on every API response.

## Data hygiene rules

- Only **synthetic** data. Never commit real student data, receipts, `.env.local` or `.data/`.
- Demo credentials live in env config (`MODE_DEMO_PASSWORD`). Set a unique value for any shared demo.
- Dev and start servers bind to loopback by default.

## Known gaps (accepted for the MVP or planned)

| Gap | Plan |
|---|---|
| No rate limiting or lockout on login | Not in MVP scope |
| No password reset or email verification | Not in MVP scope |
| No CORS config | Dev-only `proxy.ts` with `MODE_CORS_ORIGINS`; production web is same-origin |
| Unpaid holds can be farmed by a determined script | Accepted; mitigated by 30-minute hold expiry and one ticket per person per event |
| Receipt uploads (#7) | Planned: JPG/PNG/PDF ≤ 5 MB, magic-byte check, `nosniff`, `Content-Disposition: attachment`, readable only by the submitter and reviewers |
| Payments are simulated | By design: only officers confirm, and every income row records `recorded_by` |
