# Personal instructions for datasource_pipelines (Pipes) (Diego Ramirez)

Not part of any repository. Claude Code loads this file in every worktree below it, on top of the repo's own
`CLAUDE.md`, and after `~/Developer/CLAUDE.md` (folder layout, worktrees, shared local files, where plans live).

## Folder layout (`~/Developer/repos/datasource_pipelines/`)

```text
datasource_pipelines/
  .bare/            the git repository (bare clone of git@github.com:iDerive-com/datasource_pipelines.git)
  .shared-files/    the env file only, linked into every worktree
  CLAUDE.md         this file
  compose.yml       a standalone local Postgres (compose project `datasource_pipelines`), not the app stack
  dev/              worktree on `dev`, the base branch for tickets; also keeps every other local file
  main/             worktree on `main` (what prod runs)
  ID-<n>-<slug>/    one worktree per ticket branch
```

- New worktrees follow `ID-<n>-<slug>` (Task 0 below). One older worktree still uses the lowercase form
  (`id-25876-s3-connector`, PR #1040 for ID-26686).
- Remove a worktree once its PR is merged: first copy any untracked files it holds into the ticket's plan
  directory, then `git worktree remove` it and `git branch -D` its local branch.

## Plans (`~/Developer/plans/`)

Ticket plans, runbooks and their working files live in `~/Developer/plans/`, outside every repository (see
`~/Developer/CLAUDE.md`). Refer to them by that absolute path; don't keep copies inside a worktree. Never stage
anything under a `plans/` path. The layout is by state, then by ticket:

```text
plans/
  todo/   not started
  wip/    in progress (code, deploy, or post-deploy data work still open)
  done/   ticket closed and nothing left to do
```

- **Every ticket is a directory** `plans/<state>/<TICKET>/` with four files that link each other:
  - `<TICKET>_ticket.md`: the ClickUp ticket as read (link, status, description, the comments that matter).
  - `<TICKET>_design.md`: design and spec, with each decision logged as it is taken. For a bug, the
    investigation (queries, example runs, root cause) is its first section.
  - `<TICKET>_plan.md`: a `## Status` section at the top (done, what's left, where to resume), then the
    implementation plan. Until the plan is written, the `## Status` section sits at the top of the design doc.
  - `<TICKET>_timesheet.md`: one row per working session (start, end, work done), times in UTC. `ticket-kickoff`
    and each resumed session open a row; `wrap-up` closes it and posts it to ClickUp as a manual time entry on
    Diego's OK. Full session time per ticket, overlapping parallel sessions included. Never the ClickUp timer.

  Every artifact goes in the same directory, prefixed with the ticket id: scripts, their tests, generated SQL,
  CSVs, captured outputs and snapshot subdirectories (`applied_<YYYYMMDD>/`, `regen_<HHMM>/`). Never write
  plans or specs to `docs/superpowers/`. Skills: `ticket-kickoff` creates the directory, `write-ticket-plan`
  writes the plan, `review-plan` checks it and gives the execution prompt, `wrap-up` updates the status.
- **Older tickets keep their layout:** one main `<TICKET>_<slug>.md` with the plan at its end as
  `## Implementation Plan`, either flat or in a `<TICKET>/` directory with its artifacts. Don't split them;
  their status lives in that file.
- **Work that spans tickets** (a prod hotfix) gets its own directory named for it, for example
  `plans/wip/HOTFIX_20261002/`. Its main file says which tickets it covers.
- **A release** gets `plans/<state>/RELEASE_<pr>_<YYYYMMDD>/RELEASE_<pr>_<YYYYMMDD>.md`, made and run with the
  `release-checklist` skill. It holds that release's steps and checks plus every open task the shipped tickets' plans hold for it, ticked in both files.
- **A follow-up split out of a ticket** gets its own ticket and its own directory, and moves between states on its
  own.
- **Move the whole file or directory when the state changes**, and update any `plans/...` paths that
  point at it (`grep -rn "plans/<old path>" plans`). Move to `done/` only when the ticket is closed and
  its checklist has nothing open. A runbook with open post-deploy steps stays in `wip/`.
- **Update the ClickUp ticket's status in the same step as the move** (see "ClickUp tickets" below).
- **Every implementation plan starts with this setup task** (Task 0), using the ticket's id and a short slug.
  The branch and the worktree directory share the name `ID-<n>-<slug>` (for example `ID-28128-csv-correctness`):

  1. **Open a new worktree forked from `dev`:**
     ```bash
     cd ~/Developer/repos/datasource_pipelines
     git fetch origin
     git worktree add -b ID-<n>-<slug> ID-<n>-<slug> origin/dev
     cd ID-<n>-<slug>
     ```
     The `post-checkout` hook links the env file from `../.shared-files/` into the new worktree; there is nothing
     to copy or link by hand.
  2. **Create the virtual env with uv:** `uv sync --all-groups`
  3. **The plan stays in `~/Developer/plans/`:** the plan is at `~/Developer/plans/<state>/<path to the plan>`.
     Don't create `plans/` inside the worktree or symlink plan files into it; those links break every time a plan
     moves between `todo/`, `wip/` and `done/`.
  4. **Never commit plan files.** Before every commit, run `git status --short` and confirm it lists no
     `plans/` path. Stage files by explicit path, never `git add -A` or `git add .`.
- **Local stack run before any pipes-dev deploy.** Every plan whose change touches a run's request, download or load
  path (`connectors/`, `lambda_handler.py`, the Lambda worker, `batch_service/worker.py`) has a task that runs the
  change end to end on the local stack, after the tests and before the PR into `dev` and any pipes-dev deploy. It is
  one real run, not the CI-only `-m end_to_end` suite (repo README "Local Docker" and the single-run dispatch).
  1. Rebuild the services the run uses from the worktree, e.g. `docker compose --profile worker up -d --build worker`
     (add `--profile django` / `--profile batch_service` as needed). Never `docker compose down -v`: the DB volume is
     shared by every worktree. If the local DB is at a sibling branch's migration, ask Diego.
  2. Create the run through the app (Django admin action or `ScheduleRunsService.create_runs_from_schedule()`); no raw
     SQL, no schedule-time edits to make cron pick it up. Pick a schedule whose credential works locally.
  3. Dispatch only that run, one step at a time (REQUEST, DOWNLOAD, LOAD), never a whole tick:
     `LAMBDA_TARGET=local uv run python -m dispatch_lambda_workers --run-id <id>` (compose worker) or
     `LAMBDA_TARGET=local-python …`. It calls the real APIs and writes to the local DB and `id_raw_dev`: say so first.
  4. Check the result read-only (`nectar-db-reader`, connection `local-pipes`): final run status, each worker's result,
     rows in the file vs rows loaded, `memory_peak_mb` when memory matters. Record the run ids and results in the
     plan's `## Status` and Log, plus any local state changed (schedules toggled, runs left RUNNING, containers now on
     the branch).
  The local runner doesn't enforce the Lambda memory limit: for a memory fix, record the peak on a large report.
  A deploy-only or infra-only change needs no local run: the plan says so and why. Skipping it for a run-path change
  needs Diego's OK, recorded in `## Status`.
- **Scripts in a plan directory must not assume their depth.** Find the repo root by walking up to
  `pyproject.toml`, not by counting `os.path.dirname()` calls, so the directory can move between
  states. Run them with `PYTHONDONTWRITEBYTECODE=1` (and pytest with `-p no:cacheprovider`) so no
  `__pycache__` or `.pytest_cache` is left inside `plans/`.
- **Scripts that run against a remote database pay for every new connection** (Pipes, Batch Service or Redshift;
  prod or dev). Over the VPN a connection costs ~1.5 s (TCP + TLS + auth, measured on the prod Pipes RDS), and the app
  opens one per call: `db_connection.connect_to_db` builds `NullPool` engines, and some helpers build a new engine on
  every call. `create_backfill()` alone opens 3, so 329 of them took ~30 min ([ID-26349](https://app.clickup.com/t/86bbqmn8z)). Write them like this:
  - Run the script's own queries on one connection, batched (one query for all rows, not one per row).
  - Before calling app helpers that use a module-level engine in a loop, swap in a pooled one, e.g.
    `backfill._master_engine = create_engine(app_connection_string(AppDatabase.PIPES), pool_size=5, pool_pre_ping=True)`.
  - Have the dry run print the number of helper calls and an estimate of the time they will take.
  - If a helper builds its own engine per call, or the run is still long, copy the script to the host that sits next
    to the database (pipes-prod, pipes-dev or batch-service) and run it there.

## Sub-agents

Delegate work to a **fresh** sub-agent per job (a new `Agent` call, never a continued one), with the model set
explicitly:

| Job | Model |
| --- | --- |
| Exploration (searching code, docs, history) | `haiku` |
| Implementing and running code (one plan task each) | `sonnet` |
| Reviewing each task once it is implemented | `opus` |
| Checking a plan is standalone before handing it off (`review-plan`) | `fable` |
| After the whole plan is done: checking the full implementation against the plan file | `opus` |

## CodeRabbit review limits

CodeRabbit (Essentials plan) limits reviews per developer over a rolling hour: each review frees up 60 minutes after
it ran, and all of them can be spent at once. The hourly rate depends on the PR reviews in the last 7 days
(0-29: 5/h, 30-39: 4, 40-49: 3, 50-59: 2, 60+: one at a time), so every review spent today lowers the rate for the
week ([rate limits](https://docs.coderabbit.ai/management/rate-limits)).

- **Every push costs one review, however many commits it carries.** So do opening a PR, a force-push or rebase,
  GitHub's "Update branch" / "Resolve conflicts", reopening a PR, marking a draft ready, and `@coderabbitai review`
  (incremental) or `@coderabbitai full review` (from scratch; only when the earlier review no longer applies). A push
  or a `@coderabbitai review` that gets rate-limited costs nothing, but neither is queued: CodeRabbit answers "Review
  rate limited" and the review has to be requested again once one is free (seen on PR #1147).
- **Push once per round.** Commit every fix locally (a whole `address-pr-review` pass, for example) and push them
  together.
- **Rebase only when needed:** on a conflict, or right before merging (the `dev` ruleset requires an up-to-date
  branch). Fold the rebase into a push you are making anyway: commit the fixes, `git rebase origin/dev`, push once.
- **A rebase-only push (or a restack) on a PR CodeRabbit has finished with:** comment `@coderabbitai pause` on the PR
  first. The docs don't say whether a paused push is free; compare the usage before and after.
- **Open a PR as a draft while it is still changing.** `.coderabbit.yaml` has `drafts: false`, so pushes to a draft
  aren't reviewed; marking it ready costs one review.
- **When the next review is free:** the "Review limit reached" warning in CodeRabbit's summary comment says "wait N
  minutes", counted from that comment's `updated_at`
  (`gh api repos/iDerive-com/datasource_pipelines/issues/<n>/comments`). The usage dashboard is
  `https://app.coderabbit.ai/dashboard/review-capacity` (sign in with GitHub Cloud).
- **Never tick "Run on-demand review"** (billed per review) or "Ask an admin to make reviews automatic" (turns on
  usage-based billing). After a rate-limited push, request the review with `@coderabbitai review` once a review is
  free, and only when Diego asks: it is a top-level PR comment.

## ClickUp tickets

### Link every ticket you reference

**Everywhere you name a ClickUp ticket, write its id as a link to the task:**
`[ID-28127](https://app.clickup.com/t/86bccxj9t)`. That means replies to Diego (tables and lists included), plan
files, PR bodies and ClickUp task descriptions. A plain `ID-28127` is not clickable and isn't connected to the other
task. The one exception is ClickUp comments (below).

- **Build the link from the internal task id.** `clickup_get_task` with the custom id returns it in `id` (and the
  full link in `url`). Never guess it from the custom id.
- **This covers every reference:** "related to", "waits on", "moved to", "folded in from", "found while building".
- **When you edit a description that already has plain ids, link them.**
- **Comments are different.** The API returns comment text without link targets (see "Comments for every PR"), so
  a link hidden behind the id text is lost. In a comment, write the id followed by the full URL as text:
  `ID-28127 https://app.clickup.com/t/86bccxj9t`.
- **A formal relationship also needs the ClickUp relation:** `clickup_add_task_link` for "related", and
  `clickup_add_task_dependency` for "waits on" / "blocks". The link in the text is for the reader; the relation
  shows on both tasks.

### Status follows the plan's state

When a plan moves between `plans/` states, set its ClickUp ticket (`ID-<n>`) to the matching status with
`clickup_update_task` (the custom id works as `task_id`). The Pipes list's statuses:

| Plan move | ClickUp status |
| --- | --- |
| into `todo/` (plan written, not started) | leave as is |
| `todo/` → `wip/` (work starts) | `in progress - nectar` |
| stays in `wip/`: PR into `dev` open, only review (and post-merge deploy/verify steps) left | `under review - nectar` |
| `wip/` → `done/` (ticket finished, nothing open) | `completed` |

- A plan whose PR is waiting for review stays in `wip/`: the post-merge steps (deploy, verify on `pipes-dev`,
  release, post-deploy checks) are still open. Set `under review - nectar` once the PR is open, CI is green and
  nothing but the review is missing before the merge.

- Read the ticket first (`clickup_get_task`, `expand_statuses: true` to see the list's valid statuses) and skip
  the update if it already has that status. Only move a ticket forward: if it is already past the target (for
  example `under review - nectar`, `deploying`, `completed`), leave it and say so.
- Report the status change (or why it was skipped) along with the plan move.
- Work spanning several tickets (a hotfix directory) updates every ticket its main file names.
- `ENG-*` tickets are out of the connector's reach: report the status as not updated.

### Comments for every PR

Every PR opened gets a comment on its ClickUp ticket (`ID-<n>`, from the branch name or PR title), posted
right after the PR is created with the ClickUp connector (`clickup_create_comment`, the task's custom id works
as `entity_id`).

- **PR into `dev`:** `Here is the link to the PR into dev:` followed by a bullet with the PR URL. With several
  PRs for one ticket, use `Here are the links to the PRs into dev:` and one bullet per PR.
- **Release PR into `main`:** on every ticket the release ships, post `Here is the link to the PR into main (prod
  release):` with the release PR URL.
- Write the full `https://github.com/iDerive-com/datasource_pipelines/pull/<n>` URL as text, not a hyperlink
  behind words: ClickUp's API returns comment text without link targets, so a hidden link can't be found later.
- Before posting, read the ticket's comments and skip a link that is already there.
- A PR with no ticket id gets no comment; say so when reporting the PR.
- `ENG-*` tickets live in a workspace the connector can't reach; report the comment as not posted rather than
  skipping it silently.
