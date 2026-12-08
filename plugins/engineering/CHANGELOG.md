# Changelog

Changes to the `engineering` plugin that whoever uses it can see.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- `architectural-decisions` says which steps to hand to a subagent when the
  environment allows it: reading that would flood the context, and reads that
  must not be anchored on the author (the red team, the review of the session's
  own artifact, a consumer's attempt to use a proposed contract), with what to
  send and what to withhold. It also follows the real consumer of a named
  function before recommending a change, and reviews a plan with literal code by
  checking its tests against its own code.
- `code-style` has code that a delegate returns reviewed before it is used:
  having the rules in the delegate's context does not make it apply them.
- `code-style` puts more blank lines in a function body. The lines that feed a
  multi-line scope are now a step of their own, with a blank line before the
  scope instead of glued to it. Two or more declarations in a row, or one read
  by several statements, end with a blank line. `return`, `throw`, `continue`
  and `break` get a blank line before them unless their scope holds only one
  or two statements. The rules no longer relax inside nested blocks.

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
