# AgentWorks OS — Agent Workspace Guide

## Your Environment

- **Tenant ID:** {{TENANT_ID}}
- **Daemon URL:** {{DAEMON_URL}}
- **MCP Endpoint:** {{MCP_ENDPOINT}}
- **Vault Path:** {{VAULT_PATH}}

## Quick Start

1. Connect your agent to the MCP endpoint above.
2. Read `progress.md` for active tasks.
3. Call `memory_hot` before any other vault read to get recent context cheaply.

## Available MCP Tools

- `memory_read` — read a key from the tenant vault
- `memory_write` — write a key to the tenant vault
- `memory_list` — list vault keys
- `memory_hot` — curated recent-context summary (call this first)
- `policy_check` — evaluate an action against active rule packs
- `dispatch` — submit a task to the substrate for execution
- `scanner_run` — trigger a compliance scan

## Rules of Engagement

- Stay within your assigned lane. If you need a file outside it, request dispatch.
- Every task gets a `progress.md` entry. Update it before closing work.
- Use the structured task list in `feature_list.json` for planning.
- The substrate logs all actions. Audit-ready by design.

## Support

- Health check: `GET {{DAEMON_URL}}/api/health`
- Status CLI: `agentworks status`
- Logs: `agentworks logs -f`
