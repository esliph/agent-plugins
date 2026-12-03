# Changelog

Changes to the `documentation` plugin that whoever uses it can see.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- The `diataxis` skill, copied from Josh Thomas: classifies, writes and
  reorganizes docs by Diátaxis type, and loads the pages of diataxis.fr it needs
  as references.

### Removed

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
