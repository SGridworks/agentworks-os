# AgentWorks `packages/policy-engine`

YAML rule pack loader, evaluator, and shadow-mode execution engine. Consumes rule packs authored by ComplianceConsultant, evaluates proposed actions against tenant policy, and emits allow / block / route_to_review decisions with evidence hashes.

## Your lane

- **TechLead** (escalated) — `^packages/policy-engine/`
- **BackendEngineer** — `^packages/policy-engine/` (implementation of loader + evaluator)

Architecture decisions (schema changes, new decision types, evaluator sequencing) require TechLead RFC sign-off. Routine implementation (loader bug fixes, evaluator performance) is BackendEngineer's lane.

## Public API surface

Other packages may import:

- `src/evaluator.ts` — `evaluateAction(proposedAction, context)` → `PolicyDecision`
- `src/loader.ts` — `loadRulePack(tenantId, packPath)` → `RulePack`
- `src/shadow.ts` — `shadowEvaluate(...)` — logs decision without enforcing
- `src/types.ts` — `PolicyDecision`, `RulePack`, `EvidenceItem` interfaces

Do NOT import UI concerns or HTTP handlers into this package. It is pure business logic.

## Do not edit

- `rule-packs/**` (ComplianceConsultant owns YAML content)
- `packages/admin-ui/**` (FrontendEngineer)
- `packages/scanner-worker/**` (PythonEngineer)
- `docs/awcp.md` without ComplianceConsultant sign-off

## Relevant LEARNINGS

- §4 — Schema drift without migrations. New decision fields need a DB migration in agentos-d.
- §15 — Cross-cutting destructive edits + silent peer-review skip. Policy engine changes affect every tenant; get review.
- §17 — Auto-commit + off-scope work = noise. Don't let unrelated fixes creep into policy-engine commits.
