# AgentWorks `packages/memory`

Tenant-isolated, file-backed memory wrapper that ports vault-contract logic into a TypeScript library. Used by `agentos-d` to persist agent memory, session state, and per-tenant vault shards without reaching out to operator vaults directly.

## Your lane

- **BackendEngineer** — `^packages/memory/`

## Public API surface

Other packages may import:

- `src/vault.ts` — `Vault` class (tenant-scoped read/write)
- `src/memory.ts` — `MemoryStore` interface + implementation
- `src/ports/*.ts` — ported vault skill logic (search, ingest, hot-cache)

## Do not edit

- `packages/shared/**` (consume types; don't redefine them)
- `packages/agentos-d/**` (caller, not owner)
- `packages/scanner-worker/**` (PythonEngineer)
- `docs/**` (TechnicalWriter)

## Relevant LEARNINGS

- §11 — Process-loss-on-queue-pickup loses in-flight productive work. Memory writes must be atomic and recoverable.
- §12 — Project workspace cwd unset = agent runs in an empty scratch dir. Memory package must not depend on a specific cwd.
