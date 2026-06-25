# helm-mcp

Custom MCP servers consumed by Helm agents.

Sibling repos:
- `../helm-backend/` — FastAPI + Hermes Agent runtime
- `../helm-portal/` — Next.js supervision UI

Brain page: `~/brain/wiki/projects/helm.md`.

## Build order

| Subdir | Week | Agent | Purpose |
|---|---|---|---|
| `stripe-mcp/`     | 2 | Sales      | Invoicing, subscriptions, payment status |
| `postiz-mcp/`     | 3 | Marketing  | Cross-channel social posting (via Postiz) |
| `accounting-mcp/` | 4 | Operations | QuickBooks or Xero |
| `crm-mcp/`        | 4 | Lead/Sales | Self-hosted Postgres CRM (after migrating off Notion) |
| `brain-wiki-mcp/` | 5 | PM         | Read-only `~/brain/wiki/` access |

Each subdir is independently runnable. Hosted alongside `helm-backend` on Railway.

## Tool-calling reliability rubric (NainsiDwiv 7-step)

Every MCP must satisfy the 7 criteria from `helm-backend/master-claude.md` and `~/brain/wiki/projects/helm.md`:
protocol, tool definitions as contracts, error handling, parallelization annotations, catalog-size discipline, security, and per-call evaluation.
