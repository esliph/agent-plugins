# Esliph Agent Plugins

Claude Code plugins maintained by esliph.

| Plugin                                             | Use it to                                                                                                                                                      |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`engineering`](plugins/engineering/README.md)     | Bring an engineering method into the session as skills: architectural decisions, code style at the syntax level, and skills designed with a declared boundary. |
| [`documentation`](plugins/documentation/README.md) | Write documentation that works for its reader: a co-authoring workflow, the Diátaxis types, and audience-aware READMEs.                                        |

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install <plugin>@esliph
```

Each plugin's README covers its setup, commands and checks.

## Contributing

Each plugin is a project under `plugins/<name>/`, with its own toolchain and
tests; its README says how to work on it. From the root, for every plugin at
once:

```bash
./spur install
./spur plugins
```

`./spur` is the command runner committed at the root; it needs a POSIX shell
with `awk` (on Windows, Git Bash or WSL), and `./spur --list` shows every task.
See [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.
