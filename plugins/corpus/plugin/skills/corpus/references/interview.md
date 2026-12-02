# Interview: ask whoever knows what the sources cannot say

An interview covers what code does not show: why a rule exists, business policy, exceptions agreed outside the system, and the words users really use. It does not replace the code: where the code states a fact, the code is the authority.

## Prepare

Before the first question, read what the corpus cannot answer yet:

- the open gaps from earlier reports;
- the open disagreements;
- the questions in the set whose status is `gap`.

Order them by how many questions each one blocks, and keep the list short enough for one sitting. Leave out what a source can answer: read the source instead.

## Beyond the gaps

The gaps are not the only thing an interview is for. Policy and exceptions agreed outside the system leave no trace in the code, so the corpus cannot list them as gaps: nobody knows they are missing. For each rule the corpus already states in the area under interview, add one concrete-case question to the list: how the rule works in practice today, for whom, and whether the staff ever do something different (a season, a kind of member, an agreement with someone). Ask it as a case, without reading out the figure or the behaviour the corpus states. If the answer differs from what the corpus says, that is the point of asking: it is a policy the code does not show, or a claim that contradicts the code, and the rules below say where each goes.

Put these questions after the prepared gaps, never instead of them.

## Ask

- **One question per turn.** Wait for the answer before the next.
- **About a concrete case**, never "describe how it works": "a member wants to book a room for a group of eight, what happens?" A case brings out the exceptions that a description leaves out.
- **Ask for the words.** When the interviewee says what users call something, capture the exact words. Each becomes the second term of writing rule 2: the document gives the product's term and the one users say.
- **Do not suggest the answer.** Do not read the code's value to the interviewee before they answer; a policy and a value that disagree are the point of asking.
- Stop when the prepared list is exhausted, or when the interviewee does not know. "I don't know" is an answer: the item stays a gap.

## Play back, then write

After each answer, say it back in one sentence and wait for confirmation or correction. Write nothing before the playback is confirmed. A correction replaces the answer; it never adds to it.

Then, for each confirmed answer:

- **A policy or an exception the code does not show** is written with the interview as its only source. The ledger row has the kind `interview`, the interviewee's **role** as the source and the date as the time.
- **A claim that contradicts the code** (a value, a limit, a behaviour the code states otherwise) opens a disagreement with both claims and their sources. It is not written into any document, and the report names it.
- **An answer about a limit that could be protective** is treated as in `references/extract.md`: ask whether it is protected before writing it.

## Names

The source is the role and the date, never the name. A name the interviewee gives for themselves or anyone else is not written anywhere in the repository: not in a document, a ledger row, a disagreement, a question, a commit message or the report. If the person introduces themselves by name, ask for the role and use it.

## Report

What the interview settled and where it was written, disagreements opened, items the interviewee did not know (still gaps), the words users say that were added, and what a person must do next. Say that the interview is done only once everything it settles has been written.
