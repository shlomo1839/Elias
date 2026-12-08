# Technical specification V1

## Stack and structure
React, TypeScript strict, Vite, shadcn/ui, Tailwind CSS, TanStack Query, React Hook Form, React Router, Zod. Node.js, Express, TypeScript REST API, PostgreSQL, Prisma. Vitest, Supertest, Docker Compose, GitHub Actions. PWA. Modular monolith; no Redux or microservices initially. Proposed icons Lucide and charts Recharts.

```
apps/web
apps/api
packages/shared
docs
.github/workflows
docker-compose.yml
README.md
```
API modules Auth, Categories, Commitments; future Purchases, Notifications, Finance. Router/controller/service/repository/database; pure schedule calculation functions; shared validation/contracts. Server authoritative for financial calculations. Central error handling, no unnecessary any, Decimal money, date-only calendar values.

## Data model
- User: id UUID, email unique, passwordHash.
- Category: id, userId FK, name.
- Commitment: id UUID, userId FK, categoryId FK, name, type enum, totalAmount Decimal nullable, totalInstallments int nullable, startDate Date, cancelledAt Date nullable (effective cancellation), notes nullable, createdAt/updatedAt DateTime.
- CommitmentPriceHistory: id, commitmentId FK, monthlyAmount Decimal, effectiveFrom Date, createdAt DateTime. Initial price inserted atomically with commitment. No monthly price duplicate on commitment. No persisted derived status, next/last dates, remaining amount or forecast.

## Proposed calculation contract (review before implementation)
Monthly dates anchored to original day; clamp to last day of shorter months, restore original day when possible. Price for a charge is latest effectiveFrom <= charge date. Cancellation excludes charges on or after effective date. Use calendar dates in Asia/Jerusalem, not UTC timestamp comparisons. Proposed convention: dates before today are elapsed, today remains scheduled; current month includes elapsed and upcoming scheduled charges. Completed after last scheduled date passes; cancelled when effective date arrives. Future balance includes finite charges on/after today, excluding cancelled charges. Future price changes affect only eligible charges. Validate positive money/count, finite fields together, initial price effective on first charge; prevent ambiguous duplicate effective dates. Rounding to two decimal places; approved monthly amount drives totals, no automatic final installment adjustment. Confirm exact boundary/edit rules before coding.

## Proposed API
POST /auth/login, POST /auth/logout, GET /auth/me; GET/POST /categories, PATCH/DELETE /categories/:id; GET/POST /commitments, GET/PATCH/DELETE /commitments/:id, POST /commitments/:id/prices, POST /commitments/:id/cancel, GET /commitments/summary. Filter/search on list; summary returns metrics and six monthly buckets. Exact payloads and error codes to be finalized in shared schemas.

## Security
Single pre-provisioned account, no public signup. Proposed secure HttpOnly SameSite cookie session, password hashing, login rate limits, CSRF protection as appropriate, HTTPS, secrets outside repository, authorization by user on every resource. Private data, no sensitive logs. Backup and restore test. Service worker caches static assets only, not authenticated financial responses. Deployment and session implementation choices pending.

## Design system
Emerald Finance + Monochrome Premium. Primary #047857, accent #ECFDF5, background #F8FAFC, surface #FFFFFF, foreground #0F172A, muted #64748B, border #E2E8F0, destructive #DC2626, warning #B45309. Heebo; headings 28px, section 20px, body 14–16px, amounts 36px. Card radius 16px, button 12px, input 10px; mobile button 48px; spacing base 4px, card gap 16px, mobile padding 16px, desktop 32px. CSS variables, minimal shadows, light mode, accessible contrast/focus, logical CSS properties, html lang=he dir=rtl. Header brand right/user left; sidebar right; mobile home rightmost. Center home content. Verify actual RTL on device.
