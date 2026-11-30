# Releasing template versions

The template is versioned with Git tags in `vMAJOR.MINOR.PATCH` form. Git tags are the version source of truth; the repository has no separate `VERSION` file.

## Publish a release

1. Merge the reviewed change into `main`.
2. Open **Actions → Release template → Run workflow** and select the `main` branch.
3. Enter a new stable version such as `v1.0.0`.
4. Review the run and the generated release notes.

The workflow validates the version, rejects an existing tag, creates the tag at the current `main` commit, and publishes a GitHub Release with generated notes. GitHub provides ZIP and tar.gz source archives for the tag. Because this is a Markdown template, there is no compiled binary build step.

The workflow needs the repository's Actions token to have `contents: write`. Organization settings or tag rulesets may still restrict release creation.

## Choose a version

- **Major**: incompatible changes to the recommended structure or specification.
- **Minor**: backward-compatible additions such as a new guide, skill, or optional directory.
- **Patch**: corrections and clarifications that do not change the convention.

Only run a release for a reviewed state on `main`. Do not reuse a published version tag.