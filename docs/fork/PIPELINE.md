# Fork development pipeline

How every change to this fork moves from an idea to a merged PR. The goal: the state of the work lives
in the repo and on GitHub, never only in a chat, so any new session can pick it up and say what is done.

## Where the state lives

| What | Where |
|---|---|
| What is done, in progress, next | `docs/fork/STATUS.md` (updated at the end of every session) |
| What a change must do | `docs/fork/requirements/REQ-NNN-<slug>.md` with testable acceptance criteria |
| Why the code is shaped this way | `docs/adr/` (upstream) and `docs/fork/HISTORY.md` (fork) |
| The unit of work | one GitHub issue → one branch → one PR |

## Start of every session

1. Read `CLAUDE.md`, `docs/fork/STATUS.md` and the issue or REQ named in the request.
2. If the request names neither, ask which one, or propose a new REQ first. No code without a REQ,
   except upstream syncs, typo fixes and docs-only changes.

## Stages and agents

The main session is the orchestrator: it delegates each stage to the agent in `.claude/agents/` and
does not write code itself. Each agent has one job and is told what it must not do.

| # | Stage | Agent | Output | Gate |
|---|---|---|---|---|
| 1 | Requirement | `requirements` | `REQ-NNN-*.md`, status `proposed` | **Owner approves** (status `approved`) |
| 2 | Plan | `planner` | steps, files touched, tests to write, in the REQ's "Plan" section | none |
| 3 | Tests first | `tester` | failing tests for every acceptance criterion | tests fail for the right reason |
| 4 | Build | `backend-dev`, `frontend-dev` | code that makes the tests pass | repo checks pass locally |
| 5 | Review | `reviewer` (fresh context, read-only) | findings against the REQ, OWASP checklist, upstream parity | no open findings |
| 6 | Docs | `docs-writer` | STATUS, HISTORY entry, CLAUDE.md file map if files moved | none |
| 7 | PR | orchestrator | PR body from the template below | **CI green**, then owner merges |

Loop rules: a reviewer finding sends the work back to stage 4 (or 3 if a test was missing). The tester
owns the tests: the dev agents never edit a test to make it pass. Run one REQ at a time; parallel
agents only when the work splits into files that don't overlap (for example backend and frontend
after the API schema is fixed).

## Gates that don't depend on an agent saying "done"

- **CI** (`ci.yml`): backend lint, types, tests on PostgreSQL, coverage; frontend typecheck, lint, tests.
- **Fork privacy check** (`fork-privacy.yml`): no personal data in the PR's commits.
- **Fork process check** (`fork-process.yml`): a PR that changes `backend/` or `frontend/` must update
  `docs/fork/STATUS.md` and name a `REQ-NNN` or an issue in its body. Upstream sync branches
  (`sync/*`) are exempt.
- Branch protection on `main` (owner setting): require these checks before merging.

## PR body template

```markdown
## What
<one paragraph>

## Requirement
REQ-NNN (`docs/fork/requirements/REQ-NNN-<slug>.md`) · Closes #<issue>

## Acceptance criteria
- [x] AC1 … (test: `path::name`)

## Checks run
- [ ] Backend: ruff, ty, pytest -W error
- [ ] Frontend: typecheck, eslint, vitest
- [ ] Reviewer agent: no open findings
- [ ] `scripts/fork/privacy-check.sh` clean
- [ ] `docs/fork/STATUS.md` updated
```

## Data rule

The repo is public. Agents use only synthetic data in tests, fixtures, docs and screenshots: generic
names ("Checking account", "Groceries"), round made-up amounts. Never the owner's real data.
