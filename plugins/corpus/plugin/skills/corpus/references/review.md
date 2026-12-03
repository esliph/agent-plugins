# Review: check the corpus against the questions

The review asks one thing of every question in the set: does the corpus answer it, in words a search can link to it? It writes the question set and nothing else. Documents to write or fix are listed in the report, not written.

## For each question

1. **Find the document that answers it.** Read the documents on the question's surface. Set `answered_by` to their ids.
2. **Check the vocabulary.** Does the answering document carry the question's own words, or only a synonym a search may not link? A user who asks how to "sign up" is not found by a document that says only "register". A finding of this kind names both words: the one in the question and the one in the document. The fix is to add the user's word beside the product's, which is the writer's job, not the review's.
3. **Judge the answer.** `answered` when the document answers the whole question. `partial` when it answers part: say which part is missing.
4. **A question no document answers is a `gap`.** Say whether the corpus's sources can fill it (a limit in the code, a message on a screen) or only a person can (a policy, an agreement made outside the system). The second kind is reported as one to fill by interview.
5. **A question blocked by an open disagreement stays a `gap`** and names the disagreement. The review never decides which claim answers it.
6. **A question with no surface**, or a surface the declaration does not know, is reported for a person to place; its status is still set.

## The documents

Read each document that answers a question against the internal-detail checklist in `references/extract.md`. A document that fails it is reported, with the line, as one to fix. Do not edit it.

A document with no ledger rows is reported as untraced, and one with rows for only some sections as partly traced; neither is treated as verified.

## The question set

Set each question's `status` to `answered`, `partial` or `gap`. No question is left `unreviewed`. Change nothing else in an entry: not its text, origin, surface or id.

Questions with the channel `authored` get statuses too, but they prove nothing about real users. The report counts them apart from the real ones and never merges the two in a coverage figure.

## Report

- Real questions: how many are answered, partial and gap. Then the same for the `authored` ones, on a separate line.
- Vocabulary findings: each with the question's word and the document's word.
- Documents to write or fix: a list, each with the question or the finding that calls for it, and whether a source can fill it or an interview is needed.
- Documents that fail the checklist, and untraced documents.
- What a person must do next.
