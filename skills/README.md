# Skills index

This folder contains reusable skills bundled with the `mdfiles` template and user-authored portable skills added by an adopter. Copy or link a skill into the skill directory supported by your agent, or ask the agent to read it directly. The install location and automatic discovery behavior vary by platform; see [Agent integration](../docs/agent-integration.md).

## Bundled template skills

- [`mdfiles`](mdfiles/SKILL.md) — use and manage the repository during everyday work.
- [`mdfiles-import`](mdfiles-import/SKILL.md) — import accessible learnings, knowledge, and saved memories from an existing AI agent.
- [`mdfiles-setup`](mdfiles-setup/SKILL.md) — inventory and restore skills, plugins, MCP servers, and connectors on another machine.

## Add user-authored skills

Store portable skills that the owner maintains in this folder and add an index entry. Keep files Markdown-first and free of secrets.

## Reference external skills

Record skills with an official external home and skills that are specific to a provider or plugin in [`environment/manifest.yaml`](../environment/manifest.yaml). This manifest is the source of truth for those entries; link to them here if useful, but do not copy their bodies into this repository.

A bundled skill provides instructions; it does not install itself, grant repository access, or authorize writes. Never include secret values in skill files.
