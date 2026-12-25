# AgentWorks `packages/scanner-worker`

Python/FastAPI sidecar that wraps the Apache-2.0 `agentguard-scanner` package. Exposes an internal HTTP API for `agentos-d` to request security posture scans of agent configs (CLAUDE.md, .cursorrules, MCP configs) and returns structured findings.

## Your lane

- **PythonEngineer** — `^packages/scanner-worker/`

## Public API surface

Other packages may import:

- None. This is a sidecar service. `agentos-d` calls it over HTTP at `http://scanner-worker:${SCANNER_WORKER_PORT:-3101}`.

## Do not edit

- `packages/agentos-d/**` (BackendEngineer — TS caller)
- `packages/policy-engine/**` (BackendEngineer)
- `packages/admin-ui/**` (FrontendEngineer)
- `docs/**` (TechnicalWriter)
- External orchestration runtimes (read-only unless explicitly assigned)

## Relevant LEARNINGS

- §6 — Repo-boundary violations. scanner-worker is a NEW package in agentworks-os, NOT a fork of agentguard-scanner.
- §15 — Cross-cutting destructive edits. Don't patch upstream agentguard logic here; contribute upstream.
