# Changelog

Changes to the `documentation` plugin that whoever uses it can see.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.0] - 2026-12-03

### Added

- The `diataxis` skill, copied from Josh Thomas: classifies, writes and
  reorganizes docs by Diátaxis type, and loads the pages of diataxis.fr it needs
  as references.
- The `crafting-effective-readmes` skill, adapted from Josh Thomas: writes or
  improves a README matched to its audience and to the kind of project. It reads
  the project before asking anything and asks only what the code does not
  answer, then runs the commands and checks the paths and links the README
  cites before handing it over, with a list of what was verified, what was not
  and what it fixed.

### Removed

- The dependency on the `crafting-effective-readmes` plugin. The skill now ships
  inside this plugin, so the `joshthomas-agent-skills` marketplace is no longer
  needed. If you installed that plugin only for this one, uninstall it, or the
  same skill loads twice.
- The `documentation` skill, copied from Matteo Collina. `diataxis` replaces it:
  call `/documentation:diataxis` where you called `/documentation:documentation`.

## [0.1.0] - 2026-12-03

### Added

- The `doc-coauthoring` skill, copied from Anthropic: a workflow that writes a
  document with you in three stages and tests it on a reader with no context.
- The `documentation` skill, copied from Matteo Collina: writes and reviews docs
  by Diátaxis type.
- The `crafting-effective-readmes` plugin, by Josh Thomas, as a dependency:
  installing `documentation` installs it too.
