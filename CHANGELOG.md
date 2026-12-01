# Changelog

This file is aimed at whoever installs plugins from this marketplace. Each
plugin keeps its own changelog in its directory under `plugins/`.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

An entry is born in the PR that causes the change, not on the eve of the release.

## [Unreleased]

### Added

- The `engineering` plugin: three skills — `architectural-decisions`,
  `code-style` and `bounded-skill` — that Claude loads when a decision, a line
  of code or a skill is on the table. Its own changelog is in
  `plugins/engineering/CHANGELOG.md`.
- The `documentation` plugin: `doc-coauthoring` and `documentation`, copied
  from their authors, and the `crafting-effective-readmes` plugin as a
  dependency from another marketplace, which must be added before installing.
  Its own changelog is in `plugins/documentation/CHANGELOG.md`.
