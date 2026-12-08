# Development plan V1

Target: approximately three weeks, not a fixed deadline. Deliver small vertical slices, review diffs and test before moving on.

## 1. Foundation
- [ ] Initialize GitHub monorepo, strict TS, lint, formatting, CI, env example.
- [ ] Set up PostgreSQL Docker Compose, Prisma migrations, shared Zod contracts.
- [ ] Implement single-account authentication and protected routes; test unauthorized access.
- [ ] Build shadcn theme, RTL shell, responsive navigation, welcome and Coming Soon pages.

## 2. Commitments vertical slice
- [ ] Confirm schedule/date boundaries, metadata edit rules, rounding and API contract.
- [ ] Implement schema and category CRUD with ownership and used-category restriction.
- [ ] Implement pure monthly schedule, effective pricing, status, cancellation and forecast calculations with unit tests.
- [ ] Implement commitment creation (atomic initial price), list/detail, metadata update, price update, cancellation, deletion and summary endpoints.
- [ ] Build dynamic creation form and integrate API; verify persistence and validation.
- [ ] Build overview metrics, six-month chart, search/filter, mobile cards and desktop table.
- [ ] Build details panel/full screen, edit, price history/update, cancel and delete confirmation.
- [ ] Add loading/error/empty/success states and responsive accessibility checks.

## 3. Release
- [ ] Integration tests against real test database; CI green.
- [ ] PWA manifest/icons/installability; verify iPhone and desktop sync; no private response caching.
- [ ] Choose hosting, configure HTTPS/secrets/database, deploy; backup and restore verification.
- [ ] README setup, architecture, ERD, API contract and screenshots; production smoke test.

## Required tests
6000/12 = 500; override 520; unlimited; Jan 31 -> Feb last day -> March 31; leap year; completed/upcoming; effective price history; cancellation excludes effective-date charges; negative/invalid inputs rejected; atomic initial price; used category cannot be deleted; unauthorized requests denied; ownership enforced; real DB forecast and summary consistency.

## Definition of Done
Functional requirements complete; no silent history rewriting; server authoritative; strict typing and validation; tests pass; responsive RTL on real phone and desktop; installable PWA; secure production deployment and verified backup; documentation updated. No claim of completion until verified.

## Subsequent releases
Purchases/receipts/warranty -> reminders -> personal capital/cashflow -> consolidated dashboard. Advanced charts and monthly closing later. Final product name/logo, hosting and storage providers remain open.
