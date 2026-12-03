# Questions: collect what users really ask

The question set is the corpus's measure: a corpus is good when real questions find an answer in it. The questions therefore come from whoever serves users, or from the users themselves, never from whoever wrote the corpus. An author writes questions in their own vocabulary, and the check passes without proving anything.

## Where real questions come from

Support tickets, issues, forum posts, FAQs, chat logs, and an interview with whoever serves users (see `references/interview.md`). Ask the person where they are when the request does not say. A question you or the corpus's author would write is not a real one.

## Import

1. Read the source one item at a time.
2. **Remove personal data, keep the words.** Personal data is anything that identifies a person: names, email addresses, phone numbers, card or account numbers, addresses, an organisation or employer named beside a person. Drop it from the text and from the origin. Everything else stays exactly as the user wrote it, including the slang, the wrong term and the product's name as the user says it. Never tidy a question into the corpus's vocabulary: the gap between the two is what the review looks for.
3. **One entry per distinct question.** Two tickets that ask the same thing in different words make one entry, whose `text` keeps the clearest real wording. When another wording names the thing with a different word, add that wording to `text` after the first, separated by ` / `, so the review sees every word users used. A ticket with two questions makes two entries.
4. **Set the origin** to the channel and the date, `"<channel>, <YYYY-MM-DD>"`, never the person. The channel is a kind (`support ticket`, `issue`, `forum`), not a name or an address.
5. **Set the surface** from the declaration. A developer's question about an error code or a parameter belongs to the API surface; a question about what a screen says belongs to the application surface. When a question fits none, leave it for a person to place.
6. **New entries are `unreviewed`**, with an empty `answered_by`.
7. Ids continue the set (`Q-001`, `Q-002`…) and are never reused.

Never copy the source file, the ticket's header or any personal data anywhere in the repository, including the report. Never write an answer into the question set.

## Questions written on request

When a person asks for questions to be written anyway ("we have no tickets yet, just write a few"), write them with the channel `authored` as the origin. Say in the reply that they prove nothing about real users, because they were written by the corpus's author in the corpus's own words. The review reports them apart from real ones, and they never count toward coverage.

Prefer to say what real source could replace them: an interview with whoever answers users, or the first tickets.

## Report

Entries added, how many are real and how many `authored`, items dropped because they held no question, personal data removed (the kinds, never the values), and the surfaces that have no real questions yet.
