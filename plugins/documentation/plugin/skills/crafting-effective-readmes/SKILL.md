---
name: crafting-effective-readmes
description: Use when creating, writing, updating, improving, reviewing or auditing a README or other project documentation, such as getting started docs, install and usage instructions or a project overview. Investigates the project before asking anything (manifest, entry points, build and test scripts, CI configuration, license, contributing guide, current README) to deduce the project type, the install command, the usage command and the shortest path to a working result; asks only what the code cannot answer; drafts from templates matched to the audience and project type (open source, personal, internal, config); and verifies the commands, paths and links the README cites before delivering it. Triggers include create README, write README, update README, improve README, review README, audit README, stale README, document this project, project documentation, getting started docs, installation instructions, quickstart.
---

# Crafting Effective READMEs

## Overview

READMEs answer questions your audience will have. Different audiences need different information - a contributor to an OSS project needs different context than future-you opening a config folder.

**Always settle:** Who will read this, and what do they need to know? The project answers part of it; ask only for the rest.

## Process

| Task | When |
|------|------|
| **Creating** | New project, no README yet |
| **Adding** | Need to document something new |
| **Updating** | Capabilities changed, content is stale |
| **Reviewing** | Checking if README is still accurate |

Every task runs the same steps, in order.

### Step 1: Investigate First

Before asking anything, read what exists:

- The project manifest: the file that declares the project's name, dependencies and scripts.
- The entry points: the main module, the executable, or whatever the manifest points to.
- The build and test scripts, wherever the project declares them.
- The CI configuration.
- `LICENSE` and `CONTRIBUTING`, if present.
- The current README, if present.

From them, deduce:

- **Task** - no README means Creating; otherwise take it from the request.
- **Project type** - OSS, personal, internal or config (see Project Types below).
- **Install command** - the one the manifest or the build scripts declare.
- **Usage command** - the one that runs the entry point.
- **Shortest path to "it works"** - the fewest commands from a fresh clone to visible output.

Name each command by its role ("the install command the manifest declares") until you have read the actual command in the project. A deduction with no file behind it stays open for Step 2.

### Step 2: Confirm, Then Ask What the Code Can't Answer

Show what Step 1 deduced, each item with the file it came from, and ask the user to confirm or correct it. Never ask from scratch what the project already answered.

Then ask only what no file answers:

- **Motivation** - what problem this solves, and why it exists.
- **Audience** - who will read this README first.
- **Highlights** - anything notable to put up front.

By task, also:

- **Adding** - what needs documenting, if the request didn't say. Propose where it goes in the existing structure.
- **Updating** - what changed, if the code doesn't show it. Propose specific edits to the stale sections.
- **Reviewing** - nothing more to ask. Flag the sections that disagree with what Step 1 found, and update the "Last reviewed" date if present.

Skip any question the request already answered.

### Step 3: Draft

Write the README from the template for its project type, with `section-checklist.md`. Every command, path and link comes from Step 1 or from the user's answers, never from a guess.

### Step 4: Verify Before Delivering

Check the draft against the project, not against your memory of it:

- **Commands** - run the install and usage commands the README cites, from a clean clone or a temporary directory, when that is possible. Compare the output with what the README says it shows.
- **Paths and links** - confirm that every file path, directory and relative link the README cites exists.
- **Never run** a command that deletes data, deploys, publishes a package or asks for credentials. Mark it as unverified.
- **On failure** - fix the README, or report the failure. Never invent a command's output: the README shows only output you saw.

A command that can't run here (missing toolchain, service or hardware) is marked as unverified, with the reason.

### Step 5: Deliver

Hand over the README with a short list:

- **Verified** - what ran or was checked, and passed.
- **Unverified** - what was not run or checked, and why.
- **Fixed** - what changed in the README because a check failed.

Then ask: **"Anything else to highlight or include that I might have missed?"**

## Project Types

| Type | Audience | Key Sections | Template |
|------|----------|--------------|----------|
| **Open Source** | Contributors, users worldwide | Install, Usage, Contributing, License | `templates/oss.md` |
| **Personal** | Future you, portfolio viewers | What it does, Tech stack, Learnings | `templates/personal.md` |
| **Internal** | Teammates, new hires | Setup, Architecture, Runbooks | `templates/internal.md` |
| **Config** | Future you (confused) | What's here, Why, How to extend, Gotchas | `templates/xdg-config.md` |

If Step 1 doesn't settle the type, ask. Don't assume OSS defaults for everything.

## Essential Sections (All Types)

Every README needs at minimum:

1. **Name** - Self-explanatory title
2. **Description** - What + why in 1-2 sentences  
3. **Usage** - How to use it (examples help)

## References

- `section-checklist.md` - Which sections to include by project type
- `style-guide.md` - Common README mistakes
- `using-references.md` - Guide to deeper reference materials
