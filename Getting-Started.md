# Getting started

## Requirements

- **Node.js 24 LTS** (recommended; `.nvmrc` pins 24). Node 22.13+ on the 22.x line also works.
- **Node 23 is not supported.** The backend uses the built-in `node:sqlite` module, and `package.json` declares `"node": ">=22.13.0 <23 || >=24.0.0"`.
- Nothing else. No Postgres, Redis, Docker or cloud account.

## Run

```sh
git clone https://github.com/nitishssh/MODE.git
cd MODE
npm ci
npm run dev
```

Open http://127.0.0.1:3000.

On the first API request the server:

1. creates `.data/mode.sqlite` (and its `-wal`/`-shm` files),
2. applies every migration up to the current schema version (2 today),
3. seeds fictional data once: 3 starter members, 4 demo officer accounts, 2 events, 1 announcement, 2 products, 3 tasks and 3 ledger rows.

Data persists across restarts. Existing databases migrate in place.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Next.js dev server on `127.0.0.1:3000` (loopback only) |
| `npm run build` | Production build |
| `npm start` | Production server on loopback |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | `tsx --test tests/*.test.ts` (Node's built-in test runner) |
| `npm run check` | typecheck + test + build, the same gate CI runs |

Both server commands bind to `127.0.0.1` on purpose. A LAN script (`start:lan`, binding `0.0.0.0`) is planned for the phone demo in #14.

## Configuration

Copy `.env.example` to `.env.local` if you need to change anything. Every variable is optional.

| Variable | Default | Purpose |
|---|---|---|
| `SQLITE_PATH` | `.data/mode.sqlite` | Database file. Point it at a new filename to try a separate dataset. |
| `MODE_DEMO_PASSWORD` | `mode-demo-2026` | Password for the seeded officer accounts. Set your own before any shared demo. |
| `MODE_DEMO_NOW` | unset (real time) | ISO timestamp that freezes the server clock, for demonstrating expiry and deadlines. |

`MODE_DEMO_PASSWORD` is hashed into the database **when migration v2 runs**. Changing it later does not change existing accounts. Delete the database (or use a new `SQLITE_PATH`) to reseed.

Never commit `.env.local` or `.data/`. Both are gitignored.

## Demo accounts

| Email | Role |
|---|---|
| `lead@example.com` | admin (club lead) |
| `organizer@example.com` | organizer |
| `treasurer@example.com` | treasurer |
| `volunteer@example.com` | volunteer |

Password: the value of `MODE_DEMO_PASSWORD` (default `mode-demo-2026`).

The three starter members (`asha@`, `rohan@`, `meera@example.com`) have no password until an admin sets one.

## Try the API

The current web UI has **no sign-in screen**. It will be replaced by the Expo client. To exercise protected routes, use curl and a cookie jar. Login enforces the same-origin check, so send a matching `Origin`:

```sh
curl -i -c jar.txt -H "Origin: http://127.0.0.1:3000" -H "Content-Type: application/json" \
  -d '{"email":"organizer@example.com","password":"mode-demo-2026"}' \
  http://127.0.0.1:3000/api/auth/login

curl -b jar.txt http://127.0.0.1:3000/api/auth/me
curl -b jar.txt http://127.0.0.1:3000/api/members

curl -b jar.txt -H "Origin: http://127.0.0.1:3000" -H "Content-Type: application/json" \
  -d '{"name":"Test Student","email":"test@example.com"}' \
  http://127.0.0.1:3000/api/members
```

`GET /api/health` reports the schema version. See [[API Reference]] for every route.

## Reset

Stop the server and delete `.data/` (or set `SQLITE_PATH` to a new file). The next request recreates and reseeds the database.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Cannot find module 'node:sqlite'` or a similar startup error | Wrong Node version. Use 24 (or 22.13+). |
| "Database schema is newer than this application supports." | The database was created by a newer branch. Use another `SQLITE_PATH`, or check out the newer code. |
| `403 Cross-origin writes are not allowed.` | A cookie write without a matching `Origin`/`Host`. See [[Security Model]]. |
| "Add member" in the UI fails with 401 | Expected. Member creation needs an organizer or admin session, and the starter UI has no login. Use the API. |
| Demo password doesn't work | `MODE_DEMO_PASSWORD` was different when the database was seeded. Reset the database. |
