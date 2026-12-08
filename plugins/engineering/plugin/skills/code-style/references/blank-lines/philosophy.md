# Blank Lines: Philosophy and Principles (full document)

Source document of the skill. Consult it when you need examples in a specific language, the table of grouping levels, each ecosystem's conventions or what formatters can automate.

## Contents

- Premise
- Fundamental principles
- Grouping levels
- Recurring categories (dependencies, constants, members, function body, guards, control, tests)
- Conventions by language
- Anti-patterns
- Blank lines and refactoring
- Automation: what the tools solve
- Review checklist

## Premise

A blank line is punctuation: it separates **ideas**, not lines. It works like a paragraph break in a text. Lines that only make sense together stay together, and a change of intent gets a blank line.

Code is read far more often than it is written. The reader does not read line by line: they first scan the visual shape of the function to understand its structure, and only then read the detail of the part that matters. Blank lines are what give shape to that first reading.

Vertical space is therefore information. Each blank line states something: "a step ends here". When it appears where there is no change of step, the statement is false and the reader is misled. When it is missing, the reader has to find out alone where the steps start and end.

These principles hold for any language with imperative syntax: C, C++, Java, C#, PHP, TypeScript, Python, Go, Rust. The examples alternate between languages on purpose, because the idea is the same in all of them.

## Fundamental principles

Six principles cover almost every decision. The remaining cases derive from them.

1. **Cohesion defines the block.** Lines that work together toward a single goal form a block, and a block is never split in half. A blank line appears where the goal changes, plus at three edges the reader looks for in the first scan: around a multi-line scope, after a group of declarations, and before the exit of a longer scope.
2. **The mental title test.** If you can give a short name to each block ("validates the input", "builds the query", "writes the result"), the grouping is correct. If a block needs two names, it is two blocks. If two blocks take the same name, they are one.
3. **A single intensity.** Within a file, use at most one blank line in a row. Two lines do not reliably communicate "bigger separation", because each author uses them differently. Larger hierarchy is expressed by the language's structure (functions, classes, modules), not by more space. The exception is a formal language convention, such as PEP 8's two lines between top-level definitions.
4. **Proximity between declaration and use.** A variable stays next to the lines that consume it, and not in a distant "declarations" block. That way each block carries everything it needs to be read on its own.
5. **Delimiters already separate.** Braces, `begin/end` and indentation already mark the start and end of a scope. A blank line right after opening a block, or right before closing it, repeats that information and only wastes space.
6. **Cohesion beats symmetry.** Space does not exist to make the code "airy" or visually balanced. It exists to communicate structure. Dense, well-grouped code is better than uniformly spaced code.

## Grouping levels

The same rule repeats at different scales. At each level, the blank line separates the units of that level, and the language's structure takes care of the level above.

| Level | Unit separated | What the blank line communicates |
| --- | --- | --- |
| File | Header, imports, constants, types, implementation | Change of module section |
| Type (class, struct) | Groups of fields, constructors, methods | Change of member role |
| Function | Phases: guard, preparation, processing, result | Change of algorithm step |
| Inner block | Sub-steps inside a loop or condition | Change of sub-step (many of them signal extraction) |
| Long expression | Groups of keys in a literal or arguments | Change of semantic group |

The rules do not relax with depth: a nested scope, a declaration group or an exit is separated as it would be at the top of a function. What depth signals is size: a loop body that needs three inner blocks is asking to become a function.

## Recurring categories

The same shapes appear in every language. Each example below uses a different language, but the pattern transfers unchanged.

### Dependencies: one group per origin

The order is: standard library, then external dependencies, then the project itself. The blank line tells the reader where each thing comes from and how much of it they control.

```cpp
#include <cstdint>
#include <vector>

#include <glm/vec3.hpp>
#include <spdlog/spdlog.h>

#include "ecs/world.hpp"
#include "physics/body.hpp"
```

### Constants and configuration: one group per domain

```python
MAX_ENTITIES = 100_000
CHUNK_SIZE = 16_384

GRAVITY = -9.81
FIXED_DT = 1 / 60
```

### Members of a type: one group per role

Data fields, control state, construction and operations form distinct groups. Parallel members, such as the arrays of an SoA layout, stay together because they represent a single idea.

```php
final class Inventory
{
    private array $itemIds = [];
    private array $quantities = [];

    private int $count = 0;

    public function __construct(private readonly int $capacity) {}

    public function add(int $itemId, int $qty): void
    {
        if ($this->count >= $this->capacity) {
            throw new OverflowException('Inventory full');
        }

        $i = $this->count++;

        $this->itemIds[$i] = $itemId;
        $this->quantities[$i] = $qty;
    }
}
```

### Function body: guard, preparation, processing, result

Most functions follow this sequence of phases, and each phase takes one block.

```ts
async function importLevel(path: string): Promise<Level> {
  if (!path.endsWith(".json")) throw new Error(`Invalid format: ${path}`);

  const raw = await readFile(path, "utf8");
  const data = LevelSchema.parse(JSON.parse(raw));

  const entities = data.entities.map(toEntity);
  const tilemap = buildTilemap(data.tiles, data.width);

  return { name: data.name, entities, tilemap };
}
```

### Guard clauses: a single block

Several guards in a row form a single step ("reject invalid cases") and so they stay together. This also holds when each guard is a braced block whose body only leaves (`return`, `throw`, `continue`, `break`): the group gets the blank line before and after, not each guard.

```python
def can_attack(attacker, target):
    if attacker is None or target is None:
        return False
    if not attacker.alive:
        return False
    if target.invulnerable:
        return False

    return distance(attacker, target) <= attacker.range
```

A single-line guard that tests a single declaration stays glued to it: the value and the check of the value are one step, and neither opens a scope. After two or more declarations, the guard starts a block of its own (see "Declarations").

### Declarations: a step of their own

A group of declarations answers "what values does this step work with"; the statements after it answer "what is done with them". Two or more declarations in a row form their own block, with a blank line before the first statement that is not a declaration, a single-line guard included. A single declaration stands apart too when several statements read it, or when its only reader comes later: the blank line tells the reader that the value is an input to what follows, not a detail of the next line.

A single declaration with a single reader on the next line is the exception: a call, an assignment or a single-line guard that consumes it. The two lines say one thing, and separating them is the split block below.

Wrong — the declarations and the `if` that checks them read as one block:

```go
func (s *Server) handle(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	user, err := s.users.Find(id)
	if err != nil {
		http.Error(w, "not found", http.StatusNotFound)
		return
	}

	body, _ := json.Marshal(user)
	w.Write(body)
}
```

Correct — the two declarations form their own step, and the `if` that checks `err` is a multi-line scope with a blank line before it. The exit of its two-statement body stays glued, and so does `body` to its single reader on the next line:

```go
func (s *Server) handle(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	user, err := s.users.Find(id)

	if err != nil {
		http.Error(w, "not found", http.StatusNotFound)
		return
	}

	body, _ := json.Marshal(user)
	w.Write(body)
}
```

### Control structures: space before and after

A multi-line loop or condition opens a scope, and so does a call whose callback or lambda body spans several lines. Every such scope gets a blank line right before its opening line and right after the line that closes it. Here the rule follows the shape, not the step: opening a scope is where the reader changes indentation level, and the blank line makes every scope visible in the first scan of the function's shape.

The lines that exist only to feed the scope — the value the loop condition tests, the default the `if` may overwrite, the result of a lookup the `if` checks, the accumulator the `for` fills, the `clear()` before rebuilding a vector, the open before the `if` that checks the handle — form a step of their own, "prepare", and the scope is the next one, "do". The blank line goes between them. Glued, the preparation reads as part of the scope's first line and the scope's edge disappears in the first scan; apart, the reader sees where the values come from and where the work on them begins.

**Shape before pairing, steps before shape.** When a syntax rule separates an operation from its counterpart — an open and the check of its handle, a state change and the callback that undoes it later — the visible edge wins and the pair is split. But the step boundary must not disappear: if the reader can no longer see where the step starts and ends among its neighbours, the fix is to extract the step into a function named after it. The function restores the hierarchy with the language's structure, which is principle 3, instead of with more space.

Exceptions:

- No blank line right after `{` or right before `}` (principle 5): a block that is the first or the last statement of its parent stays attached to the brace.
- `else`, `catch` and `finally` continue the same structure.
- Consecutive guards stay together as one block; the group gets the space before and after.
- Single-line statements without braces are not scopes: they follow the step and declaration rules.

```cpp
// Wrong: the preparation is glued to the scope it feeds
std::size_t size = std::max<std::size_t>(minSize, used + reserve);
while (size < required) {
    size += step;
}

// Correct: preparation and scope are two steps; the scope's edge stays visible
std::size_t size = std::max<std::size_t>(minSize, used + reserve);

while (size < required) {
    size += step;
}
```

Nested blocks follow the same rule, with principle 5 at the opening brace:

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

A declaration read by several statements, and callbacks as scopes:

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

`id`, `timeoutMs` and `retryMs` feed three statements, so they form a step of their own. `markRunning` and the two callbacks are one idea, start the job and schedule its end, but each callback is a scope and takes its own blank lines. Inside a longer function, this is the case to extract into `startJob(queue, timers, job)`.

### Exits: `return`, `throw`, `continue`, `break`

An exit is where control leaves the scope, and the reader looks for it as much as for the scope's opening. So `return`, `throw`, `continue` and `break` get a blank line before them, unless their scope holds only one or two statements. In a scope that short — a guard body with one action and its exit, a function that computes a value and returns it — the whole scope is read at once, and the blank line would only split it. A single-line guard (`if (x) return;`) is one statement, not an exit after work: the guard rules decide it.

```cpp
Slot* claim(std::vector<Slot>& slots, OwnerId owner) {
    for (Slot& slot : slots) {
        if (!slot.free) {
            continue;
        }

        slot.free = false;
        slot.owner = owner;

        return &slot;
    }

    return nullptr;
}
```

The `continue` is the only statement of its guard, so it stays attached. The `return &slot` closes a loop body of four statements and gets its blank line; the final `return nullptr` follows the loop, which already brings one.

```cpp
Entity World::place(Archetype& archetype) {
    Entity entity = store_.allocate();
    EntityRecord& record = store_.record(entity.index);

    record.row = archetype.table.pushUninitialized(entity);
    record.archetype = &archetype;

    return entity;
}
```

Three steps: get identity and slot, place in the archetype, deliver. The `record` stays with the allocation because it is a lookup derived directly from the previous line; a declaration that bridges two steps stays in the step that produces it when it is a derived lookup, and in the one that consumes it when it is built for that step.

```cpp
void integrate(Motion& m, float dt) {
    for (std::size_t i = 0; i < m.count; ++i) {
        m.velY[i] += kGravity * dt;
    }

    for (std::size_t i = 0; i < m.count; ++i) {
        m.posX[i] += m.velX[i] * dt;
        m.posY[i] += m.velY[i] * dt;
    }

    m.dirty = true;
}
```

### Tests: Arrange, Act, Assert

In tests, the blocks have a formal meaning: there are exactly three, and they win over the declaration and exit rules — the object built in Arrange stays with the calls that set it up. If the act block has more than one line, the test probably checks more than one behaviour.

```php
public function testRemoveKeepsArrayDense(): void
{
    $pool = new Pool(4);
    $pool->spawn(1);
    $pool->spawn(2);

    $pool->remove(0);

    $this->assertSame(1, $pool->size());
    $this->assertSame(2, $pool->get(0));
}
```

## Conventions by language

The philosophy is universal, but each ecosystem fixes a few numbers. When there is an official guide or a standard formatter, it prevails over personal preferences, because consistency within the ecosystem is worth more than any individual choice.

| Language | Reference | Vertical spacing rules |
| --- | --- | --- |
| Python | PEP 8, Black, Ruff | 2 lines between top-level definitions; 1 between methods; sparing use inside functions |
| PHP | PSR-12, PHP-CS-Fixer | 1 line after `namespace` and after the `use` block; `use` grouped by kind (classes, functions, constants); no blank line right after the opening brace |
| C++ | Google Style, clang-format | Minimize vertical space; do not start or end blocks with a blank line; `MaxEmptyLinesToKeep: 1` |
| TypeScript / JS | Prettier, ESLint | Prettier reduces runs to 1 line; ESLint `padding-line-between-statements` and `lines-between-class-members` for fine-grained rules |
| Go | gofmt | Reduces runs to 1 line; `import` groups separated by a blank line |
| Rust | rustfmt | `blank_lines_upper_bound` default of 1 |

Python is the main exception to the single-intensity rule: the two lines between top-level definitions are a formal convention, not an author preference. They make up for the absence of braces, which in the other languages already visually delimit each definition.

Values according to the documentation known up to 2026; check the guide for the version your project uses.

## Anti-patterns

Each anti-pattern is a blank line that states something false, or the absence of one that should be there.

- **Wall.** Validation, I/O and computation in a row, with no separation at all. The reader has to rebuild alone where each step starts and ends.
- **Uniform spacing.** A blank line between every statement. If everything is separated, nothing is grouped, and the space stops communicating.
- **Empty frame.** A blank line right after opening a block or before closing it, which duplicates the information of the brace or the indentation.
- **Split block.** A pair that only makes sense together, separated by a blank line that no syntax rule asks for: a `lock` and its `unlock`, a declaration and its single reader in the next statement, an operation and its counterpart.
- **Space by syntax.** A blank line before a single-line `if`, between a declaration and its single reader on the next line, or before the exit of a one- or two-statement scope, because "it looks more organized". It is symmetry, not structure: outside the three syntax rules, the criterion is the change of step, not the kind of the next statement.
- **Glued block.** A multi-line scope attached to any line above or below it, its own preparation included. The scope's edge disappears in the first scan, and the other lines read as part of the block.
- **Buried declarations.** A group of declarations glued to the statements that read them. The reader cannot see where the values end and the work on them starts.
- **Buried exit.** An exit glued to the work above it in a scope of three or more statements. The way out of the scope hides at the end of a step.
- **Hierarchy by quantity.** Two or three blank lines to signal a "more important section", outside a formal language convention.
- **Title comments inside functions.** Lines like `// --- Validation ---` dividing a long body. The need for titles indicates that each section should be a function with that name.
- **Whitespace diff.** Changing blank lines in code you are not modifying. It pollutes the history and makes review harder.

```python
# Split block: the path and its single reader separated
path = os.path.join(root, name)

handle = open_device(path)

# Correct: the two lines form a single step
path = os.path.join(root, name)
handle = open_device(path)
```

## Blank lines and refactoring

A well-delimited block is a function that has not been extracted yet. The blank line marks the cut point, and the block's mental title is already the name of the new function.

This creates a useful cycle. First, group the code into cohesive blocks. Then, when a function accumulates many blocks (as a rule of thumb, more than 3 or 4), extract each one. The original function becomes a sequence of named calls, and the blank lines inside it almost disappear, because each line is already a whole step.

```ts
// Before: three steps with implicit titles; the syntax rules split the last one in three
function processOrder(order: Order): Receipt {
  if (!order.items.length) throw new EmptyOrderError();
  if (!order.customer.verified) throw new UnverifiedError();

  const subtotal = order.items.reduce((s, i) => s + i.price * i.qty, 0);
  const discount = subtotal > 500 ? subtotal * 0.1 : 0;
  const total = subtotal - discount;

  const receipt = { orderId: order.id, total, issuedAt: new Date() };

  repository.save(receipt);

  return receipt;
}

// After: each step became a function named after its title
function processOrder(order: Order): Receipt {
  validate(order);
  return issueReceipt(order.id, calculateTotal(order.items));
}
```

"Issue the receipt" is one step, but the declaration rule and the exit rule cut it into three one-line blocks, and its edges among the other steps blur. That is the signal to extract it, not to remove the blank lines.

The reverse path also works as a diagnosis. If you cannot decide where to put a function's blank lines, its responsibilities are probably mixed. The problem is not formatting, but design.

## Automation: what the tools solve

Formatters solve the **mechanical** part, but the **semantic** part remains a human decision. They enforce limits (at most 1 line in a row, no line at the start of a block, 2 lines between definitions in Python). They do not know, however, where a step of the algorithm ends, because that depends on the meaning of the code.

| Aspect | Automatable | Tools |
| --- | --- | --- |
| Limit of lines in a row | Yes | Prettier, Black, gofmt, rustfmt, clang-format |
| Lines at the start and end of blocks | Yes | clang-format, PHP-CS-Fixer, ESLint |
| Space between definitions and members | Yes | PEP 8 via Black/Ruff, ESLint `lines-between-class-members` |
| Import groups | Yes | isort, ESLint `import/order`, clang-format `IncludeBlocks` |
| Line before `return` or after declarations | Partially | ESLint `padding-line-between-statements` |
| Where a logical step ends | No | Human review |

ESLint's `padding-line-between-statements` can enforce part of the declaration and exit rules (a blank line after a group of `const`/`let`, before `return`), but not their exceptions: the single declaration glued to its single reader, and the scope of one or two statements whose exit stays attached. A blanket "always a blank line before `return`" fragments two-line functions with no gain, which is why the exit rule has that exception. Use the lint as a first pass and leave the exceptions to review.

Configure the formatter in the project and run it in CI. That way review discussions are limited to what the tool cannot decide.

## Review checklist

- [ ] Each block has a single, short mental title
- [ ] No block needs two titles, and no pair of neighbouring blocks shares the same title
- [ ] At most 1 blank line in a row (except where the language convention defines another value)
- [ ] No blank line right after opening a block or before closing it
- [ ] Variables declared next to the block that consumes them
- [ ] Inseparable pairs (lock/unlock, declaration/single reader on the next line, operation/counterpart) stay together, except where a syntax rule splits them
- [ ] Two or more declarations in a row, or one read by several statements or not by the next one, end with a blank line
- [ ] Multi-line scopes (control blocks and multi-line callbacks) have a blank line right before the opening line and right after the closing line, their preparation included (except after `{`, before `}`, and between consecutive guards)
- [ ] Exits (`return`, `throw`, `continue`, `break`) have a blank line before them in scopes of three or more statements
- [ ] Consecutive guards form a single block
- [ ] Tests follow exactly three blocks: Arrange, Act, Assert
- [ ] Functions with more than 3 or 4 blocks were considered for extraction
- [ ] The diff does not change blank lines in unrelated code