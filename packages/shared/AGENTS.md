# AgentWorks `packages/shared`

Shared types, Zod schemas, JSON-schema exports, and utility functions used by every other package in the monorepo. This package has no runtime server and no business logic. It is the contract layer.

## Your lane

- **TechLead** (escalated) — `^packages/shared/`
- **BackendEngineer** — `^packages/shared/` (when adding types consumed from agentos-d / awcp)

No other role may add, remove, or rename exports without TechLead review. Schema changes must include Zod definitions + tests + JSON-schema export in the same commit.

## Public API surface

Other packages may import:

- `src/schema/*.ts` — canonical action schema, policy decision data model, scanner findings shape
- `src/types/*.ts` — shared TypeScript interfaces (tenant, agent, issue, comment)
- `src/utils/*.ts` — pure helpers (hash, slug, date formatting)

Do NOT import from `packages/shared` into itself using relative paths that bypass the package root.

## Do not edit

- `docs/**` (TechnicalWriter)
- `packages/policy-engine/**` (call the evaluator; don't edit it)
- `packages/scanner-worker/**` (PythonEngineer)
- `packages/admin-ui/**` (FrontendEngineer)
- Any agent's `AGENTS.md` in `agents/`

## Relevant LEARNINGS

- §4 — Schema drift without migrations = comments break instance-wide. Every schema change here needs a migration in `packages/agentos-d/migrations/`.
- §6 — Repo-boundary violations when scope sections invite "rebrand". This package is the boundary. Don't let backend or frontend logic leak in.
