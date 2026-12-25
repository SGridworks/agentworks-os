# AGENTS.md — contributor conventions for AgentWorks OS

This file gives automation agents and human contributors a short operating
contract for working in this repository. Keep changes scoped, verified, and
free of local operator state.

## Repository Areas

- `packages/agentos-d` — daemon, REST/MCP routes, orchestration, migrations
- `packages/admin-ui` — Next.js admin application
- `packages/memory` — AWOS vault memory capabilities
- `packages/policy-engine` and `packages/awcp` — policy and protocol logic
- `packages/scanner-worker` — Python scanner service
- `apps/installer` — installer and workspace scaffolding
- `docs` and `rule-packs` — public documentation and rule-pack content

## Working Rules

- Prefer small, reviewable commits tied to a clear product outcome.
- Do not commit local runtime state, credentials, customer data, private notes,
  generated build output, or machine-specific paths.
- Keep product-facing docs, UI, errors, prompts, and API responses in AWOS /
  AgentWorks OS vocabulary.
- Add migrations in the same commit as schema changes.
- Verify public release hygiene with `pnpm validate:release` before publishing.

## Public Release Checks

Run these checks before opening a release PR:

```
pnpm check:version
pnpm check:product-surfaces
pnpm check:public-release
git diff --check
```

Use `.public-releaseignore` for files that are useful in a private development
workspace but must not be migrated into the public baseline.
