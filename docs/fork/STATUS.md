# Fork status

Updated at the end of every session. Newest first.
Keep it short: this is the first file a new session reads.

## In progress
- (none)

## Next
- (none yet: add a REQ in `docs/fork/requirements/` to start)

## Done
- 2026-11-28: pipeline simplified: Superpowers runs the flow, only the `reviewer` agent kept; sessions shape each request (best prompt + questions) before a REQ.
- 2026-11-28: development pipeline set up (`docs/fork/PIPELINE.md`, agents in `.claude/agents/`,
  fork process check in CI).
- 2026-11-26: refactor phase 3 (fork frontend out of upstream files), see `docs/fork/HISTORY.md`.

## Known issues / decisions waiting on the owner
- Enable branch protection on `main` requiring CI, "Fork privacy check" and "Fork process check".
