# Getting started

## Create your copy

1. Open the official `wgtechlabs/mdfiles` repository and choose **Use this template**.
2. Create a repository named `mdfiles` under the account or organization you control.
3. Choose visibility deliberately. Share a reviewed setup publicly if you want others to learn from it; keep sensitive project setups private.
4. If you want both public sharing and private context, use two repositories: a public `mdfiles` for shareable setup and a separate private `mdfiles-private` for sensitive entries. Do not link the private repo from the public one.
5. Clone or open your new repository and read its `README.md` and `AGENTS.md`.

If the template button is unavailable, download the source or create an empty repository and copy the files. Do not fork a private or personal knowledge base as a way to adopt the convention.

## Make it yours

1. Replace the placeholders in `profile/` only with details you want this repository to retain.
2. Remove sections and directories you do not need. Add directories later when a clear use appears.
3. Rename example files to describe their topic and update the relevant index.
4. Review visibility, collaborators, backups, and access before adding non-public context.
6. Connect one agent using [Agent integration](agent-integration.md), install the `mdfiles` skill, and confirm it can read only what you intended.
7. On another machine, use [`mdfiles-setup`](../skills/mdfiles-setup/SKILL.md) to compare your inventory with installed tools and prepare a reviewed restore plan.
8. If you already have useful saved context in another AI agent, use the bundled [`mdfiles-import` skill](../skills/mdfiles-import/SKILL.md) to migrate only the accessible, approved material.

## A small first setup

An individual can begin with just `AGENTS.md`, `README.md`, and a few notes. The full starter structure is optional; keep the parts that help you.

## Everyday use

- **Capture:** Note a durable fact, preference, workflow, or decision only when it is useful beyond the current task.
- **Review:** Check the source, scope, date, and sensitivity before adding it.
- **Update:** Edit the existing canonical note and its index rather than creating near-duplicates.
- **Retire:** Mark obsolete content, link its replacement, and archive or remove it based on retention needs.
- **Share:** Review the diff and repository access before every commit or pull request.

## Create a private personal repository

To create a personal `mdfiles` repository, use GitHub's **Use this template** flow, select your personal account, name the repository `mdfiles`, and choose **Private** before creation. This template does not create or populate that personal repository for you. Review the copied generic files first, then add your own content deliberately.
