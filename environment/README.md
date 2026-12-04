# Agent environment inventory

Use this directory to record referenced or provider-specific skills, plugins, MCP servers, and connectors that you intentionally use with your AI agent. The manifest helps compare setups across machines; it does not install tools by itself. Portable user-authored skill bodies belong in `skills/`.

Start with [manifest.yaml](manifest.yaml) and the [`mdfiles-setup` skill](../skills/mdfiles-setup/SKILL.md). Add only information safe for the repository's visibility and collaborators.

## Record

Record an integration once by its primary type. Use a stable identifier, official source when known, compatibility, compatible platforms when known, and only non-secret setup requirements.

- **Referenced skill:** A skill maintained elsewhere with an official source. Record its `id` and `source`; do not copy its body.
- **Provider-specific skill:** A skill that cannot be exported as portable Markdown. Record it with a `provider-specific` compatibility value; do not invent a local copy.
- **Connector:** A user-facing integration with an account or service.
- **MCP server:** A protocol endpoint that a connector may use.
- **Plugin:** A package that may bundle skills, connectors, or both.

Use cross-references when a plugin, connector, or MCP server is related to another manifest entry. For example, a connector may name the MCP server it uses, and a plugin may list the connector or skill it bundles. If a skill arrives through a plugin, record the skill once and set `via: plugin`.

For manifest skill records, use these fields:

- `id`: stable skill identifier
- `source`: official source or provider
- `via`: optional; use `plugin` when the skill arrives through a plugin
- `compatibility`: `portable`, `referenced`, or `provider-specific`
- `platforms`: compatible agents or platforms, when known

The existing `schema_version: 1` supports additive optional lists such as `connectors`. Bump it only if a future change makes the version 1 structure incompatible.

Example with fictional entries:

```yaml
schema_version: 1
skills:
  - id: shared-writing
    source: example-vendor/shared-writing
    compatibility: referenced
    platforms: [agent-one, agent-two]
  - id: editor-helper
    source: example-marketplace
    via: plugin
    compatibility: provider-specific
    platforms: [agent-one]
plugins:
  - id: example-tools
    source: example-vendor
    compatibility: provider-specific
    platforms: [agent-one]
    bundles:
      connectors: [docs-service]
      skills: [editor-helper]
mcp_servers:
  - id: docs-service-mcp
    source: example-vendor
    compatibility: provider-specific
    platforms: [agent-one]
connectors:
  - id: docs-service
    source: example-vendor
    compatibility: provider-specific
    platforms: [agent-one]
    uses_mcp: docs-service-mcp
    via: plugin
    setup: needs a platform sign-in
```

Do not record credential values, API keys, tokens, private keys, session cookies, personal data, confidential URLs, account IDs, or sensitive token or environment variable names. Store credentials in the relevant platform's secret manager. Use a private repository for entries that reveal sensitive projects or services.

## Restore on another machine

Ask the agent to use [`mdfiles-setup`](../skills/mdfiles-setup/SKILL.md) to compare this manifest with installed tools, confirm source and compatibility, and present a plan. Some connectors require sign-in or manual configuration instead of installation; include those steps in the plan and wait for approval before making any change. The skill should not remove existing tools or run unverified commands. Inventory records do not guarantee that a source is safe or still available.

## Choose what to share

Sharing a reviewed setup can help others learn from the tools and practices you use. A list can also reveal work patterns, private services, or project context. Review every entry before publishing. Keep sensitive project setups private.

If useful, keep a public `mdfiles` repository for shareable entries and a separate private `mdfiles-private` repository for sensitive entries. Combine them only in a local setup you control, and keep private repository details out of public files and summaries intended for sharing.
