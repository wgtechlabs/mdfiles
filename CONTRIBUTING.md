# Contributing

Thanks for helping improve `mdfiles`. Contributions should keep the convention useful across people, teams, tools, and agents.

The branch, commit, review, and release rules below are for development of the canonical template, `wgtechlabs/mdfiles`. A private fork or a repository created from the template is a context database. Do not use those rules for context updates in a copy. [AGENTS.md](AGENTS.md) explains how to tell the two apart.

## Before you contribute

- Open an issue for substantial proposals so the scope can be discussed.
- Keep examples fictional and generic. Do not submit personal data, credentials, customer data, or private workplace details.
- Add a note to the specification when a contribution changes the convention; keep optional ideas clearly optional.

## Branches and pull requests

- Treat `main` as the stable release branch and `dev` as the integration branch.
- Create short-lived branches from the latest `dev`, using lowercase names and prefixes such as `feature/`, `fix/`, `docs/`, `chore/`, `test/`, or `refactor/`.
- Do not commit or push directly to `main` or `dev`. Open a pull request from each working branch into `dev`; use a squash merge for feature pull requests.
- Promote `dev` to `main` through a pull request titled `🚀 release: promote dev to main`, merged with a regular merge commit.
- Before opening or updating a promotion pull request, reconcile release-generated changes on `main` (including `CHANGELOG.md`) back into `dev`. Do not force-push shared branches.

## Pull requests

- Explain the problem and the intended change.
- Keep changes focused and use plain Markdown unless a dependency is clearly needed.
- Verify that examples are internally consistent and do not imply an agent can access a repository without a configured permission path.
- Do not include unrelated generated files or personal configuration.

## Clean Commit

Use this format for commits and non-promotion pull request titles:

```text
<emoji> <type>: <lowercase description>
<emoji> <type> (<scope>): <lowercase description>
<emoji> <type>!: <lowercase description>
<emoji> <type>! (<scope>): <lowercase description>
```

Use the matching emoji and lowercase type: `📦 new`, `🔧 update`, `🗑️ remove`, `🔒 security`, `⚙️ setup`, `☕ chore`, `🧪 test`, `📖 docs`, or `🚀 release`. Write in present tense, omit a final period, and keep messages under 72 characters when practical.

## Review, labels, and validation

- Keep pull requests focused. Explain the reason and outcome, inspect the complete diff, and run the relevant checks before handoff.
- For Markdown changes, check relative links, directory indexes, and consistency with the specification. For workflow changes, validate the YAML and referenced action inputs when practical.
- Wait for configured review bots and required checks to finish. Address relevant feedback on its existing thread; do not self-approve or bypass required reviews.
- Apply relevant labels that already exist in the repository. Do not invent labels or silently change the repository's label set.
- Merge or publish only when the user or maintainer has authorized that action.

## Releases and repository enforcement

- Read [the release guide](docs/releasing.md) before changing release configuration. Pushing to `main` runs the template release workflow; do not create a duplicate manual release.
- These rules are guidance, not server-side enforcement. Maintainers should protect `main` and `dev` with GitHub rules that require pull requests and prevent force pushes. If those rules are unavailable or missing, report that limitation and still follow the no-direct-push rule.

## Project principles

- Markdown-first and usable without a required application.
- Modular, with progressive context loading.
- Agent-agnostic, with platform details kept in integration guides.
- Privacy-conscious and explicit about trust boundaries.
- Simple enough for an individual to adapt and a team to review.

The canonical project is licensed under the MIT License (see [LICENSE](LICENSE)). Before submitting third-party material, confirm its terms are compatible with MIT and identify its source.
