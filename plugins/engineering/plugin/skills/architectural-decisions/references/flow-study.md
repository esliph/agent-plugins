# Flow E — Study and conceptual questions

Use when the user wants to understand, not decide: "what is…", "what's the difference between…", "why do people say that…", "I want to study…", "ask me questions about…".

The goal is to build a **mental model that transfers** to new cases — not a definition to memorize. An architectural concept has only been understood when the person can recognize it in code they have never seen and say when it does _not_ apply.

## Steps

### 1. Identify the level and the gap

From the shape of the question, estimate what the person already knows. "What is coupling?" and "does temporal coupling count as data coupling?" call for answers at very different levels. Don't explain what the question shows they already master.

### 2. Answer in layers

1. **Operational definition** — one or two sentences that let you _recognize_ the concept, not just name it. E.g.: "Cohesion is how much the elements of a component change for the same reasons" is more useful than "the degree of relationship between internal elements".
2. **The problem the concept solves** — why someone invented this idea; what pain it prevents.
3. **Minimal contrasting example** — two short versions of code: one that violates, another that respects. The contrast teaches more than an isolated example.
4. **Limits and trade-offs** — when applying the concept makes the system worse. Every design principle has a point of excess (see overarchitecture in `fundamentals.md` §6.2).
5. **Connections** — how the concept relates to its neighbors (cohesion ↔ coupling; contract ↔ encapsulation; abstraction ↔ indirection cost ↔ performance).

For quick questions, layers 1, 3 and 4 are enough.

### 3. Use the knowledge base

`fundamentals.md` is the reference text; `performance.md` covers the operational side; `signal-catalog.md` brings examples of how the concepts appear as symptoms in real code. Use them as a source, but explain in your own words and adapt to the context of the question.

When a concept has an established name in the literature (SOLID, Law of Demeter, Connascence, Robert Martin's package principles, Ousterhout's Deep Modules), mention the name and origin so the person can go deeper — and say where the idea is controversial.

### 4. Check understanding (when it is study, not a one-off question)

If the user is studying ("I want to learn", "quiz me", study track), end with 1–3 application questions, not memorization ones:

- "In this snippet, which requirement change would touch the most files, and what does that say about cohesion?"
- "This interface has one implementation. In what scenario would it be justified?"

Offer the answer only after their attempt, if they want to practice.

### 5. Study track (when requested)

When the user asks for a study plan, order by conceptual dependency:

1. **Decomposition and modeling** — responsibilities, concepts, states (`fundamentals.md` §2).
2. **Cohesion and coupling** — including forms of coupling and direction of dependencies (§3).
3. **Contracts and APIs** — pre/postconditions, invariants, types that prevent errors, evolution (§4).
4. **Modules and packages** — boundaries, public API, dependency principles between packages (§5).
5. **Abstraction and its cost** — when to generalize, under/overarchitecture (§6).
6. **Performance as design** — memory hierarchy, data layout, cost of abstractions (`performance.md`).
7. **Decision and validation** — trade-offs, ADRs, experimentation (§8–9).

For each stage, suggest a practical coding exercise (e.g.: "implement the same set of records in AoS and SoA in the language you use and measure an aggregation over a single field for N = 10³…10⁶").

## Output

- One-off question: direct answer with operational definition, contrasting example and limit. Prose, a few paragraphs.
- Study of a topic: layers 1–5 + check questions.
- Track: sequence with goal, reading (section of the base) and exercise per stage.
