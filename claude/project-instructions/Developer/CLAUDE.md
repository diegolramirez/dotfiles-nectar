# Personal instructions for `~/Developer` (Diego Ramirez)

Not part of any repository. Claude Code loads this file in every folder below `~/Developer`, on top of each repo's
own `CLAUDE.md` and the personal one in its repo folder (e.g. `~/Developer/repos/datasource_pipelines/CLAUDE.md`).

## Folder layout

```text
~/Developer/
  CLAUDE.md                 this file
  plans/                    every ticket's plan, outside all repos (see "Plans")
  repos/
    <repo>/                 one folder per repository, with the repository's full name
      .bare/                the git repository (a bare clone)
      .git                  one line, `gitdir: ./.bare`, so git commands also work from <repo>/
      .shared-files/        optional: holds only the repo's env file, linked into every worktree
      CLAUDE.md             optional: personal instructions for this repo
      main/                 worktree on `main`
      dev/                  worktree on `dev`, where the remote has one
      ID-<n>-<slug>/        one worktree per ticket branch
```

`git worktree list`, run in `<repo>/`, is the source of truth for which folders are live worktrees.

## Worktrees

- **Every ticket gets its own worktree**, a sibling of `main/` and `dev/`. Branch and folder share the name
  `ID-<n>-<slug>`. A ticket that touches several repos gets one worktree in each, with the same name.
- **Create it with plain git**, from the repo folder:
  ```bash
  cd ~/Developer/repos/<repo>
  git fetch origin
  git worktree add -b ID-<n>-<slug> ID-<n>-<slug> origin/<base>
  ```
  `<base>` is the branch the repo's feature PRs merge into (checked 2026-12-18; the T3 project of each repo is
  set to that worktree):

  | Repo | Base |
  | --- | --- |
  | `datasource_pipelines` | `dev` (released to `main` by a release PR) |
  | `iDerive_DBT_Core_Template` | `dev` (flows `dev` → `uat` → `main`; only hotfixes go to `main`) |
  | `airflow-dags`, `python_scripts`, `dbt_iderive`, `nectar-db-reader-mcp` | `main` |
- **Each worktree has its own virtual env** (`uv sync`, with the groups the repo's instructions name). Never
  symlink `.venv` between worktrees.
- **Never use T3 Code's own "new worktree" option** (it creates them in `~/.t3/worktrees/`): those worktrees don't
  see this file, the repo folder's `CLAUDE.md` or `.shared-files/`. Create the worktree with git, then start the
  thread on that existing worktree.
- **Remove a worktree once its PR is merged:** copy any untracked files worth keeping into the ticket's plan
  directory, then `git worktree remove ID-<n>-<slug>` and `git branch -D ID-<n>-<slug>`.

## Shared env file (`<repo>/.shared-files/`)

Holds the repo's env file and nothing else. A `post-checkout` git hook (installed in every clone through
`init.templateDir`, from `~/.config/git/template`) symlinks it into every new worktree. It never overwrites a file
and only replaces a dangling link, so nothing has to be copied or linked by hand. Every other local file stays
where it is (usually in `dev/`) and is not shared.

- Agents never open the env file; creating a worktree links it without anyone reading it.
- To relink an existing worktree, run in that worktree:
  `sh ../.bare/hooks/post-checkout 0000000000000000000000000000000000000000 x 1`

## Plans

- Plans live in `~/Developer/plans/<state>/<TICKET>/` (`todo/`, `wip/`, `done/`), never inside a repo, so one
  ticket's plan covers every repo it touches. The rules for their contents are in the repo folder's `CLAUDE.md`.
- A plan folder is named for its ticket (`ID-<n>`). Work without a ticket gets a named folder instead; for
  nectar-db-reader-mcp that is `db_reader_mcp_<n>_<name>` (next free number). That repo's `CLAUDE.md` saying
  "plans under `plans/`" means `~/Developer/plans/`.
- Refer to them by absolute path (`~/Developer/plans/...`). No repo folder has a `plans` symlink.
- Never stage or commit anything under a `plans/` path.
