# Authentication and sessions

Implemented in ticket #3 (merged to `main`). Bearer tokens for native clients are part of #2 and are **in progress on `codex/p0-native-auth`**.

## Model

- Server-side **sessions**. No JWTs.
- A session token is 32 random bytes encoded as base64url (43 chars). Only its **SHA-256 hash** is stored in `sessions.token_hash`, so a copy of the database does not leak live sessions.
- TTL is **7 days** (`SESSION_TTL_MS`). There is no sliding renewal.
- Logout sets `revoked_at`. Expired or revoked sessions resolve to "signed out".
- Every member belongs to exactly one club, and the session records `club_id`.

## Passwords

`src/lib/auth/password.ts`:

- `hashPassword(pw)` → `scrypt$<16-byte salt hex>$<64-byte key hex>`
- `verifyPassword(pw, stored)` uses `timingSafeEqual` and returns `false` for a NULL hash (members without credentials).
- Policy (`passwordSchema`): 8–200 characters.

## Transports

### Browser: HttpOnly cookie

```
mode_session=<token>; Path=/; HttpOnly; SameSite=Lax; Expires=<expiresAt>[; Secure]
```

`Secure` is added when the request URL is HTTPS. Logout sends `Max-Age=0`. Web clients **must not** store the response `token` in `localStorage`.

### Native: bearer token (branch `codex/p0-native-auth`)

```
Authorization: Bearer <43-char token>
```

- Login and register return `token` in the `AuthResponse`. It refers to the **same session row** as the cookie.
- **If an `Authorization` header is present, the cookie is ignored completely.** A malformed, unknown, expired or revoked bearer returns **401**, even on the optional-auth dashboard and on logout. It never falls back to the cookie.
- The token must match `/^Bearer ([A-Za-z0-9_-]{43})$/i`. `Basic …`, an empty value, a bare `Bearer` or comma-joined values are all invalid.
- A valid bearer request **skips the same-origin check** (there's no ambient credential to abuse), but role permissions still apply.
- The planned Expo client stores the token in `expo-secure-store`.

## Flows

| Flow | Function | Behaviour |
|---|---|---|
| Register | `db.register()` | In one transaction: insert a `member` in `club-sample` with a hashed password, then issue a session. Always role `member`. 409 on duplicate email. |
| Login | `db.login()` | Looks up by lowercased email. **Same 401 message** ("Incorrect email or password.") for an unknown email and a wrong password. Then the route revokes the session the request was already carrying. |
| Who am I | `db.getActor(token)` | Hash → join `sessions` and `members` → reject revoked or expired → `Actor {memberId, clubId, role, name, email, sessionId}`. |
| Logout | `db.logout(token)` | Revokes only the selected session; its cookie and bearer both stop working. Other sessions stay valid. |
| Role change | `db.setRole(actor, id, role)` | Admin only, same club, never on yourself; audited. **Takes effect at the member's next login**, because `getActor` reads the role live from `members`. |
| Grant credentials | `db.setPassword(actor, id, pw)` | Admin only; audited `member.password_set`. No HTTP route yet. |

## Authorizing a route

```ts
// Must be signed in, must hold the permission, and a cookie write must be same-origin.
const actor = requireActor(request, db, { permission: "members:create", mutation: true });

// Public read that shows more to signed-in callers.
const actor = optionalActor(request, db); // Actor | null; throws 401 only for a bad bearer
```

| Situation | Result |
|---|---|
| No or invalid session | 401 `unauthenticated` |
| Session OK, role lacks the permission | 403 `forbidden` |
| Cookie write from another origin | 403 |
| Bearer present but invalid | 401 (never falls back to the cookie) |

## `SessionUser` (what clients get)

```ts
{ id, name, email, role, clubId, permissions: string[] }
```

Drive navigation from **`permissions`**, not from `role`.

## Not built yet

- No password reset, email verification or rate limiting on login.
- No HTTP route for `setPassword` or for listing the audit trail (domain functions exist).
- No CORS. Planned as a dev-only `proxy.ts` with `MODE_CORS_ORIGINS`. In production the web build is same-origin.
- The starter web UI has no login screen.
