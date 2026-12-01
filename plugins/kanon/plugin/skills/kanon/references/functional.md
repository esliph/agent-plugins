# Functional requirements (FR)

One file, one section per item, grouped by feature. The reader is whoever builds or tests behaviour and needs to know what the system must do, one observable behaviour at a time.

Default path: `docs/requirements/functional.md`. Default prefix: `FR`.

## Template

```markdown
# Functional requirements

## <Feature>

### FR-0001 — <the behaviour, as one declarative sentence>

- Status: draft
- Source: (optional)
- Rationale: (optional)
- Applies: (optional, BR IDs)
- Subject to: (optional, NFR and CON IDs)
- Out of scope: (optional)
- Verified by: (optional, the test that cites this ID)
- Revoked by / Revokes: (optional, FR IDs)
```

Only the status is required; leave every other field out until there is something to put in it.

## Writing the statement

The requirement is written in the project's language, in plain prose, without a template grammar. One declarative sentence, with the project's "must": "The system must record the return of a book." One behaviour per item, and no design solution: it says what the system does, not how.

A policy that would survive a rewrite of the interface is a business rule, not an FR: write it as a rule and cite it from the FR that applies it.

## Statuses

`draft | active | revoked`. New items are `draft`. A person activates an item once it is agreed; a revoked item stays in place with what revoked it. Kanon changes the status only when asked.

## IDs

The next ID is the highest present plus one, counting revoked items. IDs are never reused.

A test that verifies an FR cites its ID. Kanon looks in the tests for the IDs they cite only to resolve a link; it does not write tests.

## Consolidating an approved feature spec

When a feature spec is approved, its requirements join the project's. The spec itself is not one of the nine artifacts and is never edited.

1. Read the spec's items.
2. Send each item to its artifact by the classification table: behaviour to FR, a measurable property to NFR, a limit on the solution to CON, a business policy to BR. Each item becomes one project item, in the artifact it mostly is: an item that also holds a policy or a measurable property is written once, and the reply names what else it holds. An item that is none of these is reported, not written.
3. Write each as a `draft` item with the next project ID of its artifact, in the project's shape and language.
4. Search before creating: an item that duplicates an existing one is reported with the existing ID, not written twice.
5. Check the terms each item leans on against the glossary, and the IDs it cites. Report every finding.
6. Put a table in the reply from each spec item to the project ID it became (or to the reason it did not become one).

An item too vague to verify ("must feel fast") is not rejected: report it as unverifiable and ask for the measure, or, if it is a quality, write it as a `draft` NFR without a scale (see the non-functional reference).

## What enters and what does not

Enters: observable behaviour of the system.

Does not enter: a measurable property, a limit, or a policy (they go to their own artifacts), a design solution, a task, or a test case.

## Anti-patterns

- Several behaviours in one item ("and… and…").
- A requirement that dictates the implementation.
- An FR that restates a business rule instead of citing it.
- Editing the feature spec to match the project's requirements.
