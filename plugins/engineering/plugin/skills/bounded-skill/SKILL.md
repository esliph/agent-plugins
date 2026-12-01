---
name: bounded-skill
description: "Designs skills as territories with a declared boundary, so they compose without referencing each other. Use ALWAYS when creating or editing a skill, and ALWAYS when a set of skills starts citing each other by name (\"trigger X\", \"that belongs to Y\"), repeating each other's content, or when nobody knows who owns a given decision. Applies to \"create skill\", \"review skill\", \"the skills are coupled\", \"confusing scope between skills\", \"should this skill know about that?\", \"audit my skills\", \"why was the wrong skill loaded\", \"I want independent skills\", \"skill composition\", \"boundary\", \"scope\", \"responsibility\", \"coupling\" — and before resolving a conflict by pasting one skill's content into another, because that is the wrong way out. Does not cover the loop of testing and measuring a skill nor tuning the description for triggering: that is another territory."
---

# Bounded skill

A skill is not a manual about a subject. It is a **territory of authority**: the set of decisions that only it makes. The boundary is the line where its authority ends — and it is the part almost every skill leaves implicit, which produces the familiar symptom: a handful of specialist skills that only work when loaded together, each citing the others, none able to say where it ends.

Two well-designed skills touch **without knowing each other**.

## Boundary

**Territory** — defines how to decide what a skill decides, where that authority ends, and how to write it so the skill stays correct when its neighbors change name, shape or existence. Arbitrates who owns a disputed decision, and diagnoses an already-coupled set.

**Outside the boundary** — the subject content of any concrete skill (what a good test, a good commit, a good deploy is); the loop of running a skill against test cases and measuring the result; tuning the `description` to get triggering right. These are real decisions that belong to someone else: here they appear only as boundary.

**What I don't need to know** — the project's stack, language, package manager or domain. If something here only makes sense in one kind of repository, it leaked.

**Edge contract** — I receive a draft skill, an existing skill or a directory of skills; I deliver each one with the `## Boundary` block filled in and the name references removed or converted into a declared dependency.

## Why the name reference is the problem

Skills are not functions called by name. They are triggered by the match between the `description` and the current context. So `trigger stack-runner` is not a call — it is a **bet** that the name still exists, still does that, and is the best option now. Every such bet charges three prices:

- **Silent breakage.** The neighbor is renamed, split in two or replaced, and your skill keeps telling the agent to invoke it. Nobody reviews skill A when editing skill B.
- **Unnecessary load.** Whoever reads your skill has to load the other one to understand yours. Two skills become one big skill spread over two files.
- **Confused territory.** When A says "that belongs to B", the reader does not know whether A *doesn't know*, A *shouldn't*, or A *didn't want to write it*. Three very different things.

**The fix is not copying the neighbor's content.** It is the most likely mistake of someone applying this literally, and the worst of both worlds: the duplicate rots, and one skill starts enforcing a rule the owner has already revoked. The way out of "don't reference" is **saying less**, not saying what belongs to the other.

## The inversion

> Whoever knows **what** doesn't need to know **how**. Whoever knows **how** doesn't need to know **why**.

The skill that knows the intent declares it in its own language; the one that knows the form carries it out. Neither names the other.

The canonical case — a testing skill and a command-execution skill:

| | Coupled | Bounded |
|---|---|---|
| Testing skill | "Run `make -C app test-unit` through the `stack-runner` skill" | "Run this repository's unit suite, restricted to the files of the changed slice" |
| Execution skill | "the test content belongs to `spec-writer`" | "Every execution happens inside the container; the canonical form is a Makefile target" |

The testing skill gained portability: it stays correct if tomorrow the project swaps `make` for `npm`, or the container for running on the host. The execution skill gained focus: it doesn't know what a unit suite is, and doesn't need to.

**Write the need in the vocabulary that triggers the neighbor.** That is what replaces the name. "Run this repository's unit suite" is exactly the phrase that matches the `description` of an execution skill — composition happens through the shared vocabulary of the domain, not through a pointer. If composition fails in practice, the fix goes in the neighbor's `description`, making it explicit for that category of need. Never in a reference inside yours.

## The `## Boundary` block

Every skill gets this block, right after the opening paragraph. Five fields, in this order:

```markdown
## Boundary

**Territory** — the decisions only this skill makes.

**Outside the boundary** — the neighboring decisions, named by *category*, never by owner.

**What I don't need to know** — what this skill can safely ignore, and why.

**Edge contract** — the shape of what it receives and what it delivers.

**Hard dependency** — only when it truly exists. Anchored on the artifact, not on the skill.
```

How to fill each one:

- **Territory.** One to three sentences, each starting with a decision verb: *defines*, *chooses*, *arbitrates*, *names*, *approves*. If you write "helps with X", it is not a territory yet — helping is not deciding. Test: if another skill in the set could make the same decision, one of the two is wrong.
- **Outside the boundary.** Write "how the command is executed on this machine", not "`stack-runner`". The category survives the rename, the split and the replacement of the owner; the name does not. Also include here what is a **human act** — accepting a decision, promoting a state, approving a merge — because the boundary with the person is a boundary like any other.
- **What I don't need to know.** The rarest and most valuable field: it is the explicit license to ignore. Without it, whoever runs the skill tends to go fetch context that changes nothing in the decision, and each such fetch is a chance for the skill to have an opinion outside its territory. Not knowing, however, never authorizes inventing — see edge case 8.
- **Edge contract.** The shape, not the content. "I deliver a command as a string, relative to the repository root, without presuming the executor." "I receive a diff or a list of paths."
- **Hard dependency.** See edge case 1. Absent in most skills — and absence is the healthy state.

**Omission rule:** a field with no real content is omitted. Filling it with noise just to complete the table is worse than not having it, because it teaches the reader to ignore the whole block. If the absence is surprising — a writing skill with no "what I don't need to know", for example — say why in one line.

## The three tests

Run them on the draft, before considering the skill done. They are cheap and catch different things.

**Transplant.** Take the skill to another repository, with another stack. What needs to be rewritten is what leaked. That doesn't mean every skill must be generic — many are deliberately project-specific. It means the specific part must be **concentrated and visible**, not scattered through the examples.

**Substitution.** Swap the neighbor for another that does the same category of thing a different way: `make` for `npm`, one test framework for another, one doc format for another. If your skill needs to change, it knew too much.

**Solitary reading.** Load the skill alone, with no other. Does it lead to a correct result, or at least to an honest stop ("this depends on a decision that is not mine: how commands are executed here")? If instead it silently produces something wrong, the boundary is declared but not respected.

And the blunt tool that closes the account: **grep for the neighbors' names inside your skill.** Zero is the goal; every occurrence needs a named justification.

## Edge cases

**1. Genuinely strict dependency.** It exists. Test: if the neighbor disappeared, would this skill still have value? If not, there are two legitimate outcomes, and neither is a loose reference in the middle of the text:

- **Merge.** If the two always change in the same commit, they are already one skill in two files. The coupling is not a writing defect, it is the design asking for correction.
- **Declare.** If they are separate for a good reason, the dependency becomes one line in the **Hard dependency** field, and whenever possible anchored on the **artifact**, not the skill: "requires the ownership map in `docs/.ownership.yml`" is stable; "requires the `docs-keeper` skill" is fragile. The artifact exists independently of who reads it — it is the canonical way for two skills to touch without knowing each other.

**2. Mandatory order.** Flows like brainstorm → plan → implementation seem to require each stage to name the next. They don't: compose by **artifact state**. The planning skill consumes "an approved specification" and doesn't care who wrote it; its trigger is the artifact existing in that state, not the previous stage having run. Side benefit: the stage can be skipped or done by a person without breaking anything.

**3. Overlapping scope.** Two skills claim the same decision. Arbitration rule: **the decision belongs to whoever would change along with it** — if that decision were revised, which of the two skills would need to be edited? That one is the owner. The other removes the subject and, if it needs it, declares it in **Outside the boundary**.

**4. Orphan decision.** No skill claims it. Never resolve it by silently attaching it to whichever skill was open at the time: either you attach it to the nearest territory **and write that into its Territory**, or you record the gap and stop. An unresolved orphan becomes the subject each skill decides differently.

**5. Router skill.** A skill whose content is "for X use A, for Y use B" is almost always a symptom: routing is the `description`'s job, done by the triggering mechanism. The legitimate exception is when there is a **real arbitration decision** — non-obvious criteria about when one path beats the other. Then its territory is the arbitration, not the summary of the two paths.

**6. Boundary with the repository.** A skill is **method**; the repository is **fact**. A fact that changes without the skill changing — a version, a path, a command, a number — lives in the repository (`CLAUDE.md`, docs, config), and the skill points to where it is. Pointing to a file is **not** coupling: the file is the materialized boundary. A fact transcribed into the skill is the origin of "this skill is outdated" six months later.

**7. Global convention.** Commit language, branch format, PR policy: these are no skill's territory. They live in the repository's configuration. A skill that repeats a global convention creates a second source that will diverge from the first.

**8. The other side doesn't exist.** The skill reaches the boundary and nobody is there: the neighbor isn't installed, the tool doesn't exist, the decision was never made. **Not knowing doesn't authorize inventing.** Declare the need out loud, as a category — "this depends on how commands are executed in this repository, and I didn't find that decision" — and stop, or ask. Silence is what turns a guess into a de facto rule.

**9. Leak through examples.** The subtlest and the most common. The prose is impeccable and the example block embeds someone else's knowledge: the exact command, the exact path, the target name. Examples go unnoticed because nobody reads them as normative content — but that is exactly how they get followed. When reviewing, **read the examples first**, with grep on.

## Flow: writing a new skill

1. **Name the territory** in one sentence with a decision verb. If you can't, the cut doesn't exist yet — you probably have two skills, or half of one.
2. **List what the skill will need but doesn't decide.** Each item becomes a line of **Outside the boundary**, written as a category.
3. **List what it can ignore**, and why. This is the field nobody writes; write it.
4. **Write the edge contract** — input and output shape.
5. **Write the body** and, at each boundary, declare the need in the neighboring domain's vocabulary, without a proper name.
6. **Run the three tests** and the grep.

## Flow: auditing an existing set

1. **Inventory.** List the skills and extract from each the decision it makes. Where there is no clear sentence, note it: an implicit territory is the root defect.
2. **Reference matrix.** Grep each skill's name inside all the others, `description` included. The result is the coupling map.
3. **Classify each occurrence** as: name reference · content leak · leak through example · legitimate hard dependency. The first three get fixed; the fourth gets declared.
4. **Cross the territories** looking for overlap (case 3) and orphan decisions (case 4).
5. **Refactor one skill at a time**, showing the before and after of each passage, and fill in the `## Boundary` block. One at a time matters: moving a decision changes the boundary of two.
6. **Close with the grep again.** An audit that doesn't end at zero — or at declared hard dependencies — isn't finished.

## Checklist

- [ ] The `## Boundary` block exists, with Territory, Outside the boundary, What I don't need to know and Edge contract; empty fields were omitted, not filled with noise.
- [ ] The Territory starts with a decision verb, and no other skill in the set could make the same decision.
- [ ] No other skill's name appears in the body, the examples or the `description` — except as a declared Hard dependency.
- [ ] No other skill's decision was copied here to avoid citing it.
- [ ] The examples were read with grep on (case 9).
- [ ] Repository facts point to the file that holds them, instead of being transcribed here (case 6).
- [ ] The skill passes transplant, substitution and solitary reading.
- [ ] Each outgoing boundary is written in the vocabulary that triggers the neighbor, not in its name.
