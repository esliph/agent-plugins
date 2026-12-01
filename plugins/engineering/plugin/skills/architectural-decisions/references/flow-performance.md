# Flow D — Performance investigation and decision

Use when the request involves computational cost: slowness, optimization, choosing a data structure for performance, memory layout, allocations, GC, parallelism, or benchmark design.

The principle: **performance is a measured property, not an argued one.** Structural analysis generates ordered hypotheses; measurement decides. Supporting technical knowledge is in `performance.md`.

## Steps

### 1. Define what "fast" means here

- **Metric**: latency (p50, p99?), throughput, time per batch/iteration, peak memory, number of allocations, startup time.
- **Target**: a number or budget (e.g.: p99 ≤ 50 ms per request, or process 10⁷ records in under 30 s). Without a target, optimization has no stopping criterion.
- **Representative scenario**: real data size, real distribution, target hardware/runtime.

If the user doesn't know where the cost is, the first step is profiling, not optimizing.

### 2. Locate the cost before proposing changes

- With a profile available: identify the hot spots (CPU self time, allocations, GC pauses).
- Without a profile: say how to get one (tools per ecosystem in `performance.md` §5.3) and, meanwhile, do structural analysis.
- Amdahl's rule: a section that takes 5% of the time limits the total gain to 5%, however much it is optimized. Say so when the user is focused on the wrong place.

### 3. Generate ordered cost hypotheses

Go through the cost sources in the order in which they typically dominate (details in `performance.md`):

1. **Algorithm** — accidental complexity (O(n²) from a linear search inside a loop, avoidable recomputation, missing query cache).
2. **Access pattern and layout** — scattered traversal, pointers/objects spread across the heap, cold fields mixed with hot ones, AoS where access is per field.
3. **Allocations** — temporary objects on the hot path, closures, intermediate arrays (`map/filter`), strings.
4. **Indirection and dispatch** — virtual/megamorphic calls in a tight loop, preventing inlining and vectorization.
5. **Branching** — unpredictable branches on random data.
6. **Synchronization and scheduling** — contention, false sharing, task granularity.

For each hypothesis: the mechanism (why it would cost), the signal that would confirm it in the profile, and the expected order of magnitude **[hypothesis]**.

### 4. Design the experiment

For each relevant hypothesis, a minimal benchmark that isolates it:

- Compare the current version with the proposed one **in the same harness**, same data, same machine.
- Warm up the runtime (JIT) and discard the first iterations; with optimizing compilers, prevent dead code elimination (see `performance.md` §5.2).
- Vary N on a logarithmic scale (10³, 10⁴, 10⁵, 10⁶) — regime changes show up when the data leaves L1/L2/L3.
- Repeat and report median and spread; a difference smaller than the variability is not a difference.
- Also measure the secondary metric (memory, allocations) so you don't trade one cost for another without knowing.

Use the "Benchmark plan" template from `templates.md` when the experiment is part of the deliverable.

### 5. Propose the change considering the architectural cost

Every optimization has a design cost. State explicitly:

- What the optimization does to the API and to encapsulation (does it expose internal layout? does it force consumers to change?).
- Whether it can be contained behind a stable boundary (e.g.: internal columnar storage with a per-record query API).
- Whether the expected gain justifies the maintenance cost, given the budget from step 1.

An optimization that takes the system from 3 ms to 1 ms when the budget is 4 ms may not be worth the loss of readability.

### 6. Interpret results (when the user brings numbers)

- Check the methodology before accepting the conclusion (warm-up, DCE, representative data, variance).
- Explain the result through the mechanism, not just the number. A speedup without an explanation doesn't transfer to another case.
- If the result contradicts the hypothesis, say so and revise the mental model — that is the most valuable part of the experiment.
- Compute speedup as `t_old / t_new` and make clear which metric it refers to.

## Output

1. **Conclusion or main hypothesis** on the first line.
2. **Where the cost is** (or how to find out).
3. **Ordered hypotheses** with mechanism and order of magnitude.
4. **Experiment** to confirm.
5. **Proposed change** with architectural impact.
6. **Stopping criterion** — when to stop optimizing.
