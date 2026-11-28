---
name: requirement-change
description: Change a Monthwise requirement that is already merged to main without rewriting it, by adding a numbered appendix to its requirements document and repeating the change in the plan. Use when a feature, fix or review finding changes behaviour that an approved requirements document on main describes.
---

# Requirement change

Follows [Changing requirements](../../../CONTRIBUTING.md#changing-requirements) in
`CONTRIBUTING.md`. Read it first. Stop for the user's approval at every **Stop**.

## Which rule applies

- The requirements are **not yet on `main`** (only on the current feature branch): edit them
  directly and update the plan to match. This skill does not apply.
- The requirements **are on `main`** (merged through a pull request): never edit the approved
  text or earlier appendices. Add a new appendix as below.

Check with `git fetch origin && git diff origin/main -- docs/feature-requirements/<feature>.md`
before touching the file: the diff must only add lines at the end.

## 1. Branch

Work on the branch that makes the change, created from the latest `main` with a name from
[Branches](../../../CONTRIBUTING.md#branches) (`feat/...` or `fix/...`, never `claude/...`), as
in the `new-feature` skill.

## 2. Appendix in the requirements document

Append to the end of `docs/feature-requirements/<feature>.md`, numbered after the last appendix
(`grep -n "^## Appendix" docs/feature-requirements/<feature>.md`). Use the format from
CONTRIBUTING.md plus a **Why** line, as the existing appendices do (for example
`production-packaging.md`, Appendix 6):

```markdown
## Appendix <n>: <short title>

- **Date:** YYYY-MM-DD
- **Branch:** `fix/<short-name>`
- **Changes:** FR-5 (extended), FR-2 (changed), new acceptance criteria 19 to 21

**Why:** <the reason: user request, review finding, bug found during implementation>

**FR-5 <original title>** (extended)
- <the new or changed requirement, written like the original ones: what, never how>

**Acceptance criteria** (new)

19. <numbered on from the last criterion in the document and its appendices>

**Out of scope**
- <what this change deliberately leaves alone>
```

- Mark each requirement as `(changed)`, `(extended)`, `(new)` or `(removed)`, and keep its
  original number and title so the reader can find what it replaces.
- The newest appendix wins where appendices differ; say so when it overrides an earlier one.
- A visible change still needs English and Croatian texts and both user manuals (`CLAUDE.md`).
- **Stop** until the user approves the appendix. Then propose the commit message (for example
  `docs: add appendix <n> to <feature> requirements`), **Stop** for approval of the message,
  commit and push.

## 3. The same change in the plan

In `docs/plans/<branch-name>.md` (from `docs/plans/_TEMPLATE.md`):

- **Requirements** line links the appendix by its heading anchor, e.g.
  `[production-packaging.md, Appendix 6](../feature-requirements/production-packaging.md#appendix-6-today-is-the-households-date-not-the-servers)`.
- **Requirement changes** section links the appendix again and repeats each change in short
  bullets, with the same FR and criterion numbers and the **Why**, so the plan shows what is
  built and why without opening the requirements. See `docs/plans/fix-household-time-zone.md`
  or `docs/plans/fix-export_password_length.md`.
- **Stop** for approval of the plan and its commit message
  (`docs(plans): add plan for <change>`), then commit and push.

If the requirement changes again before this branch is merged, edit this branch's appendix and
plan section directly; they are not on `main` yet.
