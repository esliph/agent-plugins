# Changelog

Changes to the `engineering` plugin that whoever uses it can see.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.0] - 2026-12-03

### Added

- The `architectural-decisions` skill: a method that turns architecture, design
  and performance requests into justified decisions, with a knowledge base on
  cohesion, coupling, contracts, cost of abstractions and data layout.
- The `code-style` skill: a code style standard at the syntax level, by topic —
  blank lines and comments.

### Changed

- `architectural-decisions` no longer ships an ADR template. It shapes a
  decision with the ADR template the project keeps with its decision records
  and asks for it to be recorded there; it never creates the record file or
  picks its number. Without a template, it delivers the decision's content.
