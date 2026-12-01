# Changelog

This file is aimed at whoever installs plugins from this marketplace. Each
plugin keeps its own changelog in its directory under `plugins/`.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

An entry is born in the PR that causes the change, not on the eve of the release.

## [Unreleased]

### Added

- The `engineering` plugin: two skills — `architectural-decisions` and
  `code-style` — that Claude loads when a decision or a line of code is on the
  table. Its own changelog is in `plugins/engineering/CHANGELOG.md`.
- The `documentation` plugin: `doc-coauthoring` and `documentation`, copied
  from their authors, and the `crafting-effective-readmes` plugin as a
  dependency from another marketplace, which must be added before installing.
  Its own changelog is in `plugins/documentation/CHANGELOG.md`.
- The `skill-design` plugin: the `bounded-skill` skill, which Claude loads when
  a skill is created, edited or audited. Its own changelog is in
  `plugins/skill-design/CHANGELOG.md`.
