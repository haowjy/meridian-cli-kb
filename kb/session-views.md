# Session views

How the person running agents, and the agents themselves, see what is running: `meridian live` (live primaries in every project), `meridian spawn tree` (a primary and what it spawned), `meridian spawn trace` (a work item's spawns as Markdown for a pull request), the triage header at the top of `meridian session export`, and `meridian dashboard`, a web page over the same state. How to use the commands is in meridian-cli `docs/spawning.md`, under "See what a session spawned", "See which sessions are live", "Decide whether to continue a session" and "Go back to the terminal a session ran in"; the dashboard is taught in `docs/dashboard.md`. This page holds the reasons those pages don't give. [Session browse](launch/session-browse.md) is the separate terminal picker for re-entering a session.

All of it reads state Meridian already writes under `~/.meridian/`: no second store and no copy of a transcript.

## The commands print and exit

`meridian live` and `spawn tree` print a table (or `--json`) and exit; neither has a terminal UI. The owner runs every session in herdr, a terminal multiplexer, and herdr already provides the interactive part: switching terminals, attaching, layout. A Meridian TUI would duplicate that, and the [dashboard](#the-dashboard) covers browsing. Each view's table and its `--json` come from the same `lib/ops/` model, so an agent gets what the person sees.

**Tables fit the window for a person, and stay whole for an agent.** In `human` [render mode](codebase/guide.md#render-mode-says-who-is-reading), `live`, `spawn tree`, `spawn list` and `spawn children` drop their least useful columns first (empty ones before any other) and shorten free text to fit the terminal width (`$COLUMNS`, else 80, when stdout isn't a terminal); a wrapped row was unreadable on a narrow terminal. In `agent` mode, and with `--json`, every column prints, since an agent can't widen its window and loses what is cut. For now render mode alone decides, with no separate check of whether stdout is a terminal, so piped human output is fitted too.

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

## The dashboard

`meridian dashboard` serves a read-only web page on `127.0.0.1`, organised by work item: each item's goal as its headline, its live and recent primaries, a session's triage block, spawn tree and conversation, the work directory's files and the spawns' reports, and every live primary across projects. It covers what terminal UIs for `live` and `spawn tree` would have shown. How to use it is in meridian-cli `docs/dashboard.md`; the rules that guard its code are in `src/meridian/dashboard/AGENTS.md`. This section holds the reasons.

**Built in, for now.** In-process reads answer a click in about 0.3 to 0.5 s, against about 1.0 to 1.3 s when a separate app shells out to `meridian ... --json`, and a built-in page needs no second install and always matches the Meridian version. The cost is a long-running Python server and about 1,250 lines of page HTML, CSS and JavaScript with no test or lint setup in this repo. The owner chose it knowing the [Rust rewrite](codebase/rust-rewrite.md) replaces it.

**Thin, because the rewrite replaces it.** A route validates its input, calls one `lib/ops/` function and returns that function's model as JSON. Where a command prints the same thing (`spawn tree --json`, `spawn trace --json`), the route returns the same model, so the rewrite has one JSON contract to keep. The page renders JSON and holds no rules about what state means: a work item's attention and the sort order live in `lib/ops/work_views.py`, in Python beside the rest of the ops layer, not in untested JavaScript.

**One owner for state words.** A live primary's state and the words for it come from `primary_status()` in `lib/ops/live.py`, the function `meridian live` prints its STATE column from. Before it was the one owner, the page called a primary `working` when its own turn was idle and only its spawns ran, while `meridian live` said `idle 12m (warm)` with `2 active`. A work item in that state reads `spawns running` in the list of work items, sorted after `working` and before unread results and `warm`: it doesn't need the person, and it wakes by itself when the spawns finish.

**Which primaries a work item shows.** A primary belongs to its session's current work item ([work items](state/work-items.md#which-spawns-belong-to-an-item)), so a primary that started spawns under one item and then switched to another would drop out of the first while those spawns still run. The dashboard also lists, under the first item, any live primary with a running child there, marked `now on <other item>`.

**"All recent projects" is bounded.** Reading every project's history took 5.26 s for 346 projects. The overview reads projects with a live primary first, then by recent activity, and stops at 25 projects or 1.5 s, saying how many it left out. A project whose history index can't be read (written by a newer build, mid-rebuild, corrupt) is left out instead of failing the whole read; `meridian live` and `spawn list --global` were changed to do the same.

### Why the server is locked down

The page shows transcripts, reports and work files: text written by models and tools, which can hold anything. The server's rules keep that text from acting in the browser and keep other web pages from reading it.

- **`127.0.0.1`, `GET` and `HEAD` only, no CORS, no auth.** Reaching it from another machine or a phone goes through a port forward the person already has (`ssh -L`, or herdr's tunnel for printed localhost URLs), so Meridian adds no remote access and every URL on the page is relative. The cost: any local user on the machine can read every transcript the server can.
- **A trusted-host check for `localhost` and `127.0.0.1`, any port.** It stops DNS rebinding, where a foreign site points its own hostname at `127.0.0.1` and reads the page through the browser. A forward still works because `ssh -L` delivers `Host: localhost:<local port>`, and herdr's tunnel is that same `ssh -L`. Opened by a LAN address or Tailscale name, the server answers 400.
- **Markdown is rendered in Python, raw HTML off, images as plain links.** The renderer is the security boundary, so it sits in Python instead of in JavaScript that has no tests. Fields that carry untrusted Markdown are typed `MarkdownText`, the server renders every such field in one function, and the page sets `innerHTML` only from those fields. Together with a CSP that allows no inline script and no remote fetch, a transcript can neither run script nor load a remote URL.
- **Nothing on the page changes state.** Commands are copy buttons. The server drops the launching session's project variables and runs from the home directory, so no row is marked as the caller and every printed command carries `-C <project>`, ready to paste into any terminal.
- **Read objects are built fresh per request.** Meridian's read objects were written for one command per process and aren't safe to share across requests on worker threads. Only the `meridian live` listing is shared, recomputed at most every three seconds, so several open tabs cost one read.
- **A restart notice after an upgrade.** An old server process can't read state a newer build wrote, so each response compares the running version with the installed one and the page asks for a restart on a mismatch. Every response passes the same middleware, errors included, because a failed read after an upgrade is when the notice matters most.

The page polls every 10 seconds; nothing streams, by the owner's choice. Polling stays cheap because every open tab shares one `live` read.

Planned next, by the owner's choice: a filter for sessions waiting on the person ([#1300](https://github.com/haowjy/meridian-cli/issues/1300)) and a card at each spawn in a session's turns ([#1301](https://github.com/haowjy/meridian-cli/issues/1301)).

## No task list under a work item

A task list under a work item, with a folder per agent, is not built and is left for later debate. A task folder would be one more place, outside the work directory agents already share, that every agent has to know about. Each spawn already has its own directory under the project's runtime state, and the spawn tree shows how spawns group under the session that ran them.
