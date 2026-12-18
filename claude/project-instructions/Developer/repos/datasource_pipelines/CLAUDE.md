# Pipes (datasource_pipelines): personal rules

Loaded on top of the repo's `CLAUDE.md` and `~/Developer/CLAUDE.md` (layout, worktrees, plans).

## Tickets and plans

- Base branch `dev`. A ticket's worktree is `ID-<n>-<slug>` from `origin/dev`, then `uv sync --all-groups`.
- Plan folder: `~/Developer/plans/<todo|wip|done>/<TICKET>/` with `<TICKET>_ticket.md`, `_design.md`,
  `_plan.md` (`## Status` at the top) and `_timesheet.md`. Every artifact goes there, prefixed with the ticket id.
  Never in `docs/superpowers/`.
- Never commit plan files; stage by explicit path, never `git add -A` / `git add .`.
- Move the plan folder when its state changes, and set the ClickUp status in the same step (see ClickUp).

## Local stack run

A change to a run's request, download or load path (`connectors/`, `lambda_handler.py`, the Lambda worker,
`batch_service/worker.py`) gets one real local run after the tests and before the PR into `dev`:

- Rebuild only what it needs (`docker compose --profile worker up -d --build worker`). Never `docker compose down -v`:
  the DB volume is shared by every worktree. If the local DB is at another branch's migration, ask Diego.
- Create the run through the app (no raw SQL, no schedule-time edits), then dispatch only that run, one step at a time:
  `LAMBDA_TARGET=local uv run python -m dispatch_lambda_workers --run-id <id>`. It calls real APIs and writes to
  `id_raw_dev`: say so first.
- Check it read-only with `nectar-db-reader` (`local-pipes`) and record the run ids and results in the plan.

Skipping it for such a change needs Diego's OK, recorded in the plan.

## Scripts

- Scripts in a plan folder find the repo root by walking up to `pyproject.toml`, and run with
  `PYTHONDONTWRITEBYTECODE=1` (pytest with `-p no:cacheprovider`).
- Each new connection to a remote DB costs ~1.5 s over the VPN: batch queries on one connection, give app helpers
  a pooled engine in loops, or run long scripts on the host next to the DB.

## Sub-agents

A fresh sub-agent per job, model set explicitly: exploration `haiku`, implementation `sonnet`, task and final reviews
`opus`, `review-plan` `fable`.

## CodeRabbit (rate-limited)

- Every push, PR opening, rebase or "ready for review" costs one review: commit fixes locally and push once per
  round; rebase only on a conflict or right before merging.
- Open PRs as drafts while they still change (drafts aren't reviewed).
- Never "Run on-demand review" or "make reviews automatic" (both bill). Post `@coderabbitai review` only when Diego
  asks.

## ClickUp

- Link every ticket you name: `[ID-28127](https://app.clickup.com/t/<internal id>)`, internal id from
  `clickup_get_task`. In ClickUp comments write the id and the full URL as plain text. "Related" or "blocks" also
  gets the ClickUp relation (`clickup_add_task_link` / `clickup_add_task_dependency`).
- Status follows the plan: `todo/` → `wip/` = `in progress - nectar`; PR into `dev` open with CI green =
  `under review - nectar`; `done/` = `completed`. Only move forward, skip if already there. `ENG-*` tickets are out
  of the connector's reach: say so.
- After opening a PR, comment on its ticket: `Here is the link to the PR into dev:` and the full PR URL as text.
  A release PR gets `Here is the link to the PR into main (prod release):` on every ticket it ships. Skip a link
  that is already there.
