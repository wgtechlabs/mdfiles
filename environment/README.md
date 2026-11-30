# Agent environment inventory

Use this directory to record skills, plugins, and MCP servers that you intentionally use with your AI agent. The manifest helps compare setups across machines; it does not install tools by itself.

Start with [manifest.yaml](manifest.yaml) and the [`mdfiles-setup` skill](../skills/mdfiles-setup/SKILL.md). Add only information safe for the repository's visibility and collaborators.

## Record

For each entry, prefer a stable name or identifier, official source or marketplace, version when relevant, user-wide or project scope, compatible agent, and non-secret configuration requirements such as environment variable names.

Do not record credential values, API keys, tokens, private keys, session cookies, personal data, or confidential URLs. Store credentials in the relevant platform's secret manager. Use a private repository for entries that reveal sensitive projects or services.

## Restore on another machine

Ask the agent to use [`mdfiles-setup`](../skills/mdfiles-setup/SKILL.md) to compare this manifest with installed tools, confirm source and compatibility, and present an install plan. Review the plan before approving installation. The skill should not remove existing tools or run unverified commands. Inventory records do not guarantee that a source is safe or still available.

## Choose what to share

Sharing a reviewed setup can help others learn from the tools and practices you use. A list can also reveal work patterns, private services, or project context. Review every entry before publishing. Keep sensitive project setups private.

If useful, keep a public `mdfiles` repository for shareable entries and a separate private `mdfiles-private` repository for sensitive entries. Combine them only in a local setup you control, and keep private repository details out of public files and summaries intended for sharing.
