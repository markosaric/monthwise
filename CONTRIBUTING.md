# Contributing to Monthwise

Working practices for this repository. Architecture and domain are described in [docs/INIT.md](docs/INIT.md).

## Feature workflow

Every feature goes through these steps in this order. Nothing is committed or pushed before the
step it belongs to is approved, and every commit message is approved before the commit.

1. **Branch:** before writing anything, create the feature branch from the latest `main`
   (see [Rebase workflow](#rebase-workflow)).
2. **Requirements:** write `docs/feature-requirements/<feature>.md` (see
   [Feature requirements](#feature-requirements)) and review it until all open questions are
   answered. After it is approved, commit it as the first commit on the branch and push the branch.
3. **Plan:** write `docs/plans/<branch-name>.md` (see [Feature plans](#feature-plans)) and review
   it. After it is approved, commit and push it.
4. **Implementation:** build the feature following the plan and leave all changes **staged, not
   committed**, so they can be reviewed as a whole (`git diff --staged`). After the review, commit
   with the approved Conventional Commits message and push.
5. **Pull request:** after the implementation is committed and pushed, open a pull request as
   described in [Pull requests](#pull-requests). It is merged with **Squash and merge**, so all
   commits of the branch become one commit on `main`, titled with the pull request title.

## Feature requirements

Every feature starts with a requirements document in `docs/feature-requirements/`, written and
approved **before** the plan.

- It describes **what** the feature must do (attributes, functional and non-functional requirements,
  out of scope, acceptance criteria), never **how** it is built.
- File name is a short kebab-case name of the feature, e.g. `docs/feature-requirements/card-reconciliation.md`.
- Open questions are answered before approval and their answers are written into the requirements
  themselves; an approved document has no open questions section.
- The approved requirements are the **first commit** on the feature branch, pushed right after
  approval: `docs: add requirements for card reconciliation`
- Fixes and refactors that do not change behaviour need no requirements document.
- Documentation-only changes (a `docs/` branch, e.g. updating the user manual) need neither a
  requirements document nor a plan. They still go through review with staged changes, an approved
  commit message and a pull request.
- A change the user can see also updates the [user manual](docs/user-manual/index.html) and its
  [Croatian version](docs/user-manual/hr/index.html) in the same branch, kept short.
- Every app text is added in English and Croatian in the same branch: screen texts in the area's
  `texts.ts` and `texts.hr.ts`, and messages the API makes up in `ServerTexts` (and a new
  predefined category in `PredefinedNames`). Tests fail on a text in only one language
  ([croatian-language.md](docs/feature-requirements/croatian-language.md) FR-9).

### Changing requirements

- **Before the feature is merged to `main`:** edit the requirements directly on the feature branch
  and update the plan to match.
- **After the requirements are merged to `main` through a pull request:** never rewrite the approved
  text. Add an appendix at the end of the requirements document instead:

  ```markdown
  ## Appendix 1: <short title>

  - **Date:** YYYY-MM-DD
  - **Branch:** `feat/<short-name>`
  - **Changes:** FR-7, A4 (the requirements this appendix replaces or extends)

  **Why:** <the reason for the change, e.g. a user request or a review finding>

  <the new or changed requirements, written the same way as the original ones>
  ```

  Appendices are numbered in order and the newest appendix wins where they differ. The plan of the
  branch that makes the change links the appendix in its **Requirements** line and repeats the
  change in its **Requirement changes** section, so the plan shows what is built and why.

## Feature plans

Every feature (and every non-trivial fix or refactor) has a written plan in `docs/plans/`.

- File name matches the branch name: branch `feat/card-reconciliation` → `docs/plans/feat-card-reconciliation.md`.
- Copy [docs/plans/_TEMPLATE.md](docs/plans/_TEMPLATE.md) and fill it in **before** writing code.
- Every feature plan links its requirements document (and any appendix it implements) in its
  **Requirements** line, and refers to requirement numbers (FR-1, A2, …) where it implements them.
- The plan is committed and pushed after it is approved, right after the requirements and before
  any code:
  `docs(plans): add plan for card reconciliation`
- If the approach changes during implementation, update the plan in the same branch.
- When the feature is done, set the plan's status to `Done`; plans stay in the repo as history.

## Dependency updates

[Dependabot](.github/dependabot.yml) proposes newer versions of the front-end (npm) and back-end
(NuGet) packages and of the GitHub Actions every Monday, and security fixes as soon as they are
published (requirements: [production packaging, Appendix 4](docs/feature-requirements/production-packaging.md#appendix-4-no-known-high-risk-vulnerabilities-kept-current-automatically)).

- Minor and patch updates arrive grouped in one pull request per kind; each major version arrives
  on its own.
- Titles already follow Conventional Commits: `build(deps): …` for packages, `ci(deps): …` for
  actions.
- Such a pull request is a version change only, so it needs **no requirements document and no
  plan**. Read the release notes, let CI pass, and merge it with **Squash and merge**. Nothing is
  merged automatically.
- If an update needs code changes (usually a major version), close the proposal and do it on its
  own `build/` or `fix/` branch with a plan, following the [feature workflow](#feature-workflow).
- CI fails when any package has a known vulnerability rated high or critical. Check locally with
  `npm audit` in `frontend` and `dotnet restore` in `backend`; low and moderate findings are
  reported but do not fail.

## Secrets and sensitive data

Never commit secrets or store them in code. This covers passwords, connection strings with
passwords, API keys, tokens, certificates and private keys, as well as personal financial data
(real bank statements, account or card numbers, exported budget files).

- Local settings go in `.env` (git-ignored; only `.env.example` with placeholder values is committed)
  and in .NET user secrets (`dotnet user-secrets`), never in `appsettings*.json`.
- CI secrets go in GitHub Actions secrets; values used only by throwaway CI containers may stay in the
  workflow.
- Test data uses made-up values only. Real data stays in git-ignored folders such as `data/private/`.
- Before committing, check `git diff --staged` for anything sensitive.
- If a secret is committed by mistake, treat it as leaked: rotate it first, then remove it from
  history before pushing. Rewriting history does not undo a push.

## Working with Git

### Branches

- `main` is always buildable and its history is **linear** (no merge commits).
- Every feature or fix gets its own short-lived branch from the latest `main`:

  | Prefix | Use |
  |---|---|
  | `feat/<short-name>` | new feature, e.g. `feat/card-reconciliation` |
  | `fix/<short-name>` | bug fix |
  | `chore/`, `docs/`, `refactor/`, `test/`, `ci/` | matching commit types (see below) |

- One branch = one feature. Do not mix unrelated changes.
- Dependabot's update branches (`dependabot/...`) are the only other names allowed; see
  [Dependency updates](#dependency-updates).

### Rebase workflow

1. Start from an up-to-date `main`, before writing the requirements:
   ```bash
   git switch main && git pull --rebase
   git switch -c feat/card-reconciliation
   ```
2. Commit the approved requirements, then the approved plan, then the reviewed implementation
   (see [Feature workflow](#feature-workflow)), each with a Conventional Commits message (below).
3. Keep the branch current by **rebasing**, never by merging `main` into it:
   ```bash
   git fetch origin
   git rebase origin/main
   ```
4. After a rebase, push with lease (never plain `--force`):
   ```bash
   git push --force-with-lease
   ```
5. Merge the pull request with **Squash and merge** (GitHub setting: only "Allow squash merging"
   enabled, with the pull request title as the default commit message). All commits of the branch
   become one commit on `main`, so `main` stays linear and has one commit per feature.
   Delete the branch after merging.

Rules:
- Never rewrite history on `main` and never force-push to `main`.
- Rebase only your own feature branches.
- Recommended config: `git config --global pull.rebase true` and `git config --global rebase.autoStash true`.

### Commit messages: Conventional Commits

All commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types**

| Type | When |
|---|---|
| `feat` | a new feature for the user |
| `fix` | a bug fix |
| `docs` | documentation only |
| `style` | formatting, no code meaning change |
| `refactor` | code change that neither fixes a bug nor adds a feature |
| `perf` | performance improvement |
| `test` | adding or fixing tests |
| `build` | build system, dependencies (npm, NuGet) |
| `ci` | CI configuration |
| `chore` | other maintenance |
| `revert` | reverts a previous commit |

**Scopes** (optional): a part of the code (`frontend`, `ui`, `backend`, `domain`, `api`, `db`, `docs`,
`ci`, `deploy`, `docker`), `deps` for dependency updates, or a feature area (`cards`, `bills`,
`dashboard`, `login`, `revolving`, …).

**Rules**
- Description in English, imperative mood, lowercase, no trailing period, max ~72 characters:
  `feat(domain): calculate remaining installments per card`
- Body explains *why*, wrapped at 72 characters.
- Breaking changes: add `!` after the type/scope and a `BREAKING CHANGE:` footer:
  ```
  feat(api)!: rename period endpoints

  BREAKING CHANGE: /api/months is now /api/periods
  ```
- Reference issues in the footer: `Refs: #12` or `Closes: #12`.

**Examples**
```
feat(frontend): add month overview page
fix(domain): stop counting finished installment plans
docs: describe rebase workflow
test(backend): cover card statement reconciliation
build(frontend): bump vite to 7.1
```

### Pull requests

- Title follows the Conventional Commits format; it becomes the message of the squashed commit
  on `main`, e.g. `feat: add input cash flow (#3)`.
- The PR links its plan in `docs/plans/` and its requirements in `docs/feature-requirements/`.
- Before requesting review: rebased on `origin/main`, build and tests pass locally.
- Keep pull requests small and focused on one feature.
