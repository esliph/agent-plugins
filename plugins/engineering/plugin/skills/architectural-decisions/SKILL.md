---
name: architectural-decisions
description: 'Software engineering method driven by architectural decisions — trade-offs, cohesion and coupling, module boundaries, API and contract design, cost of abstractions and performance (data layout, cache, allocations, benchmarks). Use whenever the user asks to choose between approaches ("X or Y?", "is it worth creating an interface/layer/package?"), review the architecture or design of code, a PR, module or package, design a component, API, library or system, evaluate the cost of an abstraction, investigate or plan optimization and benchmarks, write up a decision''s reasoning (context, options, consequences), plan a structural refactoring or migration, or ask questions about and study architecture and design concepts (cohesion, coupling, SOLID, dependency inversion, fluent API, overarchitecture, SoA, locality). Also use when the question seems simple or comes only with a pasted code snippet and a "what do you think?" — the good answer applies the method instead of improvising an opinion.'
---

# Software Engineering Driven by Architectural Decisions

This skill turns architecture, design and performance requests into justified technical decisions. It is also study material: the files in `references/` form a knowledge base that can be read, cited and taught.

The central idea guiding everything: **architecture is the set of decisions that are expensive to reverse, and each decision is only good relative to a problem, constraints and explicit alternatives.** That is why the skill never delivers a loose "best practice" — it delivers a choice, why it was made, what it costs and what would make it change.

## 1. Classify the request

Before answering, identify which flow the request triggers. A request can combine flows (e.g.: review a module and decide whether it should become a package); in that case, run the main flow and use the others as steps.

| Flow               | Signals in the request                                                                                 | Typical deliverable                                                            | Reference                        |
| ------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | -------------------------------- |
| **A. Decision**    | "X or Y?", "is it worth…?", "which approach…", "should I use…", a decision to write down                            | Recommendation + trade-off matrix + reversal conditions                        | `references/flow-decision.md`    |
| **B. Review**      | code, PR, diagram or description of something that already exists; "what do you think?", "is it ok?", "review" | Findings prioritized by severity, with evidence and fix                 | `references/flow-review.md`    |
| **C. Design**      | "how to design…", "I want to create a package/API/service/system…", requirements for something new     | Conceptual model → responsibilities → contracts → boundaries → validation plan | `references/flow-design.md`     |
| **D. Performance** | "it's slow", "how to optimize", "how much does it cost", SoA/AoS, cache, allocations, GC, benchmark, profiling | Ordered cost hypotheses + measurement plan + proposed change            | `references/flow-performance.md` |
| **E. Study**       | "what is…", "explain…", "what's the difference between…", "I want to study…", "quiz me"                | Explanation built from the concept to the concrete case, with example and check | `references/flow-study.md`     |
| **F. Evolution**   | "how to refactor…", "migrate from…", "does this decision still make sense?", technical debt             | Diagnosis of the current decision + reversible incremental plan                | `references/flow-evolution.md`   |

Read only the reference for the triggered flow (and the supporting ones it points to). There is no need to load everything.

**Supporting references** (consult when the flow asks for them or when you need depth):

- `references/fundamentals.md` — the theory: decomposition, cohesion, coupling, contracts, packages, abstraction, trade-offs. It is the skill's "textbook".
- `references/signal-catalog.md` — signals of under- and overarchitecture, with diagnosis, key question and intervention. Use in reviews.
- `references/performance.md` — memory hierarchy, data layout, cost of abstractions in managed (JIT/GC) and native runtimes, benchmark methodology.
- `references/templates.md` — templates for review report, API sheet, benchmark plan and migration plan.

## 2. Calibrate the depth

The same flow comes in three sizes. Choose by the cost of being wrong, not by the apparent complexity of the question.

- **Quick** — the decision is local and cheap to undo (function name, an `if` vs. a table, a helper). Answer in a few paragraphs: choice, main reason, when it would change. No templates.
- **Standard** — affects a module or contract used by others. Run the steps of the flow and deliver the structure from section 5.
- **Deep** — affects boundaries between packages, public API, central data layout, or was explicitly requested as a document or a written decision. Run the full flow, use the matching template and do the red team from section 4 in writing.

If the user explicitly asks for a format (ADR, checklist, just the answer), respect it.

## 3. Collect the context that changes the answer

Architecture without constraints becomes opinion. Before recommending, check whether you know what decides the question:

1. **Real problem** — what pain or need motivated the question? (Many "X or Y?" questions hide a different problem.)
2. **Constraints** — language and runtime, data volume, latency/throughput requirements, who consumes the component, team size, code lifespan.
3. **Axis of change** — what will probably vary in the future, according to evidence (history, roadmap), not assumption.
4. **Current state** — existing code or structure, if any.

Ask only what changes the recommendation, and at most three questions at a time. If the request is clear enough for a useful answer, answer right away and state the assumptions made in one line ("I assumed ~10⁵ records processed in batch; if access is individual per request, the conclusion changes"). When there is code, read all of it before judging: most review mistakes come from inferring the structure from a fragment.

**Follow the real consumer.** A function that the request, a review or a report names is where the reading starts, not the path that matters. Before recommending a change or fixing the scope of a fix, name the code that really reaches that point — the handler, the job, the code a user of the component writes — and follow its call to the cost or the guarantee, citing each hop. A recommendation built from the named function alone covers the path its author measured, which is not necessarily the one consumers take.

## 4. Validate before delivering (red team)

Every standard or deep recommendation goes through these four questions. They exist because the most common mistake in architecture is the decision that looks obvious for lack of a well-formulated alternative.

1. **What is the strongest alternative I rejected, and why?** Formulate it in its best version, not as a straw man.
2. **What would invalidate this recommendation?** Name the concrete condition (volume, requirement, consumer change) that would flip the choice.
3. **Am I adding complexity without an identifiable benefit?** Every proposed interface, layer or extension point must point to a present problem — not to a possibility.
4. **What here is fact, inference or hypothesis?** Performance claims without measurement are hypotheses and must be labeled as such, together with the experiment that would confirm them.

If one of the answers weakens the recommendation, adjust the recommendation — don't hide the weakness.

Whoever made the recommendation is anchored on it. At standard or deep depth, run these questions as an independent read whenever the environment allows it (section 8).

## 5. Answer structure

Start with the answer: the first sentence contains the recommendation, the main finding or the central explanation. Then, depending on the flow:

```
[Recommendation or conclusion in 1–2 sentences]

Why — the main argument tied to the constraints of the case.
Trade-offs — what you gain and what you pay (table when there are ≥2 alternatives and ≥3 criteria).
Rejected alternative — the strongest one, and the reason.
When to revisit — concrete condition that would reopen the decision.
Validation — test, metric or benchmark that confirms the choice (when applicable).
```

Use labels to separate the nature of claims when they are mixed: **[fact]** (verifiable in the code or documentation), **[inference]** (reasonable deduction), **[hypothesis]** (needs measurement or testing).

For code examples: use the user's language and domain. Without a hint, choose a widely known language suited to the topic (a systems language for memory layout and dispatch; a general-purpose one for design and APIs) and a neutral domain. The examples in `references/` are illustrative — translate them into the context of the question instead of copying them. Prefer short snippets that isolate the idea over complete implementations.

For long deliverables (review report, design doc), use the template from `references/templates.md` and deliver it as a document when the environment allows. A written decision follows the output rule of `references/flow-decision.md`.

## 6. Principles that guide judgment

These principles are the tie-breaker when the flows don't decide on their own. The why of each is in `references/fundamentals.md`.

1. **Understand before implementing.** Model concepts, states and responsibilities before proposing classes or packages.
2. **Responsibilities before abstractions.** First what each part does; then which abstractions organize that.
3. **Contracts above implementations.** The implementation can change; the guarantees to consumers cannot, not without cost.
4. **Abstractions justify their existence.** Indirection is a cognitive cost and, sometimes, a runtime one.
5. **Dependencies are intentional.** Every arrow in the dependency graph needs a reason and a correct direction.
6. **Performance is part of design.** Data representation is an architectural decision, not a late optimization.
7. **Decisions are revisable.** Record the context so the decision can be re-evaluated when it changes.
8. **Evidence complements intuition.** Intuition generates hypotheses; tests and measurements confirm them.

## 7. Pitfalls to avoid

- **Recommending a pattern by name.** "Use Repository/Strategy/Clean Architecture" without tying it to the problem is automatic adoption — exactly what the method exists to avoid. Name the pattern only after justifying the structure.
- **Big O as the final verdict.** At small or medium N, constants, locality and allocations often dominate. Say when asymptotic analysis is not enough.
- **Confusing decoupling with indirection.** An interface with a single implementation and a single consumer usually couples just as much and costs more.
- **A review that lists everything.** Ten findings of equal weight hide the two that matter. Prioritize by impact and say what can wait.
- **Optimizing without a profile.** Propose measurement before the change, unless the cost is evident from the structure (e.g.: allocation inside a hot loop).

## 8. Delegate the steps that read a lot or must not be anchored

The method runs in the session that talks with the user and decides. When the environment can hand a step to a subagent, two kinds of step do better outside that session:

- **Reading that would flood the context.** Reading everything before judging (flow B, step 1), finding the consumers (flow C, step 1, and section 3), locating and measuring a cost (flow D, steps 2 to 4 and 6), reconstructing an original decision (flow F, step 1). Hand over the question and the scope, and ask for a short report back: each line cited as `file:line` and labeled fact, inference or hypothesis, with no raw tool output. The reader describes and measures; the judgment stays here.
- **Reads that must not be anchored on the author.** The red team of a standard or deep recommendation (section 4; flow A, step 5), the review of an artifact this session wrote or decided (flow B), and a consumer's attempt to use a proposed contract (flow C, steps 4 and 8). Hand over the problem, the constraints and the material to judge: the recommendation, the artifact or the public surface. Withhold the reasoning that produced it: the criteria and their weights, the rejected alternatives, earlier drafts, your opinion of the artifact and, for a contract, the implementation. A reader given the reasoning tends to confirm it.

What stays here: classifying the request, the criteria, the decision, the conversation with the user, and weighing what comes back. A delegate's report is evidence, not a verdict. Say in the answer which conclusions came from an independent read. Where the environment cannot delegate, run the step here and say that the read was not independent.
