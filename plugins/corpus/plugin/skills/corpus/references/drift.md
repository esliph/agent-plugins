# Drift: keep the corpus true when the product changes

The ledger makes drift cheap. Each fact is anchored on a named symbol at a commit, so a change to the product sends back only the sections whose anchor changed, and everything else stays untouched.

## What changed

Take the scope from the person: a commit range, a diff, or "since each fact was last verified". With the last, each entry's own `At` is the starting point. With no history to compare against (no commits, or a source outside the repository), ask which sources changed.

## Find the entries that moved

For each ledger row:

- **`code`**: compare the anchored symbol's text at the recorded commit (`git show <hash>:<file>`) with its text now. Compare the symbol, not the file: an edit to another function in the same file is not a change.
- **`document`**: compare the source document's anchored section at the recorded commit with its text now, the same way.
- **`pending`**: whatever scope the person gave, check every `pending` row. If its commit now exists, re-read the symbol as it stands and check it against the fact the section states. Still the same: record the commit that holds it. Different: it is a changed fact, handled below. Never write the current hash without that check.
- **`interview` and `decision`**: no automatic expiry. Revisit one only when someone says the policy changed. The code or document row that sits beside a `decision` row is checked like any other.

An untraced document has no rows to compare, and a partly traced one has none for some sections. List each as such; do not treat it as verified.

## For each entry whose anchor changed

1. **Re-read the source** and compare the fact with the document's section. When a `decision` row also stands for that fact, a person settled it: do not edit the section. Report that the source the decision rested on changed, and leave the choice to a person.
2. **The fact changed:** edit only that section, to the new fact, in the section's existing wording. Give the entry a fresh hash. Do not rewrite a section whose fact did not change.
3. **The fact did not change:** leave the document as it is. Update only the entry's hash.
4. **The symbol is gone:** look for it under a new name or in another file, with the same value and the same role. When found, re-anchor the entry on the new name and file and leave the document alone. When not found, report the section and do not edit it: the source may have been removed on purpose, and a person decides what the document says.
5. **Take the scope of each edit from the ledger.** Everything the diff touched that no row anchors on is not the corpus's business and is not documented. A rename or rewrite of an internal symbol changes no document. What the diff added to a declared public surface (a new operation, screen or message) is not an internal symbol: report it as a gap and offer the extract episode, and write nothing about it in this run.

## Review again what was revised

The questions answered by each revised document go back to the review episode in the same run (`references/review.md`): set them back to `unreviewed` and review them. Questions answered by documents that did not change keep their status.

## Never

Edit a document whose entries did not move. Rename, reformat or reorder anything in a revised document beyond the fact that changed. Reuse an id. Settle a disagreement a change may have opened: if the source now contradicts another source, open one.

## Report

The entries that moved and what each led to: the section revised, the entry re-anchored with no document change, the entry whose symbol was not found, the pending hashes filled in. Then the additions to a declared surface that no document covers, the questions reviewed again and their new statuses, the untraced and partly traced documents, and what a person must do next.
