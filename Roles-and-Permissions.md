# Roles and permissions

Source of truth: `src/lib/auth/permissions.ts`, mirrored in `docs/API.md`. A test in `tests/auth.test.ts` pins key rows of the matrix.

## Roles

| Role | Who | How you get it |
|---|---|---|
| `member` | Any student | Self-registration, or officer-created |
| `volunteer` | Door and event helpers | Assigned by an admin |
| `organizer` | Runs events, members, merch, announcements, tasks | Assigned by an admin |
| `treasurer` | Money: ledger, dues, payment confirmation, reimbursements | Assigned by an admin |
| `admin` | Club lead; holds **every** permission | Seeded (`lead@example.com`) or assigned by another admin |

Self-registration always creates a `member`. Only `roles:manage` (admin) can change roles. You can't change your own role, and every change is audited.

## Matrix

| Permission | member | volunteer | organizer | treasurer | admin | Used by |
|---|:-:|:-:|:-:|:-:|:-:|---|
| `roles:manage` | | | | | ✓ | PATCH role, setPassword, listAudit |
| `members:create` | | | ✓ | | ✓ | POST /api/members |
| `members:read` | | | ✓ | ✓ | ✓ | GET /api/members, dashboard `members` |
| `membership:record_payment` | | | ✓ | ✓ | ✓ | #4 dues |
| `membership:reminders` | | | ✓ | | ✓ | #4 renewal reminders |
| `events:write` | | | ✓ | | ✓ | #5 |
| `events:report` | | | ✓ | ✓ | ✓ | #5 sold / attended / revenue |
| `tickets:check_in` | | ✓ | ✓ | | ✓ | #5 door scanner |
| `bookings:create` | ✓ | ✓ | ✓ | ✓ | ✓ | #5 |
| `payments:confirm` | | | ✓ | ✓ | ✓ | #5, #6 officer confirmation |
| `products:write` | | | ✓ | | ✓ | #6 |
| `orders:create` | ✓ | ✓ | ✓ | ✓ | ✓ | #6 |
| `orders:fulfil` | | | ✓ | | ✓ | #6 |
| `ledger:read` | | | | ✓ | ✓ | dashboard `transactions`/balance, #7 |
| `expenses:submit` | ✓ | ✓ | ✓ | ✓ | ✓ | #7 |
| `expenses:review` | | | | ✓ | ✓ | #7 approve and pay |
| `announcements:write` | | | ✓ | | ✓ | #8 |
| `outbox:manage` | | | ✓ | | ✓ | #8 |
| `tasks:write` | | | ✓ | | ✓ | #9 |

Permissions for #4–#9 are **reserved now** so the UI can be built against the final matrix. Their routes land with each ticket.

## Using permissions

**Server:**

```ts
requireActor(request, db, { permission: "payments:confirm", mutation: true });
// or, inside a domain function:
assertPermission(actor, "ledger:read");
// or a soft check:
hasPermission(actor.role, "members:read");
```

**Client:** read `SessionUser.permissions` and show or hide screens from it. Don't hard-code role names.

## Changing the matrix

1. Edit `ROLE_PERMISSIONS` (and `PERMISSIONS` for a new key).
2. Update the table in `docs/API.md` and on this page.
3. Update the matrix test in `tests/auth.test.ts`.
4. Announce it on the ticket. Nitish owns contract decisions.

## Data visibility rules today

- The anonymous dashboard shows events, announcements, products and tasks. It returns `members: []`, `transactions: []`, `balancePaise: 0` and `access: {members:false, finance:false}`.
- Organizer: members visible, finance hidden.
- Treasurer and admin: members and finance visible.
- The `access` flags tell the UI "withheld", not "empty".
