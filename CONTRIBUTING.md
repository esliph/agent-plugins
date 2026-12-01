# How to contribute

This repository is a marketplace of Claude Code plugins.

## The environment

Each plugin is a project under `plugins/<name>/`, with its own toolchain. The
root has none: it needs only a POSIX shell with `awk` to run `./spur` — on
Windows, Git Bash or WSL. What a plugin's toolchain needs is in its `README.md`.
Every command is a task of `./spur`, the runner vendored at the root:
`./spur --list` shows the root's tasks, and `../../spur --list` from a plugin
project shows that plugin's. Dependencies come in with `./spur install`:

```bash
./spur install
./spur plugins
./spur check
```

## Adding a plugin

A plugin is a project under `plugins/<name>/`, and what is installed is its
`plugin/` directory. The minimum:

- `plugins/<name>/plugin/.claude-plugin/plugin.json`, and what the plugin ships
  (`skills/`, `commands/`, `agents/`, `hooks/`) beside it, inside `plugin/`;
- `plugins/<name>/README.md` for whoever installs, and `CHANGELOG.md`;
- one entry in `.claude-plugin/marketplace.json` with
  `source: ./plugins/<name>/plugin`, and one row in the root `README.md`.

A plugin with code adds its own toolchain in the project (a `package.json`, a
`pyproject.toml`) and a `.github/workflows/plugin-<name>.yml`. Tests,
documentation and toolchain stay outside `plugin/`.

A plugin with commands of its own keeps them in a `Spurfile` in its project,
each task calling its tools directly; its workflow runs them through
`../../spur`. Which tasks it has is the plugin's call. The root `Spurfile` knows
two names and requires neither: `./spur install` runs the plugin's `install`,
and `./spur plugins` runs its `check`. A plugin with no `Spurfile`, or without
one of those tasks, is skipped with a notice. The root `Spurfile` lists the
plugin in `PLUGINS`, after any plugin it depends on.

## Commits and changes

- A commit message uses the form `type(scope): subject`.
- Run `./spur check` before you open a pull request.
- A change that whoever uses a plugin can see goes in that plugin's
  `CHANGELOG.md`.

## Language

Everything versioned here is English: prose, comments, test names and
commit messages.
