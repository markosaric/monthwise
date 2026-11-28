---
name: new-feature
description: Start a new Monthwise feature or behaviour-changing fix the project way: branch from the latest main, then an approved requirements document, then an approved plan, before any code. Use when the user asks to add, build or change something the app does.
---

# New feature

Follows the [feature workflow](../../../CONTRIBUTING.md#feature-workflow) in `CONTRIBUTING.md`
and the rules in `CLAUDE.md`. Read both first; this skill only orders the steps and points out
what is easy to miss. Stop for the user's approval at every **Stop**.

A fix or refactor that changes no behaviour needs no requirements document (skip step 2 and set
the plan's Requirements line to "none"). A `docs/` change needs neither document. A change to
requirements already merged to `main` uses the `requirement-change` skill instead of a new
document.

## 1. Branch

- Pick the name from [Branches](../../../CONTRIBUTING.md#branches): `feat/<short-name>` or
  `fix/<short-name>`, kebab-case. Never work on an auto-assigned `claude/...` branch.
- Create it from the latest `main` before writing anything:
  ```bash
  git fetch origin && git switch -c feat/<short-name> origin/main
  ```

## 2. Requirements: `docs/feature-requirements/<feature>.md`

- Read `docs/INIT.md` and the related requirements in `docs/feature-requirements/` (including
  their appendices) so terms and numbers match. Use a recent document such as
  `money-lending.md` or `month-range.md` as the model for the layout:
  - title `# Requirements: <feature>`, then **Branch**, **Status** (`Draft`, later
    `Approved (YYYY-MM-DD)`) and **Date**, and the note that it describes what, not how, and
    names the plan file to come
  - numbered sections: Goal, Terms, (attributes if the feature has data), Functional
    requirements as `**FR-n <title>**` with bullets, Non-functional requirements, Out of scope,
    Acceptance criteria as a numbered list
- **What, never how:** no classes, endpoints, tables, components or libraries. Describe what the
  user sees and can do, rules and limits, amounts in EUR (stored as cents is a given, not a
  requirement to restate).
- Cover the project-wide needs where they apply: texts in English and Croatian, both user
  manuals for a visible change, signed-in access (login.md, ADR 0008), export and import of new
  data (backup-and-restore.md).
- List open questions for the user while drafting. **Stop** until each is answered, write the
  answers into the requirements and remove the questions; the approved document has none.
- After approval: set Status to `Approved (date)`, propose the commit message
  (`docs: add requirements for <feature>`), **Stop** for approval of the message, then commit
  and `git push -u origin <branch>`.

## 3. Plan: `docs/plans/<branch-name>.md`

- File name is the branch with `/` replaced by `-`: `feat/card-reconciliation` →
  `docs/plans/feat-card-reconciliation.md`.
- Copy `docs/plans/_TEMPLATE.md` and fill in every section. The **Requirements** line links the
  requirements document (relative link `../feature-requirements/<feature>.md`); refer to FR and
  acceptance criteria numbers where the plan implements them. Remove the "Requirement changes"
  section unless the plan implements an appendix.
- Set Status to `Draft` and resolve open questions with the user. **Stop** for approval.
- After approval: Status `In progress`, propose `docs(plans): add plan for <feature>`, **Stop**
  for approval of the message, then commit and push.

## 4. Afterwards

Implementation, review of the staged changes, the commit and the pull request follow steps 4 and
5 of the feature workflow. If a requirement changes while the feature branch is still unmerged,
edit the requirements and the plan directly on the branch; set the plan to `Done` at the end.
