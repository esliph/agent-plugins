# How to contribute

This repository is a marketplace of Claude Code plugins. Each plugin is a folder
under `plugins/<name>/`, and what Claude Code installs is its `plugin/`
directory.

## The environment

Commands run through `./spur`, the task runner committed at the root. It needs a
POSIX shell with `awk`; on Windows, Git Bash or WSL. `./spur --list` shows the
tasks.

## Add a plugin

1. Create `plugins/<name>/plugin/.claude-plugin/plugin.json` with the plugin's
   `name`, `version` and `description`.
2. Put what the plugin ships beside it, inside `plugin/`: one folder per skill
   under `plugin/skills/`, each with a `SKILL.md` and, when it needs more, a
   `references/` folder; and one file per subagent under `plugin/agents/`,
   named `<agent>.md`.
3. Write `plugins/<name>/README.md` for whoever installs the plugin: what each
   skill is for and how to install it.
4. Create `plugins/<name>/CHANGELOG.md` with an `[Unreleased]` section that
   lists what the plugin adds.
5. Add an entry to `.claude-plugin/marketplace.json` with
   `source: ./plugins/<name>/plugin` and the same `version` and `description`
   as `plugin.json`.
6. Add a row to the plugin table in the root `README.md`, and an entry to the
   root `CHANGELOG.md`.

## Change a skill

A skill written here is edited in place.

A skill copied from another repository is never edited here. To update it, copy
the newer upstream version over it and move the source link in the plugin's
`README.md` to the commit it was copied from. Keep the license file beside the
skill.

## Record the change

A change that whoever uses a plugin can see goes in that plugin's
`CHANGELOG.md`, in the same commit that makes it. If an entry only makes sense
to whoever wrote the skill, it does not belong there.

The root `CHANGELOG.md` records changes to the marketplace itself: a plugin
added, removed or renamed, or a new dependency on another marketplace. It has
one section per date, newest first, because the marketplace has no version.

## Before you open a pull request

- The commit message uses the form `type(scope): subject`.
- Everything versioned is English: prose, comments and commit messages.
- `./spur check` passes.
