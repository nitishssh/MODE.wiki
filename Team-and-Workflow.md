# Team and workflow

## People

| Person | GitHub | Owns | Tickets |
|---|---|---|---|
| **Nitish** | [@nitishssh](https://github.com/nitishssh) | Architecture, integration, API contracts and auth review, announcements, volunteers, reimbursements, CI, hosting, release | #1, #2 (integration), #7, #8, #9, #10 (scaffold support), #14, #15, #16 |
| **Divyank** | [@DIVYANK-BHARDWAJ](https://github.com/DIVYANK-BHARDWAJ) | Backend foundation, schema and migrations, auth, dues, ticketing, merch, module tests | #3 (done), #2, #4, #5, #6 |
| **Azman** | [@Azmanshaikh](https://github.com/Azmanshaikh) | Expo frontend: screens, Ruled Paper design, role-aware navigation, Member Pass, scanner, treasurer register | #10, #11, #12, #13 |

## Tickets

Board: https://github.com/users/nitishssh/projects/14 · Milestone: https://github.com/nitishssh/MODE/milestone/1

| # | Title | State |
|---|---|---|
| 1 | Foundation: runnable starter and quality checks | open |
| 2 | P0 shared membership, ledger and native-auth foundations | open |
| 3 | Base authentication, club roles and protected APIs | **closed** |
| 4 | P1 dues, renewals and reminder outbox | open |
| 5 | P2 tickets, expiring holds and check-in | open |
| 6 | P3 merchandise stock holds and ledger | open |
| 7 | P5 reimbursements, traceable ledger and CSV | open |
| 8 | P4 announcements, outbox and notifications | open |
| 9 | P5 volunteer assignments and progress | open |
| 10 | P6a/P6 Expo shell, auth and navigation | open |
| 11 | P6 Member Pass, tickets, holds and scanner | open |
| 12 | P6 merchandise and announcement screens | open |
| 13 | P6 volunteer board and treasurer register | open |
| 14 | P8 LAN API, Expo Go and web/PWA builds | open |
| 15 | P7 semester journey and reconciliation | open |
| 16 | P7 release demo and submission | open |
| 17 | Officer handover and assets | closed (deferred) |

Dependencies are in `docs/TASKS.md`. They describe integration prerequisites; you can design against agreed types without waiting.

## Branches

- Branch from the latest `main`: `codex/<issue>-<short-name>` (for example `codex/4-membership`).
- Existing remote branches: `codex/4-membership`, `codex/5-events`, `codex/6-merchandise`, `codex/7-treasury`, `codex/8-announcements`, `codex/9-tasks`, `Divyank`, `fix/auth-followups`.
- One feature branch and one linked PR per ticket.

```sh
git switch main
git pull --ff-only
git switch -c codex/<issue>-<name>
npm ci
npm run dev
```

## Before opening a PR

```sh
npm run typecheck
npm test
npm run build
```

The PR template asks for:

- what changes for the user, with the linked issue
- verification: checks pass, acceptance criteria demonstrated, loading/empty/error states checked for UI, no secrets or real data committed
- API and data changes: migrations, contract changes, setup steps
- desktop and mobile screenshots for visible changes

Use `Closes #N` only when the PR completes the issue. Move the card to **In review**.

## Working agreement

- **Nitish owns final scope and API contract decisions.** Publish contract changes in the issue and `docs/API.md` before integrating.
- `contracts.ts`, `docs/API.md` and the tests change **together**.
- **Coordinate migration version numbers** before merging. Parallel branches collide otherwise.
- Board flow: Backlog → Ready → In progress → In review → Done. At most one active feature per person where practical.
- **Done** means the acceptance criteria are met, relevant tests pass and the feature works in a demo. A scaffold or mock payment does not close a feature ticket.
- Module owners write their own contract and failure tests. Nitish owns the cross-module journey test.
- Every contributor must be able to explain their own code.
- Ask for focused help when blocked; don't silently change ownership.
- Use synthetic data only. Credentials go in env config, never in code.

## Schedule checkpoints (10–11 Oct 2026, IST)

| Time | Checkpoint |
|---|---|
| 18:00 | Nitish reviews P0 and P6a progress and re-baselines the schedule |
| 21:00 | Cut-line: approved scope reductions if P2 has slipped |
| 22:00 | Portal check: is a hosted URL mandatory? |
| **11 Oct 10:00** | **Core acceptance deadline** (recheck the event portal's submission rules) |

## Demo checklist

`docs/DEMO.md` has the starter acceptance steps, full MVP acceptance (join and pay, member vs. guest price, last seat, single check-in, announcement archive and outbox, hoodie size stock, task status, reimbursement approval, treasurer totals matching sources) and Nitish's release checklist.
