---
name: calmgate-customize
description: Extend and customize CalmGate policies, thresholds, Shadow Mode rules, editable field allowlists, plain-language UI presenters, and backend integrations. Use when editing policy.yaml, adding new guarded action types, or extending the CalmGate codebase.
license: Apache-2.0
metadata:
  version: "1.4.2"
  repo: "https://github.com/DennisRauscher/calmgate"
---

# CalmGate Customization & Extension

Use this skill when adapting CalmGate rules, UI presentation, or code to new business workflows.

## 1. Policy rules (`policy.yaml`)

CalmGate enforces `default: deny`. Any action not explicitly matched by a rule in `policy.yaml` is blocked automatically.

When adding a new guarded action, define:
- `action`: exact name or glob (`stripe.refund`, `erp.create_*`).
- `when`: safe comparison expression using payload fields and `threshold.<key>`.
- `effect`: `allow`, `deny`, or `require_approval`.
- `mode`: start new rules in `shadow` to observe without blocking, then switch to `enforce` in the UI (`PUT /v1/policy/rules/{rule_id}/mode`).
- `display_fields`: deterministic list of payload fields shown in the verified receipt.
- `editable_fields`: strict allowlist of fields a reviewer may modify before approving (keep financial/recipient fields read-only!).
- `require_step_up_when`: condition requiring a 6-digit OTP (e.g. `amount_eur >= threshold.otp_step_up_limit`).
- `required_approvals` & `required_approvals_when`: configure multi-approval quorum (e.g. `required_approvals: 2` always, or conditional quorum like `[{"when": "amount_eur >= 1000", "count": 2}]`). Can also be overridden live per rule via `PUT /v1/policy/rules/{rule_id}/quorum`.
- `forbid_self_approval`: set `true` for separation of duties.

## 1b. Multi-step editorial pipelines & flexible HITL inputs

To run multi-step creative or approval pipelines (`editorial.*` or any custom action), include these fields on `POST /v1/approvals`:
- `run_id`, `run_title`, `step_index`, `step_name`, `pipeline_steps` (list of ordered stage names).
- `allow_retrigger: true` to let reviewers jump back and re-open earlier gates (`POST /v1/approvals/{id}/retrigger`).
- `input_mode`: `approve_deny` (default), `multiple_choice`, `text_input`, or `hybrid`.
- `choices`: list of `{id, label, description}` option cards.
- `assets`: list of `{type: "image"|"text"|"html"|"pdf"|"spreadsheet"|"file", label, url|content, filename, mime_type, size_bytes, preview_rows, preview_format}` rendered in the step gallery (`preview_format`: `desktop|mobile|full|source` for HTML/email, `fit|16:9|1:1|4:5` for images; HTML is sandboxed read-only; revisions happen via MCP `calmgate_update_draft` or `PATCH /v1/approvals/{id}/draft`). Upload binary files via `POST /v1/attachments`.
- **Timeout auto-approve / auto-decline:** configure `expires_in_minutes` and `on_expire` (`deny` or `approve`) in `policy.yaml` or live via `PUT /v1/policy/rules/{rule_id}/timeout`; a background sweeper resolves expired items automatically and logs Ed25519-signed `timeout_auto_approved` / `timeout_auto_denied` events.
- **Spam & loop protection:** configure `enabled`, `max_per_minute_per_source`, `max_per_hour_per_project`, `max_pending_per_project`, and `dedupe_window_seconds` live via `PUT /v1/spam/settings` or under **Policies & Limits** (`HTTP 429` with `Retry-After` on runaway loops).
- **Reference pipeline example:** see `examples/daily_blog_pipeline.py` (4-step Daily Blog -> Hero & HTML Review -> Publish -> Fan-out to LinkedIn & X/Newsletter gates under one `run_id`).
- **MCP capability toggles:** configure `enabled`, `allow_read`, `allow_request`, `allow_edit_draft`, `allow_retrigger`, and `allow_decide` (default `false`) via `PUT /v1/mcp/settings` or in the Policies UI.

## 2. Live runtime configuration (no restart needed)

Admins can update `policy.yaml` and thresholds at runtime via the **Policies & Limits** UI, REST API, or Admin MCP (requires `admin:config` API key scope):
- Validate & hot-reload `policy.yaml`: `POST /v1/config/policy-yaml/validate` and `PUT /v1/config/policy-yaml` (or MCP `calmgate_update_policy_yaml` when `allow_admin_config` is enabled).
- Update a numeric threshold (logged and Ed25519-signed in the audit ledger):
```bash
curl -X PUT http://localhost:3080/v1/policy/thresholds/refund_auto_limit \
  -H "Content-Type: application/json" \
  -d '{"value": 100, "actor": "admin@acme.de"}'
```

## 3. Plain-language UI presentation (`app/static/presenter.js`)

When introducing a new action type, add a matching branch in `hgDescribe(item)` and human-readable field labels in `FIELD_LABELS` inside `app/static/presenter.js` so reviewers immediately see:
1. Plain-language headline (what happens if approved)
2. Clear risk explanation (why it paused)
3. Clean receipt labels (no raw snake_case keys)
4. Clear next-step guidance

## 4. Safety invariants to preserve when editing code

- Never render `agent_summary` as trusted HTML or allow it to override canonical payload fields.
- Never allow GET requests to approve or mutate state (email link scanners pre-click GET links).
- Keep Ed25519 signing keys outside SQLite (`/app/data/ed25519_signing_key.pem`).
- Rebuild and verify after changes:
  ```bash
  docker compose up -d --build calmgate
  curl -s http://localhost:3080/v1/health
  ```
