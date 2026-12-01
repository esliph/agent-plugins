# Non-functional requirements and constraints (NFR, CON)

One file with two sections: the quality items (NFR) and, apart, the constraints (CON). The reader is whoever designs or verifies the system and needs to know how well it must work and within which limits.

Default path: `docs/requirements/non-functional.md`. Default prefixes: `NFR` and `CON`.

## Quality items (NFR)

A measurable property of the system.

```markdown
## Quality

### NFR-0001 — <the property, in one sentence>

- Characteristic: the quality it belongs to (time behaviour, availability, security…)
- Scale: what is measured
- Meter: how it is measured (the benchmark, test or monitor)
- Must: the threshold that has to hold
- Target: the value aimed for
- Status: draft
```

The characteristic uses the vocabulary of ISO/IEC 25010 (performance efficiency, reliability, security, maintainability…), unless the project already has its own words.

An item without a scale and a meter is still written, as `draft`, and reported as unverifiable: the reply asks for the scale and the meter. Kanon does not invent either, and does not refuse to write the item.

## Constraints (CON)

A limit imposed on the solution, apart from the quality items.

```markdown
## Constraints

### CON-0001 — <the limit, as one sentence>

- Reason: why the limit exists, or the ADR it comes from
- Verified by: review
- Status: draft
```

A constraint born of a choice among alternatives cites its ADR, and the ADR links back. A constraint imposed from outside (a budget, a regulation, existing hardware) states its reason.

## Which is which

- NFR or constitution: a property of the product is an NFR; a criterion for the team's decisions is a constitution principle.
- ADR or CON: was there a choice among alternatives? Then it is an ADR, and the CON cites it.

## Statuses

`draft | active | revoked`. New items are `draft`; a revoked item stays in place. Kanon changes the status only when asked.

## IDs

Each prefix has its own sequence: the next ID is the highest of that prefix plus one, counting revoked items.

## What enters and what does not

Enters: a property that can be measured, or a limit the solution must respect.

Does not enter: observable behaviour (FR), a business policy (BR), a team principle (constitution), or a wish with no way to tell whether it was met.

## Anti-patterns

- "Fast", "scalable", "user-friendly" with no scale.
- A threshold with no meter: nobody can tell whether it holds.
- A constraint that is really a decision with alternatives, left without its ADR.
