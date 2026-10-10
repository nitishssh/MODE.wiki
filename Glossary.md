# Glossary

| Term | Meaning |
|---|---|
| **Actor** | The authenticated caller resolved from a session: `{memberId, clubId, role, name, email, sessionId}`. Every domain function scopes by `actor.clubId`. |
| **Admin / lead** | The club lead role; holds every permission. |
| **Audit event** | A row in `audit_events` recording who did what (`member.created`, `member.role_changed`, `member.password_set`). |
| **Bearer token** | The session token sent as `Authorization: Bearer …` by native clients. Same session row as the cookie. |
| **Class-mode** | An earlier project (Express + Postgres + Redis) whose patterns are ported into MODE, not its code. |
| **`classmode-mobile`** | The Expo shell the MODE client is scaffolded from. |
| **Club date** | The calendar day in Asia/Kolkata (UTC+05:30), from `clubDate()`. |
| **Contracts** | `src/lib/contracts.ts`, the single source of truth for API shapes. |
| **Cut-line** | The 21:00 checkpoint where pre-agreed scope reductions apply if the schedule slips. |
| **Door contract** | The table of scan results the check-in scanner must produce. See [[MVP Design and Roadmap]]. |
| **Hold** | A pending booking or order reserving a seat or stock for 30 minutes (`hold_expires_at`). |
| **Ledger** | The `transactions` table; with v3 every row links to its source. |
| **Member Pass** | The planned member screen with the member QR, ticket QRs, status and orders. |
| **`membershipState()`** | Planned function that derives `active` / `expired` / `none` from `expires_on`. Never stored. |
| **`MODE_DEMO_NOW`** | Env var that freezes the server clock for demos. |
| **Mutation guard** | `assertSameOrigin()`, the CSRF check for cookie writes. |
| **Opening balance** | `source_type` for the 3 starter ledger rows once v3 backfills them. |
| **Outbox** | Planned table of per-member messages written in the same transaction as an announcement. The inspectable "mailing list"; no real email is sent. |
| **Paise** | 1/100 rupee. All money is integer paise. |
| **`postLedgerEntry()`** | Planned helper; the only way to write money. |
| **Reconciliation test** | Planned test proving ledger rows and their source rows match one-to-one. |
| **Ruled Paper / Thinking Ledger** | The client design system (paper colours, hairlines, dense registers). |
| **Schema version** | `PRAGMA user_version`; reported by `/api/health`. |
| **Session** | A row in `sessions`: hashed token, 7-day expiry, optional `revoked_at`. |
| **`SessionUser`** | The client-facing user, including `permissions`. |
| **Short code** | Planned 10-char Crockford base32 code, typed in when a QR can't be scanned. |
| **Starter preview** | A UI section that shows seed data read-only until its ticket lands. |

## FAQ

**Why SQLite and not Postgres?** Zero setup, one file, synchronous transactions that serialize properly. Enough for a single club on one instance.

**Why does the UI's "Add member" fail?** Member creation needs an organizer or admin session, and the starter UI has no login. Use the API ([[Getting Started]]) or wait for the Expo client.

**Can I deploy to serverless?** Not with SQLite as storage. It needs a persistent disk and one writable instance.

**Why can't members pay in the app?** By design. Payments are simulated officer confirmations, so every income row records who received the money.

**Where do I change who can do what?** `src/lib/auth/permissions.ts`, then `docs/API.md`, then the matrix test. See [[Roles and Permissions]].
