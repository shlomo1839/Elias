# Decisions

Record of project decisions. Accepted decisions apply until superseded by a new entry; provisional decisions are expected to be revisited.

## Accepted

### DEC-001: Official project name is Elias

- **Decision:** The official project name is Elias. Existing references to "My Finance" refer to the same project.
- **Rationale:** "My Finance" was the working name in the original specifications. Recording the mapping keeps those documents usable without rewriting them.

### DEC-002: npm Workspaces for monorepo management

- **Decision:** Manage the monorepo with npm Workspaces.
- **Rationale:** Built into npm, requires no additional tooling, and is sufficient for a small number of workspaces.

### DEC-003: Workspace structure

- **Decision:** Use `apps/web`, `apps/api` and `packages/shared` as the workspaces, configured as `apps/*` and `packages/*`.
- **Rationale:** Follows the structure defined in `TECHNICAL_SPEC.md`: a web client, a REST API, and a shared package for types and validation contracts.

### DEC-004: LF line endings via `.gitattributes`

- **Decision:** Enforce LF line endings for text files with `.gitattributes` (`* text=auto eol=lf`), without changing global Git settings.
- **Rationale:** Keeps line endings consistent in the repository regardless of each machine's Git configuration (the current machine has `core.autocrlf=true`).

### DEC-005: Default branch is `main`

- **Decision:** Use `main` as the default Git branch.
- **Rationale:** Current convention; the repository was initialized on `main`.

### DEC-006: Original specifications are preserved under `docs/`

- **Decision:** Keep `PRODUCT_SPEC.md`, `TECHNICAL_SPEC.md`, `DEVELOPMENT_PLAN.md` and `My_Finance_V1_Tasks.pdf` under `docs/` and preserve their contents.
- **Rationale:** They are the project's source of truth. Clarifications and changes are recorded in separate documents such as this one.

### DEC-007: Private GitHub repository

- **Decision:** Host the Elias source code in a private GitHub repository.
- **Rationale:** Maintain control over source code visibility, protect project documentation and intellectual property, and allow future collaboration through explicit access permissions.
- **Security note:** Secrets and personal financial data must never be committed, regardless of repository visibility.

## Provisional

### Use `.gitkeep` for empty workspace directories

- **Decision:** Track empty workspace directories with `.gitkeep` files until each workspace is implemented.
- **Rationale:** Git does not track empty directories. The placeholders can be removed once a workspace has its own files.

### Ignore `.vscode/`

- **Decision:** Ignore `.vscode/` in `.gitignore` for now.
- **Rationale:** Avoids committing personal editor settings. Reconsider during INF-05, when shared editor settings may be useful.

## Development environment

Windows, VS Code and Git Bash are the current local development environment. They are not mandatory architectural requirements.
