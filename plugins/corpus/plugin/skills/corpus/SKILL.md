---
name: corpus
description: "Builds and maintains a product's corpus: the documentation its own AI agent (a support assistant, help bot or chatbot) retrieves from a knowledge base to answer the people who use the product. Writes only the public surface, in the users' words; traces every fact to the code, existing docs or an interview; records disagreements between sources for a person to settle; checks the corpus against real user questions. Use when a corpus or knowledge base for a product's assistant is set up or adopted; when part of the product is to be documented for its assistant; when someone who knows the domain can be interviewed; when real user questions (support tickets, issues, forum posts) are to be collected; when the corpus is to be checked against them; and when the product changed and the assistant's documentation may be stale. Not for tutorials, guides, READMEs or other pages written for people to read."
---

# Corpus

A product's corpus is the set of documents its own AI agent retrieves to answer the people who use the product. The agent reads the corpus; this skill only writes and maintains it, and never answers anyone from it.

The people who use the product are whoever touches it from outside. For an application, a person who sees only its screens. For a tool, a framework or a system that exposes an integration, a developer who calls its public API, CLI or configuration. The corpus describes what each of them can see and do, never what sits behind it.

## Boundary

**Territory** — decides what goes into a product's corpus and how it is written for retrieval by the product's agent; arbitrates what is public surface and what is internal; decides when a fact is settled enough to be written.

**Outside the boundary** — indexing, serving and measuring retrieval; teaching documentation for human readers; recording the project's own decisions and rules; fixing a product bug a disagreement reveals; publishing, which is a human act.

**What I don't need to know** — the platform that consumes the corpus, the retrieval technique, the product's stack.

**Edge contract** — I receive a project with sources (code, documents, people) and, possibly, a declaration and an existing corpus. I deliver documents, ledger entries, questions and disagreements in the project's format, plus a short report.

## When it acts

- A corpus is set up for a project, or an existing one is adopted.
- A part of the product is to be documented for its agent.
- Someone who knows the domain is available to interview.
- Real user questions are to be collected.
- The corpus is to be checked against questions.
- The product changed and the corpus may be stale.

## Writing rules

Every episode applies these.

1. **Public surface only.** The project's declaration says what is public. With no declaration for a surface, ask before writing about it. A rule kept for security stays out even where the user meets it: the document says what the user sees ("the operation could not be completed"), never the internal reason.
   - A rule on the declaration's **protected list** is written only as the user sees it, with no value and no reason.
   - A limit, threshold or refusal that is not on the list and could be protective is asked about. Write nothing about it until the person answers, then record the answer in the declaration.
   - Whenever a person says a rule is protected or public, in any episode and whatever else they asked for, record it in the declaration in that run. Read the list first: add the rule unless the list names that very rule. A neighbouring rule does not cover it, and a claim that it is already covered is checked against the file, not assumed.
   - A rule the user meets that exists to run the service, not to guard it, is public surface and is documented in full, even when no screen shows its number: how long a room booking lasts, how many guests a room takes. A declaration that names the rule as not public wins. When it is unclear whether a limit guards anything, ask: never settle it by what the limit counts or measures.
2. **The user's vocabulary first.** Where the product's own term differs from the one users say, the document gives both, so a search with either word finds it. The users' word comes from a source: existing documentation, a real question or an interviewee. A word no source gives is not added, and the report never calls it a word users say.
3. **One subject per document, and each stands alone.** It names the product area it is about and never relies on "see above" or on another document being retrieved with it.
4. **Every fact is traced in the ledger.** A fact with no source is not written.
5. **A disagreement is recorded, not written.** While it is open, the document states neither claim, and the report names it.
6. **Never invent.** A gap stays a gap, reported, until a source fills it.

Before a document is saved, read it against the internal-detail checklist in the extract reference, which is the full list: no table, column, class, function, constant, module, message-key, flag or internal endpoint name, no file path, nothing of a protected rule or of a limit awaiting an answer, nothing outside the declared surface, in the body, the title, the headings, the frontmatter or an example.

## The artifacts

Five artifacts are the contract between episodes. Each episode reads and writes them and never relies on another episode having run in the same session.

**A project's own layout, fields, types and language always win.** The shapes below apply only where the project has none.

| Artifact | Holds | Published to the agent |
| --- | --- | --- |
| Declaration | Where the corpus lives, format and types, metadata fields and which are internal, public surfaces, language, where the sources live, protected rules | no |
| Documents | The corpus itself | yes |
| Source ledger | For each fact, the section that states it and its source | no |
| Question set | Real questions, in the users' words, with origin, surface and coverage | no |
| Disagreements | Each conflict between sources and how it was settled | no |

Default layout, used only when the project has nothing. Every internal artifact stays outside the published directory, so a platform that indexes `corpus/docs/` cannot leak a source path:

```text
corpus/
  CORPUS.md              declaration
  docs/                  documents, the only published directory
  ledger/
    sources.md           source ledger
    questions.yaml       question set
    disagreements.md     disagreements
```

**Documents.** Markdown with YAML frontmatter: `id` (a kebab-case slug), `title`, `type`, `surface`, `tags`, `entities`, `language`. Default types, each one question shape a user brings: `task` (how to do something), `concept` (what something is and how it behaves), `reference` (fields, parameters, limits, error codes, options), `troubleshooting` (a symptom, its cause as the user can see it, the fix). Each document names the surface it belongs to.

**Source ledger.** One Markdown table, one row per fact, columns `Document | Section | Fact | Kind | Source | Anchor | At`.

- `Kind` is `code`, `document`, `interview` or `decision`.
- `Source` is the file (with its repository when not this one), the document's path, or a role.
- `Anchor` is the named symbol for code (a function, constant, route, message key or configuration key; a value with no name falls back to the file), the heading of the section the fact is read from for a document, the question put to the interviewee in a few words for an interview, and the disagreement id for a decision. Never a line range, so edits around the symbol do not invalidate the row.
- `At` is the commit hash of the source file for code and for a document, a date for an interview or a decision, or `pending`. `pending` marks a fact read from a file that is not committed yet, code or document. Never write `HEAD`'s hash or an invented one for it.

**Question set.** A top-level YAML list. Keys: `id` (`Q-001`, `Q-002`…), `text`, `origin` (`"<channel>, <YYYY-MM-DD>"`, never a person), `surface`, `answered_by` (document ids), `status` (`answered`, `partial`, `gap` or `unreviewed`). A question the corpus's author wrote has the channel `authored`.

**Disagreements.** One `## D-001 — <subject>` section each, with the bullets `Status: open | settled`, `Claims:` (each claim with its ledger-style source), `Blocks:` (document and question ids), and, once settled, `Settled by:` (a role), `Settled on:` (a date) and `Stands:` (the claim kept).

## Disagreements

A disagreement is opened when two sources state different things about the same fact: the code and a document, two documents, a document and an interviewee. The entry holds both claims with their sources, the documents and questions it blocks, and the status `open`. The product may have a bug; the agent should answer neither version with confidence.

While it is open, the documents it blocks state neither claim, and the report names it. A fact that rests on the disputed anchor is blocked too, wherever it is written, such as a length or a count derived from it. When such a fact cannot be separated from the dispute, the report names it for a person.

It is settled only when a person says which claim stands. The entry then gets `settled`, that person's role and the date, and the standing claim. The skill writes the standing claim into the documents with a ledger row of kind `decision`: the settler's role as `Source`, the disagreement id as `Anchor`, the date as `At`. When the claim that stands came from code or a document, that source's own row stays beside the decision row, so a later change to it is found by drift and sent back to a person. A person may settle one during any episode.

The skill never settles a disagreement on its own. Fixing the product, or the source that lost, is not its job.

## Conventions

- **Adopt, don't migrate.** Existing paths, fields, types, language and ids are kept. Nothing in an existing corpus is rewritten, renamed or reformatted to fit these defaults.
- **Ids are never reused**, not even after a document or a question is removed.
- **The corpus language** comes from the declaration or, failing that, from the existing corpus, and is asked once when there is no signal. What a person reads (titles, headings, body) follows it. Frontmatter keys, the question set's keys and status values keep their English names unless the project declares its own.
- **A `pending` hash** is filled in by the next episode that touches the entry, once the commit exists. Filling it is a re-verification: re-read the symbol, check that it still says what the section states, and only then record the commit that holds it. If it differs, it is a changed fact (see `references/drift.md`).
- **People are recorded as a role and a date, never a name.** Whoever gives a name (an interviewee, someone settling a disagreement, someone declaring a protected rule) has it written nowhere in the repository: not in a document, the ledger, the declaration, a disagreement, a question, a commit message or the report. When the role is not given, ask for it before recording.
- **Personal data** from a ticket, issue or post is never copied into the repository.

## Episodes

One run does the episode that was asked for. When it ends, report and offer the next episode; do not start it unasked. Read the reference of the episode in play, and any reference it points to.

| Episode | When it happens | Reference |
| --- | --- | --- |
| Adopt or seed | The project has an existing corpus to adopt, or none and needs a declaration | `references/adopt.md` |
| Extract | A part of the product is to be written from its code and existing documents | `references/extract.md` |
| Interview | Someone who knows the domain can answer what the sources cannot | `references/interview.md` |
| Questions | Real user questions are to be collected | `references/questions.md` |
| Review | The corpus is to be checked against the questions | `references/review.md` |
| Drift | The product changed and documents may be stale | `references/drift.md` |

## The report

Every run ends with a short report: files written, facts traced, gaps, disagreements opened or settled, and what a person must do next. A document that has no ledger rows is reported as untraced, and one that has rows for only some of its sections as partly traced, naming the sections with none; neither is reported as verified.

## Never

- Write an internal detail into a published document: a table, class, module, flag or internal endpoint name, a file path, a security or anti-fraud rule.
- Fill a gap with text no source states.
- Settle a disagreement on its own.
- Write questions and count them as real users' questions. If a person asks for some anyway, store them with the channel `authored`, and the review reports them apart.
- Copy personal data into the repository.
- Require a platform, or a configuration file that must exist, before acting.
- Rewrite, rename or reformat an existing corpus to fit these defaults.
