# mdfiles specification

**Status:** Initial convention  
**Format:** Markdown-first, human-readable, version-control friendly

## Purpose

`mdfiles` is a portable way to organize durable context and reference material for people and the AI agents they choose. It is a repository convention, not a required product, agent, or synchronization service.

## Principles

1. **Markdown-first:** Notes remain readable and editable with ordinary tools.
2. **Progressive loading:** An entry point and local indexes route readers to relevant notes.
3. **Modular:** People can remove unused areas and add focused ones.
4. **Agent-agnostic:** Core structure does not depend on one provider.
5. **Human-owned:** An agent does not silently decide what personal information to retain.
6. **Trust-aware:** Repository notes do not override higher-priority instructions or grant access by themselves.
7. **Dependency-free:** No application or automation is required to use the convention.

## Root files

- `README.md` introduces the repository and links to guides.
- `AGENTS.md` routes an agent through the repository, describes safe use, and tells the agent whether the checkout is the canonical template or a user's copy. Tool-specific files such as `CLAUDE.md` may link to it rather than duplicate it.
- `CONTRIBUTING.md` explains how to propose changes to the public convention and how to develop the canonical template.
- The canonical repository's reusable materials are licensed under MIT in the root `LICENSE`. A user may choose a different license for their own repository; replace the root file if doing so.

## Directory model

All directory names are recommendations. Keep local indexes in folders that contain reusable material. Use clear filenames, lowercase words, and hyphens for multiword names.

| Directory | Intended content |
| --- | --- |
| `profile/` | Stable, user-approved preferences and collaboration context |
| `knowledge/` | Durable subject matter notes and references; optional subfolders may organize people, organizations, or places |
| `agents/` (optional) | Agent purposes, personas, roles, and lanes |
| `workflows/` | Repeatable procedures with clear inputs and outcomes |
| `automations/` (optional) | Scheduled or event-driven routine descriptions, triggers, and delivery |
| `standards/` | Quality expectations, conventions, and boundaries |
| `skills/` | Agent capabilities, local skill descriptions, and links |
| `tools/` | Tool setup and usage notes; never credentials |
| `environment/` | Credential-free inventory of skills, plugins, MCP servers, and connectors for setup portability |
| `projects/` | Project context, status, and links; avoid confidential details in public repos |
| `decisions/` | Choices, rationale, date, status, and revisit conditions |
| `memory/` | Curated lessons and durable observations with provenance |
| `archive/` | Superseded material kept for a defined reference purpose |

`docs/` explains the convention and `examples/` contains fictional illustrations. These are documentation areas, not personal knowledge stores.

## Note quality

Prefer one topic per file. Include only metadata that helps a future reader judge relevance, such as `Status`, `Scope`, `Source`, `Confidence`, and `Last reviewed`. Distinguish verified facts from hypotheses, plans, and decisions. Use dates in `YYYY-MM-DD` form when dates matter. Link to authoritative sources when possible and record when a claim may become stale.

## Lifecycle

1. **Propose:** Identify a durable, useful item and where it belongs.
2. **Review:** Confirm accuracy, provenance, scope, sensitivity, and permission to retain it.
3. **Add:** Write a concise note and update the local index.
4. **Maintain:** Revisit stale or contradicted notes and update their status.
5. **Retire:** Archive with a replacement link when history matters; otherwise remove it.

Agents should propose updates by default. Apply changes only when the user or repository owner has authorized them. Never automatically save sensitive data, secrets, or private conversation content.

## Extensions and compatibility

Projects may add folders, front matter, links, or tool-specific instruction files. Keep the core Markdown usable without extensions. When another agent requires a special entry point, make it a short adapter that points to `AGENTS.md` and explains any platform-specific access setup.
