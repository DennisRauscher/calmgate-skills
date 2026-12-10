---
name: calmgate-audit
description: Perform compliance audits, verify Ed25519 hash-chain integrity, inspect approval trails, verify anti-TOCTOU execution tokens, and export auditor-ready CSV/JSON evidence from CalmGate. Use when an auditor or compliance lead reviews AI decisions or checks ledger integrity.
license: Apache-2.0
metadata:
  version: "1.3.0"
  repo: "https://github.com/DennisRauscher/calmgate"
---

# CalmGate Compliance & Auditing

Use this skill to verify cryptographic integrity, review team decisions, and prepare compliance evidence.

## 1. Verify the Ed25519 hash chain

Every event in `audit_ledger` is hash-chained (`prev_hash` to `entry_hash`) and signed with an Ed25519 private key stored outside SQLite (`/app/data/ed25519_signing_key.pem`).

Run a full chain verification:
```bash
curl -s http://localhost:3080/v1/audit/verify
```

Expected healthy response:
```json
{"valid": true, "total": 42, "public_key": "..."}
```

If `valid` is `false`, inspect the reported `seq` and `error` immediately (`Chain break`, `Tampered payload hash`, or `Invalid Ed25519 signature`).

## 2. Export evidence for external auditors

Download the complete signed ledger:
- **CSV (for Excel / tax advisors / auditors):** `GET http://localhost:3080/v1/audit/export?format=csv`
- **JSON (includes verification status & public key):** `GET http://localhost:3080/v1/audit/export?format=json`
- **Search & browse approved/denied history (SQLite FTS5 + pagination):** `GET http://localhost:3080/v1/approvals?status=approved&q=<term>&page=1&page_size=20`

## 3. Compliance review checklist

When auditing a CalmGate deployment, check:
1. **Default-Deny active:** `GET /v1/policy` reports `"default": "deny"`.
2. **No unintended Shadow Mode rules:** confirm high-risk financial/deletion rules run in `effective_mode: "enforce"`.
3. **Separation of Duties:** verify `forbid_self_approval: true` on high-risk payment and deletion rules.
4. **Anti-TOCTOU verification:** confirm critical downstream executors call `POST /v1/approvals/verify-token` with both `token` and the actual execution `payload` before side effects occur.
5. **External Auditor Read-Only Access:** onboard auditors with role `auditor` (read-only) so they can inspect the visual Audit Ledger timeline and export evidence without approval rights.
6. **Multi-Approval Quorum & Pipeline Integrity:** verify that `human_partial_approved` events show distinct approvers before final `human_approved`, and check any `gate_retriggered`, `selected_choice`, and `human_text_response` entries on editorial/multi-step pipeline runs (`GET /v1/runs/{run_id}`).
7. **Production Fail-Closed, DSGVO & HIPAA posture:** confirm `CALMGATE_MODE=production`, an explicit `CALMGATE_ALLOWED_RESUME_HOSTS` allowlist, encrypted volumes for `/app/data`, MCP `allow_decide: false` (unless explicitly approved), and follow `docs/deployment-and-compliance.md` for EU DSGVO (AVV, EU residency, pseudonymization) or US HIPAA (signed BAA, KMS encryption, SSO+MFA, 6-year WORM audit archives).
