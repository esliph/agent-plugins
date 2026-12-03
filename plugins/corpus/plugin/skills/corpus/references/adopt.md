# Adopt or seed a corpus

Two starting points: the project already has documentation meant for an agent, or it has none. Look first; ask only when the files do not answer.

## Find what exists

Look for a directory of documents written for an assistant (a knowledge base, a `docs` folder for a bot, a folder of articles with metadata headers), and for a declaration, a ledger, a question set or a list of disagreements already in use. A README beside the documents often states the layout.

If you find a corpus, adopt it. If you find several candidates, or the published directory is not clear, ask which one is published. A directory the agent does not read gets no documents.

## Adopt an existing corpus

Read the existing documents to learn, from the files and not from the defaults:

- the published directory and the naming of its files;
- the frontmatter fields and their names, the document types and their names;
- the language of the prose and the headings;
- the scheme that gives each document its id.

Adopting writes no document. When a document is written into an adopted corpus later, it follows the extract episode (a ledger row per fact, the internal-detail checklist in `references/extract.md`) and takes the form the existing documents have, with the next id the project's scheme gives. Never rename, reformat, translate or move an existing file, and never add the default fields to it.

Place the declaration, the ledger, the question set and the disagreements **beside** the corpus and **outside** whatever directory is published, so a platform that indexes the published directory cannot reach a source path. Where the project's own layout does not make that place clear, ask.

Existing documents have no ledger rows. Adopting reports how many documents are untraced and changes none of them. A section is traced the first time an episode touches it; until every section has a row, review and drift list the document as **untraced** or **partly traced** (naming the sections with no row), never as verified. Offer a full tracing pass in the report; run it only when asked.

The full tracing pass, for each section of each existing document: look for the source that states the claim (the code, another document). With one, add the ledger row. A claim no source states gets no row and is listed in the report as unsourced; it stays in the document, untouched. A claim a source contradicts opens a disagreement and is not edited. The pass changes no document.

The declaration records what was found: the published directory, the fields, the types, the language, the id scheme. It records what the project has, not what these defaults would have been.

## Seed a project with no corpus

Ask, in one message, for:

- **Each surface** of the product: who uses it, what is public on it, and which artifact defines that (an API specification, the screens, a CLI's help output). A product may have more than one surface; each is a separate audience with its own vocabulary.
- **The format** the platform that consumes the corpus expects, if there is one. With none, use the default layout and shapes from `SKILL.md`.
- **The language** the corpus is written in.
- **Where the sources live**, since they may be in another repository.
- **The protected rules already known**: limits, thresholds or refusals the user meets and whose value or reason must stay out of the documents.

Write nothing until the person answers. Then write the declaration, and no document: the declaration holds the surfaces with what defines each, the format, the language, the sources and the protected rules, each rule described only as the user sees it.

Seeding ends there, even when the request was to "set up a corpus" and the answers make the next step obvious. Do not read the sources to write documents, and create no ledger, question set or disagreements file. Report the declaration and offer the extract episode; it starts only when the person asks for it.

## Report

Files written, how many existing documents are untraced, what the declaration still lacks, and what a person must do next.
