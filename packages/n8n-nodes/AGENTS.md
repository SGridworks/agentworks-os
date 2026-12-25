# AgentWorks `packages/n8n-nodes`

Custom n8n nodes for AgentWorks substrate integration. Exposes `policy_check`, `memory.read`, `memory.write`, and `dispatch` nodes that n8n workflows can use to interact with the AgentWorks policy engine and memory store.

## Your lane

- **BackendEngineer** — `^packages/n8n-nodes/`

## Public API surface

Other packages do NOT import from n8n-nodes. It is a leaf package consumed by n8n at runtime.

## Do not edit

- `packages/agentos-d/**` (call APIs; don't edit the daemon)
- `packages/policy-engine/**` (BackendEngineer)
- `packages/admin-ui/**` (FrontendEngineer)
- `docs/**` (TechnicalWriter)

## Relevant LEARNINGS

- §6 — Repo-boundary violations. These nodes are NEW code for agentworks-os, not modifications to n8n core.
- §16 — Substrate idempotency. Node execution must be idempotent; use deterministic node IDs.
