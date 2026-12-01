# engineering

An engineering method, written down as skills. Claude loads each one on its own when
the conversation calls for it, and you can also call one by name.

| Skill                                  | Use it to                                                                                                                                                                                            |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/engineering:architectural-decisions` | Turn a choice between approaches, a design or code review, an optimization or an ADR into a justified decision: trade-offs, cohesion and coupling, cost of abstractions, data layout and benchmarks. |
| `/engineering:code-style`              | Write, review and plan code to one style at the syntax level: where blank lines go, and which comments stay, go out, or become a name, a type or a constant.                                         |
| `/engineering:bounded-skill`           | Create or edit a skill as a territory with a declared boundary, so a set of skills composes without citing each other.                                                                               |

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install engineering@esliph
```

The plugin has no toolchain and needs nothing on the machine.

## Working on it

Each skill is a folder under `plugin/skills/`, with a `SKILL.md` and, when it
needs more, a `references/` folder it loads on demand. A change a reader of the
skill would notice goes into [`CHANGELOG.md`](CHANGELOG.md).
