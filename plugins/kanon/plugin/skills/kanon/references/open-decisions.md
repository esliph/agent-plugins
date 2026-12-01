# Open decisions (OD)

One file, one section per item. The reader is whoever is about to build on something nobody has answered yet: it keeps the question visible, with what is known so far, until an ADR or a business rule closes it.

Default path: `docs/decisions/open.md`. Default prefix: `OD`.

## Template

```markdown
# Open decisions

### OD-0001 — <the question>

- Status: open
- Context: why the question came up
- Options known so far: …
- Recommendation: (optional)
- Affects: IDs and paths
- Closed by: (an ADR or BR ID, once closed)
```

The title is the question, in one sentence. Everything but the title and the status is optional; leave an unknown field out rather than fill it with a guess.

## Statuses

`open | resolved | dropped`.

New items are `open`. An item becomes `resolved` when an ADR (a technical choice) or a BR (a policy) answers it, and `dropped` when the question no longer matters. Kanon changes the status only when asked.

Closing an item records `closed-by` with the ID that answered it, and writes the reverse link in that ADR (`related`) or BR (its source) in the same edit. A resolved or dropped item stays in the file.

## Open items do not stop work

When the work in hand touches what an open item affects, mention the item in the reply and go on. Do not wait for the answer, and do not guess it into a rule.

## What enters and what does not

Enters: a question about behaviour, policy or structure that nobody has answered and that the work will eventually need.

Does not enter: a task ("write the load test"), a bug, a preference the person has already stated (that is a rule or a decision), or a question the code already answers.

## Anti-patterns

- A question phrased so that it already contains its answer.
- An open item kept for months with no one named as owing the answer: report it when it is touched.
- A recommendation written as if it were the decision.
