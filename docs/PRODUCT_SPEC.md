# Personal Finance — Product specification V1

## Vision
Know where I stand financially, what I pay for, and what needs my attention. A single-user Hebrew RTL personal finance PWA for phone and desktop. Working name: My Finance.

## Scope
First release: secure login, app shell, centered welcome home, complete commitments module. Purchases, personal capital and notifications appear as clickable Coming Soon screens. No registration, bank integration, transaction-level tracking, AI, OCR or shared accounts.

Future modules: purchases with private receipt images/PDFs, camera upload, warranty and search; reminders for expiry, renewals and ending installments (one month ahead), with external delivery and deduplication; personal capital with balances, savings, investments, debts, income, aggregate variable expenses and cashflow; consolidated dashboard. Monthly closing remains undecided.

## Commitments
One entity for subscriptions, fixed expenses, insurance, installments and loans. Type and editable category are separate. Monthly frequency only. Name, type, category, first charge date, optional notes. No provider or manual end date. Finite commitments: original total and positive integer count; calculate monthly amount, allow override, show planned total and discrepancy. Unlimited: enter monthly amount directly. Price changes have effective dates and preserve history. Schedule is projected, not bank-confirmed. No individual payment confirmation.

Statuses computed: upcoming, active, completed, cancelled. Cancel using effective date, retaining history; deletion reserved for mistaken entries, with confirmation. Categories can be added/edited and deleted only when unused.

## Screens
- Home: centered welcome; logo/name right, user left, bell near user. Desktop right sidebar; mobile bottom navigation starts with Home on right, then commitments, purchases, personal capital. Notifications via bell on mobile. Future modules have Coming Soon pages.
- Commitments overview: current month, next month, future finite payment balance, active count; six-month forecast; search and status filters; mobile cards with progress, desktop table.
- Details: monthly amount, status, category, original total, remaining scheduled installments/amount, first/next/last dates, price history, notes. Hide finite-only fields for unlimited commitments. Edit metadata, separate price update, cancel, secondary delete action. Mobile full screen, desktop right-side panel.
- Create/edit: dynamic finite/unlimited fields, calculated monthly amount editable, last date, planned total and warning; annual estimate for unlimited. Mobile full screen, desktop dialog. Edit metadata without silently rewriting history.

## Acceptance
All CRUD, categories, status/filter/search, historical pricing, cancellation and forecast work end-to-end. Responsive Hebrew RTL, loading/error/empty/success states, secure access, installable iPhone PWA, synchronized data and production backup. Design examples are illustrative, not actual financial data.
