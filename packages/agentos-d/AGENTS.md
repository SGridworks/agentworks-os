# AgentWorks `packages/agentos-d`

The substrate daemon. REST + MCP server, DB migrations, legacy bridge integration, and the core orchestration service that routes agent actions through policy checks before execution. This is the runtime heart of AgentWorks OS.

## Your lane

- **BackendEngineer** — `^packages/agentos-d/`

## Public API surface

Other packages may import:

- `src/routes/*.ts` — HTTP route handlers (internal use only; external callers use the REST API)
- `src/services/*.ts` — business logic services
- `src/migrations/` — Drizzle migrations (run by the daemon at startup)

Other packages must NOT import:
- `src/circuit-breaker/*` — internal resilience layer
- `src/cost-meter/*` — internal metering (v1.1)

## Do not edit

- `packages/policy-engine/**` (consume evaluator; don't edit it)
- `packages/scanner-worker/**` (PythonEngineer)
- `packages/admin-ui/**` (FrontendEngineer)
- `docs/**` (TechnicalWriter)
- External orchestration runtimes (read-only unless explicitly assigned)

## Relevant LEARNINGS

- §4 — Schema drift without migrations = comments break instance-wide. Add a migration in the SAME commit as any schema change.
- §6 — Repo-boundary violations. agentos-d is NEW code in agentworks-os, not a fork of upstream runtime code.
- §16 — Substrate idempotency: one POST can create two tickets. Use unique constraints and retries.
- §17 — Auto-commit + off-scope work = noise on `main`. Keep commits scoped to the ticket.
