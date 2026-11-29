# Fork development pipeline

How every change to this fork moves from an idea to a merged PR. The state of the work lives in the
repo and on GitHub, never only in a chat, so any new session can pick it up.

## Where the state lives

| What | Where |
|---|---|
| What is done, in progress, next | `docs/fork/STATUS.md` (updated at the end of every session) |
| What a change must do | `docs/fork/requirements/REQ-NNN-<slug>.md` with testable acceptance criteria |
| Why the code is shaped this way | `docs/adr/` (upstream) and `docs/fork/HISTORY.md` (fork) |
| The unit of work | one REQ → one branch → one PR |

## 1. Shape the request (before any REQ)

When the owner asks for a change, don't start building. First:
- Propose the prompt that would get the best result for this change, ready to paste.
- Ask the questions that make it robust: who uses it and when, what "done" looks like, edge cases
  (empty data, other currencies, month and year boundaries, viewer role), what is out of scope, how it
  must match upstream pages. Ask until the acceptance criteria are testable; at most a few questions
  per round, starting with the one that changes the design most.
- Small requests (typo, copy, a one-line fix) skip this and go straight to a PR.

## 2. The flow

| Step | Who | Gate |
|---|---|---|
| REQ from `requirements/TEMPLATE.md`, status `proposed` | session | **Owner approves** |
| Plan | Superpowers `writing-plans` | none |
| Tests first, then code, one subagent per task | Superpowers `subagent-driven-development` + `test-driven-development` | tests fail first, then pass |
| Independent review against the REQ | `.claude/agents/reviewer.md` (fresh context, read-only) | no open findings |
| Evidence | Superpowers `verification-before-completion`: paste the check output | checks pass |
| STATUS, REQ status, HISTORY, CLAUDE.md file map | session | none |
| PR (body below), CI | Superpowers `finishing-a-development-branch` | **CI green**, owner merges |

Without the Superpowers plugin, follow the same steps by hand. One REQ per session; keep PRs small
(split a REQ with more than about five acceptance criteria).

## Gates that don't depend on an agent saying "done"

- **CI** (`ci.yml`): backend lint, types, tests on PostgreSQL, coverage; frontend typecheck, lint, tests.
- **Fork privacy check** (`fork-privacy.yml`): no personal data in the PR's commits.
- **Fork process check** (`fork-process.yml`): a PR that changes `backend/` or `frontend/` must update
  `docs/fork/STATUS.md` and name a `REQ-NNN` or an issue in its body. `sync/*` branches are exempt.

## PR body template

```markdown
## What
<one paragraph>

## Requirement
REQ-NNN (`docs/fork/requirements/REQ-NNN-<slug>.md`)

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

The repo is public. Only synthetic data in tests, fixtures, docs and screenshots.
