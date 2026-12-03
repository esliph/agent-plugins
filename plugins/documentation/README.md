# documentation

Skills for writing documentation that works for whoever reads it. Claude loads
each one on its own when the conversation calls for it, and you can also call one
by name.

| Skill                                       | Use it to                                                                                                                 |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `/documentation:doc-coauthoring`            | Write a spec, proposal or decision doc in three stages: gather context, build it section by section, test it on a reader. |
| `/documentation:diataxis`                   | Classify, write or reorganize docs by Diátaxis type: tutorial, how-to guide, reference or explanation.                    |
| `/documentation:crafting-effective-readmes` | Write or improve a README matched to its audience and to the kind of project.                                             |

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install documentation@esliph
```

The plugin has no toolchain and needs nothing on the machine.

## Where the skills come from

The three skills in this plugin come from other repositories, each with its
license beside it. `doc-coauthoring` and `diataxis` are kept as they were
published. `crafting-effective-readmes` is adapted: it reads the project before
asking anything, and verifies the commands, paths and links a README cites
before handing it over.

| Skill                        | Source                                                                                                                                                         | License                           |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `doc-coauthoring`            | [`anthropics/skills`](https://github.com/anthropics/skills/tree/00756142ab04c82a447693cf373c4e0c554d1005/skills/doc-coauthoring)                               | Apache 2.0                        |
| `diataxis`                   | [`joshuadavidthomas/agent-skills`](https://github.com/joshuadavidthomas/agent-skills/tree/735bdc30b7eeca2330e2c1f61a5b82ffa3f0a8a9/diataxis)                   | MIT; reference pages CC BY-SA 4.0 |
| `crafting-effective-readmes` | [`joshuadavidthomas/agent-skills`](https://github.com/joshuadavidthomas/agent-skills/tree/516dee7a422b90937b2958d11c03694154ab9c09/crafting-effective-readmes) | MIT; `art-of-readme.md` CC BY 2.0 |
