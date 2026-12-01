# Performance as a design decision

Technical knowledge supporting flow D and the performance sections of the other flows. The numbers are typical orders of magnitude for recent x86/ARM hardware — they are for reasoning, not a substitute for measurement.

## Contents

1. Memory hierarchy and why it dominates
2. Data representation: AoS, SoA, AoSoA and the like
3. Cost of abstractions by runtime type
4. High-performance architectural patterns
5. Benchmark methodology
6. Quick cost checklist

---

## 1. Memory hierarchy and why it dominates

| Level    | Typical latency              | Typical size         |
| -------- | ---------------------------- | -------------------- |
| Register | ~0 cycles                    | —                    |
| L1       | ~4 cycles (~1 ns)            | 32–64 KB per core    |
| L2       | ~12–15 cycles                | 256 KB–2 MB          |
| L3       | ~40–60 cycles                | several MB, shared   |
| DRAM     | ~200–300 cycles (~80–100 ns) | GB                   |

Practical consequences:

- **The unit of transfer is the cache line (64 bytes).** Reading one `float` brings its 15 neighbors. If you use the neighbors, the read was almost free; if not, you wasted bandwidth.
- **Sequential access is predictable**: the hardware _prefetcher_ loads the next lines before you ask. Scattered access (following pointers) defeats the prefetcher.
- **Following pointers is serial**: each `node.next` must finish before the next address is known. A linked list of 10⁶ nodes out of cache can cost ~100 ns per node; a contiguous array, ~1 ns per element.
- **Regime changes**: time per element jumps when the working set leaves L1, L2 and L3. That is why benchmarks should vary N on a logarithmic scale.

## 2. Data representation

### 2.1 AoS × SoA

Example: a set of sensor readings (or transactions, or log lines) over which aggregates are computed.

```cpp
// AoS (Array of Structures): each record contiguous
struct Reading { int64_t timestamp; int32_t sensorId; float value, min, max; uint32_t flags; float lat, lon; }; // 40 bytes
std::vector<Reading> readings;

// SoA (Structure of Arrays): each field contiguous
struct Readings {
  std::vector<int64_t> timestamp; std::vector<int32_t> sensorId;
  std::vector<float> value, min, max, lat, lon; std::vector<uint32_t> flags;
};
```

Computing the mean of `value` reads 4 bytes from each record.

- **AoS**: each 64-byte line brings 1.6 records, of which 90% of the bytes are useless for this operation.
- **SoA**: each line brings 16 useful values; the loop is trivially vectorizable (SIMD processes 4–16 floats per instruction).

It is the same principle that separates row-oriented databases (OLTP: read/write whole records) from columnar databases (OLAP: aggregate a few columns over many records).

**When AoS wins:** random access to individual records using many fields at once (e.g.: displaying a record, a rule that uses almost all fields). It also wins on ergonomics.

**Hybrids:**

- **Hot/cold splitting** — fields accessed on every iteration in one block, rare fields in another.
- **AoSoA** — blocks of 4/8/16 elements in SoA (`struct Block { float value[8]; int64_t ts[8]; }`), balancing locality and vectorization.
- **Grouping by schema** — records with the same set of fields stored together in columns (the pattern of columnar databases and data-oriented architectures).

### 2.2 In managed runtimes

In GC languages (JavaScript, Java, C#, Python etc.), an array of objects is typically an array of **references** to objects scattered across the heap, each with its own header. The SoA equivalent uses arrays of primitive types:

```ts
// AoS: individual objects on the heap
const readings: { timestamp: number; value: number; flags: number }[] = []

// SoA: contiguous memory, no object per record, no GC work per record
class Readings {
    timestamp: Float64Array
    value: Float32Array
    flags: Uint32Array
    count = 0
    constructor(cap: number) {
        this.timestamp = new Float64Array(cap)
        this.value = new Float32Array(cap)
        this.flags = new Uint32Array(cap)
    }
    mean(): number {
        const { value, count } = this
        let sum = 0
        for (let i = 0; i < count; i++) sum += value[i]
        return count ? sum / count : 0
    }
}
```

Equivalents: `double[]`/`float[]` in Java, `Span<T>`/arrays of structs in C#, `numpy`/`array` in Python, `Vec<f32>` in Rust.

Notes:

- Smaller types (float32) reduce memory and bandwidth, but may require conversion to the language's native numeric type on each operation. Measure.
- A single memory block with several views keeps everything contiguous and makes it easy to share with threads, GPU or I/O.
- **Efficient removal**: _swap-and-pop_ (copy the last element to the removed position and decrement `count`) is O(1) but doesn't preserve order; if others hold indices, use generational _handles_ (index + generation) or a _sparse set_.

### 2.3 Choosing structures by access pattern

| Need                                        | Typical structure                     | Note                                                                                              |
| ------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Sequential traversal                        | Contiguous array                      | Almost always the answer                                                                          |
| Lookup by key, small N (≲ 32–64)            | Array + linear search                 | Beats hashing on constants and locality                                                           |
| Lookup by key, large N                      | Open-addressing hash map              | Implementations with allocated nodes (e.g.: `std::unordered_map`) lose locality; prefer flat maps |
| O(1) insertion/removal with dense iteration | Sparse set                            | Common in data-oriented systems                                                                   |
| Stable references to removable elements     | Slot map / generational handles       | Avoids dangling pointers                                                                          |
| Order + range lookup                        | Sorted array (read-heavy) or B-tree   | Node-based binary trees are cache-hostile                                                         |
| Spatial query                               | Uniform grid, quadtree, BVH           | Grid wins when density is uniform                                                                 |
| Priority queue                              | Binary heap in an array               | —                                                                                                 |

## 3. Cost of abstractions by runtime

### 3.1 Managed runtimes with JIT and GC

Applies, with variations, to JavaScript (V8, SpiderMonkey), the JVM and .NET. The examples below use V8 terminology; the mechanisms have analogues in the others.

- **Hidden classes (shapes)**: objects created with the same fields in the same order share a shape. Adding fields later, in different orders, or deleting fields creates new shapes.
- **Inline caches**: an access site (`obj.x`) that sees 1 shape is _monomorphic_ (fast); 2–4, _polymorphic_; beyond that, _megamorphic_ (slow, generic lookup). A loop over a heterogeneous collection of objects with different shapes becomes megamorphic. The JVM and .NET have the same phenomenon in virtual/interface calls.
- **Allocation and GC**: temporary objects are cheap to allocate in the young generation, but on hot paths they cause frequent collections, visible as latency spikes or pauses. Common sources: chained `map/filter/reduce` or streams, spread copies, closures/lambdas created per iteration, boxing of primitives, temporary return objects, string concatenation.
- **Boxing and array representation**: generic collections of primitives may store references to boxed values (`List<Integer>` on the JVM; in JS, mixing types or creating holes demotes the array to a generic representation). Prefer primitive arrays on the hot path.
- **Per-instance closures**: objects created by a factory function with closures allocate one function per method per instance; class methods are shared.
- **Exceptions and `try/catch`**: cheap on the happy path nowadays, expensive when thrown — don't use exceptions as control flow on a hot path.

### 3.2 Native languages (C, C++, Rust and the like)

Examples in C++; Rust has direct equivalents (`dyn Trait` × generics, `enum`, arena allocators).

- **Virtual dispatch**: the cost of the call (~1–3 ns) rarely matters; what matters is that it **prevents inlining and vectorization**, and that each polymorphic object typically lives behind a pointer on the heap (poor locality). A `std::vector<std::unique_ptr<Shape>>` with virtual calls in a loop is the classic anti-pattern.
- **Alternatives**: split by type (one vector per concrete type — "per-collection dispatch"), `std::variant` + `std::visit` (no heap, but watch out for large variants), templates/CRTP (static polymorphism).
- **Allocations**: `new`/`malloc` cost tens to hundreds of ns and fragment memory. Use `reserve`, arenas/region allocators, pools, `std::pmr`.
- **Implicit copies**: passing containers by value, `auto x = vec[i]` copying large structs, returning without RVO.
- **Aliasing**: the compiler may not vectorize if it can't prove pointers don't overlap (`__restrict`).
- **False sharing**: threads writing to different variables on the same cache line get serialized. Align to 64 bytes (`alignas(std::hardware_destructive_interference_size)`).
- **Branches**: random data with an unpredictable `if` costs ~15–20 cycles per misprediction; sorting the data or using branchless code (`cmov`, masks) helps.

### 3.3 General principle

Abstraction itself is rarely the problem; **abstraction that forces a bad data representation** is. A `record.process()` interface called record by record forces individual objects; a `processBatch(values, flags)` or `aggregate(column)` interface allows any layout.

## 4. High-performance architectural patterns

- **Data orientation**: design from the transformations over the data (who reads what, how often), not from real-world objects.
- **Batch processing**: one call for N items instead of N calls — amortizes dispatch, enables vectorization and parallelism. Applies to linear algebra (matrix × matrix instead of several matrix × vector), database queries (one `IN`/join instead of N queries), network calls (batch endpoints), disk writes and rendering.
- **Cached queries / materialized views**: precompute and maintain the set that satisfies a query, invalidating incrementally, instead of re-evaluating on every cycle or request.
- **Deferred removal**: mark for removal during iteration and compact at the end — avoids invalidating iterators and keeps the loop simple.
- **State double buffering**: read from the previous buffer, write to the next — removes ordering dependencies and makes parallelism easier.
- **Pools and recycling**: reuse objects/buffers instead of allocating; in GC runtimes, it reduces collections; in native code, it reduces allocation cost and fragmentation.
- **Task scheduling**: split the work into blocks large enough to amortize the scheduling cost (~tens of µs of work per task), with explicit dependencies between stages.
- **Matrix organization**: row-major vs. column-major must match the order of the inner loop; in multiplication, _tiling/blocking_ keeps blocks in cache.

## 5. Benchmark methodology

### 5.1 Design

- **Precise question**: "Is columnar storage faster than an array of objects for computing the mean of a field with N between 10³ and 10⁶ in this runtime?" — not "is SoA faster?".
- **Isolation**: compare one variable at a time.
- **Representative data**: real size, distribution and access pattern. Sorted or repeated data favor branch prediction and cache unrealistically.
- **Vary N** on a logarithmic scale to see regime changes.

### 5.2 Pitfalls

- **No warm-up** — in JIT runtimes (JS, JVM, .NET), the first runs execute interpreted or barely optimized; discard them.
- **Dead code elimination** — if the result isn't used, the compiler may remove the work. Use the framework's barriers (`DoNotOptimize` in Google Benchmark, `Blackhole` in JMH) or accumulate and use the result.
- **Constant folding** — inputs known at compile time may be precomputed.
- **Unrepresentative microbenchmark** — in isolation everything fits in cache; in the real system, other data competes. Confirm in the system.
- **Noise** — variable CPU frequency (turbo, throttling), other processes, GC. Repeat, use the median, report spread (standard deviation or IQR).
- **Measuring the harness** — individually timing nanosecond operations measures the clock. Measure batches.

### 5.3 Tools

Examples per ecosystem (benchmark frameworks / profilers):

- **JavaScript/TypeScript**: tinybench, mitata / Chrome DevTools, `node --cpu-prof`.
- **Java/JVM**: JMH / async-profiler, JFR.
- **C#/.NET**: BenchmarkDotNet / dotnet-trace, PerfView.
- **Python**: pyperf, `timeit` / py-spy, cProfile, Scalene.
- **Go**: `testing.B` / pprof.
- **Rust**: criterion / `cargo flamegraph`.
- **C/C++**: Google Benchmark, nanobench / VTune, Tracy.
- **System level (any native or JIT language)**: `perf stat` (cache misses, branch misses, IPC), `perf record`, flame graphs; Compiler Explorer to inspect the generated code.

### 5.4 Reporting

Include: hardware and runtime, version, compilation flags, N, number of repetitions, median and spread, speedup (`t_old / t_new`) with the metric made explicit, and **the explanation through the mechanism** (e.g.: "fewer cache misses — L1d misses dropped from X to Y in `perf stat`").

## 6. Quick cost checklist

Use in reviews and designs when there is a performance requirement:

- [ ] Is the hot path identified (by profile, not by intuition)?
- [ ] Is the algorithmic complexity the expected one (no linear search hidden in a loop)?
- [ ] Is data accessed together stored together in memory?
- [ ] Does the hot loop allocate? (closures, intermediate collections, temporary objects, boxing, strings)
- [ ] Is there dynamic/megamorphic dispatch in the hot loop?
- [ ] Does the API force materializing individual objects where processing is in batch?
- [ ] Are removals and insertions during iteration handled without invalidating indices?
- [ ] Is there unnecessarily shared state between threads (or false sharing)?
- [ ] Is there a benchmark backing the decision, with its methodology described?
