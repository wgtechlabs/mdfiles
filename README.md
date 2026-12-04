# mdfiles

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://ghrb.waren.build/render/banner?header=%21%5Bicon+src%3D%22https%3A%2F%2Fraw.githubusercontent.com%2Fwgtechlabs%2Fmdfiles%2Fead73019f3d0a60d75772c2365e06bcf18bb9ba9%2F.github%2Fassets%2Fmdfiles%2Ficon-light.png%22+w%3D%22100%25%22%5D+mdfiles&amp;subheader=Dotfiles+for+the+AI+era.&amp;bg=F3F4F6&amp;color=16181B&amp;subheadercolor=5C626B&amp;headerfont=IBM+Plex+Mono&amp;subheaderfont=Inter&amp;stats=false&amp;support=false" />
  <img alt="mdfiles folder icon and wordmark — Dotfiles for the AI era." src="https://ghrb.waren.build/render/banner?header=%21%5Bicon+src%3D%22https%3A%2F%2Fraw.githubusercontent.com%2Fwgtechlabs%2Fmdfiles%2Fead73019f3d0a60d75772c2365e06bcf18bb9ba9%2F.github%2Fassets%2Fmdfiles%2Ficon-dark.png%22+w%3D%22100%25%22%5D+mdfiles&amp;subheader=Dotfiles+for+the+AI+era.&amp;bg=16181B&amp;color=FFFFFF&amp;subheadercolor=F3F4F6&amp;headerfont=IBM+Plex+Mono&amp;subheaderfont=Inter&amp;stats=false&amp;support=false" />
</picture><!-- Created with GitHub Repo Banner: https://ghrb.waren.build -->

`mdfiles` is a Markdown-first convention and starter repository for keeping durable context useful across projects and AI agents. It provides a modular place for preferences, knowledge, workflows, decisions, and curated memory without requiring a specific app or AI provider.

[Getting started](docs/getting-started.md) · [Specification](docs/specification.md) · [Agent integration](docs/agent-integration.md)

## ✨ Features

- **Modular knowledge base:** Keep profile, knowledge, workflows, standards, projects, decisions, and memory in focused folders; optionally add agent and automation indexes.
- **Progressive context loading:** Use `AGENTS.md` to route an agent to only the notes relevant to a task.
- **Agent skills:** Use the bundled [mdfiles skill](skills/mdfiles/SKILL.md) for everyday maintenance and [mdfiles-import skill](skills/mdfiles-import/SKILL.md) to bring accessible learnings and saved memory from an existing AI agent into the repository.
- **Portable agent setup:** Track skills, plugins, MCP servers, and connectors, then compare that inventory with a new machine.
- **Human-reviewed updates:** Preserve sources and uncertainty, avoid duplicates, update indexes, and keep sensitive information out of public examples.
- **Markdown-first:** Read and edit the repository with ordinary tools; no runtime or vendor lock-in is required.

## 🚀 Getting Started

The official repository is being prepared. The GitHub **Use this template** flow will be available after the repository is public and its template setting is enabled.

When it is available:

1. Choose **Use this template** on `wgtechlabs/mdfiles` and create a repository under an account you control.
2. Choose visibility deliberately: share a reviewed setup publicly if you want others to learn from it; keep sensitive project setups private.
3. If you want both, keep a public `mdfiles` repo for shareable setup and a separate private `mdfiles-private` repo for sensitive entries. Do not link the private repo from the public one.
4. Open your copy, read `AGENTS.md`, and remove or adapt the generic examples.
5. Give your agent an authorized way to read the repository, then install or expose the bundled skills using that agent's supported method.
6. To bring over existing agent memory, provide access to its supported export or selected saved context and use `mdfiles-import`.
7. On another machine, use `mdfiles-setup` to compare the inventory with installed tools and prepare a reviewed restore plan.

An agent can import only memory that its platform exposes or that you provide. The repository does not connect to AI accounts automatically.

> **Privacy notice:** A list of skills, plugins, MCP servers, and connectors can reveal tools, work patterns, or private services. Review it before sharing. Keep sensitive setups in a private repository, and never store credentials in `mdfiles`.

## 📖 Usage

Ask an agent to load only the context needed for a task. For setup reconciliation, ask it to read `environment/manifest.yaml`, compare it with the current machine, and show an install plan before making changes:

```text
Read AGENTS.md, then follow its routing to the notes relevant to this task.
If I ask to import knowledge from an existing AI agent, use mdfiles-import to
curate the accessible memories, preserve their sources, avoid duplicates, and
update the relevant indexes. Ask about sensitive or materially uncertain items.
```

For example, a stable preference belongs in `profile/`, reusable subject knowledge in `knowledge/`, and an established lesson in `memory/`. The indexes explain what each area contains; the skills guide the agent through the work.

## 📚 Documentation

- [Getting started](docs/getting-started.md) — adopt and personalize the template.
- [Specification](docs/specification.md) — directory roles and the knowledge lifecycle.
- [Agent integration](docs/agent-integration.md) — connect agents and expose the bundled skills.
- [Environment inventory](environment/README.md) — track skills, plugins, MCP servers, and connectors without credentials.
- [Releasing](docs/releasing.md) — create versioned template releases.
- [Integration guides](docs/integrations/README.md) — notes for Codex, ChatGPT, Claude, Cursor, and Grok Bot.
- [Privacy guidance](docs/privacy.md) — handle personal and sensitive information.
- [Examples](examples/README.md) — fictional note and workflow examples.

## 🤝 Contributing

Open an issue for substantial proposals, then send a focused pull request. Keep examples generic, update indexes and links, and follow the project's [contribution guidance](CONTRIBUTING.md).

## 🐛 Issues & Support

The repository is currently private, so only collaborators can use the [GitHub issue tracker](https://github.com/wgtechlabs/mdfiles/issues). Do not post private knowledge, credentials, or confidential project details in an issue.

## 📄 License

No license has been specified yet. Check with the maintainers before reusing or redistributing this project.

## 👥 Authors & Contributors

Maintained by [WG Technology Labs](https://github.com/wgtechlabs). See the [contributors](https://github.com/wgtechlabs/mdfiles/graphs/contributors).
