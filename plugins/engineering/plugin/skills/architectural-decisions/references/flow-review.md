# Flow B — Architecture and design review

Use when there is something concrete to evaluate: code, PR, folder structure, diagram, description of a system. Includes the common case of "I pasted this code, what do you think?".

The value of a review lies in **prioritization**. A report that lists twenty observations of the same weight hands the judgment work back to the author.

## Steps

### 1. Read everything before judging

Read the complete material. If it is a repository or several files, first map the structure (modules, entry points, import graph) and only then go into the details. Inferring the architecture from an isolated file is the main source of wrong findings.

If a part needed to judge is missing (e.g.: who calls this class), say what is missing and treat the dependent findings as **[inference]**.

### 2. Reconstruct the intent

Before criticizing, write down for yourself:

- What problem does this code solve?
- What are the domain concepts and how are they represented?
- What are the responsibilities of each component — the declared ones (names, comments) and the real ones (what the code actually does)?

The divergence between declared and real responsibility is, on its own, one of the most valuable findings.

### 3. Go through the analysis lenses

Apply the lenses in order — from those that generate the most expensive problems to the cheapest. Use `signal-catalog.md` to recognize symptoms.

1. **Boundaries and dependencies** — direction of the arrows, cycles, implementation details crossing boundaries, modules that know too much about each other.
2. **Contracts and public API** — what is exposed, whether the API is hard to misuse, whether invalid states are representable, whether the surface is larger than needed.
3. **Responsibilities and cohesion** — components with multiple reasons to change, domain logic scattered around, shared state without an owner.
4. **Abstractions** — interfaces with no second implementation nor a consumer that needs them, layers that only forward calls, premature generalization; or, at the other extreme, duplication that already calls for abstraction.
5. **Data representation and cost** — structures unsuited to the access pattern, allocations on the hot path, accidental algorithmic complexity. Details in `performance.md`.
6. **Testability and validation** — can the contracts be tested without assembling the whole system? Do the tests verify behavior or implementation?

Style, naming and formatting only come in if they affect understanding in a relevant way.

### 4. Classify each finding

For each problem found, record:

- **Severity**:
    - **Critical** — causes a defect, prevents planned evolution or creates growing structural cost (cycle between packages, public API that leaks details, invalid state representable in persisted data).
    - **Important** — increases the cost of change or execution measurably, but is contained.
    - **Minor** — local improvement, can wait.
- **Evidence** — snippet, file or line. A finding without evidence is an opinion.
- **Why it matters** — the concrete consequence (which change becomes expensive, which bug becomes possible, which cost appears).
- **Proposed fix** — the smallest change that solves it, with a code sketch when it helps.

### 5. Acknowledge what is good

State explicitly which decisions are correct and why. This is not courtesy: it prevents the author from "fixing" what already works and calibrates confidence in the negative findings.

### 6. Close with action priority

Order: what to fix now, what to plan, what to leave. If there is a larger implied refactoring, route it to flow F (evolution) instead of dumping it into the review.

### Plans and specs with literal code

Whoever executes a plan copies its code blocks and runs its commands as written. Read such material as a program that has not run yet, on top of the lenses:

- Check each test the plan writes against the plan's own code, step by step, mentally or by running it, and check the counts and results the plan says to expect.
- Follow each contract, command and piece of state a task produces to the task or module that consumes it, however many tasks later.

A step that cannot pass as written is a finding of its own; the calibration table below gives its severity.

## Output

- **Quick** (small snippet): verdict in one sentence, 1–3 main findings with fixes, what is good.
- **Standard / Deep**: "Review report" template from `templates.md`.

## Severity calibration — examples

| Finding                                                        | Severity                                 | Reason                                                                                |
| -------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------- |
| `domain/` imports from `infra/http`                            | Critical                                 | Inverts the dependency direction; the domain starts changing when the transport changes |
| `IUserService` interface with one implementation and one consumer | Minor (or Important if there are dozens) | Cognitive and navigation cost, no benefit; removing it is cheap                      |
| Chained `filter().map()` over 10⁵ items on every request       | Important                                | Two intermediate collections per call; GC pressure visible as latency spikes          |
| Fluent builder that allows `build()` without a required field  | Important                                | Invalid state representable; error only at runtime                                    |
| Unclear variable name                                          | Outside the architecture review          | Unless it hides a wrong responsibility                                                |
| Plan step whose test cannot pass against the plan's own code   | Critical (Important if only a count or a fixture is wrong) | Execution stops there, or a contract defect passes as green                 |
