---
name: calmgate
description: General guide and router for CalmGate, the open-source Human-in-the-Loop approval gate, centralized team decision inbox, and Ed25519 compliance audit ledger for n8n, AI agents, and MCP. Use when answering general questions about CalmGate, explaining its compliance and team-gate value, or routing to the specialized setup, customize, audit, or access skills.
license: Apache-2.0
metadata:
  version: "1.4.0"
  repo: "https://github.com/DennisRauscher/calmgate"
---

# CalmGate (General Guide & Router)

CalmGate is a self-hosted, open-source (Apache-2.0) approval gate, editorial pipeline inbox, and compliance ledger for AI agents and workflow automations.

## Core value

1. **One centralized team gate:** Instead of scattering AI approvals across random Slack DMs, emails, and brittle Wait nodes, the whole team works out of one structured 3-column inbox with separate queues per project, distinct category icons, sorting/filtering, configurable multi-approval quorum (1, 2, 3+ distinct sign-offs), dedicated Approved/Denied/Callback-Error views, server-side pagination, built-in SQLite FTS5 full-text search, and fail-safe agent incident reporting (`POST /v1/incidents`, MCP `calmgate_report_incident`).
2. **Multi-step editorial pipelines, Rich-Text & file attachments:** Group multi-stage runs (`run_id`, `pipeline_steps`, `step_index`) into a GitLab-style pipeline stepper with sandboxed read-only HTML/Rich-Text previews, inline PDFs, Excel/CSV table previews, downloadable binary attachments (`POST /v1/attachments`), optional gate re-triggering (`allow_retrigger`), and multiple-choice, free-text, or hybrid human responses.
3. **Compliance and auditor readiness:** Every request, draft revision, partial sign-off, edit, choice, rejection, gate re-trigger, MCP permission toggle, threshold change, and approval is written to an append-only SQLite WAL ledger signed with an external Ed25519 key. External auditors inspect records with a dedicated read-only role and verify the entire hash chain mathematically.
4. **Deterministic guardrails & MCP capability gating:** Policies live in `policy.yaml` (`default: deny`), critical fields render directly from canonical JSON (blocking UI prompt injection), callers receive short-lived signed approval tokens, and MCP capabilities (`allow_read`, `allow_request`, `allow_edit_draft`, `allow_retrigger`, `allow_decide`) are individually toggleable (`allow_decide` is off by default so AI cannot auto-approve).
5. **Connect anything:** REST API, zero-dependency Python (`@gate.guard`) and TypeScript SDKs, `n8n-nodes-calmgate` community node, native Slack Block Kit & Microsoft Teams Adaptive Card adapters, and a Dual-Mode MCP proxy (`POST /mcp` Streamable HTTP + `stdio` async ticket pattern).

## Routing to specialized skills

When the user asks for a concrete task, load the matching skill from this repository:

- **Install CalmGate or connect n8n, OpenClaw, Hermes, Claude, ChatGPT, or local scripts:** use `calmgate-setup` (`skills/calmgate-setup/SKILL.md`).
- **Add new actions, edit `policy.yaml`, tune thresholds, switch Shadow Mode, or extend the UI/API:** use `calmgate-customize` (`skills/calmgate-customize/SKILL.md`).
- **Verify the Ed25519 audit ledger, export compliance evidence, or onboard an external auditor:** use `calmgate-audit` (`skills/calmgate-audit/SKILL.md`).
- **Manage team members, project-scoped queues, EUR approval limits, or Keycloak/OIDC SSO:** use `calmgate-access` (`skills/calmgate-access/SKILL.md`).

## Quick architecture facts

- **Default ports:** CalmGate on `http://localhost:3080`, companion n8n demo on `http://localhost:5678`, optional Keycloak profile on `http://localhost:8090`.
- **Primary repo:** https://github.com/DennisRauscher/calmgate
- **Skills repo:** https://github.com/DennisRauscher/calmgate-skills
