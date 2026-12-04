# Privacy and sensitive information

An `mdfiles` repository may accumulate personal context over time. Decide who should access it before adding content and recheck that decision as the repository grows.

## Avoid storing

- Passwords, API keys, access tokens, private keys, recovery codes, or session cookies.
- Payment card details, government identifiers, authentication answers, or similarly sensitive records.
- Confidential customer, employer, client, or third-party information without explicit permission and an approved storage location.
- Private conversations or personal details that are not necessary for the repository's purpose.

Use a dedicated secret manager for credentials. A private GitHub repository still has collaborators, account, device, backup, and service-access risks; private does not mean risk-free.

## Choose a public or private destination

Keep finance records, health information, precise location details such as a home address, family or relationship details, and other information that could identify or harm someone in an approved private destination. Public `mdfiles` copies may contain reviewed engineering standards, public workflows, and open-source project context the owner is authorized to share.

When sensitivity is unclear, do not put the item in a public repository. Use an approved private destination and ask the owner. If no approved private destination is accessible, hold the item out of the public diff and ask instead. Never claim that an item was moved when it was only held back. Public files must not identify or link to a private repository.

## Before committing

1. Review the exact diff and file names.
2. Check repository visibility, collaborators, organization policies, and any connected agents.
3. Review commit author and committer metadata as well as file contents. If you do not want your email exposed, configure your hosting account's privacy-protecting commit address before creating commits; existing commits retain their recorded addresses.
4. Remove information that is unnecessary, identifying, confidential, or outside the repository owner's permission.
5. Remember that deleting a file from the latest version does not erase it from Git history or existing clones.

If sensitive data is committed, revoke or rotate exposed credentials immediately and follow the hosting provider's guidance for removing sensitive history. Do not rely on a later deletion alone.

## Sharing your agent setup

Sharing a reviewed setup can help others learn from your skills, plugins, MCP servers, and workflows. The inventory can also reveal work patterns, private services, or project context. Check every entry and source before making a repository public. Keep setups for sensitive projects private.

If you want both openness and privacy, keep a public `mdfiles` repository for shareable entries and a separate private `mdfiles-private` repository for sensitive entries. Combine them only in a local setup you control; do not link private inventory from public files. Repository privacy does not replace a secret manager, and credentials must never be stored in either repository.

## In public contributions

Use fictional names, sample domains, and invented values. Do not include personal examples merely because they appeared in the author's own setup. When in doubt, omit the detail or ask its owner for permission.
