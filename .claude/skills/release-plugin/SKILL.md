---
name: release-plugin
description: Release one plugin of this marketplace, given its name and the new version.
disable-model-invocation: true
---

# Release a plugin

A release is the same edits in three files, a validation and a tag. The tag is what ties them together: it refuses to exist unless the plugin's own manifest and its marketplace entry carry the same version, so a version bumped in only one place cannot go out.

The arguments are the plugin name and the new version: `$ARGUMENTS`.

## Boundary

**Territory** — defines the order of a release: which files take the new version, how `[Unreleased]` becomes a released section, which checks gate the tag, and where the work stops for a human.

**Outside the boundary** — what the changelog entries say, how the new version number was chosen, committing and pushing (a human act in this repository), and how the plugin's own files are built or tested.

**What I don't need to know** — what the plugin's skills do or what changed in them. The only thing read from the changelog is whether `[Unreleased]` has entries.

**Edge contract** — I receive a plugin name and a version. I deliver three edited files, left uncommitted, and, once the user has committed them, a `<name>--v<version>` tag at `HEAD`.

**Hard dependency** — the layout in `CONTRIBUTING.md`: each plugin has `plugins/<name>/plugin/.claude-plugin/plugin.json` and `plugins/<name>/CHANGELOG.md`, and `.claude-plugin/marketplace.json` has one entry per plugin.

## Before touching anything

Stop and say which check failed if any of these does not hold. A release started on a bad premise has to be undone by hand.

- Both arguments are present, and the version is `MAJOR.MINOR.PATCH`.
- `plugins/<name>/plugin/.claude-plugin/plugin.json` exists and its current version is lower than the new one.
- `.claude-plugin/marketplace.json` has an entry named `<name>`.
- The `## [Unreleased]` section of `plugins/<name>/CHANGELOG.md` has entries. An empty section means there is nothing to release.
- `git status --porcelain` prints nothing. The release commit should hold only the release, and the tag refuses a dirty tree anyway.

## Steps

1. **Bump the version in both manifests.** Change only the `version` value in `plugin.json` and in the marketplace entry whose `name` is `<name>`. Include that `name` line in the edit's context, because every entry has a `version` line and the edit must hit one. Leave the rest of both files as they are, formatting included.

2. **Rename `[Unreleased]`.** In `plugins/<name>/CHANGELOG.md`, put a new heading right under `## [Unreleased]`, so the entries now sit below it and `[Unreleased]` is left empty above:

   ```markdown
   ## [Unreleased]

   ## [<version>] - <date>
   ```

   Take the date from `date +%F`, never from memory. Change nothing else in the file.

3. **Validate.** Run both, because the first reads the plugin and the second reads the marketplace entry that points to it:

   ```bash
   claude plugin validate --strict plugins/<name>/plugin
   claude plugin validate --strict .
   ```

   If either fails, stop. Show the output, make no tag, and do not drop `--strict` to get past it: it exists to fail on what the runtime tolerates, and a warning accepted here ships to everyone who installs the plugin.

4. **Hand over for the commit.** Show `git diff --stat` and stop. Committing is the user's act in this repository, and the tag marks `HEAD`, so it has to wait for the commit. Past releases used the message `docs(changelog): release <version> of <name>`. Continue only after the user says the commit is made, or explicitly asks for it.

5. **Tag.** Preview first, then create it:

   ```bash
   claude plugin tag --dry-run plugins/<name>/plugin
   claude plugin tag plugins/<name>/plugin
   ```

   This is the step that proves the two manifests agree: it reads `plugin.json` and the marketplace entry and refuses when their versions differ. A refusal means step 1 left them apart; fix the one that is wrong, amend nothing silently, and ask the user before redoing the commit. Never pass `--force` or `--push`.

6. **Report.** Say the version, the three files changed, the tag name (`<name>--v<version>`), and that the tag is local: pushing it is left to the user.
