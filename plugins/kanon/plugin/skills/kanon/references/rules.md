# Business rules (BR)

One file, one section per rule, grouped by domain area. The reader is whoever implements, tests or reviews behaviour and needs the policy the software has to honour, stated apart from any screen or procedure.

Default path: `docs/requirements/rules.md`. Default prefix: `BR`.

## Template

```markdown
# Business rules

## <Domain area>

### BR-0001 — <the rule, as one declarative statement>

- Status: draft
- Source: the authority or regulation it comes from
- Effective since: (optional)
- Exceptions: (optional)
- Examples: (optional)
- Applied by: (optional, FR IDs)
```

## Writing the statement

A declarative sentence, subject first, with one "must" or "only": "A borrower may hold at most five books at the same time." The statement survives a rewrite of the interface: if it names a screen, a button or a step, it is a requirement or a procedure, not a rule.

A procedure is not a rule. "The librarian scans the card, then the book" belongs in documentation or a requirement.

The terms the statement leans on are the glossary's terms. When one is missing from the glossary, report it in the reply; the rule is still written.

## Statuses

`draft | active | revoked`. New rules are `draft`. A person activates a rule when its source is confirmed; a revoked rule stays in place, with what revoked it and when. Kanon changes the status only when asked.

## IDs

The next ID is the highest present plus one, counting revoked rules. A revoked `BR-0003` is followed by `BR-0004`; the number is never reused.

## What enters and what does not

Enters: a business policy that would survive rewriting the software, stated by the person or found in an authority they cite.

Does not enter: observable behaviour of the system (FR), a measurable property (NFR), a limit on the solution (CON), a team criterion (principle), or a rule nobody stated. Kanon never invents a rule: a gap is reported, and recorded as an open decision when the answer is unknown.

## Anti-patterns

- A rule that is really a screen flow.
- Two musts in one statement: split it into two rules.
- A rule with no source, kept `active`.
- A rule that restates a requirement with the same wording.
