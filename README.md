# Elias

Elias is a single-user personal finance progressive web app (PWA) in Hebrew (RTL) for phone and desktop. It shows where you stand financially, what you pay for, and what needs your attention. The first release covers secure login, the application shell, and a complete commitments module (subscriptions, fixed expenses, insurance, installments and loans).

> Earlier project documents use the working name "My Finance". It refers to Elias.

## Architecture

Elias is a modular monolith in an npm Workspaces monorepo:

- **Web client** — React, TypeScript (strict), Vite, shadcn/ui, Tailwind CSS, TanStack Query.
- **API** — Node.js, Express, TypeScript REST API, PostgreSQL, Prisma. The server is authoritative for all financial calculations.
- **Shared package** — validation schemas and API contracts (Zod) used by both the client and the API.

See [`docs/TECHNICAL_SPEC.md`](docs/TECHNICAL_SPEC.md) for the full stack, data model and API.

## Repository structure

```
apps/
  web/          Web client (PWA)
  api/          REST API
packages/
  shared/       Shared types, schemas and contracts
docs/           Product, technical and planning documents
```

## Documentation

- [`docs/PRODUCT_SPEC.md`](docs/PRODUCT_SPEC.md) — product scope, screens and acceptance criteria
- [`docs/TECHNICAL_SPEC.md`](docs/TECHNICAL_SPEC.md) — stack, data model, API and security
- [`docs/DEVELOPMENT_PLAN.md`](docs/DEVELOPMENT_PLAN.md) — delivery plan, required tests and definition of done
- [`docs/My_Finance_V1_Tasks.pdf`](docs/My_Finance_V1_Tasks.pdf) — V1 task backlog

## Current state

Repository initialization (INF-01) only. The workspace directories are placeholders: they contain no package manifests or source code yet, and no dependencies are installed. Setup and run instructions will be added as the frontend, backend and shared package are initialized.
