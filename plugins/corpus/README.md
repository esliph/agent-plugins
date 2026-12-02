# corpus

A skill that builds and maintains the corpus a product's AI agent answers its
users from: the documents the agent retrieves, written about the public surface
only and in the users' own words. Claude loads it on its own when a corpus or
knowledge base for a product's assistant is set up or adopted, when part of the
product is to be documented for that assistant, when someone who knows the
domain can be interviewed, when real user questions are to be collected or
checked against the corpus, and when the product changed and the assistant's
documentation may be stale. You can also call it by name.

| Skill            | Use it to                                                                                                                                                       |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/corpus:corpus` | Write and maintain a product's corpus from its code, its existing documents and interviews, trace every fact to its source and check it against real questions. |

## The five artifacts

| Artifact      | What it holds                                                                          | Published to the agent | Default path                     |
| ------------- | -------------------------------------------------------------------------------------- | ---------------------- | -------------------------------- |
| Declaration   | Surfaces, format, language, sources and the rules kept out of the documents            | no                     | `corpus/CORPUS.md`               |
| Documents     | The corpus itself                                                                      | yes                    | `corpus/docs/`                   |
| Source ledger | For each fact, the section that states it and the code, document or person it rests on | no                     | `corpus/ledger/sources.md`       |
| Question set  | Real user questions, with their origin and whether the corpus answers them             | no                     | `corpus/ledger/questions.yaml`   |
| Disagreements | Each conflict between sources, and how a person settled it                             | no                     | `corpus/ledger/disagreements.md` |

The defaults apply only to a project that has nothing. A project that already
keeps a corpus in another layout, with its own fields or in another language,
keeps it: the skill adopts what is there and never migrates it.

## What it never does

- Write an internal detail (a table, class, module, flag, file path or security
  rule) into a published document.
- Fill a gap with text no source states.
- Settle a disagreement between sources on its own.
- Count questions it wrote as real users' questions.
- Copy personal data into the repository.
- Require a platform, or a configuration file, before it can act.
- Rewrite, rename or reformat an existing corpus.

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install corpus@esliph
```

The plugin has no toolchain and needs nothing on the machine.
