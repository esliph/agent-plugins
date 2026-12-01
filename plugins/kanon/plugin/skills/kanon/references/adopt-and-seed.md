# Adopting and seeding a canon

Read this when a project's living documents are set up or adopted. The reader is whoever is about to write the first or the next artifact in a project.

## Adopting a canon that exists

1. **Inventory.** Look for each of the nine artifacts by file name and directory, in any case and either language. Read the project's agent instructions file for a "where the truth lives" table.
2. **Map.** For each artifact found, note its path, its ID prefix, its number padding, its status words and its language.
3. **Report what is missing.** Name the artifacts the project has no file for. Do not create them: the person asks for the ones they want.
4. **Offer the pointer.** If the agent instructions file has no "where the truth lives" table, or its table disagrees with the disk, say so and offer the table in the reply. Never write it unasked.
5. **Change nothing else.** No reformatting, no renaming, no renumbering, no added template file in a project that already has its own records.

When the instructions table and the disk disagree, the disk wins: write to the path that exists and report the stale row.

## Seeding a canon that does not exist

Create only the artifacts the person asks for, at the default paths in the artifact table of `SKILL.md`, in their minimal form: the template's required fields and nothing optional.

The first item written into a per-item directory (`decisions/adrs/`, `decisions/debt/`) brings a `TEMPLATE.md` with it, so the next person writes in the same shape. A single-file artifact (glossary, open decisions, requirements) needs no template file: its first entry shows the shape.

Offer the agent instructions pointer in the reply, as a table of question, artifact and path, and say it has not been written. Do not create any other file.

## What does not belong here

- Migrating a project's records to these defaults. A format change is proposed, never applied.
- Creating every artifact "for completeness". An empty artifact is noise.
