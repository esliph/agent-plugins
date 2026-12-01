# skill-design

A method for designing skills, written down as a skill. Claude loads it on its
own when a skill is being created, edited or audited, and you can also call it
by name.

| Skill                         | Use it to                                                                                                              |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `/skill-design:bounded-skill` | Create or edit a skill as a territory with a declared boundary, so a set of skills composes without citing each other. |

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install skill-design@esliph
```

The plugin has no toolchain and needs nothing on the machine.

## Working on it

Each skill is a folder under `plugin/skills/`, with a `SKILL.md` and, when it
needs more, a `references/` folder it loads on demand. A change a reader of the
skill would notice goes into [`CHANGELOG.md`](CHANGELOG.md).
