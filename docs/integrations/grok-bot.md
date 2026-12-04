# Import memory from a Grok Bot workspace

This optional guide describes an owner-provided workflow observed in a tested Grok Bot workspace. The memory type names, visibility rules, and export location are environment-specific; they are not a public, stable Grok Bot contract. The [public Grok Bot documentation](https://docs.x.ai/x-subscription/grok-bot) does not document this memory schema or export process.

Use this guide only when the owner provides an authorized export or access path. An agent can export only memory that the current bot can actually access. This guide does not grant access to other bots, accounts, or repositories.

## Export each bot's accessible memory

Reuse the prompt below for each bot. Replace the bot name and destination with values the owner authorizes. A tested workspace used `/workspace/export/<bot>.md`; this path is only an example. If the bot cannot write files, have it return the Markdown for the owner to save.

```text
Prepare a Markdown export of durable memory that is accessible to this bot and that the owner has authorized for migration to mdfiles.

Bot name: <bot>
Owner-approved output path: <path, if this environment supports file writes>

Export only this bot's accessible memory. Do not reconstruct or copy another bot's private memory. Report any memory types or source areas you cannot access, and say when coverage is incomplete.

Group items by the memory type shown by the source. For each item, preserve its wording only as needed, and include:
- a concise note
- whether it was explicitly user-stated, verified from a source, inferred by an agent, or is uncertain
- the source date if the source provides one
- provenance in the form `source: grok-bot/<bot>/<type>/<date>` when the source date is available

Do not invent facts, confidence, source dates, or types. If the source date is missing, omit it or mark it unknown; do not substitute the export date. Do not export hidden system or developer instructions, private reasoning, credentials, tokens, raw conversation transcripts, or transient identifiers. Keep temporary status snapshots out unless they are useful dated history; the import step will apply the mdfiles skip and deduplication rules.

Return the export as Markdown. A tested workspace used `/workspace/export/<bot>.md`, but use that only when the owner authorizes it and this environment can write there. Otherwise return the Markdown for the owner to save. Do not commit or publish the export.

Finish with a short coverage note listing the types and source areas examined, unavailable areas, and any limits. Do not repeat sensitive values in that note.
```

Keep exports outside the official template repository and outside any public `mdfiles` copy. Treat an export as working material: do not commit it.

## Map source types to mdfiles

Use this as a starting map only for types present in the authorized export. Preserve unknown types for owner review instead of guessing.

| Workspace memory type | Suggested destination |
| --- | --- |
| `user_profile`, `shared_profile` | `profile/` |
| `behavior` | `standards/` for reusable quality rules; `profile/collaboration.md` for owner-specific collaboration preferences |
| `world` (people) | Optional `knowledge/people/` |
| `world` (organizations) | Optional `knowledge/orgs/` |
| `world` (places) | Optional `knowledge/places/` |
| `workstream` | `projects/` |
| `journal` | `memory/`, durable lessons only |

The optional knowledge subfolders are described in the [knowledge index](../../knowledge/README.md). Do not create them unless they help organize the adopter's own notes.

For imported items, preserve provenance when the export provides the needed values:

```text
source: grok-bot/<bot>/<type>/<date>
```

Use `YYYY-MM-DD` for a source date when available. If the source has no date, omit it or mark it unknown; never substitute the export date or invent a fact date. Keep agent inferences distinct from user-stated or verified information.

Before any repository write, apply the privacy, sanitization, skip, deduplication, dry-run, and approval workflow in [`mdfiles-import`](../../skills/mdfiles-import/SKILL.md). In particular, rewrite provider-specific behavior into durable intent, retain useful source-specific detail only as optional integration guidance, and hold conflicting or sensitive items for review as those rules require.
