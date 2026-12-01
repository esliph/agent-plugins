# Flow F — Evolution, refactoring and revisiting decisions

Use when something existing needs to change shape: structural refactoring, architecture migration, extracting a module/package, changing the data layout, or the question "does this old decision still make sense?".

Architectural decisions are revisable, but revisiting has a cost. This flow serves to decide **whether** to change, **to what** and **how to get there without stopping the system**.

## Steps

### 1. Reconstruct the original decision

- What problem did the current structure solve, and under which constraints?
- If there is an ADR or history, read it. If there isn't, infer it and label it **[inference]**.
- Many "bad" structures were good decisions in a context that changed. Recognizing this avoids trading a solution suited to an old problem for one suited to none.

### 2. Identify what changed

- Requirements, volume, number of consumers, team size, understanding of the domain.
- What concrete pain the current structure causes today: changes that touch many files, recurring bugs in one area, runtime cost over budget, difficulty testing.
- Quantify when possible: frequency of the pain, files touched by a typical change, build time, latency or runtime cost.

### 3. Decide whether changing is worth it

Compare the cost of living with the current structure (pain × frequency × horizon) with the cost of the migration (effort + risk + period during which both forms coexist). If the pain is rare or the area is close to being discontinued, the right answer may be not to change — say so.

If it is worth it, use flow A to choose the target structure.

### 4. Plan the incremental migration

Prefer sequences of small steps, each leaving the system working and shippable:

- **Protect the behavior first** — characterization tests at the boundaries that will change.
- **Introduce the new boundary next to the old one** (strangler fig, branch by abstraction) instead of replacing it all at once.
- **Migrate consumers one by one**, keeping temporary adapters when needed.
- **Explicitly deprecate** the old form in public APIs (`@deprecated` annotation, version, deadline).
- **Remove the old path** — and record that removal as an explicit step, or it never happens.

For each step: what changes, how to verify nothing broke, and whether it is reversible.

### 5. Define success and abandonment criteria

- How to know the migration reached its goal (the pain from step 2 decreased observably).
- Under what condition to stop or revert (cost exceeded X, a new constraint made the target unsuitable).

### 6. Record the new decision

Ask for the new decision to be recorded in the project's decision records as superseding the previous one. The next person to revisit this structure needs the context you reconstructed in step 1.

## Output

- Diagnosis of the current decision (original context × present context).
- Recommendation: keep, adjust or migrate — with justification.
- If migrating: "Migration plan" template from `templates.md`.
