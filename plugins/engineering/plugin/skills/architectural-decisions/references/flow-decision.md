# Flow A — Decision between alternatives

Use when the user needs to choose: "X or Y?", "is it worth creating…?", "which structure/pattern/organization to use?", or asks for a decision to be written down.

The goal is not to elect the "best in general" option, but the option that best serves **this** problem under **these** constraints — and to record what would make the choice change.

## Steps

### 1. Reframe the problem behind the question (internally)

Choice questions often arrive with the solution already embedded. "Should I use inheritance or composition?" may actually be "how do I vary shipping cost rules per carrier without duplicating code?". Identify:

- What pain or need generated the question.
- What property the user is trying to obtain (flexibility, performance, readability, isolation of change).
- Whether the alternatives presented cover the solution space or a relevant option is missing (including "do nothing" / "keep it simple").

If the real problem differs from the stated one, say so on the first line of the answer.

### 2. Gather the decisive constraints

The ones that most often flip the decision:

- **Scale and frequency**: how many elements, how many calls, on which path (hot/cold).
- **Consumers**: who uses the component, how many, whether they are in the same repository (cheap change) or outside (expensive change).
- **Likely axis of change**: what varied in the past and what the roadmap indicates will vary.
- **Reversal cost**: is the decision local (an afternoon refactor) or structural (public API, persisted format, central data layout)?
- **Runtime and language**: the cost of an abstraction in a compiled native language (inlining, monomorphized templates/generics) differs from its cost in a managed runtime (JIT, GC, dynamic dispatch).

### 3. Define criteria before evaluating

Choose 3 to 6 criteria derived from the constraints — not a generic list. Use the trade-off table in `fundamentals.md` §8 as a source of dimensions (flexibility × simplicity, encapsulation × direct access, modularity × indirection cost etc.).

Assign implicit weight: say which criterion dominates and why. A matrix without a hierarchy of criteria decides nothing.

### 4. Evaluate each alternative

For each option:

- **Main benefit** with respect to the criteria.
- **Main cost** (cognitive, runtime, evolution).
- **Risk**: what goes wrong if the premise fails.
- **Consequence for evolution**: what becomes easier and what becomes harder later.

When it helps, show a short code sketch of each alternative at the point where they differ — the concrete comparison often resolves what the abstract one doesn't.

### 5. Decide and run the red team

Pick one. If there is a real tie, say which fact would break it and how to obtain it (measure, ask a consumer, prototype).

Apply the four questions from section 4 of SKILL.md; at standard or deep depth, as an independent read when the environment allows it (SKILL.md section 8). In decisions with a performance hypothesis, include the minimal experiment that confirms it (see `flow-performance.md` §4).

### 6. Record the revisit conditions

Every decision ends with the concrete trigger that reopens it: "If the number of carriers exceeds ~20 or the operations team needs to register rules without a deploy, migrate the rules to data-driven configuration."

## Output

- **Quick**: choice + dominant reason + revisit trigger, in prose.
- **Standard**: structure from section 5 of SKILL.md, with a trade-off table.
- **Deep / written decision**: shape the decision with the ADR template the project keeps with its decision records, and ask for it to be recorded there. Do not create the record file or choose its number: filing, numbering and the links to other records belong to whoever keeps those records. Without a template in the project, deliver the decision's content — context, options, dominant criterion, consequences, revisit condition — and say the project has no record format yet.

## Condensed example

> **Question:** "In the registration module, should input validation throw exceptions or return a `Result` type?"
>
> **Answer (opening):** Return `Result` for expected validation failures and reserve exceptions for unexpected failures (bug, unavailable infrastructure). Invalid input is a normal domain outcome: the caller needs to handle it, and the return type makes that visible in the signature instead of relying on documentation.
>
> **Trade-off:** `Result` makes caller code more verbose and requires a convention for propagating errors across layers; exceptions are more concise, but the error flow becomes invisible in the contract.
>
> **Rejected alternative:** typed exceptions for everything. It is coherent and idiomatic in several ecosystems, but it mixes business errors with technical failures and lets an expected case reach the edge of the system unhandled.
>
> **When to revisit:** if the rest of the codebase and the libraries used are strongly exception-oriented, the conversion cost at each boundary may outweigh the gain — in that case, standardize domain exceptions with a central handler.
