# AgentWorks `packages/agent-adapters`

Adapter SDK for connecting external agent runtimes and legacy bridge shims to the AgentWorks substrate. Provides a uniform interface for action serialization, heartbeat integration, and policy callback registration.

## Your lane

- **BackendEngineer** — `^packages/agent-adapters/`

## Public API surface

Other packages may import:

- `src/localGateway.ts` — local runtime adapter
- `src/claudeLocal.ts`, `src/codex.ts` — adapter implementations
- `src/base.ts` — shared adapter base types and helpers

## Do not edit

- `packages/agentos-d/**` (consume the daemon's API; don't edit it)
- `packages/policy-engine/**` (BackendEngineer)
- `packages/admin-ui/**` (FrontendEngineer)
- `docs/**` (TechnicalWriter)

## Relevant LEARNINGS

- §6 — Repo-boundary violations. Adapters are NEW code in agentworks-os, not edits to upstream runtimes.
- §17 — Auto-commit + off-scope work = noise. Adapter changes must not include policy engine logic.
