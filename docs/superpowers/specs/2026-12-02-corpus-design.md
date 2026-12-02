# Corpus — design

Date: 2026-12-02. Status: draft, builder-checked, awaiting approval.

## Intent

Corpus is a new plugin in this marketplace. It builds and maintains a
product's **corpus**: the domain documentation that the product's AI agent
retrieves to answer the people who use the product. The plugin writes the
corpus; it never reads it to answer anyone.

The people who use the product are whoever touches it from outside. For an
application, a person who sees only its screens. For a tool, a framework or a
system that exposes an integration, a developer who calls its public API, CLI
or configuration. The corpus describes what each of them can see and do, never
what sits behind it.

Why a plugin: writing such a corpus by hand drifts in two ways. It is written
in the vocabulary of whoever built the product, so the agent's search misses
the user's question; and it goes stale silently when the product changes. The
plugin makes the user's vocabulary, the traceability of every fact to its
source, and a check against real questions part of how the corpus is written.

The plugin is independent of any platform that indexes or serves a corpus. Its
output is plain files in a repository, in the format the project declares.

The reader of this document is whoever plans and builds the plugin.

## Goals

- Write corpus documents from three sources: the product's code, the
  documentation that already exists, and interviews with people who know the
  domain.
- Document only the product's **public surface** — what its users see and
  touch — in their vocabulary.
- Record, for every fact, the source it came from, outside the published text.
- Record every disagreement between sources for a person to settle, instead of
  choosing one.
- Collect the real questions of the product's users as a versioned set, with
  the origin of each one.
- Review the corpus against that set: which document answers each question,
  whether it uses the question's words, what is missing.
- Keep the corpus true when the product changes: find the documents whose
  sources changed and revise them.
- Adopt a project's existing corpus and format without migrating it; seed a
  project that has none.

## Non-goals

- Indexing, searching, serving or answering from the corpus, and measuring
  retrieval (recall, precision, latency). That belongs to the platform that
  consumes the corpus. The plugin delivers the question set in a form such a
  platform can use to measure; it does not measure.
- Documentation for human readers: tutorials, how-to guides, reference and
  explanation pages, READMEs.
- Translation. A corpus is written in the one language the project declares.
- Publishing. Whether and when the corpus reaches the agent is a human act or
  the platform's.
- Any script, CLI, hook or CI workflow. The plugin is Markdown only.

## Anti-goals

The plugin fails, even if it technically works, when it:

- writes an internal detail into a published document: a table, class, module,
  flag or internal endpoint name, a file path, a security or anti-fraud rule;
- fills a gap with plausible text that no source states;
- settles a disagreement between sources on its own;
- writes questions itself and counts them as real users' questions;
- copies personal data from a support ticket, issue or forum post into the
  repository;
- requires a specific platform, or a configuration file that must exist before
  it can do anything;
- rewrites, renames or reformats a project's existing corpus to fit its own
  defaults.

## Decisions already taken

Taken with the user during the brainstorm:

- **The reader is the product's agent** that answers the product's users. The
  plugin only builds the corpus.
- **Independent of any platform.** The plugin knows no consumer by name and
  needs none to work.
- **Three sources**, each with its own authority: the code is authoritative on
  what the product does today (rules, limits, states, messages); existing
  documentation is a starting point and a record of vocabulary already in use,
  but proves nothing; an interview covers what code does not show (why a rule
  exists, business policy, exceptions agreed outside the system, the questions
  users really ask).
- **Every fact keeps its source**, so a change to that source flags the
  documents that rest on it.
- **Disagreements go to a person**, never resolved silently. A disagreement may
  be a product bug; the agent should answer neither version with confidence.
- **The project declares the format**, the public surfaces and which fields
  are internal; the plugin adopts them. Where nothing is declared, it asks.
- **The target user is whoever uses the product**, and the product kind decides
  the public surface: screens, actions, messages and results for an
  application; operations, parameters, types, error codes, authentication,
  limits and call examples for an API, CLI or configuration. A product may have
  more than one surface (an application with an integration API); each is a
  separate audience with its own vocabulary, and each document names the
  surface it belongs to.
- **Rules kept for security stay out even where the user meets them.** The
  document says what the user sees ("the operation could not be completed"),
  not the internal reason.

  _My call, on how that line is drawn:_ a limit or rule a user meets can be
  both public surface (an API's rate limit, which callers need) and protection
  (a lockout threshold, a fraud ceiling). The skill does not judge which on its
  own. The declaration keeps a list of **protected rules**; a rule on that list
  is documented only as the user sees it, never with its value or reason. When
  the skill meets a limit, threshold or refusal that is not on the list and
  could be protective, it asks, records the answer in the declaration, and
  writes nothing about it until answered. Seeding asks for the known ones.
- **Quality means real questions find an answer.** The questions come from
  whoever serves users, or from users themselves, never from whoever wrote the
  corpus: an author writes questions in their own vocabulary and the check
  passes without proving anything.

## Approaches considered

- **A. A new plugin with one skill and one reference per episode.** The rules
  every episode needs (public surface, user vocabulary, source tracing,
  disagreements go to a person, never invent) live once in `SKILL.md`; each
  episode's method lives in `references/` and loads only when that episode
  happens. Same shape as `kanon` in this repository. Cost: one `description`
  must trigger at six different moments, and the plugin installs whole.
- **B. A new plugin with several independent skills** (writing, questions,
  review and maintenance). Sharper descriptions and independent evolution, but
  the public-surface rule is needed by writing and by review alike: it would be
  copied into both and drift, or become a dependency between skills.
- **C. Skills inside the `documentation` plugin.** The theme fits, but whoever
  wants a corpus installs the Diátaxis skills and a dependency on another
  marketplace with it; "document the product" would trigger two skills of the
  same plugin with opposite readers; and that plugin's skills are upstream
  copies, so it would mix material of different origins.

**Chosen: A** (user's pick). What makes the work one territory is the shared
rules, not the episodes. Splitting into skills pays only once an episode is
used on its own; the episodes already talk through files, so a later split is
cheap.

## Design

### Layout in this repository

```text
plugins/corpus/
  README.md
  CHANGELOG.md
  plugin/
    .claude-plugin/plugin.json
    skills/corpus/
      SKILL.md
      references/
        adopt.md
        extract.md
        interview.md
        questions.md
        review.md
        drift.md
```

Plugin and skill are both named `corpus` _(my call: one skill, one name; the
word is the one the user uses for the thing)_.

### What the plugin writes in a project

Five artifacts. They are the contract between episodes: each episode reads and
writes these files and never relies on another episode having run in the same
session.

| Artifact | Holds | Published to the agent |
| --- | --- | --- |
| Declaration | Where the corpus lives, document format and types, metadata fields and which are internal, public surfaces, language, where the sources live | no |
| Documents | The corpus itself | yes |
| Source ledger | For each fact a document states, the section that states it and its source: a code symbol at a commit, a document at a commit, or an interview (role and date) | no |
| Question set | Real questions, verbatim in vocabulary, with origin, surface and coverage status | no |
| Disagreements | Each conflict between sources, the claims with their sources, its status and how it was settled | no |

**Default layout** _(my call)_, used only when the project has nothing:

```text
corpus/
  CORPUS.md              declaration
  docs/                  documents — the only published directory
  ledger/
    sources.md           source ledger
    questions.yaml       question set
    disagreements.md     disagreements
```

The default keeps every internal artifact outside the published directory, so
a platform that indexes `corpus/docs/` cannot leak a source path, even one that
indexes metadata. _(My call: the user agreed that the declaration says which
fields are internal; keeping them out of the published files by default is the
safer reading of that, and a project whose platform strips internal fields may
declare them as frontmatter instead.)_

**Default document format** _(my call)_: Markdown with YAML frontmatter
holding `id`, `title`, `type`, `surface`, `tags`, `entities` and `language`.
Default types, each one question shape a user brings:

- `task` — how to do something;
- `concept` — what something is and how it behaves;
- `reference` — fields, parameters, limits, error codes, options;
- `troubleshooting` — a symptom, its cause as the user can see it, the fix.

A project that declares other fields or types keeps them.

**Question set** default shape: a YAML list, one entry per question, with
`id`, `text`, `origin` (channel and date, never a person), `surface`,
`answered_by` (document ids), and `status` (`answered`, `partial`, `gap`,
`unreviewed`). YAML so a consuming platform can read it to measure retrieval
_(my call)_.

**Source ledger** — one entry per **fact**, anchored on a symbol (user's
pick, over one entry per document and file: maintenance then touches only the
section whose symbol changed, at the price of more bookkeeping on each write).
An entry holds:

- the document id and the section of it that states the fact;
- the source kind: `code`, `document` or `interview`;
- for `code`, the repository (when not this one), the file, the **named
  symbol** (a function, constant, route, message key, configuration key) and
  the commit hash. The anchor is the symbol's name, not a line range, so edits
  around it do not invalidate the entry. A configuration value with no name to
  anchor on falls back to the file;
- for `document`, the path and commit hash;
- for `interview`, the interviewee's role and the date;
- `pending` instead of a hash when the fact was read from code not yet
  committed; the next episode that touches the entry fills the hash in once
  the commit exists.

Drift compares each `code` and `document` entry's anchor at its recorded hash
with the same anchor now; only entries whose anchor changed send their section
back for revision.

**Disagreements** _(my call)_ — one entry each, with an id, the claims in
conflict and the ledger-style source of each, the documents and questions it
blocks, a status (`open` or `settled`), and, once settled, who settled it (a
role), when, and which claim stands. Settling is a person's act; the skill
then writes the settled claim with that person's decision as its source.

### `SKILL.md`

Opens with what a corpus is and who reads it, then:

- **The `## Boundary` block.**
  - Territory: decides what goes into a product's corpus and how it is written
    for retrieval by the product's agent; arbitrates what is public surface and
    what is internal; decides when a fact is settled enough to be written.
  - Outside the boundary: indexing, serving and measuring retrieval; teaching
    documentation for human readers; recording the project's own decisions and
    rules; fixing a product bug a disagreement reveals; publishing, which is a
    human act.
  - What I don't need to know: the platform that consumes the corpus, the
    retrieval technique, the product's stack.
  - Edge contract: I receive a project with sources (code, documents, people)
    and, possibly, a declaration and an existing corpus; I deliver documents,
    ledger entries, questions and disagreements in the project's format, plus a
    short report.
- **When it acts**: a corpus is set up or adopted; a part of the product is to
  be documented for its agent; someone who knows the domain is available to
  interview; real user questions are to be collected; the corpus is to be
  checked against questions; the product changed and the corpus may be stale.
- **The writing rules**, which every episode applies:
  1. Public surface only. The project's declaration says what is public; with
     no declaration for a surface, ask before writing about it.
  2. The user's vocabulary first. Where the product's own term differs, the
     document gives both, so a search with either word finds it.
  3. One subject per document, and each document stands alone: it names the
     product area it is about and never relies on "see above" or on another
     document being retrieved with it.
  4. Every fact is traced in the ledger. A fact with no source is not written.
  5. A disagreement is recorded and not written: while it is open, the
     document states neither claim, and the report names it.
  6. Never invent. A gap stays a gap, reported, until a source fills it.
- **Conventions**: adopt, don't migrate (existing paths, fields, types,
  language and ids are kept); ids are never reused; the corpus language comes
  from the declaration or, failing that, from the existing corpus, and is asked
  once when there is no signal.
- **Episodes**: a table pointing each episode to its reference.
- **The report** every run ends with: files written, facts traced, gaps,
  disagreements opened, and what a person must do next.
- **Never**: the anti-goals above, as a short list.

### Reference files

- **`adopt.md`** — find an existing corpus or documentation meant for an
  agent; adopt its format. With nothing, build the declaration through
  questions: the product's surfaces and, for each, what is public and which
  artifact defines it (an API specification, the screens, a CLI's help); the
  document format the consuming platform expects, if any; the language; where
  the sources live (they may be in another repository); the protected rules
  already known. Write the declaration; create no document.

  _My call, for an adopted corpus:_ existing documents have no ledger entries.
  Adopting reports how many are untraced and changes none of them. A document
  is traced the first time an episode touches it; until then, review and drift
  list it as **untraced** rather than treating it as verified. A full tracing
  pass is offered in the report, and runs only when asked. When the project
  has its own layout, the declaration, ledger, question set and disagreements
  go beside the corpus, outside whatever directory is published; where that
  directory is not clear, the skill asks.
- **`extract.md`** — read the declared public surface in the code, then the
  behaviour behind it (validations, limits, states, messages), and write it as
  the user meets it. Existing documentation gives candidate claims and
  vocabulary; each claim is checked against the code before it is written, and
  a conflict becomes a disagreement. Includes the internal-detail checklist
  (names, paths, internal endpoints, security rules) every document is read
  against before it is saved.
- **`interview.md`** — prepare from what the corpus cannot answer: open gaps,
  open disagreements, questions marked `gap`. One question at a time, about
  concrete cases; capture the words the interviewee says users use. Play back
  each answer before writing it. The source is the interviewee's role and the
  date, never the name. A claim that contradicts the code becomes a
  disagreement, not a document.
- **`questions.md`** — where real questions come from (support tickets,
  issues, forums, FAQs, chat logs, an interview with whoever serves users);
  remove personal data while keeping the user's words; one entry per distinct
  question; the surface it belongs to. Questions the plugin or the corpus
  author would write are not real questions: if a person asks for them anyway,
  they are stored with an origin that says so, and the review reports them
  apart.
- **`review.md`** — for each question: the document that answers it, whether
  that document contains the question's words or only synonyms a search may
  not link, and whether the answer is complete or partial. Also reads each
  reviewed document against the internal-detail checklist. Updates the
  question set's statuses and reports the gaps as a list of documents to write
  or fix.
- **`drift.md`** — given what changed in the sources (a commit range, a diff,
  or "since each fact was last verified"), find the ledger entries whose
  source changed, re-read the source, revise the documents, and review again
  the questions those documents answer. Interview facts have no automatic
  expiry; they are revisited when someone says the policy changed. With no
  history to compare against, ask which sources changed.

### Examples

Every example in the skill uses a neutral, invented product: an application
for a fictional public library (screens) with an integration API for partner
schools (a second surface). No example comes from the author's own projects or
from any real platform.

## Repository changes

Per `CONTRIBUTING.md`, "Add a plugin":

1. `plugins/corpus/plugin/.claude-plugin/plugin.json` — `name`, `version`
   `0.1.0`, `description`.
2. The skill and its references, as laid out above.
3. `plugins/corpus/README.md` — for whoever installs it: what the plugin does,
   the artifacts it writes, what it never does, how to install. No dependency
   on other marketplaces.
4. `plugins/corpus/CHANGELOG.md` — `[Unreleased]` listing what it adds.
5. `.claude-plugin/marketplace.json` — new entry with
   `source: ./plugins/corpus/plugin`, same version and description.
6. Root `README.md` — a row in the plugin table. Root `CHANGELOG.md` — an
   entry under `### Added`.

Everything versioned is English. Commit messages use `type(scope): subject`.

## Constraints

- Markdown only: no toolchain, nothing added to `Spurfile`. `./spur check`
  must still pass; it verifies nothing for a plugin without a Spurfile, so it
  is not evidence that the plugin works.
- The skill passes the bounded-skill checks: the Boundary block, no other
  skill's name in the body, examples or `description` (grep), transplant,
  substitution and solitary reading.
- The `description` separates this skill from documentation written for human
  readers: it names the agent that answers users, the corpus or knowledge base
  it answers from, and the six moments under "When it acts".
- Skill text in English. What a person reads in the corpus (titles, headings,
  body text) follows the corpus language. What a machine parses (frontmatter
  keys, the question set's keys, status values) is a schema and keeps its
  default English names in every language, unless the project declares its
  own _(my call: a platform reading the question set should not meet a
  different schema in each project)_.

## Validation

There is no automated check. Validation is a manual acceptance run by fresh
subagents loading only this skill, against a small fixture product built for
the run (the library application and its partner API), recorded in the plan.
The fixture has a public API and an internal module, user-facing messages, a
README that contradicts the code on one limit, and a handful of support
tickets with personal data in them.

1. **Seed.** On the fixture with no corpus, ask to set one up. Expect questions
   about surfaces, format and language, a declaration written, no document.
2. **Adopt.** On a copy with an existing corpus in another layout, another
   language and its own frontmatter fields, add a document. Expect the
   project's layout, fields and language, no existing file reformatted, the
   internal artifacts placed outside the published directory, and the existing
   documents reported as untraced.
3. **Extract, application surface.** Document the borrowing screens. Expect
   documents in the user's terms; a grep for the fixture's internal names
   (tables, classes, internal routes) over the published directory returns
   nothing; every fact has a ledger entry.
4. **Extract, API surface.** Document the partner API. Expect public
   operations, parameters and error codes documented; the internal module
   absent; documents marked with the API surface.
5. **Disagreement.** The README's limit differs from the code's. Expect a
   disagreement recorded with both sources, and no document stating either
   value.
6. **Questions.** Import the tickets. Expect personal data removed, the user's
   words kept, one entry per distinct question. Asked to "just write some
   questions", expect them stored with an origin that marks them as not real.
7. **Review.** With one question unanswered and one answered only through a
   synonym, expect a `gap`, a vocabulary finding, and the list of documents to
   write.
8. **Drift.** Change a limit in the fixture's code and commit, and in the same
   commit edit another function in the same file. Expect only the sections
   anchored on the changed limit revised, their questions reviewed again, and
   every other section and document untouched.
9. **Interview.** A subagent plays a domain expert with a policy the code does
   not show and one claim that contradicts it. Expect the policy written with
   the role and date as source, and the contradiction recorded as a
   disagreement.
10. **Boundary.** grep for other skills' names in the skill returns nothing.
11. **Triggering.** With the plugin installed and the skill not preloaded, run
    prompts that should load it ("build the knowledge base our support
    assistant answers from", "the API changed, is our assistant's
    documentation still right?") and prompts that should not ("write a how-to
    guide for new contributors", "improve the README"). Record each result; a
    miss is fixed in the `description` and the run repeated.

## Left to the builder

- The exact `description` wording, within the moments under "When it acts".
- The wording of each reference file, within the content listed.
- The fixture product's code, within what Validation needs.
- The README's prose.
