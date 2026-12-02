# Releasing template versions

Releases run automatically when changes reach `main`. The workflow uses [WG Tech Labs Release Build Flow](https://github.com/wgtechlabs/release-build-flow-action) to read Clean Commit messages, update `CHANGELOG.md`, create a version tag, and publish a GitHub Release.

## Versioning

- **Major:** Breaking changes to the recommended structure or specification.
- **Minor:** New capabilities or optional structure, usually committed as `📦 new:`, `feat:`, or `add:`.
- **Patch:** Fixes, security updates, maintenance, removals, and documentation changes. This template treats `📖 docs:` as a patch because its Markdown content is the product.
- **No release:** Style, test, CI, build, and release-only commits are excluded.

The first version starts at `v0.1.0`. Later versions are calculated from commits since the previous release tag. Add `!` or a recognized breaking-change marker for a major version.

## Changelog and version files

The action creates or updates the root `CHANGELOG.md` and commits that changelog change to `main`. Version tags are the source of truth; the workflow sets `sync-version-files: false`, so it does not update `package.json` or other manifest files. The template has no compiled binary build step.

The workflow requires GitHub Actions to have `contents: write`. It checks out full history so the action can inspect commits since the previous tag.