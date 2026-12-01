# Kanon — design

Date: 2026-12-01. Status: draft, builder-checked, awaiting approval.

## Intent

Kanon is a new plugin in this marketplace. It keeps a project's living
artifacts straight: the documents that state what the project holds to be true,
against which code, specs and reviews are measured. The name comes from the
Greek _kanṓn_, the straight rod builders used to measure and check their own
work, which later came to mean rule, standard, and a body of authoritative
texts.

It replaces, in spirit, an earlier plugin by the same author (`living-docs`
0.1.0, never published from this repository). That plugin proved the artifacts
are worth keeping, but it enforced them with hooks that blocked edits to ADRs
and requirements, a CLI validator, CI checks and a mandatory ownership map. Its
author found it too fixed and restrictive. **Kanon keeps the method and drops
the machinery**: it guides, checks what is cheap to check, and reports. It
never blocks.

The readers of the artifacts are the people and the agents working on the
target project. The reader of this document is whoever plans and builds Kanon.

## Goals

- One skill that decides **which artifact a piece of knowledge belongs in**,
  and writes it there in the project's own conventions.
- Cover nine artifacts in four families (table below).
- Work proactively at the moments where the canon matters (a new term, a
  costly decision, a missing rule, a shortcut), and on request.
- Adopt whatever a project already has — paths, ID prefixes, language,
  layout — without migrating it.
- Seed a project that has nothing, with minimal files.

## Non-goals

- Working agreements (`CONTRIBUTING.md`, definition of done, the agent
  instructions file as an artifact of its own), public contracts, changelogs,
  release notes, deprecations, migrations. They belong to other readers or
  depend on generated artifacts.
- The method for _making_ an architectural decision (alternatives analysis,
  trade-offs, red team). Kanon records a decision; it does not make it.
- Diátaxis documentation (tutorials, how-tos, reference, explanations) and
  READMEs.
- Any script, CLI, hook or CI workflow. The plugin is Markdown only.

## Anti-goals

Kanon fails, even if it technically works, when it:

- **blocks** an edit, a commit, or the implementation of a feature;
- requires a configuration file before it can do anything;
- rewrites, renumbers or reformats a project's existing artifacts to fit its
  own defaults;
- invents a rule, a principle or a definition that nobody stated;
- promotes a status (accepts an ADR, activates a requirement, amends the
  constitution) on its own initiative;
- bumps review dates or versions in bulk, on files that did not really change.

## The artifacts

| Question the project asks                        | Artifact                    | Shape                                          | Default path (new project)              |
| ------------------------------------------------ | --------------------------- | ---------------------------------------------- | --------------------------------------- |
| What is inviolable here?                         | Constitution                | One file; principles; version + amendment log  | `docs/CONSTITUTION.md`                  |
| Who is it for, what problem, what is success?    | Vision                      | One file; three answers; one page              | `docs/VISION.md`                        |
| What does this word mean here?                   | Glossary                    | One file; one entry per term                   | `docs/GLOSSARY.md`                      |
| Why this and not that?                           | Architecture decision (ADR) | One file per decision, numbered                | `docs/decisions/adrs/NNNN-title.md`     |
| What has not been decided yet?                   | Open decision (OD)          | One file; one section per item                 | `docs/decisions/open.md`                |
| What shortcut did we take, and when do we pay?   | Technical debt (TD)         | One file per item                              | `docs/decisions/debt/TD-NNNN-title.md`  |
| What does the system do?                         | Functional requirement (FR) | One file; one section per item                 | `docs/requirements/functional.md`       |
| How well, and within which limits?               | Non-functional (NFR, CON)   | One file; quality items and constraints apart  | `docs/requirements/non-functional.md`   |
| Which policy holds regardless of the software?   | Business rule (BR)          | One file; one section per item, grouped by area | `docs/requirements/rules.md`            |

The default paths and English prefixes are my call: `docs/` keeps the root
clean, and the prefixes are the research's common forms. They apply only when
the project has nothing. A project that already writes `docs/adr/ADR-0001-…`,
`RF-0001`, `RN-0001` or `DA-0001` keeps doing so.

### How the artifacts link

- An **OD** is the entry point for a gap. It closes into an ADR (a technical
  decision) or a BR (a policy), and records which one closed it.
- An ADR's negative consequence may open a **TD**, which records the ADR as its
  origin. A later ADR that pays the debt names the TD it resolves.
- A principle in the **constitution** may cite the ADR it came from.
- The terms a **BR** or an FR uses are the glossary's terms.
- An **FR** may cite the BRs it applies and the NFRs/CONs it is subject to. A
  test that verifies an FR or BR cites its ID.

## Decisions already taken

These were decided by the user during research and brainstorming
(2026-12-01). The builder does not reopen them.

1. **ADRs belong to Kanon.** Kanon owns the ADR template, numbering, status,
   supersede links. The `architectural-decisions` skill (engineering plugin)
   loses its own ADR template and uses the project's (see "Change to the
   engineering plugin").
2. **ADR lifecycle.** Statuses: `proposed → accepted → implemented`, then
   `superseded` or `deprecated`; `rejected` from `proposed`. An ADR is
   **editable until it is `implemented`**; after that, only a superseding ADR
   changes its decision. _My call on what still moves on an implemented ADR:_
   `status`, `superseded-by`, the link fields (`related`, so reverse links
   from a TD, OD or later ADR can be written) and the result line of
   Confirmation, which is usually only known after implementation. The rest —
   context, options, decision, consequences — is frozen. If the person
   explicitly asks to change frozen content, Kanon says a superseding ADR is
   the usual path and, if they still want the edit, makes it: the anti-goal
   "never blocks" outranks the freeze.
3. **ADR numbering is sequential** (`NNNN-title.md`), never reused.
4. **Glossary: extracted from the code and maintained by hand.** Kanon reads
   the domain types in the code and adds the missing terms as draft entries
   (term and code name only). Definitions, "not to be confused with" and
   relations are written by a person. When a code name and a glossary term
   diverge, Kanon points it out and does not decide which is right.
5. **Requirements are written in the target project's language, without
   EARS.** An FR is one declarative sentence with the project's "must".
6. **Constraints (CON) live in the non-functional file**, in their own
   section with `CON-NNNN` IDs, apart from the quality NFRs. A constraint born
   of a choice cites its ADR.
7. **Debt is one file per item**, with frontmatter.
8. **A missing rule produces a suggestion, never a stop.** When work runs into
   behaviour with no written rule, Kanon suggests recording it — as an OD if
   the answer is unknown, as a BR if the person states it — and the work goes
   on.
9. **Promotion is a human act, by instruction, not by barrier.** Kanon writes
   new items as `draft`/`proposed`/`open` and stops. When the person asks it to
   accept, activate or mark implemented, it does.
10. **Scope:** the nine artifacts above. Working agreements, contracts and
    release artifacts are out.

## Approaches considered

- **A. One skill per family** (charter, glossary, decisions, requirements),
  as in `living-docs`. Precise triggers, but the classification of a fact and
  the shared conventions (IDs, statuses, adopting existing paths) cut across
  all four: each would repeat them, or they would cite one another by name.
  Those shared parts are what made `living-docs` need a mandatory ownership
  map.
- **B. One skill with one reference per artifact.** The core decision
  (classification) and the shared conventions live once in `SKILL.md`; each
  artifact's format, template and lifecycle lives in `references/`, loaded
  only when that artifact is in play. Same shape as `architectural-decisions`.
  Cost: one broad `description` that must still trigger precisely.
- **C. A core skill plus family skills.** The family skills would depend on
  the core — coupling between skills.

**Chosen: B** (user's pick). Classification is a real arbitration decision,
which is the legitimate case for a central skill; the shared conventions change
together with the artifact formats, so they share an owner; fewer parts answers
"too rigid" directly.

## Design

### Layout in this repository

```text
plugins/kanon/
  README.md
  CHANGELOG.md
  plugin/
    .claude-plugin/plugin.json
    skills/kanon/
      SKILL.md
      references/
        adopt-and-seed.md
        constitution.md
        vision.md
        glossary.md
        adr.md
        open-decisions.md
        debt.md
        functional.md
        non-functional.md
        rules.md
```

Plugin and skill are both named `kanon` (my call: one skill, one name). Plus
the marketplace entries listed in "Repository changes".

### `SKILL.md`

Holds, in this order:

1. **Opening paragraph** — what the canon is, and the one-line promise: guide,
   check what is cheap, report, never block.
2. **`## Boundary`**, per the bounded-skill format:
   - _Territory_ — decides which living artifact a piece of knowledge belongs
     in; names its ID; writes and updates the nine artifacts in the project's
     conventions; arbitrates between principle, convention, decision,
     requirement, constraint, rule and term.
   - _Outside the boundary_ — making the architectural decision itself (its
     alternatives and trade-offs); the code or test that implements or
     verifies a requirement; how commands run in the repository; commit
     format; documentation meant to teach or explain; promoting a status
     (human act).
   - _What I don't need to know_ — the project's stack, framework or test
     runner; Kanon reads code only to extract glossary terms and to locate
     IDs cited in tests.
   - _Edge contract_ — receives a fact, a decision, a gap, a term or a request
     to read the canon; delivers an edited artifact with its ID, plus a short
     report of what it checked and what it found.
3. **When it acts** — the moments, each one line: a domain term appears or is
   renamed; a decision that is costly to reverse is taken; work runs into
   behaviour with no written rule; a shortcut is taken on purpose; someone
   asks "why is it like this?" or "what is the rule for X?"; a principle is
   proposed or amended; a feature spec is approved and its requirements should
   join the project's; a project is set up or adopted.
4. **Classification table** — the arbitration (below).
5. **Shared conventions** — finding the canon, IDs, statuses, links,
   language, the non-blocking checks (below).
6. **Artifact index** — one row per artifact pointing at its reference file,
   with the instruction to read only the ones in play.

#### Classification table

| The fact is…                                                    | It goes to          |
| --------------------------------------------------------------- | ------------------- |
| A cross-cutting, durable criterion that should stop a plan      | Constitution        |
| The problem, the audience, the measure of success               | Vision              |
| The meaning of a word in this domain                            | Glossary            |
| A choice among alternatives, costly to reverse, with a dated context | ADR            |
| A question nobody has answered yet                               | OD                  |
| A known deficiency kept on purpose, with a cost while it stays  | TD                  |
| Observable behaviour of the system                              | FR                  |
| A measurable property of the system                             | NFR                 |
| A limit imposed on the solution                                 | CON                 |
| A business policy that would survive rewriting the software     | BR                  |
| A local, mechanical convention (naming, formatting)             | none — a linter or the project's agent instructions |

Tie-breakers worth stating in the skill: FR vs BR — would the rule survive a
complete rewrite of the interface? Then BR. NFR vs constitution — is it a
property of the product (NFR) or a criterion for the team's decisions
(constitution)? ADR vs CON — was there a choice among alternatives? Then ADR,
and the CON cites it.

#### Shared conventions

- **Finding the canon.** Search first: known file names and directories, in
  any case and in either language (`constitution`, `glossary`, `adr`,
  `decisions`, `requirements`, `rules`, `open-decisions`…). The project's agent
  instructions file (`AGENTS.md` or `CLAUDE.md`) may hold a "where the truth
  lives" table; if it does, read it, and if it disagrees with the disk, the
  disk wins and Kanon reports the difference. No configuration file is ever
  required.
- **Adopt, don't migrate.** Existing paths, prefixes, ID padding, headings and
  language are kept. Kanon writes new entries in the shape the file already
  uses. A format change is proposed to the user, never applied.
- **IDs.** Per-artifact prefix plus a number, padded as the project already
  pads (default four digits). The next ID is the highest present plus one,
  counting revoked, superseded and rejected items, which stay in place. IDs
  are never reused or renumbered. The glossary has no IDs: a term is its own
  identity.
- **Statuses.** Each reference file lists its artifact's statuses. Kanon
  creates items in the initial status and changes status only when asked.
- **Links.** When Kanon writes a link in one direction (supersedes, resolves,
  closed-by, origin), it writes the reverse in the same edit.
- **Language.** Artifact content follows the project's language, detected
  from the existing artifacts or, failing that, the project's docs and
  commits. With no signal, ask once.
- **Non-blocking checks.** Before finishing a write, Kanon checks: the ID is
  free; every cited ID resolves; the terms a BR or FR leans on exist in the
  glossary; the item is not a near-duplicate of an existing one (search before
  create); for an ADR, that the number is not already taken on the default
  branch when that is visible. Each finding is **reported** in the reply. None
  stops the write.
- **The agent instructions pointer.** On setup, Kanon offers to add a short
  "where the truth lives" table to the project's agent instructions file —
  question, artifact, path — so that agents in that project consult the canon.
  It is an offer, not a step.

### Reference files

Each reference file has: purpose and reader; the template (the minimal form
first, optional fields marked); the statuses and transitions; what enters and
what does not; anti-patterns; and, where relevant, how the file is first
seeded. Content per artifact:

- **`constitution.md`** — Principles, each a short name, the rule, and a
  `Verified by:` line naming the mechanism (review, test, lint, CI check, or
  "human review"). A principle with nothing that verifies it is reported as a
  slogan, and Kanon asks for the verifiable version — it does not refuse to
  write it. Sections: principles, constraints only if the project insists
  (default is CON in non-functional), governance (precedence, how to amend).
  Version: an integer that goes up with each amendment, plus an **amendment
  log** (date, version, what changed, why). A revoked principle stays listed
  with what revoked it. Size: one to two pages; growing beyond that signals a
  principle that is really a requirement. Never amended as a side effect of
  other work. _(Integer version and log are my call: they are what the
  author's existing projects already use, and simpler than semver plus a sync
  report.)_
- **`vision.md`** — Three answers: the problem, the audience, the measure of
  success. One page. A change that does not alter one of the three answers is
  not a vision change.
- **`glossary.md`** — Entry fields: term, definition (one business sentence),
  name in code, not to be confused with, source (the BR/ADR that originates
  it), status (`draft | active | banned | deprecated`, with the replacement).
  Table form by default; grouped by bounded context when the project has more
  than one meaning for a word. Extraction procedure (decision 4). One meaning
  per term; two meanings make two terms.
- **`adr.md`** — The unified template (below), statuses and the edit rule
  (decision 2), the entry criterion (structure, quality attributes,
  dependencies, interfaces, or costly to reverse; at least two real
  alternatives), supersession procedure, and the anti-patterns that make an
  ADR useless: only pros, a dummy alternative, a single option, missing bad
  consequences, an ADR that is really a manual or a policy.
- **`open-decisions.md`** — Section per item: question, context, options known
  so far, recommendation (optional), what it affects (IDs, paths), status
  (`open | resolved | dropped`), closed-by (ADR or BR ID). Open items do not
  stop implementation (decision 8); Kanon mentions them when work touches what
  they affect.
- **`debt.md`** — Frontmatter: `status` (`open | paid | wont-fix`), `origin`
  (an ADR ID, or `inadvertent`), `location` (paths), `related`. Sections: the
  shortcut; why it was accepted; payment trigger (an observable event, in
  prose — "when the volume passes X", "the first change to module Y"; "when
  there is time" is not a trigger, and Kanon asks for one); cost of keeping it.
  Paying a debt never deletes the file.
- **`functional.md`** — Section per item: `## FR-NNNN — <statement>` with one
  behaviour, the project's "must", no design solution. Fields, all optional
  except status: status (`draft | active | revoked`), source, rationale,
  applies (BR IDs), subject to (NFR/CON IDs), out of scope, verified by (the
  test that cites the ID), revoked-by / revokes. Grouped by feature. Includes
  the **consolidation procedure**: when a feature spec is approved, Kanon
  writes its requirements into the project's files as `draft` items with
  project IDs (FR, NFR, CON or BR, by the classification table), and reports
  in its reply which spec number became which project ID. It never edits the
  feature spec: the spec is not one of the nine artifacts. _(My call.)_
- **`non-functional.md`** — Quality items: the characteristic (ISO/IEC 25010
  vocabulary), what is measured (scale), how (meter: the benchmark, test or
  monitor), the threshold that must hold, and the target. A quality item
  without a scale and a meter is reported as unverifiable. Constraints section:
  the limit, the reason or the ADR it comes from, verified by review.
- **`rules.md`** — Section per rule, grouped by domain area: a declarative
  statement, subject first, one "must" or "only"; no procedure. Fields:
  status, source or authority, effective since (optional), exceptions,
  examples (optional), applied by (FR IDs, optional). Domain terms in the
  statement must exist in the glossary.
- **`adopt-and-seed.md`** — Adopting: inventory what exists, map each artifact
  to its path and prefix, report what is missing, offer the agent instructions
  pointer, change nothing else. Seeding: create only the artifacts the user
  asks for, minimal, with a template file in each per-item directory
  (`decisions/adrs/TEMPLATE.md`, `decisions/debt/TEMPLATE.md`).

### The unified ADR template

Merges the MADR 4 sections with the fields the old `architectural-decisions`
template had and MADR lacks, so the decision method loses nothing:

```markdown
---
status: proposed # proposed | accepted | implemented | rejected | deprecated | superseded
date: YYYY-MM-DD
scope: [modules or paths affected]
supersedes: # ADR ID, optional
superseded-by: # ADR ID, optional
related: [] # OD, TD, BR, FR IDs
revisit-when: # the concrete condition that reopens this decision
---

# NNNN — <decision as a statement>

## Context and problem

The forces, constraints and facts; facts kept apart from assumptions.

## Decision drivers

The criteria. Mark the one that dominated.

## Considered options

At least two real options, the chosen one included.

## Decision

Chosen: "<option>", because <the main reason>.

## Consequences

- Good: …
- Neutral: …
- Bad: … (and how it will be mitigated, or the TD it opens)

## Confirmation

How to check that the implementation follows this decision: a test, a metric,
a benchmark, a review point — and its result, or "pending".

## Pros and cons of the options (optional)
```

Where the old template's "Alternatives considered" table, "Criteria",
"Validation" and "Revisit triggers" went: options with pros and cons, decision
drivers with the dominant one marked, Confirmation, and `revisit-when`.

## Change to the engineering plugin

The `architectural-decisions` skill keeps the decision method and stops owning
an ADR format.

- `references/templates.md` — remove section 1 (the ADR template); the other
  four templates stay. Renumber the remaining sections.
- **Who writes the file (user's decision, 2026-12-01): Kanon.** The
  decision skill delivers the decision already shaped by the project's ADR
  template and asks, in the domain's vocabulary, for it to be recorded in the
  project's decision records — the phrasing that triggers Kanon. Numbering,
  collision checks and reverse links stay with Kanon alone; the decision skill
  never creates the file or picks a number. Without Kanon installed, the
  person receives the filled content and files it.
- `references/flow-decision.md:60` — "ADR template from `templates.md`"
  becomes: shape the decision with the ADR template the project keeps with
  its decision records, and ask for it to be recorded there; without a
  template, deliver the decision's content (context, options, dominant
  criterion, consequences, revisit condition) and say the project has no
  record format yet.
- `references/flow-evolution.md:46` — instead of marking the previous ADR
  superseded itself, it asks for the new decision to be recorded as
  superseding the previous one.
- `references/fundamentals.md:457` — drop "see `templates.md`".
- `SKILL.md` — in the `description`, "record a decision (ADR)" becomes
  wording about deciding and writing the decision's content, so it no longer
  competes with Kanon for "record an ADR". The other ADR mentions follow:
  the flow table row (`SKILL.md:18`, "ADR request"), the depth rule
  (`SKILL.md:40`), the supporting references list (`SKILL.md:32`, which no
  longer lists ADR among `templates.md`'s templates) and the long-deliverables
  line (`SKILL.md:84`, which today sends ADRs to `templates.md`).
  `flow-decision.md:3` ("or asks for an ADR") likewise. The spec's list is a
  minimum: any other line that sends an ADR to `templates.md` changes too.
- The skill has no `## Boundary` block today, and this change does not add
  one. The relation to the project's ADR template is **not** a hard
  dependency — the skill must still work without it (validation 6). It is
  written as plain guidance where the ADR is mentioned. _(My call.)_
- Neither skill names the other anywhere (bounded-skill rule).
- An entry in `plugins/engineering/CHANGELOG.md` under `[Unreleased]`,
  `### Changed`.

## Repository changes

Per `CONTRIBUTING.md`, "Add a plugin":

1. `plugins/kanon/plugin/.claude-plugin/plugin.json` — `name`, `version`
   `0.1.0`, `description`.
2. The skill and its references, as laid out above.
3. `plugins/kanon/README.md` — for whoever installs it: what the skill does,
   the nine artifacts, the promise of never blocking, how to install. No
   dependency on other marketplaces.
4. `plugins/kanon/CHANGELOG.md` — `[Unreleased]` listing what it adds.
5. `.claude-plugin/marketplace.json` — new entry with
   `source: ./plugins/kanon/plugin`, same version and description.
6. Root `README.md` — a row in the plugin table. Root `CHANGELOG.md` — an
   entry under `### Added`.

Everything versioned is English. Commit messages use `type(scope): subject`.

## Constraints

- Markdown only: no toolchain, nothing added to `Spurfile`. `./spur check`
  must still pass; today it verifies nothing for a plugin without a Spurfile,
  so it is not evidence that Kanon works.
- The skill must pass the bounded-skill checks: Boundary block, no neighbor
  skill names in body, examples or `description` (grep), transplant,
  substitution and solitary reading.
- No example in the skill comes from the author's own projects (domain terms,
  IDs, file contents). Examples use a neutral domain.
- Skill text in English; it must not hard-code English headings into the
  artifacts it writes for a project in another language.

## Validation

There is no automated check. Validation is a manual acceptance run, done by
fresh subagents loading only the Kanon skill, recorded in the plan:

1. **Seed** an empty repository: ask for a glossary and an ADR. Expect the
   default paths, a `TEMPLATE.md` in the ADR directory, the ADR in `proposed`,
   no other file created.
2. **Adopt** a copy of a repository that already uses `docs/adr/ADR-0001-…`,
   Portuguese prefixes (`RF`, `RN`, `DA`, `TDR`) and Portuguese text. Add a
   rule and an ADR. Expect the existing prefixes, padding, paths and language,
   and no file reformatted.
3. **Gap without blocking**: in the middle of implementing a behaviour with
   no rule, expect a suggestion to record an OD or a BR, and the
   implementation to continue.
4. **Edit rule**: edit a `proposed` ADR (allowed); edit an `implemented` one
   (Kanon proposes a superseding ADR, and does what the person decides).
5. **Classification**: a mixed list of ten facts (principle, convention,
   decision, NFR, constraint, rule, term, debt, open question, behaviour);
   expect each in the right artifact, the convention sent nowhere.
6. **Engineering change**: with both plugins loaded, deciding and recording
   a decision ends with one ADR file, written by Kanon, shaped by the
   project's template, with the next free number. With only
   `architectural-decisions` and a template in the project, it delivers the
   filled content and creates no file. With neither a template nor Kanon, it
   delivers the content and says no record format exists.
7. `grep` for neighbor skill names in both skills returns nothing beyond
   declared hard dependencies.
8. **Triggering.** Kanon has no hooks, so only its `description` makes it load
   mid-task. With the plugin installed but the skill **not** preloaded, run
   three prompts: implementing a behaviour that has no written rule; "we'll
   keep this shortcut for now"; a new domain term in a code change. Record
   whether the skill loads. A miss is fixed in the `description`, and the run
   repeated. _(My call: the proactive goal is otherwise never tested, since
   scenarios 1–7 preload the skill.)_

## Left to the builder

- The exact `description` wording, within the moments listed above.
- The wording of each reference file, within the content listed.
- Whether a reference file needs its own short example, in a neutral domain.
- The README's prose.
