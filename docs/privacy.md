# Privacy and sensitive information

An `mdfiles` repository may accumulate personal context over time. Decide who should access it before adding content and recheck that decision as the repository grows.

## Avoid storing

- Passwords, API keys, access tokens, private keys, recovery codes, or session cookies.
- Payment details, government identifiers, authentication answers, or similarly sensitive records.
- Confidential customer, employer, client, or third-party information without explicit permission and an approved storage location.
- Private conversations or personal details that are not necessary for the repository's purpose.

Use a dedicated secret manager for credentials. A private GitHub repository still has collaborators, account, device, backup, and service-access risks; private does not mean risk-free.

## Before committing

1. Review the exact diff and file names.
2. Check repository visibility, collaborators, organization policies, and any connected agents.
3. Remove information that is unnecessary, identifying, confidential, or outside the repository owner's permission.
4. Remember that deleting a file from the latest version does not erase it from Git history or existing clones.

If sensitive data is committed, revoke or rotate exposed credentials immediately and follow the hosting provider's guidance for removing sensitive history. Do not rely on a later deletion alone.

## In public contributions

Use fictional names, sample domains, and invented values. Do not include personal examples merely because they appeared in the author's own setup. When in doubt, omit the detail or ask its owner for permission.
