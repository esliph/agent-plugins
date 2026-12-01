# Catalog of architectural signals

Symptoms that appear in real code, organized for reviews (flow B) and for study. Each signal brings: how to recognize it, the question that separates a real problem from a false positive, and the typical intervention.

**Usage rule:** a signal is a reason to investigate, not a verdict. Always answer the key question before recording a finding.

## Contents

- A. Signals of underarchitecture (missing structure)
- B. Signals of overarchitecture (structure without function)
- C. Signals in contracts and APIs
- D. Signals in dependencies and packages
- E. Signals of operational cost

---

## A. Underarchitecture

### A1. God class / sink module

- **Recognize:** file much larger than its neighbors; generic name (`AppManager`, `CoreService`, `utils`); imports from almost the whole system; many reasons to change.
- **Key question:** how many unrelated changes in the last period touched this file?
- **Intervention:** group methods by the fields they use (clusters) and extract each cluster with its named responsibility; start with the cluster that changes the most.

### A2. Global state / uncovered singleton

- **Recognize:** `AppState.instance`, mutable global or module variables, static contexts; functions that read state they don't receive as a parameter.
- **Key question:** can this component be tested or instantiated twice (e.g.: two tenants in the same process, tests in parallel)?
- **Intervention:** make the dependency explicit (parameter or constructor injection); keep a single composition point that creates and wires the instances.

### A3. Shotgun surgery

- **Recognize:** adding a concept (a new item type, a new field) requires editing many files, often with a `switch` over the same enum in several places.
- **Key question:** is this variation frequent and will it continue?
- **Intervention:** concentrate the variation in one place — data table, type registry, polymorphism — choosing by frequency and by who adds the cases (developers vs. business/operations team).

### A4. Domain logic in the wrong place

- **Recognize:** business rules inside HTTP handlers, UI components, framework callbacks; the same rule reimplemented in two places.
- **Key question:** can the rule be tested without starting the UI, the server or the framework?
- **Intervention:** extract the rule into pure domain functions/objects; the edge only translates input and output.

### A5. Implicit temporal coupling

- **Recognize:** "you need to call `init()` first", "`load()` after `configure()`"; objects that exist in a half-ready state.
- **Key question:** is there a valid use of the object before full initialization?
- **Intervention:** construction that delivers the object ready (async factory, constructor with all dependencies), or typestate.

### A6. Data without an owner

- **Recognize:** several components mutate the same array/object; update-order bugs; nobody can say who guarantees the invariant.
- **Key question:** who is responsible for keeping this data valid?
- **Intervention:** one owner per piece of data; the others request changes through operations (command, event) or read an immutable view.

---

## B. Overarchitecture

### B1. Single-implementation interface

- **Recognize:** `IFoo` + `FooImpl`, one consumer, no second implementation (not even a test fake in use).
- **Key question:** what present problem does this interface solve? Package boundary? Dependency inversion of a volatile detail? A mock that is actually used?
- **Intervention:** if none, use the concrete class. Extracting the interface later is an automatic and cheap refactoring; keeping it unused is a permanent cost.

### B2. Pass-through layer

- **Recognize:** `Controller → Service → Repository → DAO` where the intermediate layers only forward arguments to the next one.
- **Key question:** what decision or transformation does each layer make?
- **Intervention:** merge layers without a responsibility of their own; keep only those that isolate something that changes independently.

### B3. Speculative generalization

- **Recognize:** parameters, generics, hooks and settings no caller uses; `options` with 15 fields and 2 used; "I made it generic in case…".
- **Key question:** is there a second concrete case today?
- **Intervention:** remove what has no use; record the possibility in a note if relevant. Generalize with the second or third real case (rule of three).

### B4. Pattern for the pattern's sake

- **Recognize:** a Factory that creates a single type, a Strategy with one strategy, an Observer with one observer, a Visitor over a two-type hierarchy.
- **Key question:** would the code be harder to understand or change without the pattern?
- **Intervention:** replace it with the direct form (a function, a `switch`, a call).

### B5. Excessive fragmentation

- **Recognize:** dozens of 10-line files; understanding one flow requires opening 12 files; shallow modules (interface as large as the implementation).
- **Key question:** do these parts change independently?
- **Intervention:** consolidate into deeper modules grouped by reason for change.

### B6. Premature microservices / packages

- **Recognize:** physical separation (published packages, networked services) between parts that always change together and belong to the same team.
- **Key question:** is there a need for independent deployment, versioning or scaling?
- **Intervention:** modules with clear boundaries inside the same artifact; separate physically when the need appears.

---

## C. Contracts and APIs

### C1. Representable invalid state

- **Recognize:** optional fields that depend on each other; boolean flags combinable into impossible states (`isLoading && isError`).
- **Key question:** how many combinations of the type are legitimate states?
- **Intervention:** discriminated union / `std::variant`; one type per state (`fundamentals.md` §4.3).

### C2. Primitive obsession

- **Recognize:** swappable `userId: string, orderId: string`; `float` for meters, seconds and pixels; `createRect(10, 20, 30, 40)`.
- **Key question:** would the compiler catch two swapped arguments?
- **Intervention:** strong types/branded types; named parameter objects.

### C3. API that leaks implementation

- **Recognize:** returning the internal `Map`, exposing the array for mutation, third-party types (ORM, SDKs, frameworks) in the public signature.
- **Key question:** can the internal structure be swapped without changing the consumers?
- **Intervention:** return read-only views, iterators or copies; own types at the boundary.

### C4. Builder/fluent API that doesn't protect

- **Recognize:** `build()` available without required fields; methods that return `this` and mutate the same object reused elsewhere.
- **Key question:** which usage error does the compiler let through?
- **Intervention:** typestate, or required parameters at the start (`Email.to("ana@example.com")...`), or an immutable builder.

### C5. Inconsistent error model

- **Recognize:** some functions throw, others return `null`, others `{ ok: false }`.
- **Key question:** does the consumer know, from the signature, how each operation fails?
- **Intervention:** choose one model per layer and document it; convert at the boundaries.

### C6. Silent semantic change

- **Recognize:** same signature with different behavior across versions (unit changed, order changed, became internally asynchronous).
- **Key question:** does any consumer depend on the previous behavior (Hyrum's Law)?
- **Intervention:** a new operation with a new name; deprecate the old one.

---

## D. Dependencies and packages

### D1. Dependency cycle

- **Recognize:** A imports B which imports A (directly or transitively); circular import errors; fragile initialization order.
- **Key question:** which of the two directions is the legitimate one?
- **Intervention:** extract what both need into a third module; or invert one of the dependencies with an interface on the stable side.

### D2. Domain depending on a detail

- **Recognize:** `domain/` importing from `infra/`, `http/`, `db/` or third-party SDKs.
- **Key question:** does the business rule need to change when the transport/database changes?
- **Intervention:** dependency inversion (`fundamentals.md` §3.3).

### D3. Deep import

- **Recognize:** `import { x } from "lib/src/internal/helpers/x"`.
- **Key question:** should this symbol be public?
- **Intervention:** export it through the public API or move the need; block deep imports with `exports` in `package.json` or lint rules.

### D4. Growing "common/shared" package

- **Recognize:** a package everyone depends on that changes all the time, mixing unrelated concepts.
- **Key question:** do these items change together?
- **Intervention:** split by concept; move each item close to whoever uses it, if there is only one consumer.

---

## E. Operational cost

### E1. Allocation on the hot path

- **Recognize:** `map/filter`, spread, closures, `new` inside hot loops or paths executed on every high-frequency request.
- **Key question:** does the profile show relevant GC or malloc?
- **Intervention:** reused buffers, explicit loops, pools, arenas.

### E2. Hidden linear search

- **Recognize:** `array.find/includes/indexOf` inside another loop over data that grows.
- **Key question:** what is the realistic N, and does it grow?
- **Intervention:** index (`Map`/`Set`), pre-sorting, or cached query. For small, fixed N, it may be the best choice — measure.

### E3. Object per element where processing is in batch

- **Recognize:** thousands or millions of objects with a few numeric fields traversed repeatedly; collection of pointers to polymorphic objects with a virtual call in a loop.
- **Key question:** how many fields of each object does each operation read?
- **Intervention:** SoA, hot/cold splitting, per-collection dispatch (`performance.md` §2–3).

### E4. Megamorphic polymorphism

- **Recognize:** a loop calls the same method on objects of many different classes/shapes.
- **Key question:** does the loop need to be heterogeneous, or can it be grouped by type?
- **Intervention:** group by type and iterate each group; in JIT runtimes, keep objects with the same shape/layout.

### E5. Recomputed query

- **Recognize:** on every cycle or request, it filters all records to find "the ones that have X and Y".
- **Key question:** how often does the result change compared to how often it is queried?
- **Intervention:** cached query with incremental invalidation.
