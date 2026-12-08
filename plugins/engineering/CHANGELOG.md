# Changelog

Changes to the `engineering` plugin that whoever uses it can see.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.0] - 2026-12-08

### Added

- The `contract-consumer` agent: a blind consumer of a proposed API. Given only
  the public surface and a consumer's task, it writes the consumer's code, tries
  to misuse the API, and reports what it had to guess and which misuse passes
  without warning.
- The `style-reviewer` agent: reviews the changed lines of a diff against
  `code-style` and returns, by file, each broken rule by name with its concrete
  fix, structure before cosmetics. It never edits files.
- The `decision-critic` agent: an independent red team of a recommendation.
  Given the problem, the constraints and the recommendation, but not the
  reasoning behind it, it returns a verdict (keep, adjust or reverse) with at
  most five objections ranked by impact.
- The `code-mapper` agent: maps a scope of code for the main session (modules
  and entry points, the dependency graph, declared against real responsibility,
  and the real consumer's call path, each cited as `file:line`) in at most 60
  lines. It describes and never judges.
- The `performance-investigator` agent: investigates a slow path and returns
  only the conclusion (where the cost is, ranked hypotheses, the experiment
  and, when the brief authorizes running it, the numbers with spread and
  environment). It never applies the optimization.
- The `architecture-reviewer` agent: applies the review flow of
  `architectural-decisions` to an existing diff, pull request, module or plan,
  given the artifact and the goal of the change but not the caller's opinion of
  it. It returns at most about ten findings by severity, each with `file:line`
  evidence, why it matters and the smallest fix, then what is good and the
  order of action. It never edits files.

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
