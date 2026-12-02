# Esliph Agent Plugins

Claude Code plugins maintained by esliph.

| Plugin                                             | Use it to                                                                                                                                           |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`engineering`](plugins/engineering/README.md)     | Bring an engineering method into the session as skills: architectural decisions and code style at the syntax level.                                 |
| [`documentation`](plugins/documentation/README.md) | Write documentation that works for its reader: a co-authoring workflow, the Diátaxis types, and audience-aware READMEs.                             |
| [`skill-design`](plugins/skill-design/README.md)   | Design skills as territories with a declared boundary, so a set of skills composes without citing each other.                                       |
| [`kanon`](plugins/kanon/README.md)                 | Keep a project's canon straight — constitution, vision, glossary, decisions, debt and requirements — in its own conventions, without ever blocking. |
| [`corpus`](plugins/corpus/README.md)               | Build and maintain the corpus a product's AI agent answers its users from — public surface only, in their words, every fact traced to its source.   |

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install <plugin>@esliph
```

A plugin that depends on another marketplace says which one in its README.

To work on this repository, see [`CONTRIBUTING.md`](CONTRIBUTING.md).
