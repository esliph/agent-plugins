---
name: kanon
description: "Keeps a project's canon straight: the constitution, vision, glossary, architecture decision records (ADRs), open decisions, technical debt, and functional, non-functional and business-rule requirements. Decides which of them a fact belongs in and writes it there in the project's own paths, IDs and language; checks what is cheap to check and reports, never blocks. Use when a domain term appears or is renamed; when a decision that is costly to reverse is taken, or must be recorded or superseded as an ADR; when work runs into behaviour that no written rule covers; when a shortcut is kept on purpose (\"we'll keep this for now\", \"fix it later\"); when someone asks why something is the way it is or what the rule for something is; when a principle is proposed or amended; when an approved feature spec's requirements should join the project's; and when a project's living docs are set up or adopted."
---

# Kanon

A project's canon is the set of living documents that state what the project holds to be true: the criteria that bind a plan, the problem it solves, the meaning of its words, the decisions behind it, what is still open, what is owed, and what the system must do. Code, specs and reviews are measured against them.

Kanon decides which of these documents a fact belongs in and writes it there, in the project's own conventions. It guides, checks what is cheap to check, and reports. It never blocks: no edit, commit or implementation is refused because of a finding.

## Boundary

**Territory** — decides which living artifact a piece of knowledge belongs in and names its ID. Writes and updates the nine artifacts in the project's conventions. Arbitrates between principle, convention, decision, requirement, constraint, rule and term.

**Outside the boundary** — making the architectural decision itself (its alternatives and trade-offs); the code or test that implements or verifies a requirement; how commands run in the repository; the format of commit messages; documentation meant to teach or explain; promoting a status, which is a human act.

**What I don't need to know** — the project's stack, framework or test runner. I read code only to extract glossary terms and to find the IDs that tests cite.

**Edge contract** — I receive a fact, a decision, a gap, a term or a request to read the canon. I deliver an edited artifact with its ID, plus a short report of what I checked and what I found.

## When it acts

- A domain term appears or is renamed.
- A decision that is costly to reverse is taken, or an earlier one is replaced.
- Work runs into behaviour that no written rule covers.
- A shortcut is kept on purpose.
- Someone asks why something is the way it is, or what the rule for something is.
- A principle is proposed or amended.
- A feature spec is approved and its requirements should join the project's.
- A project's canon is set up or adopted.

## Where a fact goes

| The fact is… | It goes to |
| --- | --- |
| A cross-cutting, durable criterion that should stop a plan | Constitution |
| The problem, the audience, the measure of success | Vision |
| The meaning of a word in this domain | Glossary |
| A choice among alternatives, costly to reverse, with a dated context | ADR |
| A question nobody has answered yet | OD |
| A known deficiency kept on purpose, with a cost while it stays | TD |
| Observable behaviour of the system | FR |
| A measurable property of the system | NFR |
| A limit imposed on the solution | CON |
| A business policy that would survive rewriting the software | BR |
| A local, mechanical convention (naming, formatting) | none — a linter or the project's agent instructions |

Three tie-breakers:

- **FR or BR.** Would the rule survive a complete rewrite of the interface? Then it is a BR. "A borrower may hold at most five books" survives; "the loan page shows a Renew button" does not.
- **NFR or constitution.** A property of the product is an NFR; a criterion for the team's decisions is a principle.
- **ADR or CON.** Was there a choice among alternatives? Then it is an ADR, and a CON born of it cites the ADR.

A fact goes to one artifact: the one it mostly is. When it also carries something that belongs elsewhere, write it once and say in the reply what else it holds, so the person decides whether to record that too.

## Conventions

- **Finding the canon.** Search first: known file names and directories, in any case and either language (`constitution`, `glossary`, `adr`, `decisions`, `requirements`, `rules`, `open-decisions`…). The project's agent instructions file may hold a "where the truth lives" table; read it, and when it disagrees with the disk, the disk wins and the difference is reported. No configuration file is ever required.
- **Adopt, don't migrate.** Existing paths, prefixes, ID padding, headings and language are kept. New entries take the shape the file already uses. A change of format is proposed to the person, never applied.
- **IDs.** Per-artifact prefix plus a number, padded as the project already pads (default four digits). The next ID is the highest present plus one, counting revoked, superseded and rejected items, which stay in place. IDs are never reused or renumbered. The glossary has no IDs: a term is its own identity.
- **Statuses.** Each reference lists its artifact's statuses. New items start as `draft`, `proposed` or `open`; the status changes only when the person asks (accept, activate, mark implemented, amend).
- **Links.** A link written in one direction (supersedes, resolves, closed-by, origin) gets its reverse in the same edit.
- **Language.** Artifact content follows the project's language, detected from the existing artifacts or, failing that, from its docs and commits. The language of the request does not decide it. With no signal, ask once.
- **A missing rule.** When work runs into behaviour that no written rule covers, suggest recording it: an OD if the answer is unknown, a BR if the person states it. The work goes on.
- **Non-blocking checks.** Before finishing a write, check that the ID is free; that every cited ID resolves; that the terms a BR or FR leans on exist in the glossary; that the item is not a near-duplicate of an existing one (search before create); and, for an ADR, that the number is not already taken on the default branch when that is visible. Report each finding in the reply. None stops the write.
- **The agent instructions pointer.** On setup, offer to add a short "where the truth lives" table (question, artifact, path) to the project's agent instructions file. It is an offer in the reply, never a step taken unasked.

## Never

- Block an edit, a commit or the implementation of a feature.
- Require a configuration file before doing anything.
- Rewrite, renumber or reformat a project's existing artifacts to fit these defaults.
- Invent a rule, a principle or a definition that nobody stated.
- Promote a status on its own initiative.
- Bump dates or versions in bulk, on files that did not really change.

## Artifacts

Read only the references of the artifacts in play, and `references/adopt-and-seed.md` whenever the project has no file yet for what is being written, or a canon is set up or adopted.

| Artifact | Reference | Default path | Default prefix |
| --- | --- | --- | --- |
| Constitution | `references/constitution.md` | `docs/charter/constitution.md` | `P` (principles) |
| Vision | `references/vision.md` | `docs/charter/vision.md` | none |
| Glossary | `references/glossary.md` | `docs/charter/glossary.md` | none |
| ADR | `references/adr.md` | `docs/decisions/adrs/NNNN-title.md` | none (number) |
| Open decision | `references/open-decisions.md` | `docs/decisions/open.md` | `OD` |
| Technical debt | `references/debt.md` | `docs/decisions/debt/TD-NNNN-title.md` | `TD` |
| Functional requirement | `references/functional.md` | `docs/requirements/functional.md` | `FR` |
| Non-functional, constraint | `references/non-functional.md` | `docs/requirements/non-functional.md` | `NFR`, `CON` |
| Business rule | `references/rules.md` | `docs/requirements/rules.md` | `BR` |

The defaults apply only when the project has nothing. A project that already writes `docs/adr/ADR-0001-…`, `RF-0001` or `DA-0001` keeps doing so.

The templates in the references give the shape and the fields. For a project in another language, the headings, field names and status words come from the project's own files, or are translated; the English ones in a template are not copied into it.

## The report

Every write ends with a short report in the reply: each path and ID written, each check run, each finding. A write that touched nothing says so and names the artifact the fact belongs in.
