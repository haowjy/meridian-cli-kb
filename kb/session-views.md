# Session views

How the person running agents, and the agents themselves, see what is running: `meridian live` (live primaries in every project), `meridian spawn tree` (a primary and what it spawned), `meridian spawn trace` (a work item's spawns as Markdown for a pull request), the triage header at the top of `meridian session export`, and `meridian dashboard`, a web page over the same state. How to use the commands is in meridian-cli `docs/spawning.md`, under "See what a session spawned", "See which sessions are live", "Decide whether to continue a session" and "Go back to the terminal a session ran in"; the dashboard is taught in `docs/dashboard.md`. This page holds the reasons those pages don't give. [Session browse](launch/session-browse.md) is the separate terminal picker for re-entering a session.

All of it reads state Meridian already writes under `~/.meridian/`: no second store and no copy of a transcript.

## The commands print and exit

`meridian live` and `spawn tree` print a table (or `--json`) and exit; neither has a terminal UI. The owner runs every session in herdr, a terminal multiplexer, and herdr already provides the interactive part: switching terminals, attaching, layout. A Meridian TUI would duplicate that, and the [dashboard](#the-dashboard) covers browsing. Each view's table and its `--json` come from the same `lib/ops/` model, so an agent gets what the person sees.

**Tables fit the terminal, and stay whole in a pipe.** When stdout is a terminal and output is text, `live`, `spawn tree`, `spawn list` and `spawn children` drop their least useful columns first (empty ones before any other) and shorten free text to fit its width; a wrapped row was unreadable on a narrow terminal. Piped or redirected output, and `--json`, print every column, so `| grep` never misses a row's dropped field. The rule ignores render mode: agents whose output is a pipe (Claude, OpenCode and Pi shells, the MCP tool) get every column, and agents on Codex or agy pseudo-terminals get 80-column tables, with `--json` for the rest.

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

`meridian dashboard` serves a read-only web page on `127.0.0.1`. It opens on live triage across projects, what needs the person first, and is organised by work item: each item's goal as its headline, its live and recent primaries, a session's triage block, spawn tree and conversation, the work directory's files and the spawns' reports. A desktop Graph mode draws the same sessions as a network. It covers what terminal UIs for `live` and `spawn tree` would have shown. How to use it is in meridian-cli `docs/dashboard.md`; the rules that guard its code are in `src/meridian/dashboard/AGENTS.md`. This section holds the reasons.

**Built in, for now.** In-process reads answer a click in about 0.3 to 0.5 s, against about 1.0 to 1.3 s when a separate app shells out to `meridian ... --json`, and a built-in page needs no second install and always matches the Meridian version. The cost is a long-running Python server and about 4,300 lines of page HTML, CSS and JavaScript with no test or lint setup in this repo. The owner chose it knowing the [Rust rewrite](codebase/rust-rewrite.md) replaces it. The JavaScript is native ES modules, one per view, served as they are: no bundler, so building and releasing the wheel needs no Node toolchain and what is served is what is in the repo. The cost is no type checking or minifying of that code.

**Thin, because the rewrite replaces it.** A route validates its input, calls one `lib/ops/` function and returns that function's model as JSON. Where a command prints the same thing (`spawn tree --json`, `spawn trace --json`), the route returns the same model, so the rewrite has one JSON contract to keep. The page renders JSON and holds no rules about what state means: a work item's attention, a session's display state and the sort order live in `lib/ops/work_views.py`, and the graph's nodes, edges and folding in `lib/ops/graph_view.py`, in Python beside the rest of the ops layer, not in untested JavaScript.

**One owner for state.** A live primary's state and the words for it come from `primary_status()` in `lib/ops/live.py`, the function `meridian live` prints its STATE column from, so the page and the CLI can't disagree. How a primary is coloured and which triage group it falls in come from one function, `live_display_state()` in `lib/ops/work_views.py`, used by both List and Graph. An idle primary whose spawns still run shows as working, in the **Working** group: it doesn't need the person, and it wakes by itself when the spawns finish. Its words still say what `meridian live` says (`idle 12m (warm)`, `2 active`). A waiting primary, or one holding unread finished spawns, goes in **Needs you**.

**Which primaries a work item shows.** A primary belongs to its session's current work item ([work items](state/work-items.md#which-spawns-belong-to-an-item)), so a primary that started spawns under one item and then switched to another would drop out of the first while those spawns still run. The dashboard also lists, under the first item, any live primary with a running child there, marked `now on <other item>`.

**"All recent projects" is bounded.** Reading every project's history took 5.26 s for 346 projects. The overview reads projects with a live primary first, then by recent activity, and stops at 25 projects or 1.5 s, saying how many it left out. A project whose history index can't be read (written by a newer build, mid-rebuild, corrupt) is left out instead of failing the whole read; `meridian live` and `spawn list --global` were changed to do the same.

**Spend counts each token once, and counts main-session cache misses.** A session's spend popover sums its subtree's tokens through `uncached_input_tokens()` in `lib/harness/cost.py`: Codex counts cache reads and writes inside its input total while the other harnesses report them beside it, so adding the buckets as reported double-counts Codex's cache. The popover shows main-session prompt-cache misses (`CacheMissCounter` in `lib/harness/cost.py`, tapped during `parse_session_target`'s single transcript pass so OpenCode DBs stay scoped to the opened session and Pi follows its reopened branch) rather than a cache-hit percentage, keeping percentages in the popover solely for spawn cost shares.

### The graph

The Graph mode is built from the history index's spawn links plus the same shared live-primaries read the List uses, so it adds no store and no second notion of state. Its JSON is cached for four seconds per scope and window, so open tabs polling the graph cost one build.

- **Finished leaves fold in Live.** In the Live window a parent's finished leaf spawns fold into one `+N` pill, which shows the agents behind it on hover. A lead that ran dozens of reviewers otherwise buries the few spawns still running. The 24h and 7d windows show a capped number per session instead.
- **No message edges.** A direct `meridian message` goes over the session's socket and isn't written to disk, so edges drawn from the stored inbox would show a fraction of the messages and imply the rest never happened.
- **Stable order, person-pinned layout.** Clusters are placed by activity (needs-you first, then working, warm, cold) and then by last activity, so what needs the person sits first. A node the person drags stays where they put it until **Reset**.
- **HTML over the SVG for anything with text or controls.** The tooltip, the `+N` menu and the preview card are plain HTML laid over the SVG canvas and positioned by setting `style` properties from script. The CSP (`default-src 'self'`) blocks inline `style` attributes but not CSSOM writes, so the overlays move without loosening the CSP.

The Graph is desktop-only: on a phone (760 px wide or less) the page opens on live triage, with work items behind a switch, and a `#mode=graph` link falls back to List.

### Why the server is locked down

The page shows transcripts, reports and work files: text written by models and tools, which can hold anything. The server's rules keep that text from acting in the browser and keep other web pages from reading it.

- **`127.0.0.1`, `GET` and `HEAD` only, no CORS, no auth.** Reaching it from another machine or a phone goes through a port forward the person already has (`ssh -L`, or herdr's tunnel for printed localhost URLs), so Meridian adds no remote access and every URL on the page is relative. The cost: any local user on the machine can read every transcript the server can.
- **A trusted-host check for `localhost` and `127.0.0.1`, any port.** It stops DNS rebinding, where a foreign site points its own hostname at `127.0.0.1` and reads the page through the browser. A forward still works because `ssh -L` delivers `Host: localhost:<local port>`, and herdr's tunnel is that same `ssh -L`. Opened by a LAN address or Tailscale name, the server answers 400.
- **Markdown is rendered in Python, raw HTML off, images as plain links.** The renderer is the security boundary, so it sits in Python instead of in JavaScript that has no tests. Fields that carry untrusted Markdown are typed `MarkdownText`, the server renders every such field in one function, and the page sets `innerHTML` only from those fields. Together with a CSP that allows no inline script and no remote fetch, a transcript can neither run script nor load a remote URL.
- **Work catch-up pages run in an opaque origin.** When a work directory has `catch-up/index.html`, the work item opens on a full-frame **Catch-up** tab served from `/work-pages/{project}/{work}/…` (resolved inside the work directory with no symlinks or dotfiles). The response carries `Content-Security-Policy: sandbox allow-scripts allow-downloads; …` so agent-authored HTML runs in an opaque `null` origin with no access to `/api/*` or dashboard storage, even when opened directly in a new tab.
- **Nothing on the page changes state.** Commands are copy buttons. The server drops the launching session's project variables and runs from the home directory, so no row is marked as the caller and a printed command carries `-C <project>`, ready to paste into any terminal. A command addressed by a machine-wide chat or spawn ID leaves `-C` out, since the ID already finds its project ([machine-wide IDs](launch/session-references.md#ids-are-machine-wide)). The options go before a trailing `"..."` or `-p "..."` placeholder, so a pasted command ends where the person types.
- **Read objects are built fresh per request.** Meridian's read objects were written for one command per process and aren't safe to share across requests on worker threads. Only the `meridian live` listing and the live primaries built from it are shared, recomputed at most every three seconds, so several open tabs cost one read.
- **A restart notice after an upgrade.** An old server process can't read state a newer build wrote, so each response compares the running version with the installed one and the page asks for a restart on a mismatch. Every response passes the same middleware, errors included, because a failed read after an upgrade is when the notice matters most.

The page polls every 10 seconds; nothing streams, by the owner's choice. Polling stays cheap because every open tab shares one `live` read.

Planned next, by the owner's choice: a filter for sessions waiting on the person ([#1300](https://github.com/haowjy/meridian-cli/issues/1300)) and a card at each spawn in a session's turns ([#1301](https://github.com/haowjy/meridian-cli/issues/1301)).

## No task list under a work item

A task list under a work item, with a folder per agent, is not built and is left for later debate. A task folder would be one more place, outside the work directory agents already share, that every agent has to know about. Each spawn already has its own directory under the project's runtime state, and the spawn tree shows how spawns group under the session that ran them.
