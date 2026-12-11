---
name: gh-release
description: Create and publish a GitHub release with a conventional-changelog-formatted changelog. Use when the user asks to cut a release, publish a version, create a GitHub release, or bump and push a new tag with release notes.
---

# GitHub Release

Use this skill to cut a GitHub release end-to-end: push, fetch the latest release, gather commits, format a conventional-changelog-style changelog, present the changelog to the user with a version recommendation, create the release via GitHub CLI, and verify it.

## Prerequisites

- `git` must be configured with a remote named `origin`.
- `gh` (GitHub CLI) must be authenticated and scoped for `repo`.
- The repository must use Conventional Commits (the format described by the `conventional-commit-message` skill).
- The repository must already have at least one GitHub release/tag for the "latest release" step.

## Slash Command

When the user invokes this skill, run the full sequence below without asking for confirmation at each step. Do not ask for the version tag until after the changelog is formatted and presented to the user.

## Release Workflow

### 1. Push current branch

```bash
git push origin HEAD
```

If the push fails (e.g. non-fast-forward), inform the user and stop. Do not proceed with a failed push.

### 2. Fetch the current latest release tag

```bash
LATEST_TAG=$(gh release list --limit 1 --json tagName --jq '.[0].tagName')
```

If no releases exist yet, note that this will be the first release and proceed.

### 3. Ensure the latest release tag exists locally

```bash
git fetch origin tag "$LATEST_TAG" --depth=1
```

If `LATEST_TAG` is empty (no prior releases), skip this step.

If the fetch fails, inform the user and stop.

### 4. Gather commits since the latest release

Get all commit subjects between the latest release tag and HEAD in multiline format:

```bash
COMMITS=$(git log "${LATEST_TAG}..HEAD" --pretty=format:"%s" --no-merges)
```

If `LATEST_TAG` is empty (no prior releases), use:

```bash
COMMITS=$(git log --pretty=format:"%s" --no-merges)
```

If `COMMITS` is empty, inform the user that there are no new commits since the last release and ask whether to proceed anyway or abort.

### 5. Format the changelog using conventional-changelog conventions

Parse each commit line and group entries by conventional commit type. Use the type selection rules from the `conventional-commit-message` skill:

**Visible types (included in changelog):**
- `feat` — heading: `Features`
- `fix` — heading: `Bug Fixes`
- `perf` — heading: `Performance Improvements`
- `revert` — heading: `Reverts`

**Hidden types (excluded from changelog):**
- `docs`, `style`, `chore`, `refactor`, `test`, `build`, `ci`

For each visible commit, parse the subject line:

```
<type>[optional scope][optional !]: <description>
```

- Extract `type`, optional `scope`, optional breaking marker `!`, and `description`.
- If the commit has a `BREAKING CHANGE` or `BREAKING-CHANGE` footer in the full commit message, mark it as breaking.
- Strip the type prefix (and optional scope and `!`) from the description for the changelog bullet.
- Use the description as the bullet text. Preserve backticks around code identifiers.
- If a scope is present, format the bullet as: `` `- scope: description` `` or `` `- \`scope\`: description` ``.
- If no scope, format as: `` `- description` ``.
- For breaking changes, append `**BREAKING CHANGE**` after the bullet text, or prefix the entire entry with a `⚠ ` indicator.

Build the changelog in this structure:

```markdown
## [New Version Tag]

### Features

- description1
- scope: description2

### Bug Fixes

- description3
- scope: description4

### Performance Improvements

- description5

### Reverts

- revert description
```

Order the sections in this fixed order: Features, Bug Fixes, Performance Improvements, Reverts. Omit sections with no entries.

If no visible-type commits exist, set the changelog to:

```markdown
## [New Version Tag]

No user-facing changes since the last release.
```

### 6. Present the changelog and recommend a version

Inform the user of:

- The current latest release tag (e.g. `v1.4.2`), or note that this is the first release if none exists.
- The formatted changelog.

Recommend a new version number based on the changelog content, using SemVer conventions:

- If any commit has a breaking change (`!` or `BREAKING CHANGE` footer): recommend a **major** bump (e.g. if latest is `v1.4.2`, recommend `v2.0.0`).
- If any visible-type commit is `feat` and no breaking changes: recommend a **minor** bump (e.g. `v1.5.0`).
- If only `fix` or `perf` commits (no `feat`): recommend a **patch** bump (e.g. `v1.4.3`).
- If no prior releases exist: recommend `v1.0.0`.

Present the recommendation clearly, e.g.:

```
Current latest release: v1.4.2

### Features

- support scoped package links
- add `rest` function to read remaining arguments

### Bug Fixes

- handle empty commit body refs #123

Recommended next version: v1.5.0 (minor bump — contains features)

Please confirm the release version, or provide your own:
```

Ask the user to confirm the recommended version or provide their own. The user always has the final decision. Validate the chosen tag looks like a SemVer tag (optionally prefixed with `v`).

### 7. Create the GitHub release

Create the release using the formatted changelog as the release notes. **MUST NOT** use `--generate-notes` — the changelog is already formatted.

```bash
gh release create "$NEW_TAG" --title "$NEW_TAG" --notes "$(cat <<'RELEASE_NOTES'
<formatted changelog here>
RELEASE_NOTES
)"
```

Important: Do not pass `--generate-notes` under any circumstances. The formatted changelog from step 5 is the release description.

If the repository has no prior releases and this is the first release, the tag will be created from HEAD.

### 8. Verify the release was created

```bash
gh release view "$NEW_TAG" --json tagName,description,isDraft,isPrerelease
```

Verify:
- The tag matches `$NEW_TAG`.
- The `description` is non-empty and contains the formatted changelog content (not auto-generated notes).
- The release is not a draft unless the user requested a draft release.

Report success to the user with the release URL (obtainable via `gh release view "$NEW_TAG" --json url --jq '.url'`).

If verification fails, inform the user of the discrepancy and provide the raw `gh release view` output.

## Error Handling

- If `git push` fails: stop immediately, report the error.
- If `gh release list` returns no results on a repo that should have prior releases: warn the user and proceed with an empty compare range.
- If `git fetch` for the tag fails: stop, report the error.
- If `git log` returns no commits: warn the user, show the changelog ("No user-facing changes"), and ask whether to proceed.
- If `gh release create` fails (e.g., tag already exists): report the error and the raw output. Suggest using `gh release delete "$NEW_TAG" --yes` first if appropriate.
- If `gh release view` verification fails: report the full JSON output for debugging.

## Notes

- This skill assumes the repository uses Conventional Commits. If commit messages do not follow the format, the changelog will still be generated but entries may be less structured.
- Always use the formatted changelog as the release notes. Never use `--generate-notes` with `gh release create`.
- The changelog format follows the conventional-changelog-conventionalcommits preset style: grouped by type, with `Features`, `Bug Fixes`, `Performance Improvements`, and `Reverts` sections.
- The version recommendation in step 6 is advisory only — the user always decides the final version tag.

