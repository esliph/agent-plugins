# Templates

Templates for standard or deep deliverables. Adapt to the case: remove sections that don't apply instead of filling them with empty content.

## Contents

1. ADR — Architecture decision record
2. Architecture review report
3. API / contract sheet
4. Benchmark plan
5. Migration plan

---

## 1. ADR — Architecture decision record

```markdown
# ADR-NNN: [Decision as a statement — e.g.: "Separate tax calculation into a domain module with no dependency on the ORM"]

- **Status:** Proposed | Accepted | Superseded by ADR-XXX | Deprecated
- **Date:** YYYY-MM-DD
- **Scope:** [affected modules/packages]

## Context

The problem, the forces at play and the constraints (volume, performance, consumers, team, deadline).
Verifiable facts separated from assumptions.

## Decision

What was decided, in 1–3 sentences, in the active voice.

## Alternatives considered

| Alternative        | Main benefit | Main cost/risk | Why not  |
| ------------------ | ------------ | -------------- | -------- |
| A                  |              |                | (chosen) |
| B                  |              |                |          |
| C — do nothing     |              |                |          |

## Criteria

The criteria used and which one dominated.

## Consequences

- **Positive:** what becomes easier.
- **Negative:** what becomes harder or more expensive — and how it will be mitigated.
- **Neutral:** changes that need to be communicated.

## Validation

Test, metric or benchmark that confirms the decision, and the result (or "pending").

## Revisit triggers

Concrete conditions that reopen this decision.
```

---

## 2. Architecture review report

```markdown
# Review: [component/PR/module]

## Verdict

[1–2 sentences: overall state and the most important problem.]

## Reconstructed intent

What the code solves and how it is organized, in a few lines — confirms the review started from the correct understanding.

## Findings

### Critical

1. **[Short title]** — `file:line`
    - **Evidence:** snippet or description.
    - **Why it matters:** concrete consequence.
    - **Fix:** smallest change that solves it (with a sketch if it helps).

### Important

...

### Minor

...

## What is good

Correct decisions and why — so they are not undone.

## Action priority

1. Now: ...
2. Plan: ...
3. Can wait: ...

## Assumptions and limits of the review

What was not seen and which findings are [inference].
```

---

## 3. API / contract sheet

````markdown
# Contract: [Component name]

## Purpose

One sentence, without "and".

## Consumers

Who uses it, where they live (same repo / external), how many.

## Typical usage

```
// 2–4 snippets from the consumer's side
```

## Operations

| Operation | Input | Output | Preconditions | Postconditions | Errors | Complexity / allocates? |
| --------- | ----- | ------ | ------------- | -------------- | ------ | ----------------------- |

## Invariants

What is always true about the observable state.

## Error model

Exception / Result / code — and why.

## Non-functional guarantees

Thread-safety, ordering, stability, limits.

## Outside the contract

Observable behaviors that are NOT guaranteed (iteration order, error messages…).

## Evolution policy

Versioning, what counts as a break, deprecation process.
````

---

## 4. Benchmark plan

```markdown
# Benchmark: [precise question]

## Hypothesis

"[Variant B] reduces [metric] by [order of magnitude] relative to [A] for N ∈ [range], because [mechanism]."

## Variants

- A (current): ...
- B (proposed): ...

## Environment

Hardware, OS, runtime/compiler and version, flags.

## Data

Sizes of N (log scale), distribution, how they are generated (fixed seed).

## Procedure

- Warm-up: ...
- Repetitions: ...
- Protection against DCE/constant folding: ...
- Primary and secondary metrics (time, allocations, cache misses…).

## Decision criterion

Minimum relevant difference and relation to the performance budget.

## Results

| N   | A (median ± spread) | B (median ± spread) | Speedup |
| --- | ------------------- | ------------------- | ------- |

## Interpretation

Explanation through the mechanism; if it contradicted the hypothesis, what that reveals.
```

---

## 5. Migration plan

```markdown
# Migration: [from X to Y]

## Motivation

The current pain, quantified when possible, and why the current structure doesn't solve it.

## Target state

Final structure and corresponding ADR.

## Strategy

Strangler fig / branch by abstraction / parallel with flag / big bang (justify).

## Steps

| #   | Change                                      | Verification | Reversible? | Affected consumers |
| --- | ------------------------------------------- | ------------ | ----------- | ------------------ |
| 1   | Characterization tests in ...               |              | Yes         | —                  |
| 2   | Introduce new boundary next to the old one  |              | Yes         | —                  |
| 3   | Migrate consumer A                          |              | Yes         | A                  |
| …   | Deprecate old form                          |              |             | all                |
| N   | Remove old path                             |              | No          | —                  |

## Risks and mitigation

## Success criterion

How to know the pain decreased.

## Abandonment criterion

When to stop or revert.
```
