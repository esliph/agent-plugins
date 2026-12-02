# Glossary

One file, one entry per term. The reader is whoever meets a domain word in code, a requirement or a review and needs to know what it means here, and what it does not mean.

Default path: `docs/charter/glossary.md`. A term is its own identity: the glossary has no IDs.

## Template

Table form by default; group by bounded context when the project has more than one meaning for a word.

```markdown
# Glossary

| Term | Definition | Name in code | Not to be confused with | Source | Status |
| --- | --- | --- | --- | --- | --- |
| Hold | A reservation a borrower places on a book that is currently on loan. | `Hold` | Loan | BR-0004 | active |
```

- **Definition.** One business sentence, not an implementation note.
- **Name in code.** The type that carries the term, when there is one.
- **Not to be confused with.** The neighbouring term that people mix it up with. Optional.
- **Source.** The business rule or ADR the term comes from. Optional.
- **Status.** `draft | active | banned | deprecated`. A banned or deprecated term names its replacement.

One meaning per term: two meanings make two terms.

## Extracting terms from the code

The glossary is extracted from the code and maintained by hand.

1. Read the domain types (classes, records, enums) under the source directories. Skip framework, test and utility types.
2. For each type with no glossary entry, add a row with the term, its code name and status `draft`.
3. Leave the definition, "not to be confused with" and source empty. A person writes them: Kanon never invents a definition.
4. Do not edit or remove an existing row.

When an entry's code name matches no type, or a type looks like an existing term under another name, name both in the reply and change neither. Which one is right is the person's decision.

## Statuses

New terms are `draft`. A person moves a term to `active` once its definition is written, and to `banned` or `deprecated` when it is retired. Kanon changes the status only when asked.

## What enters and what does not

Enters: a word whose meaning in this domain differs from everyday use, or that two people could read two ways.

Does not enter: a generic programming word, a framework term, or a word whose everyday meaning is the whole meaning.

## Anti-patterns

- A definition that restates the name ("Hold: a hold").
- One entry with two meanings.
- A definition written by Kanon from a guess at what the code does.
- A term kept `draft` forever: report it when it has no definition after it has been used in a requirement or a rule.
