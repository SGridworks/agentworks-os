# AgentWorks `packages/pdf`

HTML-to-PDF rendering engine for compliance evidence reports. Puppeteer-driven, headless, tenant-styled. Consumes report JSON from `agentos-d` and emits downloadable PDFs with signatures and tamper-evident hashes.

## Your lane

- **BackendEngineer** — `^packages/pdf/`

## Public API surface

Other packages may import:

- `src/generator.ts` — `generateEvidenceReport(reportData, tenantStyle)` → PDF buffer
- `src/templates/*.ts` — report layout templates

## Do not edit

- `packages/admin-ui/**` (FrontendEngineer displays the report; you generate it)
- `packages/scanner-worker/**` (PythonEngineer)
- `docs/**` (TechnicalWriter)

## Relevant LEARNINGS

- §7 — Customer-facing docs leaked internal names. PDF headers/footers must use "AgentWorks" only.
- §17 — Auto-commit + off-scope work = noise. Template changes are scoped; don't add CLI logic here.
