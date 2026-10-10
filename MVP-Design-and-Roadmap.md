# MVP design and roadmap

Summarized from the approved design `docs/designs/mvp-ledger-spine-phased-port.md` (status: APPROVED, 10 Oct 2026). Read that file for the full reasoning and review notes.

## The brief

The Odoo x NMIT problem "Student Organization System" follows a fictional student association through six scenes: a new member joins, gala tickets, announcements, hoodie orders, fundraiser tasks and the treasurer closing the books. Judges score problem understanding, solution approach, code quality, UI/UX and practical feasibility. Must-haves: DB-backed dynamic data, robust validation, responsive UI, clean navigation and proper Git use.

## What makes MODE different

1. **Every rupee is traceable.** The ledger is the spine, not a report. Each module writes its ledger row **in the same transaction** as its own state change, and every row links back to the dues payment, ticket, order or receipt that created it.
2. **Scan once, see everything.** At the door, one scanner accepts a ticket QR *or* a member QR and shows both the admission result and the membership status.

## Two primitives

- **Membership state** is derived at read time, never stored: `membershipState(member, clubDate(now))` returns `active` when `expires_on >= today`, otherwise `expired` or `none`. Scanning, pricing, merch discounts and announcement recipients all call it.
- **Ledger:** positive integer paise, `kind` income or expense, plus `source_type`, `source_id` and `recorded_by`. Written only through `postLedgerEntry(tx, …)`.

## Payment rules (simulated)

- There is no payment gateway. Members create a booking or order in `pending_payment`. An **officer** with `payments:confirm` (or `membership:record_payment` for dues) marks it paid, as if cash or UPI had been received. That transition writes the ledger row with `recorded_by`.
- Members never get a "pay" button, so every income row names the person who took the money.
- **Membership term:** 365 days. First payment sets `expires_on = today + 365`. Renewal sets `max(today, expires_on) + 365`, so paying early never loses days.
- **Holds:** pending bookings and orders get `hold_expires_at = now + 30 min`. Every booking, order, scan or list read first runs `releaseExpiredHolds()` in the same transaction.
- **Conditional confirm:** `UPDATE … SET status='paid' WHERE id=? AND status='pending_payment'`. If 0 rows change, the result is "Hold expired, rebook" and **no ledger row** is written.
- **Seats:** `UPDATE events SET registered = registered + 1 WHERE id=? AND registered < capacity`. 0 rows means "Sold out".
- **Stock:** `UPDATE variants SET stock = stock - 1 WHERE id=? AND stock > 0`. Stock is taken at order time, so marking an order paid never fails for lack of stock. Merch is members only, with at most 2 pending units per variant per member.
- **One ticket per person per event:** partial unique indexes on `(event_id, member_id)` and `(event_id, lower(guest_email))` `WHERE status <> 'cancelled'`.
- **Reminders:** "Send reminders" on the expiring-in-30-days list is idempotent through `UNIQUE(member_id, expires_on)`.
- **Receipts:** JPG, PNG or PDF up to 5 MB, checked by magic bytes, stored at `.data/receipts/{uuid}.{ext}` and served as an attachment with `nosniff`.

## Door contract

The volunteer (`tickets:check_in`) picks the event first, then scans. Each ticket and member has a `qr_token` (128-bit) and a `short_code` (10-char Crockford base32) for typing in by hand. Lookup is never by sequential ID. **Admission is decided by the ticket. Membership is shown but doesn't gate entry.**

| Scan result | Screen |
|---|---|
| Paid ticket, not yet checked in | 🟢 **Admitted** + name + Member (active) / Member (expired: renew) / Guest |
| Paid ticket, already checked in | 🔴 **Already checked in at 19:42** |
| Unpaid ticket | 🔴 **Payment pending** |
| Another event's ticket, or an unknown token | 🔴 **Not valid for this event** |
| Member QR, active, no ticket | 🟤 **Member, no ticket** (sell one at the door) |
| Member QR, expired or none, no ticket | 🔴 **No ticket · membership expired** |

Check-in is one atomic `UPDATE tickets SET checked_in_at=? WHERE id=? AND checked_in_at IS NULL AND status='paid'`. Guests get a ticket page at `/t/{qr_token}`.

## Reconciliation invariant

`tests/ledger-reconciliation.test.ts` asserts:

1. every source row in a "money moved" state has **exactly one** matching ledger row (same `source_type`/`source_id`, amount and kind), and
2. every ledger row points to an existing source, except `opening_balance` seed rows.

| Source type | State | Kind |
|---|---|---|
| `dues_payment` | paid | income |
| `ticket` | paid | income |
| `merch_order` | paid / fulfilled | income |
| `reimbursement` | paid | expense |

**Each phase PR adds its source type to this test**, and that is part of its done criteria.

## Phases

| Phase | Ticket | Owner | Done when | Target (IST, 10–11 Oct) |
|---|---|---|---|---|
| P0 Foundation | #2 (+#3 merged) | Divyank, Nitish integrates | Bearer login, schema v3 (ledger source columns, member QR), `membershipState()`, `postLedgerEntry()`, reconciliation harness, one active + one expired demo member | 15:00 |
| P1 Membership | #4 | Divyank | Officer records dues → expiry + ledger; expiring list + idempotent reminders | 17:30 |
| P2 Gala tickets | #5 | Divyank | Member/guest booking, holds, partial unique indexes, last-seat test, officer confirm → ledger, door-scan endpoint, event report | 21:00 |
| P3 Merch | #6 | Divyank | Size variants, stock holds, member discount, confirm → ledger | 00:30 |
| P4 Announcements | #8 | Nitish | Publish → public dated archive + one outbox row and in-app notification per active member, same transaction | 18:00 |
| P5 Volunteers + reimbursements | #9, #7 | Nitish | Tasks with assignee/status/due + progress; claim with receipt → review → paid → ledger; CSV | 22:00 |
| P6a App scaffold | #10 | Claude-assisted, Nitish reviews | Expo app on Android, iOS, web; Ruled Paper theme; bearer login; role-aware tabs; contract sync + CI drift check; PWA manifest | 16:30 |
| P6 Screens | #10–#13 | Azman | Member Pass, guest ticket page, door scanner, treasurer register, pending holds, volunteer board | by 04:00 |
| P8 Builds | #14 | Nitish | Expo Go on LAN or hosted API; web export deployed; Windows PWA in Edge | 07:00 |
| P7 Integration + video | #15, #16 | Nitish | `tests/journey.test.ts` green on a fresh DB; demo video on the release commit; README marks what's simulated | 08:00 |

**Cut-line at 21:00 (Nitish decides).** If P2 isn't merged: merch drops its discount and fulfilment, task progress becomes done/total, optional extras are dropped and the Windows PWA becomes a stretch goal. **Never cut** the ledger link-through, the door contract or the reconciliation test.

## Client plan

- `client/`: Expo Router (React Native, Expo SDK 57) with react-native-web, ported from the `classmode-mobile` shell.
- iOS and Android through Expo Go, with native `expo-camera` scanning. Web via `expo export -p web`, served by the Next host at `/` (same origin, cookie auth). Windows is the web build installed as a PWA.
- Bearer tokens only on iOS and Android, kept in `expo-secure-store`.
- `npm run sync-contracts` copies `contracts.ts` into the client, and CI fails on drift.

### Design system: "Ruled Paper"

- **Colours:** paper `#FDFAF5`, panel `#F5F0E8`, hairline `#E8E4DC`, ink `#24201E`, marigold `#F0A500`, terracotta `#CC785C`, verified `#2E7D5B`, not-yet `#A5563D`, overdue `#B3261E`. Warm dark mode.
- **Type:** Literata for display, Anek Latin and Anek Devanagari for UI, JetBrains Mono for money, codes and dates.
- **Layout:** a left margin rule, hairlines rather than shadows, nothing centred, a 4px grid, dense registers for the ledger, check-in, members and stock.
- **Colour meaning:** marigold = you owe an action (at most once per screen) · terracotta = yours · green = paid/admitted/done · brown = pending · red = an institutional fact (expired, rejected, refused).

## Approaches rejected

- Forking Class-mode wholesale (needs Postgres, Redis and Docker, and would discard #3).
- Lifting only the Class-mode UI (Tailwind/Radix mid-hackathon).
- Event-sourced ledger (best architecture, too slow to build; only the reconciliation test is kept).
- Real Razorpay or SMTP (too risky).

## Deferred (`TODOS.md`, #17)

- Installable Android APK through EAS (P3).
- Real WhatsApp or email delivery from the outbox (P3).
- Officer handover and club assets (#17, closed as not planned).
- Refunds, fundraiser income and real payment gateways.

## Open questions

- Hosted API for evaluators (a host with a persistent disk), or is a LAN demo plus video enough? To be decided at 22:00 against the portal rules.
- The pace of the switch from CSS to React Native styles is the biggest schedule risk (checkpoint at 18:00).
