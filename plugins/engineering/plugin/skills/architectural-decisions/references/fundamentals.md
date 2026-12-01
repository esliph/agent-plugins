# Fundamentals — Software Engineering Driven by Architectural Decisions

The skill's knowledge base and study material. Each section brings the concept, the problem it solves, an example and the limits of its application. Code examples use TypeScript because its syntax is compact and readable; the concepts are language-independent.

## Contents

1. Overview: engineering as decision-making
2. Architectural thinking and decomposition
    - 2.1 Conceptual modeling
    - 2.2 Architectural boundaries
3. Cohesion, coupling and responsibilities
    - 3.1 Cohesion
    - 3.2 Coupling and its forms
    - 3.3 Dependency direction and inversion
    - 3.4 Responsibility and autonomy
4. API and contract design
    - 4.1 Explicit contracts
    - 4.2 Fluent APIs and typestate
    - 4.3 Making invalid states unrepresentable
    - 4.4 Contract evolution
5. Package and module architecture
    - 5.1 Public API × internal implementation
    - 5.2 Dependencies between packages
    - 5.3 The consumer's perspective
6. Abstraction and complexity control
    - 6.1 Abstraction with a purpose
    - 6.2 Under- and overarchitecture
    - 6.3 Cost of abstractions
7. Architecture and performance
8. Trade-offs and justifying decisions
9. Experimental engineering
10. Principles
11. Disciplines involved
12. Quick glossary

---

## 1. Overview: engineering as decision-making

Software engineering is not applying known patterns nor producing code that works: it is a continuous process of investigation, modeling, abstraction, evaluation and decision that determines how a system is built, executed, maintained and evolved.

A useful way to think about it: **architecture is the set of decisions that are expensive to reverse.** A variable name is not architecture; a persisted data format, the direction of dependencies between packages and the shape of the public API are. The engineer's attention should be proportional to the reversal cost.

The properties in permanent tension:

- Cohesion × granularity
- Encapsulation × direct access
- Modularity × indirection cost
- Expressiveness × predictability
- Flexibility × simplicity
- Maintainability × performance
- Extensibility × complexity control

There is no universal optimum between them — there is the point suited to a problem, under specific constraints. That is why decisions need to be justified and recorded.

---

## 2. Architectural thinking and decomposition

Architectural thinking starts from the problem, not from technologies, frameworks or patterns. Before classes, interfaces or packages, you build a mental model: concepts, behaviors, responsibilities and relationships.

**Decomposing** is finding boundaries that organize complexity into understandable units. It is not distributing functions across files: a split is only good if it matches real responsibilities and produces coherent relationships.

Questions that guide decomposition:

- What is the real responsibility of this component?
- Does it belong to this module or another?
- Is there unnecessary coupling between these parts?
- Does the abstraction represent a real concept or anticipate a need?
- Who controls the lifecycle of this object?
- Which component should know the other?
- Does the dependency point in the right direction?
- Which responsibilities evolve independently?

**Practical heuristic — decomposition by reason for change:** group what changes together, separate what changes for different reasons. List plausible changes ("swap the payment provider", "add a new type of discount", "expose the same rule in a public API") and see how many components each one touches. Changes that touch many places indicate a badly positioned boundary.

### 2.1 Conceptual modeling

Represent the system's elements before implementing them:

- **Entities and concepts** — and the distinction between _values_ (defined by content, ideally immutable: `Money`, `DateRange`) and _identities_ (persist over time with mutable state: `Customer`, `Order`).
- **Behaviors and operations** — what happens, who triggers it.
- **States and transitions** — which states exist and which transitions are valid.
- **Responsibilities and dependencies.**
- **Execution flows** — including the error path.
- **Boundaries between subsystems.**

This step reduces artificial structures — classes that exist because "every system has a `Manager`", not because the domain calls for them.

### 2.2 Architectural boundaries

A boundary determines where one component's responsibility ends and another's begins. A good boundary lets you understand, modify or replace one part without knowing the implementation of the other.

Practical test: **what needs to be true on the other side for me to work?** If the answer is a short list of guarantees (a contract), the boundary is good. If it is "I need to know that internally it uses a `Map` and calls `flush()` before `close()`", the boundary leaks.

---

## 3. Cohesion, coupling and responsibilities

### 3.1 Cohesion

**Operational definition:** cohesion is how much the elements of a component change for the same reasons and collaborate toward the same purpose.

Grouping "related" methods is not enough — operations, state and dependencies need to make sense within the same context of responsibility.

Signs of low cohesion:

- Subsets of methods that use disjoint subsets of the fields (the class is two classes glued together).
- A generic name (`Utils`, `Helper`, `Manager`, `Common`) that doesn't describe a responsibility.
- Unrelated changes always touching the same file.

```ts
// Low cohesion: business rule, presentation and persistence together
class Invoice {
    items: Item[] = []
    customer: Customer
    taxRegion: string
    total(): Money {
        /* calculation rule */
    }
    toHtml(): string {
        /* presentation */
    }
    save(db: Database) {
        /* persistence */
    }
}
```

Splitting is not always the answer: in a small prototype, this class may be adequate. The problem appears when each responsibility starts evolving at different paces or by different people (the tax rule changes with legislation; the layout with design; the database with infrastructure).

Benefits of cohesion: understanding, locating behavior, isolating changes, testability, independent evolution, lower cognitive load.

### 3.2 Coupling and its forms

**Operational definition:** coupling is how much a change in one component forces changes in another.

Reducing coupling is not eliminating dependencies — systems need to collaborate. The goal is for dependencies to be **intentional, explicit and controlled**.

Forms of coupling, from the mildest to the strongest (inspired by Meilir Page-Jones's _connascence_ taxonomy):

| Form                                 | What needs to be agreed upon         | Example                                         |
| ------------------------------------ | ------------------------------------ | ----------------------------------------------- |
| Of name                              | Name of an operation                 | Calling `queue.push(x)`                         |
| Of type                              | Type of the data exchanged           | Function receives a `Vec2`                      |
| Of meaning                           | Interpretation of values             | `status === 3` means "paused"                   |
| Of position                          | Order of arguments or fields         | `createRect(10, 20, 30, 40)` — which is width?  |
| Of algorithm                         | Both sides use the same algorithm    | Hash computed the same way on client and server |
| Temporal / of execution              | Order of calls                       | `init()` before `start()`, or it breaks         |
| Of identity / shared state           | Reference to the same mutable object | Two modules mutating the same global collection |

The general rule: **convert strong forms into weak forms** (position → name with parameter objects; meaning → type with enums/union types; temporal → construction that delivers the object ready), and **keep strong forms inside small boundaries** (algorithm coupling inside a module is acceptable; between services, dangerous).

Central concerns:

- Explicit dependencies (injected or imported, never discovered through global state).
- Encapsulation of implementations.
- Dependency direction (§3.3).
- Preventing cycles.
- Minimizing the knowledge needed about the other side (Law of Demeter: talk to neighbors, not to neighbors of neighbors — `a.getB().getC().do()` couples you to the internal structure of `a` and `b`).

### 3.3 Dependency direction and inversion

**Rule:** dependencies should point from the more volatile to the more stable, and from details to policies.

- _Policies_: business/domain rules, what the system decides.
- _Details_: database, HTTP, filesystem, queues, third-party SDKs, serialization format.

When a policy needs to use a detail, **dependency inversion** places an interface on the policy's side, which the detail implements:

```ts
// domain/ — imports nothing from infra
export interface PaymentGateway {
    charge(orderId: OrderId, amount: Money): Promise<ChargeResult>
}
export class Checkout {
    constructor(private payments: PaymentGateway) {} /* ... */
}

// infra/ — depends on the domain, not the other way around
import type { PaymentGateway } from '../domain'
export class AcmePayGateway implements PaymentGateway {
    /* ... */
}
```

**Limit:** inversion has a cost (an interface, a composition point). It is justified when the policy lives longer than the detail, when there is more than one real implementation (including a test fake you actually use), or when the detail is volatile. An interface with one implementation, consumed in a single place, in the same package, rarely pays off.

### 3.4 Responsibility and autonomy

A component should have the autonomy to fulfill its purpose without depending on other components' internal details — not absolute independence, but collaboration through contracts. Architectural quality is measured by the tendency of **changes to stay within the boundaries of the components responsible for them**.

Check question: for the 5 most likely changes, how many components does each one touch? Ideally 1; 2 is acceptable if the boundary between them is a stable contract.

---

## 4. API and contract design

An API is designed for whoever consumes it, not for whoever implements it. It should express intentions, constraints and behaviors clearly.

Properties of a good API:

- **Expressive** — the consumer's code reads like their intent.
- **Predictable** — similar operations behave similarly; no surprise side effects.
- **Consistent** — uniform names, parameter order and error model.
- **Cohesive** — exposes one concept, not a bag of utilities.
- **Type-safe** — the compiler catches usage errors.
- **Hard to misuse** — the easy path is the correct one.
- **Independent of internal details** — doesn't force a representation.
- **Evolvable** — can grow without breaking consumers.

**Core technique:** write the consumer's code before the implementation. If the usage looks odd, the API is wrong — even if the implementation is elegant.

**Depth (Ousterhout, _A Philosophy of Software Design_):** a _deep_ module offers a lot of functionality behind a small interface; a _shallow_ module has an interface almost as complex as the implementation. Prefer deep modules — the interface is the cost every consumer pays; the implementation, only the maintainer.

### 4.1 Explicit contracts

A contract defines:

- Available **operations**.
- **Preconditions** — what must be true before the call (who guarantees it: the consumer).
- **Postconditions** — what will be true afterwards (who guarantees it: the component).
- **Invariants** — what is always true about the observable state.
- **Error model** — how failures are communicated (exception, `Result`, code, `std::expected`).
- **Non-functional guarantees** when relevant — complexity, thread-safety, whether it allocates, whether it is stable (order preserved).

The more of the contract lives in the **type system**, the less of it depends on documentation and discipline.

### 4.2 Fluent APIs and typestate

Fluent APIs favor reading and chaining — but fluency is not "every method returns `this`". The goal is for the sequence of calls to express the consumer's intent as a small language.

A well-designed fluent API:

- Expresses operations declaratively.
- Is consistent across operations.
- **Doesn't allow invalid intermediate states.**
- Is predictable (no hidden mutation when reusing the builder, or documented as immutable).
- Makes the flow of use understandable without knowing the implementation.

The classic mistake is the builder that allows `build()` without the required fields. **Typestate** solves it by encoding the state in the type:

```ts
// Builder states: what still needs to be provided
type NeedsTo = { readonly step: 'needs-to' }
type NeedsSubject = { readonly step: 'needs-subject' }
type Ready = { readonly step: 'ready' }

class EmailBuilder<S> {
    // Phantom type: without using S in the structure, TS structural typing would treat
    // EmailBuilder<A> and EmailBuilder<B> as the same type and the typestate would not work.
    declare readonly __state: S
    private constructor(private readonly fields: Partial<Email>) {}
    static create(): EmailBuilder<NeedsTo> {
        return new EmailBuilder({})
    }

    to(
        this: EmailBuilder<NeedsTo>,
        address: string
    ): EmailBuilder<NeedsSubject> {
        return new EmailBuilder({ ...this.fields, to: address })
    }
    subject(
        this: EmailBuilder<NeedsSubject>,
        text: string
    ): EmailBuilder<Ready> {
        return new EmailBuilder({ ...this.fields, subject: text })
    }
    body(this: EmailBuilder<Ready>, text: string): EmailBuilder<Ready> {
        return new EmailBuilder({ ...this.fields, body: text })
    }
    build(this: EmailBuilder<Ready>): Email {
        return this.fields as Email
    }
}

EmailBuilder.create()
    .to('ana@example.com')
    .subject('Report')
    .body('…')
    .build() // ok
// EmailBuilder.create().subject("Report").build();  // compile error: the recipient is missing
```

Cost: more complex types and less friendly error messages. It is justified when the usage error is common and expensive; for simple internal builders, runtime validation may be enough.

### 4.3 Making invalid states unrepresentable

If the type allows a meaningless state, someone will produce it.

```ts
// Allows { status: "loaded", data: undefined } and { status: "error", data: ... }
type Bad = {
    status: 'loading' | 'loaded' | 'error'
    data?: Data
    error?: Error
}

// Each state carries exactly what makes sense
type Good =
    | { status: 'loading' }
    | { status: 'loaded'; data: Data }
    | { status: 'error'; error: Error }
```

Equivalents in other languages: sum types/enums with data (Rust, Swift, Kotlin `sealed`, `std::variant` in C++), immutable _records_, strong types (`Meters` instead of `float`, `Email` instead of `string`) and constructors that validate invariants, making the invalid object impossible to build.

### 4.4 Contract evolution

Public contracts are commitments. Changing them affects all consumers, even with the implementation isolated.

- **Compatible changes**: adding an operation, adding an optional field, accepting broader inputs, returning narrower outputs.
- **Incompatible changes**: removing/renaming, adding a required parameter, narrowing inputs, changing semantics with the same signature (the worst, because the compiler doesn't warn).
- Use semantic versioning, explicit deprecation with a deadline and a migration path.
- **Hyrum's Law:** with enough users, every observable behavior becomes someone's dependency — including what isn't in the contract (iteration order, execution time, error messages). A minimal surface reduces this risk.

---

## 5. Package and module architecture

A package is an architectural unit with responsibilities, contracts, dependencies and limits — not a grouping of files.

A well-designed package has: a defined purpose, bounded responsibilities, an explicit public contract, an encapsulated implementation, controlled dependencies, little knowledge of the outside world and the ability to evolve independently.

### 5.1 Public API × internal implementation

Expose only what the consumer needs. Auxiliary structures, execution mechanisms and implementation decisions stay encapsulated.

Concrete mechanisms per ecosystem (examples):

- **JavaScript/TypeScript**: the `exports` field of `package.json` (prevents deep imports), an `index` as the only door, an `internal/` convention.
- **Java**: JPMS modules (`module-info.java` with selective `exports`), package visibility.
- **C#/.NET**: `internal` and `InternalsVisibleTo`, separate assemblies.
- **Python**: `__all__`, `_` prefix for private, `_internal` subpackage.
- **Go**: `internal/` directory (enforced by the compiler), lowercase identifiers.
- **Rust**: `pub`/`pub(crate)`, modules private by default.
- **C/C++**: public headers in `include/<lib>/`, details in `src/` or a `detail` namespace, PIMPL for ABI stability, C++20 modules.

### 5.2 Dependencies between packages

The architecture should make explicit who can depend on whom. Robert C. Martin's principles are useful as heuristics:

- **ADP (Acyclic Dependencies)** — the dependency graph between packages has no cycles. Cycles make packages evolve as one.
- **SDP (Stable Dependencies)** — depend in the direction of stability: packages many others depend on should change little.
- **SAP (Stable Abstractions)** — stable packages should be abstract (contracts), so they can be extended without changing.
- **CCP (Common Closure)** — classes that change together stay in the same package.
- **CRP (Common Reuse)** — don't force consumers to depend on what they don't use.

CCP and CRP pull in opposite directions (larger × smaller packages) — one more trade-off to decide by context.

### 5.3 The consumer's perspective

A package is evaluated from the inside (organization of responsibilities) and from the outside (usage experience, clarity of the contract, knowledge needed to use it well). An excellent implementation with a bad API is a bad package. Quality needs to exist on both sides.

---

## 6. Abstraction and complexity control

Abstraction controls complexity, but it needs to be conscious. Not every similar behavior should share an abstraction; not every future possibility justifies an interface; not every implementation needs to be extensible.

### 6.1 Abstraction with a purpose

An abstraction should solve a concrete problem. It may represent:

- A contract shared between real implementations.
- An architectural boundary (§2.2).
- A policy independent of mechanism.
- A replaceable mechanism (that actually gets replaced, at least in tests).
- A responsibility reused in more than one place.
- A relevant domain concept.

**Rule of three (heuristic):** with one case, write it concretely. With two, tolerate the duplication and observe what really varies. With three, abstract what varied — now with evidence. Duplication is cheaper than the wrong abstraction (Sandi Metz).

### 6.2 Under- and overarchitecture

**Underarchitecture** — missing structure:

- Excessively coupled components.
- Mixed responsibilities.
- Implicit dependencies (global state, uncovered singletons).
- Implementations impossible to replace or test in isolation.
- Low capacity to evolve: every change becomes surgery.

**Overarchitecture** — structure without function:

- Unnecessary interfaces.
- Layers that only forward calls.
- Premature generalizations.
- Indirections without benefit.
- Excessive cognitive complexity for the size of the problem.
- Extension points nobody extends.

Both fail for the same reason: the structure doesn't match the real problem. Recognition details in `signal-catalog.md`.

### 6.3 Cost of abstractions

Every abstraction costs:

- Indirection (for the reader and, sometimes, for the CPU).
- New concepts to learn.
- Implementation complexity.
- Navigation difficulty ("go to definition" leads to an interface).
- Runtime cost (dynamic dispatch, allocation, preventing inlining — see `performance.md` §3).
- More extension surface to keep compatible.

**The question is not whether the abstraction is possible, but whether the benefit justifies the cost.**

**Zero-cost abstractions** exist in some contexts (monomorphized templates and generics in native languages, types erased at compile time in languages with static-only typing) — but even they have cognitive and compilation costs.

---

## 7. Architecture and performance

Architectural decisions determine operational properties: memory, runtime cost, scalability. When performance matters, these properties take part in the design from the start — mainly because **the data representation tends to leak into the API**, and changing the API later is expensive.

Representation aspects: memory layout, spatial and temporal locality, sequential × scattered access, choice of structures, alignment, contiguity, cost of moving data.

Operational costs: indirections, allocations, GC pressure, call and dispatch cost, algorithmic complexity, access to shared state, synchronization, scheduling, vectorization (SIMD).

**Central trade-off:** a very well separated structure can introduce unnecessary costs; a highly optimized implementation can have coupling that makes maintenance unfeasible. The technique that usually reconciles both is **optimizing behind a stable boundary** — aggressive internal layout, an API that doesn't expose it.

**Big O is not real performance.** It describes growth; memory hierarchy, access pattern, branch prediction and allocations describe constants — and at realistic N the constants often dominate. A linear search in a contiguous array of 64 integers beats a `Map`. Technical details in `performance.md`.

---

## 8. Trade-offs and justifying decisions

There is no universally correct solution. Different decisions can be equally valid in different contexts; the work is evaluating alternatives by benefits, costs and consequences.

### 8.1 Main trade-offs

| You gain           | You pay with              | When to lean to the left side                    |
| ------------------ | ------------------------- | ------------------------------------------------ |
| Flexibility        | Simplicity                | Known and frequent axis of change                |
| Generalization     | Specialization            | Three or more real cases with clear variation    |
| Encapsulation      | Direct access             | Multiple or external consumers                   |
| Modularity         | Indirection cost          | Parts evolve at different paces or by different teams |
| Reuse              | Independence              | What is shared is stable and truly identical     |
| Expressiveness     | Predictability            | Rich domain, experienced consumers               |
| Extensibility      | Complexity                | Third-party extensions are a requirement         |
| Abstraction        | Control of implementation | Details are not performance-critical             |
| Local optimization | Global efficiency         | Rarely — prefer measuring the whole system       |
| Performance        | Ease of maintenance       | Hot path proven by profile                       |

### 8.2 Justification

A justified decision answers:

1. What problem it solves.
2. What constraints exist.
3. What alternatives were considered.
4. What benefits each one offers.
5. What costs and risks it introduces.
6. What consequences it will have for evolution.

Recording this (ADR — _Architecture Decision Record_, see `templates.md`) avoids automatic adoption of patterns and allows the decision to be revisited when the context changes.

### 8.3 Revisiting

Decisions are not permanent. Be willing to question abstractions, revise responsibilities, modify contracts, reorganize dependencies and abandon solutions that no longer serve. The architecture evolves with the knowledge about the system. How to do this without breaking everything: `flow-evolution.md`.

---

## 9. Experimental engineering

A decision is not correct because it seems theoretically adequate. Whenever possible, its properties should be confronted with the real implementation — turning hypotheses into evidence.

### 9.1 Investigation cycle

1. Identify the problem or need.
2. Understand properties and constraints.
3. Formulate a solution hypothesis.
4. Evaluate alternatives.
5. Implement.
6. Verify the behavior.
7. Measure, when there is a performance hypothesis.
8. Compare with the expectation.
9. Revise the decision according to the evidence.

### 9.2 Tests and structural validation

Tests verify whether components respect contracts. Beyond functional behavior, validate architectural properties:

- Isolation (is the component testable without the whole system?).
- Consistency of the contracts.
- Behavior in the face of invalid states.
- Independence from implementations (does the test pass with an alternative implementation?).
- Correctness of interactions between modules.
- Dependency rules checked automatically (e.g.: ArchUnit in Java, dependency-cruiser in JS/TS, import-linter in Python, lint or build system rules in other languages).

### 9.3 Benchmarks and measurement

Controlled conditions and representative scenarios. Observe latency, throughput, memory, allocations, variability, scalability with N and the influence of data structures. Detailed methodology in `performance.md` §5.

The code is not only the product: it is the instrument to validate decisions and deepen understanding.

---

## 10. Principles

1. **Understand before implementing** — the implementation is a consequence of understanding, not the method for discovering the structure by trial.
2. **Responsibilities before abstractions** — first what each part does; then what organizes it.
3. **Contracts above implementations** — the implementation changes; the guarantees to consumers are preserved.
4. **Abstractions justify their existence** — without an identifiable benefit, there is no new complexity.
5. **Dependencies are intentional** — each one is an understood and justified architectural relationship.
6. **Performance is part of design** — operational cost considered at conception.
7. **Decisions are revisable** — continuous refinement is part of the process.
8. **Evidence complements intuition** — intuition formulates hypotheses; tests and measurements validate them.

---

## 11. Disciplines involved

| Discipline              | Main concern                                         |
| ----------------------- | ---------------------------------------------------- |
| Software architecture   | Structure, boundaries, dependencies                  |
| Domain engineering      | Correct representation of concepts and behaviors     |
| Software design         | Cohesion, encapsulation, responsibilities            |
| API design              | Contracts, expressiveness, usage experience          |
| Component engineering   | Modularity, reuse, independence                      |
| Performance engineering | Operational cost, memory, execution                  |
| Algorithm analysis      | Complexity and computational efficiency              |
| Experimental engineering| Hypotheses, tests, benchmarks, validation            |

---

## 12. Quick glossary

- **ADR** — short record of an architectural decision with context, alternatives and consequences.
- **AoS / SoA** — _Array of Structures_ (an array of objects) / _Structure of Arrays_ (one array per field).
- **Branch by abstraction** — migration by introducing an abstraction that lets you swap the implementation gradually.
- **Connascence** — a measure of coupling: two elements are connascent if changing one requires changing the other.
- **Contract** — a component's operations, pre/postconditions, invariants and error model.
- **Deep module** — module with a small interface and a lot of functionality.
- **Dependency inversion** — the policy defines the interface; the detail implements it.
- **Law of Demeter** — an object should talk only to its immediate collaborators.
- **Hyrum's Law** — every observable behavior becomes someone's dependency.
- **Strangler fig** — replacing a system by growing the new one around the old one until the old one can be removed.
- **Typestate** — encoding an object's state in its type, so that invalid operations don't compile.
