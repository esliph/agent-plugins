# Blank lines

A blank line is punctuation: it separates **ideas**, not lines. Each one states "a step ends here". If it appears where there is no change of step, it misleads the reader; if it is missing where there is one, it forces the reader to rebuild the structure alone. The reader first scans the visual shape of the function and only then reads the detail — blank lines are what give shape to that first reading.

**Applies to:** every language with free vertical layout (C, C++, Java, C#, PHP, TypeScript/JS, Python, Go, Rust, shell, SQL).

**Philosophy:** `philosophy.md` has examples in several languages, the table of grouping levels, per-ecosystem conventions and what formatters automate. Read it when a case is not covered here or when configuring a formatter.

## Principles

1. **Cohesion defines the block.** Lines that work together toward a single goal form a block — one step of the algorithm — and a block is never split in half. The blank line appears where the goal changes. Three syntax rules sit on top of the step rule, because each marks an edge the reader looks for in the first scan: a multi-line scope stands apart from the lines around it, a group of declarations stands apart from the statements that read it, and an exit stands apart from the work above it in any scope longer than two statements (rules below). When a syntax rule splits a step, the syntax rule wins, and a step boundary the split hides is restored by extracting the step into a function — never by more space.
2. **Mental title test.** Each block must accept a short name ("validates the input", "builds the query", "writes the result"). A block with two names is two blocks; two neighbouring blocks with the same name are one.
3. **A single intensity.** At most one blank line in a row. Larger hierarchy is expressed by the language's structure (functions, classes, modules), not by more space. Exception: formal conventions, such as PEP 8's 2 lines between top-level definitions in Python.
4. **Declaration near use.** A variable stays next to the lines that consume it, so each block reads on its own.
5. **Delimiters already separate.** No blank line right after opening a block (`{`, `:`, `begin`) nor right before closing it — the brace or the indentation already say that.
6. **Cohesion beats symmetry.** Space communicates structure, it does not "air out" the code. Dense and well grouped is better than uniformly spaced.

## Rules

Before typing a function body, think about the phases. Most follow **guard → preparation → processing → result**, and each phase is a block:

```ts
async function importLevel(path: string): Promise<Level> {
    if (!path.endsWith('.json')) throw new Error(`Invalid format: ${path}`)

    const raw = await readFile(path, 'utf8')
    const data = LevelSchema.parse(JSON.parse(raw))

    const entities = data.entities.map(toEntity)
    const tilemap = buildTilemap(data.tiles, data.width)

    return { name: data.name, entities, tilemap }
}
```

Recurring rules, all derived from the principles:

- **Imports:** one group per origin — standard library, external dependencies, project — separated by a blank line.
- **Constants:** one group per domain.
- **Type members:** one group per role (data, control state, construction, operations). Parallel members, such as the arrays of an SoA layout, stay together because they are a single idea.
- **Consecutive guards:** a single block ("reject invalid cases"), with no lines between them — also when each guard is a braced block whose body only leaves (`return`, `throw`, `continue`, `break`). The group as a whole gets the blank line before and after, except where a single-line guard stays glued to the declaration it tests (next rule).
- **Declarations:** two or more declarations in a row form a step of their own, with a blank line before the first statement that is not a declaration — a single-line guard included. A single declaration stands apart too when more than one statement reads it, or when its only reader is not the next statement. It stays glued only to a single reader on the next line: a call, an assignment, a single-line guard that tests it. When that reader is a multi-line scope or an exit, the rule of the scope or the exit decides.
- **Multi-line scopes:** a control block (`if`, `for`, `while`, `switch`, `try`, `do`), or a call with a multi-line callback or lambda, gets a blank line right before its opening line and right after the line that closes it.
  - **Preparation is a step of its own.** The lines that only feed the scope end with a blank line, and the scope starts after it: the value the loop condition tests, the default the `if` may overwrite, the result of a lookup or insertion the `if` checks, the accumulator the `for` fills, the `clear()` before rebuilding, the open before the check of its handle. The reader sees two titles, "prepare" and "do", and the scope's edge stays visible.
  - **A single-line statement between scopes stands alone**, because each neighbouring scope brings its own blank line.
  - **Exceptions:** no blank line right after `{` or right before `}` (principle 5); `else`, `catch` and `finally` continue the same block; consecutive guards stay together (rule above). Single-line statements without braces are not scopes: they follow the step and declaration rules.
- **Exits:** `return`, `throw`, `continue` and `break` get a blank line before them, unless their scope holds only one or two statements — a guard body with one action and its exit, a function that computes a value and returns it. A single-line guard (`if (x) return;`) is one statement, not an exit after work: the guard rules decide it.
- **Tests:** exactly three blocks — Arrange, Act, Assert — and they win over the declaration and exit rules. If the Act has more than one line, the test probably checks more than one behaviour.
- **Inseparable pairs stay together:** `lock`/`unlock`, operation/its counterpart (destroy the row and fill the hole), a declaration and its single reader on the next line. When the second half is a multi-line scope or an exit in a longer scope, the syntax rule wins and the pair is split: the open and its error check `if (!handle) { ... }` get a blank line between them, and so do an operation and the callback that undoes it later. If that split hides where the step starts and ends among its neighbours, extract the step into a function whose name is the step's title.

```cpp
Entity entity = store.allocate();
EntityRecord& record = store.record(entity.index);

record.row = table.pushUninitialized(entity);
record.archetype = &archetype;

return entity;
```

The preparation stands apart from the scope it feeds, at every depth: the lookup before the `if`, the accumulator before the `for`. The `return` comes after a blank line because its scope holds more than two statements:

```cpp
const Order& order = orders.at(id);

if (order.isOpen()) {
  double total = 0.0;

  for (const Item& item : order.items) {
    total += item.price * item.quantity;
  }

  return total;
}
```

A single declaration stays glued to the single-line guard that tests it; two declarations form their own step; the exit of a long scope stands apart, the exit of a two-statement scope stays glued:

```ts
function applyCoupon(cart: Cart, code: string): number {
  const coupon = coupons.find(code);
  if (coupon === undefined) return cart.total;

  const discount = cart.total * coupon.rate;
  const limit = coupon.maxDiscount;

  cart.discount = Math.min(discount, limit);
  audit.record(cart.id, coupon.id);

  return cart.total - cart.discount;
}

function unitPrice(item: Item): number {
  const gross = item.price * (1 + item.taxRate);
  return gross / item.quantity;
}
```

A declaration read by several statements is a step of its own. Each multi-line callback is a scope with a blank line before and after, so the single-line operation between the declaration and the callbacks stands alone:

```ts
const { id, timeoutMs, retryMs } = job;

queue.markRunning(id);

timers.after(timeoutMs, () => {
  if (queue.isRunning(id)) {
    queue.fail(id, "timeout");
  }
});

timers.after(retryMs, () => {
  if (queue.isFailed(id)) {
    queue.retry(id);
  }
});
```

If this sequence sits in the middle of a longer function, the reader no longer sees where "start the job" begins and ends: extract it into `startJob(queue, timers, job)`.

**Depth:** the rules do not relax inside nested blocks, loops or callbacks. What depth signals is size: a loop body that needs several inner blocks is asking to become a function.

## Blank lines as a design signal

A well-delimited block is a function that has not been extracted yet: the blank line is the cut point and the mental title is the name of the new function. Use this actively:

- Function with more than 3–4 blocks → consider extracting each block. The original function becomes a sequence of named calls and the inner blank lines almost disappear.
- Urge to write title comments (`// --- Validation ---`) inside a function → it is the same signal: each section wants to be a function with that name.
- Cannot decide where to put the blank lines → the responsibilities are mixed. The problem is design, not formatting; say so instead of just reformatting.

Do not extract on your own unless the request involves refactoring; suggest it.

## Editing existing code

- **Do not change blank lines in code you are not modifying.** A whitespace diff makes review harder and dirties the history, even if the old code violates these principles. If it is worth fixing, mention it to the user and propose a separate commit.
- **What the formatter leaves open** is only **where a logical step ends** — that is the part this topic decides.

## Anti-patterns

| Anti-pattern                                                                                                                            | Why it is bad                                                                              |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Wall** — validation, I/O and computation without separation                                                                           | The reader rebuilds the steps alone                                                        |
| **Uniform spacing** — a line between every statement                                                                                    | If everything is separated, nothing is grouped                                             |
| **Empty frame** — line after `{` or before `}`                                                                                          | Duplicates the delimiter's information                                                     |
| **Split block** — inseparable pair with a line in the middle, outside the syntax rules                                                  | States a change of step that does not exist                                                |
| **Space by syntax** — line before a single-line `if`, between a declaration and its single reader on the next line, or before the exit of a one- or two-statement scope | Visual symmetry instead of steps; splits a step that has no edge of its own                |
| **Glued block** — multi-line scope attached to any line above or below, its own preparation included                                    | Hides where the scope starts and ends in the first scan; mixes another step with the block |
| **Buried declarations** — a group of declarations glued to the statements that read them                                                | The reader cannot see where the values end and the work starts                             |
| **Buried exit** — an exit glued to the work above it in a scope of three or more statements                                             | The way out of the scope hides at the end of a step                                        |
| **Hierarchy by quantity** — 2–3 lines for an "important section"                                                                        | Each author reads it differently; use the language's structure                             |
| **Title comments inside functions**                                                                                                     | Indicates functions not extracted                                                          |
| **Whitespace diff** — touching lines of unrelated code                                                                                  | Pollutes the history and the review                                                        |

Review priority: the ones that hide structure (wall, glued block, buried declarations or exit, function with too many blocks) before the cosmetic ones (empty frame).

## Review checklist

- [ ] Each block has a single, short mental title
- [ ] No block needs two titles; no neighbouring pair shares the same one
- [ ] At most 1 blank line in a row (unless a language convention says otherwise)
- [ ] No blank line right after opening or before closing a block
- [ ] Variables declared next to the block that consumes them
- [ ] Two or more declarations in a row, or one read by several statements or not by the next one, end with a blank line
- [ ] Multi-line scopes (control blocks and multi-line callbacks) with a blank line right before the opening line and right after the closing line (except after `{`, before `}`, and between consecutive guards), their preparation included
- [ ] Exits (`return`, `throw`, `continue`, `break`) with a blank line before them in scopes of three or more statements
- [ ] Inseparable pairs kept together, except where a syntax rule splits them
- [ ] Where a syntax rule split hides a step boundary, the step is extracted into a function
- [ ] Consecutive guards in a single block
- [ ] Tests with exactly three blocks: Arrange, Act, Assert
- [ ] Functions with more than 3–4 blocks considered for extraction
- [ ] The diff does not change blank lines in unrelated code

## Delegation summary

Blank lines separate steps, not statements; a multi-line scope (control block or multi-line callback) gets one right before its opening line and right after its closing line, also when the lines above only feed it; two or more declarations in a row, or one read by several statements or not by the next one, end with a blank line, while a single declaration stays glued to a single reader on the next line (a call, an assignment, a single-line guard); `return`, `throw`, `continue` and `break` get one before them unless their scope holds only one or two statements; when a syntax rule split hides a step boundary, extract the step into a function; never after `{` or before `}`; at most one in a row; consecutive guards stay together; no whitespace changes in untouched code.
