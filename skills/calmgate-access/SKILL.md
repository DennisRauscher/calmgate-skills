---
name: calmgate-access
description: Configure CalmGate team roles, project-scoped queue permissions, EUR approval limits, read-only auditor access, and optional Keycloak/OIDC enterprise SSO integration. Use when managing who can approve which AI actions or scaling from simple local RBAC to Keycloak.
license: Apache-2.0
metadata:
  version: "1.4.0"
  repo: "https://github.com/DennisRauscher/calmgate"
---

# CalmGate Access Management & RBAC

CalmGate starts simple with built-in local RBAC and scales cleanly to Keycloak/OIDC when teams need enterprise SSO and directory-managed roles.

## 1. Role model

- `admin`: full access to all project queues, unlimited approval amounts, policy and member management.
- `approver`: can approve, edit (within allowlist), reject, or request revisions only for assigned `allowed_projects` and up to `max_approval_eur` (optional ceiling; `null` = unlimited).
- `auditor`: strictly read-only access to review queues and the Ed25519 audit ledger; any decision attempt returns `HTTP 403`.

## 2. Add or update a team member (Local RBAC)

```bash
curl -X POST http://localhost:3080/v1/members \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Laura (Finance Lead)",
    "email": "finance@acme.de",
    "role": "approver",
    "allowed_projects": ["proj_billing_n8n", "proj_datev_chatgpt"],
    "max_approval_eur": 500,
    "can_edit_policies": false,
    "oidc_group": "calmgate-finance"
  }'
```

Every member creation or permission update is recorded and Ed25519-signed in the audit ledger.

## 3. Recommended permission patterns

- **Small team / fast start:** 1 `admin` (founder/owner) + 1–2 `approver` roles with sensible `max_approval_eur` limits + 1 `auditor` for external accounting/compliance.
- **Agency with multiple clients:** create one project queue per client workflow and restrict each client contact's `allowed_projects` to only their project IDs.
- **High-value escalation:** set `max_approval_eur: 500` on team leads so larger payouts automatically require escalation to an `admin` or finance director.
- **Multi-Approval Quorum (Four-/Six-Eyes):** when a rule requires 2 or 3 approvals (`required_approvals > 1`), CalmGate enforces distinct approvers (`HTTP 409` if the same member attempts to sign twice) and records each partial signature in the Ed25519 ledger until quorum is reached.

## 4. Scoped API keys (SHA-256 hashed at rest)

Issue granular API keys for REST and MCP clients via `POST /v1/api-keys` (or under **Policies & Limits** in the UI):
- Scopes: `admin:config` (runtime `policy.yaml`, MCP toggles, API key management), `approvals:read`, `approvals:write`, `approvals:decide`.
- Keys (`hg_live_...`) are revealed **once** at creation; only the SHA-256 hash and prefix are stored in SQLite, with optional expiration (`expires_in_days`), `last_used_at` tracking, and instant revocation (`DELETE /v1/api-keys/{id}`).

## 5. Scaling to Keycloak / OIDC (Power-User & Enterprise)

Start the optional Keycloak profile bundled in `docker-compose.yml`:
```bash
docker compose --profile keycloak up -d
```

Configure CalmGate environment variables:
```bash
CALMGATE_OIDC_ISSUER=http://keycloak:8080/realms/calmgate
CALMGATE_OIDC_CLIENT_ID=calmgate-web
CALMGATE_OIDC_ROLE_CLAIM=realm_access.roles
```

Map Keycloak realm roles/groups (`calmgate-admins`, `calmgate-finance`, `calmgate-support`, `calmgate-auditors`) directly to the `oidc_group` field on CalmGate member/role definitions.
