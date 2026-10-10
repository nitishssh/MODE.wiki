# MODE wiki

**MODE** is a student organization platform built for the Odoo x NMIT hackathon problem "Student Organization System". One club workspace covers six workflows: **memberships, event tickets and check-in, announcements, merchandise, volunteer tasks and club finances.**

The brief's core pain: *members lose track of events, money goes missing, and nobody knows who still owes what.* MODE's answer is to make the **ledger the spine**. Every module that moves money writes a ledger row in the same database transaction as its own state change, and every row links back to its source.

## Where things stand (10 Oct 2026)

| Area | Status |
|---|---|
| Starter app (Next.js + SQLite dashboard, member directory) | ✅ On `main` |
| Auth: register, login, logout, hashed sessions, roles, audit trail (#3) | ✅ On `main` |
| Bearer tokens for native clients (#2) | 🚧 In progress on `codex/p0-native-auth` |
| Ledger source links, `membershipState()`, QR tokens (#2, schema v3) | 📋 Planned |
| Dues (#4), tickets (#5), merch (#6), announcements (#8), volunteers (#9), reimbursements (#7) | 📋 Planned, branches exist |
| Expo client for Android, iOS, web and Windows PWA (#10–#14) | 📋 Planned |
| Integration journey test, demo and submission (#15, #16) | 📋 Planned |

Core acceptance deadline: **11 October 2026, 10:00 AM IST.**

## Start here

| If you want to… | Read |
|---|---|
| Run it locally | [[Getting Started]] |
| Understand how the pieces fit | [[Architecture]] |
| Find a specific file | [[Codebase Tour]] |
| Work with the schema | [[Database and Migrations]] |
| Understand sign-in and sessions | [[Authentication and Sessions]] |
| Check who can do what | [[Roles and Permissions]] |
| Call an endpoint | [[API Reference]] |
| Know the CSRF, password and data rules | [[Security Model]] |
| Write or run tests | [[Testing]] |
| Understand the MVP plan, door contract and ledger rules | [[MVP Design and Roadmap]] |
| Pick up a ticket and open a PR | [[Team and Workflow]] |
| Decode a term | [[Glossary]] |

## Stack

Next.js 16 App Router (route handlers only for the API) · React 19 · TypeScript 5.9 · Zod 4 · native `node:sqlite` · plain CSS · Node 24 LTS. Planned client: Expo Router (React Native, Expo SDK 57).

No external database, cloud credentials, payment gateway or email provider is needed. Every record in the repo is fictional.

## Links

- Repository: https://github.com/nitishssh/MODE
- Project board: https://github.com/users/nitishssh/projects/14
- Issues: https://github.com/nitishssh/MODE/issues
- MVP milestone: https://github.com/nitishssh/MODE/milestone/1

> The wiki summarizes the repo. When they disagree, the code wins: `src/lib/contracts.ts` for API shapes, `src/lib/auth/permissions.ts` for the role matrix and `src/lib/db/migrations.ts` for the schema.
