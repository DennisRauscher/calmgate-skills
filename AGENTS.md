# CalmGate Skills Maintenance Rules

This repository maintains the official Agent Skills (`SKILL.md`) for [CalmGate](https://github.com/DennisRauscher/calmgate).

## Mandatory sync with core repo

1. Whenever a skill is updated, verify that every endpoint, environment variable, CLI command, and `policy.yaml` field matches the current implementation in `../calmgate`.
2. Whenever `../calmgate` adds or modifies features, update the affected skill(s) here AND ensure `../calmgate/README.md` and `../calmgate/docs/integrations/*.md` are updated in the same work session.
3. Keep `README.md` in this repository aligned with the list of skills in `skills/`.
4. Bump `metadata.version` in any modified `SKILL.md` frontmatter.
