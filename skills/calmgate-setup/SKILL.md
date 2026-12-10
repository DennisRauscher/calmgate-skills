---
name: calmgate-setup
description: Install and configure CalmGate in Docker and connect AI agents or workflow tools (n8n, OpenClaw, Hermes, Claude/MCP, ChatGPT Actions, or local Python/TypeScript scripts) with dedicated per-project queues and API keys. Use when setting up CalmGate or wiring a new agent/routine into an approval queue.
license: Apache-2.0
metadata:
  version: "1.3.0"
  repo: "https://github.com/DennisRauscher/calmgate"
---

# CalmGate Setup & Agent Integration

Follow this procedure to deploy CalmGate and connect any agent or automation source.

## 1. Deploy CalmGate with Docker

```bash
git clone https://github.com/DennisRauscher/calmgate.git
cd calmgate
docker compose up -d --build
```

Verify health:
```bash
curl -s http://localhost:3080/v1/health
```

For production deployments, set `CALMGATE_MODE=production` and configure non-demo values for:
- `CALMGATE_API_KEY`
- `CALMGATE_WEBHOOK_SECRET`
- `CALMGATE_ALLOWED_RESUME_HOSTS` (strict SSRF allowlist for outbound resume callbacks)

CalmGate fails closed on startup if any of these are missing in production mode. For full cloud hosting recipes (Hetzner DE, AWS, GCP/Azure, Caddy TLS, encrypted backups) and **DSGVO / GDPR** or **HIPAA** checklists, see `docs/deployment-and-compliance.md` in the core repository.

## 2. Create a dedicated project queue per agent or routine

Always create a separate project for each distinct routine (for example, three separate ChatGPT routines get three separate project queues):

```bash
curl -X POST http://localhost:3080/v1/projects \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ChatGPT Routine - Angebote",
    "source_type": "chatgpt",
    "description": "Prüft ausgehende Kundenangebote"
  }'
```

Supported `source_type` values: `n8n`, `openclaw`, `hermes`, `claude`, `chatgpt`, `mcp`, `python_ts`, `webhook`.

The response returns `id` (`project_id`) and a dedicated `api_key`. Passing `X-API-Key: <project_api_key>` routes requests into that project's queue automatically.

## 3. Connect by source type

- **n8n:** Use the included `packages/n8n-nodes-calmgate` community node (`Request Approval`, `Verify Token`, `Get Pipeline Run`, `Retrigger Gate`) or place an `HTTP Request` node (`POST http://calmgate:3080/v1/approvals`) right before a `Wait` node (`On Webhook Call`). Pass `resume_url: "{{ $execution.resumeUrl.replace('http://localhost:5678', 'http://n8n:5678') }}"`. Import the three starter templates via:
  ```bash
  docker exec calmgate-n8n n8n import:workflow --separate --input=/demo-workflows
  ```
- **OpenClaw:** Add a pre-action tool hook that posts to `/v1/approvals` with the project `X-API-Key` (or connect via MCP at `POST http://localhost:3080/mcp`) and waits until `status == "approved"` before executing side effects.
- **Hermes / Local Python or TypeScript:** Use the zero-dependency SDKs directly:
  - Python (`sdk/python`): `from calmgate_sdk import CalmGate` and decorate sensitive functions with `@gate.guard(action="stripe.refund")`.
  - TypeScript (`sdk/typescript`): `import { CalmGateClient } from "@calmgate/sdk"` and wrap actions with `gate.guard({ action: "..." }, fn)`.
- **Claude Desktop, Cursor & Dual-Mode MCP Proxy:** Connect via **Streamable HTTP** at `POST http://localhost:3080/mcp` (with optional `X-API-Key` header) or run the **`stdio` proxy** (`python -m app.mcp_server --url http://localhost:3080 --api-key <key>`). Uses an async ticket pattern (`calmgate_request_approval` -> `calmgate_check_ticket`) so long-running approvals never time out.
- **ChatGPT Actions / Routines:** Import the generated OpenAPI 3.1 schema directly from `GET http://localhost:3080/v1/openapi/chatgpt/{project_id}` and configure `X-API-Key` authentication.
- **Slack & Microsoft Teams Native Cards:** Set `CALMGATE_SLACK_WEBHOOK_URL` (plus optional `CALMGATE_SLACK_SIGNING_SECRET` for `POST /v1/integrations/slack/interact`) and/or `CALMGATE_TEAMS_WEBHOOK_URL`. Preview card JSON for any approval via `GET /v1/approvals/{id}/cards`.

Detailed copy-paste guides for every platform live in `docs/integrations/` in the core repository (`chatgpt.md`, `claude.md`, `openclaw.md`, `hermes.md`, `python-typescript.md`, `n8n.md`, `make-zapier.md`, `slack-teams.md`).

## 4. Smoke test the queue

Trigger a live test item directly into the new project queue:
```bash
curl -X POST http://localhost:3080/v1/projects/{project_id}/test
```
Confirm the item appears in the project's queue at `http://localhost:3080`.
