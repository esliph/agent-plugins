# Constitution

One file. The reader is whoever plans, reviews or decides in the project and needs the criteria that no plan may break: what is inviolable here.

Default path: `docs/charter/constitution.md`. A principle is numbered `P1`, `P2`… (the project's own scheme wins).

## Template

```markdown
# Constitution

Version: 1

## Principles

### P1. <short name>

<the rule, in one or two sentences>
Verified by: <review | test | lint | CI check | human review>

## Governance

Precedence, and how a principle is amended.

## Amendment log

| Date | Version | Change | Why |
| --- | --- | --- | --- |
| YYYY-MM-DD | 1 | First version | — |
```

Constraints appear in the constitution only if the project insists; by default they are CON items in the non-functional file.

## Principles

Each principle has a short name, the rule, and a `Verified by:` line naming the mechanism that checks it: a review, a test, a lint rule, a CI check, or "human review". A principle may cite the ADR it came from.

A principle with nothing that verifies it is a slogan ("we value simplicity"). Write it anyway, report it as a slogan, and ask for the verifiable version: Kanon does not refuse, and does not invent the mechanism.

A criterion that is local and mechanical (naming, formatting) is not a principle: it belongs to a linter or the project's agent instructions.

## Version and amendment log

The version is an integer. It goes up by one with each amendment, and each amendment adds one row to the log: the date, the new version, what changed and why.

An amendment is made only when the person asks for it. Kanon never amends the constitution as a side effect of other work, and no other file's version or date moves with it.

A revoked principle stays listed, with what revoked it.

## Statuses

The constitution has no per-item status. Its state is the version and the log. A new principle proposed in conversation is not written until the person asks for the amendment.

## Size

One to two pages. A constitution that grows past that holds principles that are really requirements: report it, and suggest moving them.

## What enters and what does not

Enters: a cross-cutting, durable criterion that should stop a plan.

Does not enter: a feature behaviour (FR), a measurable product property (NFR), a limit on the solution (CON), a local convention, a one-time decision (ADR).

## Anti-patterns

- A slogan with no `Verified by:`.
- A principle that is a requirement in disguise.
- An amendment without a log row, or a log row without the version change.
- Bumping the version without a change.
