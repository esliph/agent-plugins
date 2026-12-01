# Architecture decision records (ADR)

One file per decision, numbered. The reader is whoever asks later why the project is the way it is: it records the choice, the alternatives that lost, and the cost accepted. Recording is Kanon's job; making the decision is not.

Default path: `docs/decisions/adrs/NNNN-title.md`, with a `TEMPLATE.md` beside the first one.

## Template

Minimal form first: the frontmatter, the title and the five sections marked required. The last section is optional.

```markdown
---
status: proposed # proposed | accepted | implemented | rejected | deprecated | superseded
date: YYYY-MM-DD
scope: [modules or paths affected]
supersedes: # ADR ID, optional
superseded-by: # ADR ID, optional
related: [] # OD, TD, BR, FR IDs
revisit-when: # the concrete condition that reopens this decision
---

# NNNN — <decision as a statement>

## Context and problem

The forces, constraints and facts; facts kept apart from assumptions.

## Decision drivers

The criteria. Mark the one that dominated.

## Considered options

At least two real options, the chosen one included.

## Decision

Chosen: "<option>", because <the main reason>.

## Consequences

- Good: …
- Neutral: …
- Bad: … (and how it will be mitigated, or the TD it opens)

## Confirmation

How to check that the implementation follows this decision: a test, a metric,
a benchmark, a review point — and its result, or "pending".

## Pros and cons of the options (optional)
```

`revisit-when` is the concrete condition that reopens the decision ("a single desk handles every loan"), not "if needed".

## The first ADR in a project

When the project has no ADR directory, create it at the default path and write two files: the ADR, and `TEMPLATE.md` beside it holding the template above with its placeholders. Both are written in the same step; the next ADR is then written in the same shape. A project that already has ADRs, or its own template, gets no `TEMPLATE.md`.

## Statuses

`proposed → accepted → implemented`, then `superseded` or `deprecated`. `rejected` is reachable from `proposed`.

New ADRs are written as `proposed`. Kanon moves the status only when the person asks it to accept, mark implemented, reject or deprecate.

## When an ADR is editable

An ADR is **editable until it is `implemented`**. Context, options, decision and consequences may change while it is `proposed` or `accepted`.

After it is `implemented`, what still moves: `status`, `superseded-by`, the link fields (`related`, so the reverse links from a debt, open decision or later ADR can be written) and the result line of Confirmation. The context, options, decision and consequences are frozen: only a superseding ADR changes the decision.

If the person asks to change frozen content, say in the reply that a superseding ADR is the usual path, and change nothing until they decide. If they say they want the edit anyway, make it: Kanon never refuses an edit.

## Supersession

The new ADR carries `supersedes: <old>`. The old ADR gets `superseded-by: <new>` in the same edit. The old ADR's status stays as it is while the new ADR is `proposed`: it moves to `superseded` when the new ADR is accepted, or when the person asks, never before. The old ADR's body is not touched.

## A project without frontmatter

Keep status and links in the project's own form (a `**Status:**` line, a table) and write them there. Section headings follow the project's own ADRs, in the project's language; the template's English headings are the default only for a project that has none.

## The number

The highest number present in the directory plus one, counting rejected and superseded ADRs. A number is never reused. When the default branch is visible (`git ls-tree --name-only <default-branch> <adr-dir>/`), a number already taken there is reported in the reply; the write goes on.

## What enters and what does not

Enters: a choice about structure, quality attributes, dependencies or interfaces, or one that is costly to reverse, with at least two real alternatives.

Does not enter: a convention (naming, formatting), a procedure, a policy, or a manual. Those go to a linter, the project's instructions, a business rule or documentation.

## Anti-patterns

- Only pros, and no bad consequence.
- A dummy alternative that nobody considered.
- A single option.
- An ADR that is really a manual or a policy.
- Editing the decision of an implemented ADR instead of superseding it.
