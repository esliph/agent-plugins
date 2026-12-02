# kanon

A skill that keeps a project's canon straight: the living documents that state
what the project holds to be true. Claude loads it on its own when a domain
term appears, a costly decision is taken, work runs into behaviour that no
written rule covers, a shortcut is kept on purpose, or someone asks why
something is the way it is. You can also call it by name.

| Skill          | Use it to                                                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `/kanon:kanon` | Decide which artifact a fact belongs in and write it there, in the project's own paths, IDs and language, then report what it checked. |

## The nine artifacts

| Artifact                    | The question it answers                         | Default path                           |
| --------------------------- | ----------------------------------------------- | -------------------------------------- |
| Constitution                | What is inviolable here?                        | `docs/charter/constitution.md`         |
| Vision                      | Who is it for, what problem, what is success?   | `docs/charter/vision.md`               |
| Glossary                    | What does this word mean here?                  | `docs/GLOSSARY.md`                     |
| Architecture decision (ADR) | Why this and not that?                          | `docs/decisions/adrs/NNNN-title.md`    |
| Open decision               | What has not been decided yet?                  | `docs/decisions/open.md`               |
| Technical debt              | What shortcut did we take, and when do we pay?  | `docs/decisions/debt/TD-NNNN-title.md` |
| Functional requirement      | What does the system do?                        | `docs/requirements/functional.md`      |
| Non-functional requirement  | How well, and within which limits?              | `docs/requirements/non-functional.md`  |
| Business rule               | Which policy holds regardless of the software? | `docs/requirements/rules.md`           |

The defaults apply only to a project that has nothing. A project that already
keeps these documents under other paths, prefixes or in another language keeps
them: the skill adopts what is there and never migrates it.

## What it promises

It guides, checks what is cheap to check, and reports. It never blocks an edit,
a commit or an implementation, it needs no configuration file, and it never
promotes a status (accepting an ADR, activating a requirement, amending the
constitution) unless you ask.

## Install

```text
/plugin marketplace add esliph/agent-plugins
/plugin install kanon@esliph
```

The plugin has no toolchain and needs nothing on the machine.
