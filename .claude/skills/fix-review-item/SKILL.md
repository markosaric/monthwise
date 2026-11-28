---
name: fix-review-item
description: Fix one finding of a Monthwise code review (H1, M4, L11, …) on its own fix branch, test first and then the fix. Use when the user asks to fix a review item or finding.
---

# Fix one code review finding

One finding is one `fix/` branch and one pull request. The steps are the
[feature workflow](../../../CONTRIBUTING.md#feature-workflow); this skill says how they apply to
a review finding. Stop for the user's approval at every **Stop**.

## 1. Read the finding

- Read the finding and its proposed fix in the review document the user points to (the review
  checklist is kept outside the repository). Then read the code it names and confirm the problem
  is still there on the latest `main`. If it is already fixed, or the finding is wrong, tell the
  user and stop.
- Keep to that one finding. Related findings that touch the same code are named in the plan's
  "Out of scope" and follow as their own fix.

## 2. Branch

`git fetch origin && git switch -c fix/<short-name> origin/main`. The name says what is fixed
(`fix/household-time-zone`), not the finding number. Never use `claude/...`.

## 3. Requirements: decide which case it is

- **No behaviour change** (a bug against what the requirements already say, a refactor, a
  performance fix): no requirements document; the plan's Requirements line says "none" and why.
- **Changes behaviour described in requirements already on `main`:** use the
  `requirement-change` skill (a new appendix, with **Why:** naming the finding).
- **New behaviour no requirements cover:** a new requirements document, as in the `new-feature`
  skill (for example `month-range.md` for finding M1).

**Stop** for approval of the requirements and their commit message, then commit and push.

## 4. Plan

`docs/plans/fix-<short-name>.md` from `docs/plans/_TEMPLATE.md`. The Goal names the finding
("This is review finding H5"); Design explains the cause found in the code and the fix; Tests
lists the test that reproduces the finding. See `docs/plans/fix-negative_amount_edit.md`.
**Stop** for approval of the plan and its commit message, then commit and push.

## 5. Test first, then the fix

1. Write the test that reproduces the finding (unit, API or screen test, as close to the cause
   as possible) and run it: it must **fail** for the reason the finding gives. Note the failure.
2. Make the fix the plan describes, and only that.
3. Run the test again (it passes), then the checks CI runs for the side you changed:
   - back-end: `dotnet format --verify-no-changes`, `dotnet build`, and
     `CI=true MONTHWISE_TEST_DB="…" dotnet test` so the database tests really run;
   - front-end: `npm run lint`, `npm run format:check`, `npm run typecheck`, `npm test`.
4. A change users can see also updates texts in English and Croatian and both user manuals
   (`CLAUDE.md`). Set the plan's Status to `Done`.

## 6. Review and pull request

Leave everything staged. Tell the user the finding, the cause, the failing test before and the
passing run after, and propose the message (`fix(<scope>): <what is fixed>`). **Stop** for
approval, then commit, push and open the pull request linking the plan and any requirements.
