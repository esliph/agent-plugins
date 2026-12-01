# Flow C — Design of a component, API, package or system

Use when something new will be built: "I want to create a library for…", "how to design the API of…", "how to structure the system for…".

The order of the steps is deliberate: **concepts → responsibilities → contracts → boundaries → implementation → validation**. Jumping straight to classes and folders is how you produce artificial structure that doesn't match the problem.

## Steps

### 1. Understand the problem and the consumers

- What problem the component solves, in one sentence.
- **Who consumes it** — another module from the same team, external developers, a real-time system? The consumer defines what the API needs to express and how stable it needs to be.
- **Main use cases** — write 2–4 code snippets _from the consumer's side_ showing how they would like to use the component. This is the most effective API design technique: design the call before the implementation.
- **Non-functional requirements** — volume, latency, memory, concurrency, platforms.
- **What is out of scope** — as important as the scope.

If information that changes the structure is missing (external vs. internal consumer, performance requirements), ask before continuing.

### 2. Model the concepts

Identify (see `fundamentals.md` §2.1):

- Domain entities and concepts, and which are values (immutable, compared by content) vs. identities.
- Possible states and valid transitions — if there is a state machine, draw it. Invalid states should be unrepresentable whenever the type system allows.
- Operations and who triggers them.
- Main execution flows (including the error path).

### 3. Distribute responsibilities

For each candidate component, write the responsibility in one sentence without "and". If you need "and", they are probably two components — or it is acceptable, but it must be a conscious decision.

Apply the questions from `fundamentals.md` §2: who controls the lifecycle, who knows whom, which parts evolve independently.

### 4. Define the contracts

For each boundary:

- Exposed operations, input and output types, guarantees (pre- and postconditions, invariants), error behavior.
- **Minimal surface**: expose only what the use cases from step 1 require. Every public export is a future commitment.
- Make incorrect use hard: specific types instead of ambiguous primitives, construction that guarantees invariants, builders that only allow `build()` in a valid state (see _typestate_ in `fundamentals.md` §4.2).
- Decide the error model (exception, `Result`, return code) and keep it consistent.

Use the "API sheet" from `templates.md` at standard or deep depth.

### 5. Draw the boundaries and dependencies

- Group components into modules/packages by **common reason for change**, not by technical type (avoid `models/`, `services/`, `utils/` as the main organization when the system has a relevant domain).
- Draw the dependency graph and check: no cycles; dependencies point from the more volatile to the more stable; the domain doesn't depend on infrastructure details.
- Separate the public API from the internal implementation (mechanisms per ecosystem in `fundamentals.md` §5.1).

### 6. Consider data representation and cost

If there is a performance requirement, decide the data layout **now**, together with the architecture — switching from AoS to SoA after the API exposes individual objects is a contract break. See `performance.md`. Key question: _does the API force an internal representation?_ (e.g.: returning one object per record forces materializing them, even if internally the data is in columns).

### 7. Choose the level of abstraction

For each proposed extension point, answer: which **present** need does it serve? If the answer is "it might be useful later", remove it and record it as a future possibility. Prefer to start specialized and generalize when the second real case appears.

### 8. Plan the validation

- Contract tests for each public boundary.
- Invalid state tests (what happens when the consumer makes a mistake?).
- Benchmarks for each performance hypothesis, with a representative scenario.
- "Done" criterion: what needs to be true for the design to be considered validated.

## Output

Recommended structure for a standard or deep design:

1. **Summary** — the component in 2–3 sentences and the main structural decision.
2. **Consumer usage** — the snippets from step 1, already refined.
3. **Conceptual model** — concepts, states, transitions (diagram if it helps).
4. **Components and responsibilities** — table.
5. **Contracts** — public API with types.
6. **Boundaries and dependencies** — graph and rules.
7. **Decisions and trade-offs** — the 2–4 non-obvious choices, each with a rejected alternative.
8. **Validation** — tests and benchmarks.
9. **Out of scope and open points.**

For large designs, deliver in stages: first 1–4 for validation with the user, then the rest. Fixing the conceptual model is cheap; fixing the contracts after they are written is not.
