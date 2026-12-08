# Session views

How the person running agents, and the agents themselves, see what is running: `meridian live` (live primaries in every project), `meridian spawn tree` (a primary and what it spawned), `meridian spawn trace` (a work item's spawns as Markdown for a pull request), and the triage header at the top of `meridian session export`. How to use each is in meridian-cli `docs/spawning.md`, under "See what a session spawned", "See which sessions are live", "Decide whether to continue a session" and "Go back to the terminal a session ran in". This page holds the reasons those pages don't give. [Session browse](launch/session-browse.md) is the separate terminal picker for re-entering a session.

All of it reads state Meridian already writes under `~/.meridian/`: no second store and no copy of a transcript.

## The commands print and exit

`meridian live` and `spawn tree` print a table (or `--json`) and exit; neither has a terminal UI. The owner runs every session in herdr, a terminal multiplexer, and herdr already provides the interactive part: switching terminals, attaching, layout. A Meridian TUI would duplicate that, and the dashboard below covers browsing. Each view's table and its `--json` come from the same `lib/ops/` model, so an agent gets what the person sees.

## Where a primary ran: the mux terminal

A primary started inside tmux or herdr records the terminal it ran in as `mux_terminal` on its session's start event, so a view can say where the primary is and print the command that puts the person on it, to restart the session there. tmux and herdr are one feature: one record shape (kind, ID, tmux socket, name) and one resolver, `lib/platform/mux.py`, the only module that reads `TMUX_PANE`, `TMUX` or `HC_TERMINAL_ID`; `meridian.dev.lints` fails on those names anywhere else. Before that, four modules each read the environment their own way, and only one of them knew herdr. tmux is checked first because inside tmux `HC_TERMINAL_ID` names the outer herdr terminal, not the pane. The field is `mux_terminal` because `terminal` on a spawn record already means how the spawn finished. How the record survives older builds is in the source checkout's `src/meridian/lib/state/.context/history.md`.

**Meridian prints the attach command; it never types into the terminal.** A recorded terminal says where the session started, not what that terminal holds now: a restarted tmux server numbers its panes from `%0` again, and the shell there may not be at a prompt. Typing into a terminal Meridian hasn't just verified could run a command in the wrong place. The one place Meridian does type is `agy`'s own prompt box, after checking ownership and screen state each time ([Antigravity](harnesses/agy.md)).

## The PR trace

`meridian spawn trace` prints a work item's spawns, grouped under the primary that ran them, for one comment on the pull request.

**Scoped by work item, not by git.** A PR's history includes spawns that ran on other worktrees and branches before they merged into the integration branch, and those spawns carry the work item's ID. Scoping by checkout or branch would drop them, and core operations work without git. `--checkout` and explicit spawn IDs narrow a work item that produced several PRs. A spawn launched from another repository's project (Mars, for a change spanning both) is in that project's trace.

**No prompt text.** A line is the spawn ID, agent, model, status when it didn't succeed, and the spawn's `--goal` or `--desc` when the spawner set one. A prompt's first line can name a private project or path, and PRs are often public; the lead writes the words for each spawn when it edits the comment.

**A comment, not the PR body.** The trace grows with every review round, and the release job renders the changelog from the body; `gh pr edit --body-file` replaces the whole body, so rewriting it each round puts the changelog section at risk. A trace also runs to dozens of lines that would push the summary down. The output starts with a marker comment so the lead finds its earlier trace and edits it instead of posting a second. Meridian only prints the Markdown; posting and editing is the `post-dev` skill's step in the `meridian-dev-workflow` package, and the PR template's `Spawn trace:` line links the comment.

## Goals and descriptions stay out of prompts

A work item's goal and description reach agents through `meridian standing`, which agents run when they start, after a compaction and after `meridian work switch`; the system prompt only points there. A goal changes as work moves (`meridian work update --goal`), and a copy in a prompt would go stale. The cost: an agent already running sees a new goal only when it runs `meridian standing` again.

Agents get no extra instruction to pass `--goal` or `--desc` so that views and the trace have labels. The existing instruction to set the work item's goal is enough when it is followed. A spawn's `--goal` is also not a label: Meridian writes it into the spawn's first user message as a completion contract (`lib/launch/prompt.py`), so telling agents to set it for display would change how spawns behave. A spawn's `--desc` is a label only.

## The dashboard: chosen, not built

`meridian dashboard` is to be a read-only web page on `127.0.0.1`, built into meridian-cli and organised by work item: each item's goal as its headline, its live and recent primaries, a session's spawn tree one level at a time, its conversation, the work directory's files and the spawns' reports. It covers what the TUIs would have shown. Reaching it from another machine goes through a tunnel the person already has; Meridian adds no auth and no remote access.

**Built in, for now.** In-process reads answer a click in about 0.3 to 0.5 s, against about 1.0 to 1.3 s when a separate app shells out to `meridian ... --json`, and a built-in page needs no second install and always matches the Meridian version. The cost is a long-running Python server and a page whose JavaScript has no test or lint setup in this repo.

**Thin, because the [Rust rewrite](codebase/rust-rewrite.md) replaces it.** Each route calls one `lib/ops/` function and returns that function's model as JSON, the same model the matching command's `--json` prints, so the rewrite has one JSON contract to keep. The page renders JSON and holds no rules about what state means. The one piece of rendering done in Python is Markdown from transcripts, reports and work files, with raw HTML off and images as plain links, because that is the security boundary: a transcript must not run script or fetch a remote URL. The page polls; nothing streams.

Its design lives with the `session-views` work item.

## No task list under a work item

A task list under a work item, with a folder per agent, is not built and is left for later debate. A task folder would be one more place, outside the work directory agents already share, that every agent has to know about. Each spawn already has its own directory under the project's runtime state, and the spawn tree shows how spawns group under the session that ran them.
