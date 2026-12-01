# Technical debt (TD)

One file per item. The reader is whoever touches the code that carries a shortcut and needs to know why it is there, what it costs while it stays, and when it must be paid.

Default path: `docs/decisions/debt/TD-NNNN-title.md`, with a `TEMPLATE.md` beside the first one. Default prefix: `TD`.

## Template

```markdown
---
status: open # open | paid | wont-fix
origin: deliberate # an ADR ID | deliberate | inadvertent
location: [paths of the code that carries the shortcut]
related: [] # OD, ADR, FR, BR IDs
---

# TD-NNNN — <the shortcut, as a statement>

## The shortcut

What was done instead of the proper thing.

## Why it was accepted

The pressure or the fact that made it acceptable then.

## Payment trigger

The observable event that makes paying it due.

## Cost of keeping it

What it costs, per use or per change, while it stays.
```

`origin` takes an ADR ID when a recorded decision's negative consequence opened the debt, `deliberate` for a shortcut taken on purpose with no ADR behind it, and `inadvertent` for one found afterwards.

## The payment trigger

The trigger is an observable event, written in prose: "when the volume passes 50,000 titles", "the first change to the checkout module", "before a second branch opens". "When there is time" and "later" are not triggers.

A request with no trigger, or with "when there is time", still gets the file written. The reply says the trigger is missing and asks for an observable one.

## Statuses

`open | paid | wont-fix`. New items are `open`. Paying a debt sets `status: paid` and names what paid it (the ADR, the change); the file stays. `wont-fix` records a debt the project decided to live with, and why.

Kanon changes the status only when asked.

## Links

An ADR whose negative consequence opens a debt is the debt's `origin`; write the reverse in the ADR's `related` in the same edit. A later ADR that pays a debt names the TD it resolves.

## The first item in a project

When the project has no debt directory, create it at the default path and write two files: the debt item, and `TEMPLATE.md` beside it holding the template above with its placeholders. A project that already keeps debt records, or its own template, gets no `TEMPLATE.md`.

## What enters and what does not

Enters: a known deficiency kept on purpose, or found and left, with a cost while it stays.

Does not enter: a bug (it should be fixed), a wish ("it would be nicer if…"), a feature not built yet, or a convention nobody follows.

## Anti-patterns

- A debt with no cost of keeping it: it is a wish.
- A payment trigger nobody could observe.
- Deleting the file when the debt is paid.
- A debt record that restates the code instead of saying why the shortcut exists.
