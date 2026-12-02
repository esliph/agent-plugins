# Drift: keep the corpus true when the product changes

The ledger makes drift cheap. Each fact is anchored on a named symbol at a commit, so a change to the product sends back only the sections whose anchor changed, and everything else stays untouched.

## What changed

Take the scope from the person: a commit range, a diff, or "since each fact was last verified". With the last, each entry's own `At` is the starting point. With no history to compare against (no commits, or a source outside the repository), ask which sources changed.

## Find the entries that moved

For each ledger row:

- **`code`**: compare the anchored symbol's text at the recorded commit (`git show <hash>:<file>`) with its text now. Compare the symbol, not the file: an edit to another function in the same file is not a change.
- **`document`**: compare the source document's file the same way.
- **`pending`**: if the commit now exists, fill the hash in. Compare the symbol's text at that commit with the text now like any other row.
- **`interview` and `decision`**: no automatic expiry. Revisit one only when someone says the policy changed.

An untraced document has no rows to compare. List it as untraced; do not treat it as verified.

## For each entry whose anchor changed

1. **Re-read the source** and compare the fact with the document's section.
2. **The fact changed:** edit only that section, to the new fact, in the section's existing wording. Give the entry a fresh hash. Do not rewrite a section whose fact did not change.
3. **The fact did not change:** leave the document as it is. Update only the entry's hash.
4. **The symbol is gone:** look for it under a new name, with the same value and the same role. When found, re-anchor the entry on the new name and leave the document alone. When not found, report the section and do not edit it: the source may have been removed on purpose, and a person decides what the document says.
5. **Take the scope of each edit from the ledger.** Everything the diff touched that no row anchors on is not the corpus's business and is not documented. A rename or rewrite of an internal symbol changes no document.

## Review again what was revised

The questions answered by each revised document go back to the review episode in the same run (`references/review.md`): set them back to `unreviewed` and review them. Questions answered by documents that did not change keep their status.

## Never

Edit a document whose entries did not move. Rename, reformat or reorder anything in a revised document beyond the fact that changed. Reuse an id. Settle a disagreement a change may have opened: if the source now contradicts another source, open one.

## Report

The entries that moved and what each led to: the section revised, the entry re-anchored with no document change, the entry whose symbol was not found, the pending hashes filled in. Then the questions reviewed again and their new statuses, the untraced documents, and what a person must do next.
