# Extract: write from the code and the existing documents

Read the declared public surface in the code, then the behaviour behind it, and write it as the user meets it.

## Order

1. **Read the declaration** for the surface to document and the artifact that defines it: an API specification, the screens, a CLI's help output. If the surface has no declaration, ask for it in one message (who uses it, what is public on it, what defines it, the protected rules already known) and write nothing until it is answered (writing rule 1). On the answer, record the surface in the declaration and carry on with this extraction: the person does not have to ask again.
2. **Read that artifact**, then follow each public entry point to the behaviour behind it: validations, limits, states, messages. Read what the user meets: what they can do, what they are told, what refuses them.
3. **Check every limit, threshold or refusal the user meets** against the declaration's protected list. One that is on the list is written only as the user sees it. One that is not on the list and could be protective is asked about: write nothing about its value or reason until the person answers, then record the answer in the declaration. Name it in the report as a question.

   Ask about a limit that could be protective: one that may exist to guard against abuse, fraud or guessing, whatever it counts or measures (attempts, amounts, a pace, a wait). A rule that exists to run the service, not to guard it (how long a loan lasts, how long a held item waits for its owner) is public surface. Write it in full as the user meets it, even when the surface's own screens or messages never show the number, and even when the existing documentation is the only other place that states it. Leaving it out is a gap in the corpus, not caution. When it is unclear which kind a limit is, ask; and a declaration that names the rule as not public wins.
4. **Read the existing documentation** only as a source of candidate claims and of the vocabulary already in use. A claim is written once the code confirms it. A claim the code contradicts opens a disagreement and neither claim is written (see `SKILL.md`, "Disagreements"). Existing documentation also shows the words users and staff already say; the document gives both the product's term and that word.
5. **Write one document per subject**, each with the declared fields, naming the surface it belongs to. Title and headings use the words a user would type. Say what the user sees and does; never what the code does to produce it.
6. **Add a ledger row per fact**, anchored on the named symbol and the current commit. When `git status` shows the source file modified or untracked, the fact was read from uncommitted code: write `pending` in `At`, never `HEAD`'s hash and never an invented one. Fill in a `pending` hash on any entry you touch once its commit exists, as `SKILL.md` says: a re-verification, not a copy of the current hash.
7. **Read each document against the checklist below**, then save it.

## Internal-detail checklist

Before a document is saved, none of these appears in it, in the title, in a heading, in the frontmatter or in an example:

- a table, column, class, function, constant, module or message-key name;
- a file path, a repository path or an internal endpoint;
- a configuration flag or a feature switch;
- the value or the reason of a protected rule, or of a limit awaiting an answer;
- anything outside the declared surface.

Public names the user types or reads are not internal: an API's operation paths, parameters, header names and error codes, a screen's title, a message the user is shown. They belong in the document, because the user's search uses them.

A name that is public on one surface can be internal on another. Check against the surface the document names.

## What the ledger row records

The fact as one claim, the section of the document that states it, `code` as the kind, the file as the source, the symbol as the anchor and the commit or `pending` as the time. A fact that rests on more than one symbol gets one row per symbol.

A fact traced to an existing document and confirmed by the code gets two rows, one for each source.

## Report

Files written, facts traced (with how many are `pending`), limits awaiting an answer, disagreements opened, gaps where a source did not say, and what a person must do next.
