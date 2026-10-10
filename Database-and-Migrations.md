# Database and migrations

MODE uses Node's built-in **`node:sqlite`** (`DatabaseSync`). It is synchronous, needs no server and stores data in one file, `.data/mode.sqlite` by default.

## Opening the database

`openClubDatabase(filename, { now })` in `src/lib/database.ts`:

1. Resolves the path and creates parent directories. `":memory:"` is allowed for tests.
2. `PRAGMA foreign_keys = ON; PRAGMA busy_timeout = 5000;`, plus `journal_mode = WAL` for files.
3. Runs `migrate(db, now())`. On failure it closes the handle and rethrows.
4. Builds `DbContext { db, now, depth: 0 }` and the identity and dashboard modules.
5. Returns one object with every module function plus `health()` and `close()` (idempotent).

`getDatabase()` keeps one instance on `globalThis` and reopens it only when `SQLITE_PATH` changes.

## Migrations

`src/lib/db/migrations.ts` holds an ordered list:

```ts
const MIGRATIONS: Migration[] = [
  { version: 1, up: createStarterSchema },
  { version: 2, up: addIdentityAndRoles },
];
export const SCHEMA_VERSION = MIGRATIONS[MIGRATIONS.length - 1].version;
```

`migrate()`:

- runs everything inside **one `BEGIN IMMEDIATE` transaction**, so two simultaneous first requests cannot both seed;
- reads `PRAGMA user_version`, applies each newer migration and sets `user_version` after each one;
- **refuses** to open a database whose version is newer than the code ("Database schema is newer than this application supports.");
- rolls back everything on any error.

### Adding a migration

1. Write `function myChange(db: DatabaseSync, now: Date) { db.exec(`...`); }`.
2. Append `{ version: N, up: myChange }`. Never edit or reorder shipped migrations.
3. Seed only inside the migration that creates the table, so seeds never duplicate.
4. Update `contracts.ts`, `docs/API.md` and tests together.
5. **Coordinate the version number with the team before merging.** Parallel branches (#4–#9) will each want the next number.

`GET /api/health` reports `schemaVersion`.

## Schema (v2)

### `clubs` (v2)
| Column | Type | Notes |
|---|---|---|
| `id` | TEXT PK | Seeded `club-sample` |
| `name`, `description` | TEXT | "Sample Student Club" |
| `created_at` | TEXT | ISO UTC |

### `members` (v1, extended in v2)
| Column | Type | Notes |
|---|---|---|
| `id` | TEXT PK | UUID; seeds use `demo-member-N` / `demo-officer-*` |
| `name` | TEXT | |
| `email` | TEXT `COLLATE NOCASE UNIQUE` | Case-insensitive uniqueness, which is the real concurrency guarantee |
| `joined_at` | TEXT | ISO UTC |
| `expires_on` | TEXT NULL | Club calendar date `YYYY-MM-DD` |
| `dues_status` | TEXT | `paid` \| `unpaid` |
| `club_id` | TEXT | v2, default `club-sample`, indexed |
| `role` | TEXT | v2, `member` \| `volunteer` \| `organizer` \| `treasurer` \| `admin` |
| `password_hash` | TEXT NULL | v2, `scrypt$salt$hash`; NULL means the member cannot log in |

### `sessions` (v2)
| Column | Notes |
|---|---|
| `id` | UUID |
| `club_id`, `member_id` | FKs |
| `token_hash` | SHA-256 hex of the token, UNIQUE. The raw token is never stored. |
| `created_at`, `expires_at` | 7-day TTL |
| `revoked_at` | Set by logout |

### `audit_events` (v2)
`id, club_id, actor_id (nullable), action, entity_type, entity_id, details (JSON text), occurred_at`, indexed on `(club_id, entity_type, entity_id)`.
Actions today: `member.created`, `member.role_changed` (`{from,to}`), `member.password_set`.

### Starter tables (v1, not yet club-scoped)
| Table | Columns | Constraints |
|---|---|---|
| `events` | id, title, starts_at, venue, capacity, registered, member_price_paise, guest_price_paise | `0 ≤ registered ≤ capacity`; prices ≥ 0 |
| `announcements` | id, title, body, published_at | |
| `products` | id, name, price_paise, stock | ≥ 0 |
| `tasks` | id, title, assignee (free text), status | `todo` \| `in_progress` \| `done` |
| `transactions` | id, description, kind, amount_paise, occurred_at | `kind` income/expense; `amount_paise > 0` |

`transactions` is the ledger. Schema v3 (#2) extends it rather than renaming it.

## Seed data (all fictional)

Seed timestamps are relative to the clock at migration time.

- **Members:** Asha Demo (paid, expires in ~335 days), Rohan Demo (paid, ~351 days), Meera Demo (unpaid).
- **Officers (v2):** Lead (admin), Organizer, Treasurer, Volunteer, all with `MODE_DEMO_PASSWORD`.
- **Events:** Welcome meetup (+7 days, 24/60, ₹50 member / ₹100 guest), Community fundraiser (+14 days, 38/100, ₹100 / ₹150).
- **Products:** hoodie ₹799 × 18, T-shirt ₹349 × 35.
- **Tasks:** 1 in progress, 1 done, 1 to do.
- **Ledger:** +₹1,000 dues, +₹1,200 tickets, −₹350 supplies → **balance ₹1,850 (185000 paise)**.

## Transactions

```ts
transaction(ctx, () => { /* synchronous work only */ });
```

- The outermost call runs `BEGIN IMMEDIATE`, taking the write lock up front so check-then-update sequences (seats, stock) cannot interleave.
- Nested calls become `SAVEPOINT sp_<depth>` and roll back on their own.
- **Never `await` inside the callback.** `node:sqlite` is synchronous, and that is what makes the lock meaningful.

The planned conditional-write pattern for capacity and stock:

```sql
UPDATE events SET registered = registered + 1 WHERE id = ? AND registered < capacity;
-- 0 rows changed → "Sold out", and the transaction rolls back
```

## Constraint errors

`isConstraintError(error, code?)` checks `error.errcode`. Named codes: `SQLITE_CONSTRAINT_UNIQUE` (2067), `_CHECK` (275), `_FOREIGNKEY` (787). Map them to domain errors at the module boundary, as `insertMember` does for duplicate emails.

## Dates and money

- Timestamps are ISO-8601 UTC strings, which compare correctly as text.
- `clubDate(at)` gives the Asia/Kolkata calendar day (UTC+05:30). `addDays(date, n)` does date-only arithmetic.
- Money is **always integer paise**. Balances are computed in SQL: `SUM(CASE WHEN kind='income' THEN amount_paise ELSE -amount_paise END)`.

## Planned: schema v3 (#2)

- `transactions` gains `source_type`, `source_id`, `recorded_by`. The 3 starter rows are backfilled as `opening_balance`.
- `members` gains `qr_token` (128-bit, base64url, UNIQUE) and `short_code` (10-char Crockford base32, UNIQUE).
- `membershipState(member, clubDate(now))` plus a matching SQL predicate replaces the stored "active" logic.
- `postLedgerEntry(tx, {amountPaise, kind, sourceType, sourceId, memo})` becomes the only way to write money.

See [[MVP Design and Roadmap]].
