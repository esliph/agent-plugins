# documentation

Skills for writing documentation that works for whoever reads it. Claude loads
each one on its own when the conversation calls for it, and you can also call one
by name.

| Skill                            | Use it to                                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `/documentation:doc-coauthoring` | Write a spec, proposal or decision doc in three stages: gather context, build it section by section, test it on a reader. |
| `/documentation:documentation`   | Write, review or reorganize docs by Diátaxis type: tutorial, how-to guide, reference or explanation.                      |
| `crafting-effective-readmes`     | Write or improve a README matched to its audience and to the kind of project.                                             |

`crafting-effective-readmes` is not part of this plugin: it is its own plugin, by
Josh Thomas, and installing `documentation` installs it as a dependency.

## Install

The dependency lives in another marketplace, so add that marketplace before you
install:

```text
/plugin marketplace add esliph/agent-plugins
/plugin marketplace add joshuadavidthomas/agent-skills
/plugin install documentation@esliph
```

The plugin has no toolchain and needs nothing on the machine.

## Where the skills come from

The two skills in this plugin are copies, kept as they were published, each with
its license beside it:

| Skill             | Source                                                                                                                           | License    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `doc-coauthoring` | [`anthropics/skills`](https://github.com/anthropics/skills/tree/00756142ab04c82a447693cf373c4e0c554d1005/skills/doc-coauthoring) | Apache 2.0 |
| `documentation`   | [`mcollina/skills`](https://github.com/mcollina/skills/tree/3e2ffbb90fda9e31d84011c765252b00bfc2d4d6/skills/documentation)       | MIT        |

## Working on it

A copied skill changes by copying the newer upstream version, never by editing
it here; the link above then moves to the commit it was copied from. A change a
reader of the skill would notice goes into [`CHANGELOG.md`](CHANGELOG.md).
