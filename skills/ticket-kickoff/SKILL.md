---
name: ticket-kickoff
description: Use when Diego Ramirez says to start working on, start preparing, pick up or investigate a ClickUp ticket (ID-<n>) in Pipes, asks to read a ticket and create its local plan file, or to start the design, spec or brainstorming for a ticket.
---

# Ticket kickoff

Turns a ClickUp ticket into its plan directory and runs the design phase: the investigation for a bug, the
brainstorming for a feature. It ends when the design doc is agreed. Writing the implementation plan is the next
skill, `plan-write`, and only on Diego's go.

The layout and the ClickUp status rules are in `~/Developer/repos/datasource_pipelines/CLAUDE.md` ("Tickets and plans", "ClickUp").
`PLANS` below is `~/Developer/plans`.

## Step 1: Read the ticket

Load the tools with ToolSearch:
`select:mcp__clickup__clickup_get_task,mcp__clickup__clickup_get_task_comments,mcp__clickup__clickup_update_task,mcp__clickup__clickup_get_user`

- `clickup_get_task` with the custom id (`ID-<n>`), `include: ["description", "linked_tasks", "dependencies"]`,
  `expand_statuses: true`. Keep its
  internal `id` and `url`: every link to the ticket is built from them.
- `clickup_get_task_comments` for its comments.
- Read the tickets it links or depends on (`clickup_get_task` each) when the description points to them.

If the connector is missing or needs authorization, stop and tell Diego. Don't fall back to the website.

## Step 2: Find or create the directory

```bash
find ~/Developer/plans -maxdepth 2 -name 'ID-<n>*'
```

- **Something exists:** reuse it, never make a second directory.
  - An older ticket with one `<TICKET>_<slug>.md` keeps that layout: add the ticket contents and the design to that
    file, don't split it.
  - A directory whose files don't use the three standard names (for example `_implementation_plan.md`): propose
    renaming them to `_ticket.md`, `_design.md` and `_plan.md`, and do it on Diego's yes, so the other skills find
    them.
  - It sits in `todo/` and Diego says to start working on it: `mv` it to `wip/`, fix every path that points at it
    (`grep -rn "plans/todo/ID-<n>" ~/Developer/plans`), then Step 3.

  Tell Diego which files you are using.
- **Nothing exists:** create the directory with the four files below. Use `wip/` when Diego says to start working
  on the ticket; use `todo/` when he only asks to prepare it for later.

```text
PLANS/<state>/ID-<n>/
  ID-<n>_ticket.md
  ID-<n>_design.md
  ID-<n>_plan.md
  ID-<n>_timesheet.md
```

**`ID-<n>_ticket.md`** holds what ClickUp says, copied, not summarised:

```markdown
# [ID-<n>](<url>): <ticket name>

Design: [ID-<n>_design.md](ID-<n>_design.md) · Plan: [ID-<n>_plan.md](ID-<n>_plan.md)

- Read: <YYYY-MM-DD> · Status: <status> · Priority: <priority> · Assignees: <names> · List: <list>
- Related: [ID-<m>](<url of ID-m>) (<relation: related, waits on, blocks>)

## Description

<the description, verbatim>

## Comments

- <YYYY-MM-DD> <author>: <comment text, verbatim; skip bot noise and PR-link-only comments>
```

**`ID-<n>_design.md`**:

```markdown
# ID-<n> design and spec: <ticket name>

Ticket: [ID-<n>_ticket.md](ID-<n>_ticket.md) · Plan: [ID-<n>_plan.md](ID-<n>_plan.md)

## Status

Updated <YYYY-MM-DD>. Next: <first question or investigation step>.

### Log

- <YYYY-MM-DD>: kickoff, ticket read, directory created.

## Goal

## Investigation        (bugs only: queries, example runs, findings, root cause)

## Approaches           (two or three options with trade-offs, and the one chosen)

## Decisions

## Spec

## Verify

- Local stack run (`~/Developer/repos/datasource_pipelines/CLAUDE.md`, "Local stack run"): <which schedule/report, what it proves> or <not needed: reason>.
- Dev check after the deploy: <query or check>.
- Prod check after the release: <query or check>.

## Open questions
```

**`ID-<n>_plan.md`**: only the title, the links to the two other files, and `Not written yet: waiting for the
design.` The `## Status` section moves here once the plan exists.

**`ID-<n>_timesheet.md`**: one row per working session on the ticket. `wrap-up` closes the row and posts it to
ClickUp as a manual time entry.

```markdown
# ID-<n> timesheet: <ticket name>

Ticket: [ID-<n>_ticket.md](ID-<n>_ticket.md) · Plan: [ID-<n>_plan.md](ID-<n>_plan.md)

All times are UTC. `wrap-up` fills End, Duration and Work, and posts each row on Diego's OK.

| Date | Start (UTC) | End (UTC) | Duration | Work | ClickUp entry |
| --- | --- | --- | --- | --- | --- |
```

### Open the session's timesheet row

Every kickoff opens a row, whether the directory is new or reused:

1. Take the time from `clickup_get_user` (`current_time_utc`), never the Mac clock. Every timesheet time is UTC.
2. A directory without a timesheet (made before this step existed) gets one now from the template. An older
   single-file ticket gets `<TICKET>_timesheet.md` next to its main file.
3. If a row has a Start and no End (a session that closed without a wrap-up), ask Diego for its end time (UTC) and
   fill it in before adding yours. Don't post it; `wrap-up` does that.
4. Append `| <YYYY-MM-DD> | <HH:MM> |  |  |  |  |`, the UTC date and time.

## Step 3: ClickUp status

Moving into `wip/` means work started: set the ticket to `in progress - nectar` with `clickup_update_task`. Skip it
if the ticket already has that status or a later one (`under review - nectar`, `deploying`, `completed`), and say so.
A ticket kept in `todo/` keeps its status. Write nothing else in ClickUp (no comment, no description edit, no time
entry: `wrap-up` posts those) unless Diego asks.

## Step 4: Check for colliding work

Before designing, check what else touches the same area, and write the result under `## Status` or `## Open
questions`:

- `gh pr list --base dev --state open` in `~/Developer/repos/datasource_pipelines/dev`, and any open PR whose
  title or files overlap the ticket. If the work should build on one of those branches, say which and ask.
- `ls PLANS/todo PLANS/wip` for plans on the same tables, connectors or modules.
- The other repos when the ticket mentions them (`python_scripts`, `airflow-dags`, the dbt repo): read them, don't
  assume.

## Step 5: Design

Read the code before proposing anything: run `git fetch origin` and read `origin/dev` (a local `dev` can be days
behind). Read prod and dev data only through the `nectar-db-reader` MCP server, never `psql`, `.env` or `.env.db`.

- **Bug or investigation:** use `superpowers:systematic-debugging`, phases 1 to 3 only. Phase 4 (the fix) becomes
  the plan. Overrides:
  - First check whether the problem still happens.
  - Evidence comes from reads: `nectar-db-reader` queries, run ids, run logs, CloudWatch, a local reproduction.
    Instrumentation or a minimal test that needs a code change, a deploy or a write on a server is proposed to
    Diego and done only on his go.
  - Write each finding and each hypothesis (confirmed or rejected) into `## Investigation` as soon as you have it.
  - Once the root cause is shown, write the fix options into `## Approaches`. With one obvious fix, ask Diego to
    confirm it. With several, use `superpowers:brainstorming` for the fix with the overrides in the next bullet.
- **Feature or change:** use `superpowers:brainstorming`, with these overrides:
  - The spec goes into `ID-<n>_design.md`, never `docs/superpowers/specs/`, and you don't commit it (`plans/` is
    gitignored).
  - Its builder check runs on a fresh `opus` agent.
  - When the design is approved, don't invoke `superpowers:writing-plans`: go to Step 6.
- **Either:** ask Diego the open decisions **one at a time**, each with your recommendation. Write every answer into
  `## Decisions` (decision plus one line of why) in the same turn you get it, not at the end.

Keep the design to what the ticket asks. Name a related improvement once under `## Open questions`, don't design it.

## Step 6: End of design

`## Verify` names the local stack run or why it isn't needed; Diego approves it with the design.

When Diego agrees the design is complete, update `## Status` with the date and "Design agreed; next: write the
plan", then stop. Tell him the next step is `plan-write`. Don't write the plan or touch code until he says
so.

## Common mistakes

| Mistake | Instead |
| --- | --- |
| Summarising the ticket description | Copy it verbatim into `_ticket.md`; the plan's executor reads it later. |
| Making a second directory for an existing ticket | Step 2 `find` first; reuse what exists. |
| Splitting an older single-file ticket into three files | Keep its layout. |
| Writing the spec to `docs/superpowers/specs/` | `ID-<n>_design.md`. |
| Asking five decisions in one message | One at a time, each with a recommendation. |
| Logging decisions only at the end | Write each one when Diego answers. |
| Proposing a fix before the root cause is shown | Investigation first, with evidence. |
| Commenting on the ticket or creating follow-up tickets unasked | Only the status change in Step 3. |
| Creating a worktree now | The plan's Task 0 creates it. Only create one now if Diego asks. |
| Starting the ClickUp timer | The timesheet row is the record; the account has one timer and parallel tickets would fight over it. |
| Stamping the row with the Mac clock or local time | `clickup_get_user` `current_time_utc`; the timesheet is UTC. |
