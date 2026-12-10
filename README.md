# CalmGate Skills

Official agent skills for setting up, customizing, auditing, and managing access in [CalmGate](https://github.com/DennisRauscher/calmgate).

[![License](https://img.shields.io/badge/License-Apache_2.0-1A2229.svg?style=flat-square)](./LICENSE)
[![Core Repo](https://img.shields.io/badge/CalmGate-Core_Repo-E8872A.svg?style=flat-square)](https://github.com/DennisRauscher/calmgate)
[![Skills](https://img.shields.io/badge/skills-5_modules-2B6B4F.svg?style=flat-square)](#included-skills)

These skills follow the standard `SKILL.md` format and work across Antigravity, Claude Code, Cursor, OpenClaw, and Codex.

## Included skills

| Skill | Path | What it covers |
|---|---|---|
| `calmgate` | [skills/calmgate/SKILL.md](./skills/calmgate/SKILL.md) | General overview of CalmGate, compliance and team-gate concepts, and routing to the right specialized skill |
| `calmgate-setup` | [skills/calmgate-setup/SKILL.md](./skills/calmgate-setup/SKILL.md) | Docker deployment, multi-project queue creation, and connecting n8n, OpenClaw, Hermes, Claude/MCP, ChatGPT Actions, or local scripts |
| `calmgate-customize` | [skills/calmgate-customize/SKILL.md](./skills/calmgate-customize/SKILL.md) | Editing `policy.yaml`, adding custom actions and thresholds, toggling Shadow Mode, and extending UI presenters |
| `calmgate-audit` | [skills/calmgate-audit/SKILL.md](./skills/calmgate-audit/SKILL.md) | Verifying the Ed25519 hash-chain audit ledger, checking anti-TOCTOU tokens, exporting CSV/JSON evidence, and onboarding read-only auditors |
| `calmgate-access` | [skills/calmgate-access/SKILL.md](./skills/calmgate-access/SKILL.md) | Managing team roles, project-scoped queues, EUR approval limits, and scaling from simple local RBAC to Keycloak/OIDC |

## Install

Clone this repository into your global skills directory (or symlink individual folders under `skills/`):

```bash
git clone https://github.com/DennisRauscher/calmgate-skills.git
```

Copy any skill folder you want into your agent's skills directory (for example `~/.agents/skills/`):

```bash
cp -r calmgate-skills/skills/* ~/.agents/skills/
```

## Related repository

- Core application, Docker stack, and n8n workflows: [DennisRauscher/calmgate](https://github.com/DennisRauscher/calmgate)

## License

Licensed under the [Apache License 2.0](./LICENSE).
