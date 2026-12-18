---
name: wrap-up
description: Use when Diego Ramirez says to wrap up, stop for now or continue later, asks for a prompt or handoff prompt to resume later, asks what's left or what's next in a ticket, plan or release file, or asks to update or track the progress in the plan files.
---

# Wrap up

Brings the session's tracking file up to date from the live state, says what is left, and on a wrap-up gives the
prompt that resumes the work in a new session.

Two modes, chosen by what Diego asked:

- **Status:** "what's left?", "what's next?", "update the plan with the progress". Steps 1, 3, 4, then answer.
- **Wrap-up:** "let's wrap up", "stop for now", "give me a prompt to resume later". All steps.

## Step 1: Find the tracking files

The files this session worked from. Usually one, sometimes two (a ticket plan and a release file):

| Work | File | Status goes |
| --- | --- | --- |
| Ticket, three-file layout | `plans/<state>/ID-<n>/ID-<n>_plan.md` | `## Status` at the top; in `_design.md` until the plan exists |
| Ticket, older single file | its `<TICKET>_<slug>.md` | its existing status section |
| Release | `plans/<state>/RELEASE_<pr>_<date>.md` | its checklist and status section |
| Hotfix or other cross-ticket work | the directory's main file | its status section |

`plans/` is `~/Developer/plans`. If the session touched several tickets and it is unclear which ones
to cover, ask.

Each ticket also has a timesheet next to its status file: `ID-<n>_timesheet.md` (older single-file tickets:
`<TICKET>_timesheet.md`). Releases and hotfix directories have none.

## Step 2: Stop (wrap-up only)

Start nothing new. For each running background agent or command:

- **Read-only work** (exploration, tests, a review): note its output file path and what it had finished, then stop
  it with TaskStop.
- **An agent writing code** (an implementer editing or committing in a worktree): don't stop it mid-edit. Ask Diego
  whether to wait for it to finish; record it as "in flight" meanwhile.
- **Anything changing shared state** (a deploy, a migration, a backfill, a script writing to a database, a push):
  don't stop it. Tell Diego it is still running and record it as "in flight".

## Step 3: Check the live state

Take every fact from a command run now, not from memory of the conversation:

- In the worktree: the current branch, `git status --short`, and the unpushed commits:
  `git log --oneline origin/<branch>..HEAD`, or `origin/<base>..HEAD` (base `dev`, or the parent branch of a stacked
  PR) when the branch was never pushed.
- The PR, when there is one: `gh pr view <n> --json state,isDraft,mergeable,statusCheckRollup,reviewDecision`.
- The ClickUp status of each ticket covered (`clickup_get_task`).
- Results that only exist in this conversation (query outputs, decisions, things Diego says he did himself): these
  go into the file now, since the next session can't see them.

Don't commit, push, move plan files or change ClickUp here. Put each of these at the top of "Left", for Diego's go:

- uncommitted or unpushed work;
- a state move CLAUDE.md requires that hasn't happened: PR open and CI green → `under review - nectar`; merged to
  `dev` with nothing open → plan to `done/` and `completed`.

## Step 4: Update the file

Rewrite the `## Status` section to the current state. Keep every line of its `### Log` subsection (other skills
and the executing agent append there) and add one line. A file without a `### Log` gets one.

```markdown
## Status

Updated <YYYY-MM-DD HH:MM>.

- **Done:** <each item with its evidence: commit SHA, PR number, query result, check output>
- **In flight:** <running deploys, agents or reviews; "nothing" when there are none>
- **Left, in order:**
  1. <action> (<who: Diego or agent>)
  2. …
- **Waiting on:** <people, reviews, merges, with links; omit when empty>
- **Resume here:** <the single next action>

### Log

- <YYYY-MM-DD>: <one line: what this session did>
```

Also tick the `- [ ]` boxes of tasks that are done, and delete items the session showed to be stale or out of
scope. "Left" names concrete actions ("run the dry run of X on pipes-dev"), not topics ("testing").

## Step 5: Close the timesheet row (wrap-up only)

For each ticket covered. Load `select:mcp__clickup__clickup_get_user,mcp__clickup__clickup_add_time_entry`.

All timesheet times are UTC.

1. End time: `clickup_get_user` `current_time_utc`, never the Mac clock.
2. This session's row is the last one with a Start and no End. Fill End (with its date when the session crossed
   midnight UTC), Duration, and Work: one line on what the session did, the same as the `### Log` line.
   - No open row (session started before the timesheet existed, or the file is missing): create the file from the
     `ticket-kickoff` template and ask Diego for the start time (UTC).
   - Older open rows (sessions closed without a wrap-up): ask Diego for their end times (UTC).
3. The row is the full session, start to wrap-up. Parallel sessions on other tickets overlap it on purpose: each
   ticket gets its own full time.
4. Show Diego the rows to post. He checks or corrects the times (idle time); post only on his OK, one
   `clickup_add_time_entry` per row: `task_id` `ID-<n>`, `description` the Work line, `start` and `end_time` as
   `YYYY-MM-DD HH:MM`.
   - The tool takes no zone and reads those times in the ClickUp account's timezone (tested 2026-12-15: `08:00`
     sent with account timezone Europe/Paris was stored as 07:00 UTC). Call `clickup_get_user` now
     and convert the row's UTC times to its `timezone` (the offset on those dates, so DST is handled); don't reuse
     an offset from earlier.
   - Check the returned entry's `start` (epoch ms) equals the row's UTC start. If it doesn't, tell Diego and stop
     posting. Never post a test entry to find out how times are read.
   - Write the returned entry id in the row's ClickUp entry column.
5. A row that already has an entry id is posted: never post it again. To correct one, say so and ask.

## Step 6: Reply

**Status mode:** the "Left, in order" list and the "Resume here" line, plus anything Diego has to do himself. Nothing
more.

**Wrap-up mode:** the same list, then the resume prompt in one `text` code block, with these parts in this order:

```text
Resume <ticket ID-<n> (<url>) | release #<pr> | <work name>>: <one line on what the work is>.

Read first, in full: <repo>/CLAUDE.md, ~/Developer/repos/datasource_pipelines/CLAUDE.md, then <status file, absolute path> from ## Status, then <other files the next steps need, absolute paths>.
Worktree: <path> on branch <name>. PR: <url> (<state>).   <omit what doesn't exist>
First: append a row to <timesheet, absolute path> with today's UTC date and the Start from clickup_get_user's current_time_utc (End empty; the next wrap-up closes and posts it).   <ticket work only>
Before acting, check: <the one to three live facts the next step depends on, e.g. PR checks green, branch deployed on pipes-dev>.
Next steps:
1. <from "Left, in order">
2. …
<Only when it applies: one line per thing the next session must not do, with the reason, e.g. "Don't touch branch X: another agent works on it.">
```

The prompt points to the files instead of repeating them. Use absolute paths.

## Common mistakes

| Mistake | Instead |
| --- | --- |
| Writing the status from memory of the conversation | Step 3 commands first. |
| "Left: testing, docs" | Concrete actions, each with who does it. |
| Leaving done or dropped items in "Left" | Remove them. |
| Stopping a running deploy or backfill to wrap up | Leave it, record it as in flight. |
| Committing or pushing as part of the wrap-up | List it as left, unless Diego asked. |
| Pasting the plan's content into the resume prompt | Point at the files. |
| Answering "what's left" from the chat instead of the file | Update the file, then answer from it. |
| Posting time entries without Diego's OK | Show the rows first; he corrects idle time. |
| Posting a row that already has an entry id | It is posted; ask before correcting it. |
| Using the ClickUp timer | Manual entries from the timesheet only. |
