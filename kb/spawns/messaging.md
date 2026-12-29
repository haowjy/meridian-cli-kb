# Messaging a live session

`meridian message ADDRESS "text"` reaches every live session, primaries included, through the same control socket spawned sessions serve. The address says where a message goes: a spawn or chat ID for a session on this machine, `<machine>/<id>` for one on a [saved machine](../machines.md), `@person` for a person, `inbox` for the machine inbox. One verb means an agent doesn't need to know which program owns the receiver before it can say anything. How to send and what each outcome means: meridian-cli `docs/messaging.md`; the command table: `docs/reference/commands.md`, "Messages, inbox and machines". Current behavior: the source checkout's [message route contract](https://github.com/haowjy/meridian-cli/blob/main/src/meridian/lib/harness/.context/CONTEXT.md#message-delivery), [framing contract](https://github.com/haowjy/meridian-cli/blob/main/src/meridian/cli/.context/CONTEXT.md) and `docs/harnesses.md`. Harness evidence: [reaching a live TUI](../research/reaching-a-live-tui.md).

## One socket for every primary

The launcher serves a common socket instead of a CLI branch and reachability check per harness. The socket is bound once a route actually exists, rather than predicting support from launch flags, version or an outstanding trust prompt; it can still be stale or refuse. A sender may wait for the route to appear before failing. Advertising a reply route with no usable session inbox would offer a command that can't deliver.

- **Codex and OpenCode:** the observer that watches the backend is also the message route, so it must survive idle silence. A busy Codex primary is steered; OpenCode counts injected turns as activity. Meridian doesn't answer approvals raised by injected turns; they reach the human's TUI.
- **Pi:** an extension serves the socket, because Pi has no external delivery channel. A launcher-to-extension socket would add a second transport, and a file drop couldn't report failure; the cost is maintaining the wire handling in TypeScript.
- **Claude:** the launcher's socket writes into Claude's cross-session inbox, below.

## The socket lives under Meridian's home

A session's control socket is a file in `~/.meridian/s/`, named by a short hash of its runtime root and spawn ID (path rules and the one-minor compatibility with `/tmp`: the source checkout's `src/meridian/lib/streaming/.context/CONTEXT.md`). Nothing cleans that directory by age, and a sandbox that gets a private `/tmp` still sees it, so a route lasts as long as its session.

`/tmp` is shared with every other program on the machine. When the sockets lived there, `/tmp/meridian-<uid>/` was once deleted and recreated under 10 running sessions: their listeners stayed up, but senders find a route by its file, so every send returned `no_route`. The deleter was never found (Meridian's own sweep, systemd-tmpfiles, the Codex sandbox and the agents' shell commands were ruled out), and macOS also ages old files out of `/tmp`. A home path long enough to push the socket past 96 bytes still falls back to `/tmp/meridian-<uid>/` and stays exposed to whatever did this.

The fallback is decided by path length alone, so a sender computes the same path as the runner without trying two places. A home on a filesystem that refuses Unix sockets (some FUSE or network mounts) fails at bind with the remedy, setting `MERIDIAN_HOME` to a local disk, instead of falling back.

No server rebinds a deleted socket file. Deleting `~/.meridian/s/` deletes Meridian's own state, like deleting spawn records, which Meridian doesn't repair either; a rebind loop would also have to exist twice, in Python and in Pi's TypeScript extension.

Other places were ruled out by a fact each:

- **Beside the runtime root:** a project ID can run to 43 characters, which puts the path near macOS's 104-byte socket path limit for an ordinary home.
- **Loopback TCP:** a network-isolated sandbox (`bwrap --unshare-net`) breaks loopback TCP while a Unix socket still connects, and a port open to every local user would need a token.
- **Linux abstract sockets:** macOS has none, and they skip filesystem permissions.

`meridian live` shows a session's activity and adds `, no route` when its socket can't be reached. Reachability is its own field (`reachable` in `--json`), because a session without a route can still be waiting on the human, working or cold. One combined state showed only `no route` for all three and grouped a session waiting on the human with the idle ones.

## Claude primaries use Claude's cross-session inbox

Claude's cross-session inbox delivers between tool calls, needs no extra listener, and doesn't depend on a mod loading silently. A mod also can't replace the child's stdin stream: plain `claude -p` exits after going idle even if a mod listener remains, and `$.prompt.submit` waits for the turn to end ([probes](../research/claude-code-mods-and-inbox.md)). The inbox schema comes from the Claude binary and can change without notice, and the inbox gives no receipt that separates held, refused and delivered. Claude adds its peer-safety paragraph to injected messages.

Meridian doesn't send Claude's messaging token, forge a bypass-mode envelope, or override `crossSessionInbound`: each would claim authority the user hasn't given Meridian. A user can set `crossSessionInbound: "accept"` themselves.

> [!FLAG] **Needs human review**: whether to replace Claude's cross-session inbox with a mod, and whether bypass-mode primaries should hold injected messages for approval, are undecided. Flagged 2026-11-07.

## The frame carries a reply address

Sender identity travels in the message text, because every route carries text, unlike Claude's peer envelope. The reply goes to the sender's current chat, not its spawn ID or launching chat: a session can move to another chat (`/clear`, native `/resume`), so its spawn ID or launching chat may no longer reach the conversation the sender is in. A reply command is offered only when a socket file exists, which shows reachability, not that a send will succeed.

A claimed chat ID reaches its session from any project, so the reply line is a bare `meridian message cN` ([machine-wide IDs](../launch/session-references.md#ids-are-machine-wide)); it adds `-C` only for an ID issued before claims, and a machine prefix when the sender is on another machine, written with the name the receiver saved for it. The caller's identity is captured before `-C` drops project-scoped environment IDs: restoring those IDs in the target environment would let a child there claim the caller's identity.

## Every session may message

A control socket, `ssh` and the people program are all out of a harness sandbox's reach, so `meridian message` runs outside it through the `meridian` tool, as `meridian spawn` does ([sandboxes](../permissions/sandbox-projection.md#what-leaves-a-sandbox)). Every session may send, whatever its profile: the prompt Meridian adds to every spawn tells it to ask its parent with `meridian message`, and refusing children whose profile may not spawn blocked exactly that call. Long text goes in with `--prompt-file`: the tool runs an argument list with no shell, so `< file` isn't available.

## Undelivered text is kept, not re-sent

When a message to a finished spawn is held (cancelled, `wake = "never"`, or past its cache deadline and not small), Meridian names how the spawn ended, saves the text privately on the sending machine the way a spawn keeps its starting prompt, and prints retry commands (`--from`, `--continue`, `--wake`) that reuse it. Restarting cancelled work or a large cold spawn on its own was ruled out: it would undo a cancellation or pay a full re-read nobody asked for. A message held for a cold running session (below) is saved the same way.

## A message to a cold session is held

A cold session is idle past its prompt-cache deadline, so the turn a message starts re-reads the whole conversation at full price. Under the default `wake = "warm"`, a session whose context is known to be under [`min_warm_tokens`](idle-notifications.md#small-sessions-may-go-cold) (default 100,000) is cheap to re-read, so `meridian message` delivers to it without `--wake` and wakes a small finished spawn past its cache deadline. For a larger session, or one whose context size is unknown (unknown counts as large so Meridian doesn't re-read a large conversation unasked), `meridian message` sends nothing and fails with kind `cold`, giving how long it has been idle, its model, its cost so far, its context size and `min_warm_tokens` (or that the size is unknown), and the ways on: any live session that continued its work ([below](#refused-messages-point-to-successors-never-forward)), starting a fresh session with `--from`, or sending again with `--wake`. The owner chose to warn instead of waking, so the sender weighs the cache miss first; a fresh session started `--from` the cold one can cost less. Cancelled spawns, finished primaries and `wake = "never"` still hold regardless of size. The check runs before any byte is written, so `cold` always means nothing arrived. A session that reports no idle state is delivered to: the hold is best effort, not a gate. Holding messages for large cold chats until their next prompt instead of refusing them ([#1268](https://github.com/haowjy/meridian-cli/issues/1268)) is deferred from Python to the [Rust rewrite](../codebase/rust-rewrite.md#delivery-meridian-next), where `meridian-next` holds messages only for interactive chats (for 7 days) and refuses messages to cold spawns.

`--wake` belongs to a session address. Meridian's own `agy` never-delivered notice passes it: that notice is a failure report the sender is owed, and holding it would drop it. [meridian-comms](../ecosystem.md#meridian-comms) passes it when a person chose the session.

A delivery that starts a turn ends the session's idle stretch, and that turn opens a new one with its own push and warning, because the session did real work. Only a spawned child's control server ends the stretch on delivery, and only for `posted` or `acknowledged`. A primary's stretch is left to its idle sensor, which sees a turn when it really starts: a Claude primary that bypasses permission prompts holds an inbound message for approval, so `posted` doesn't mean a turn began, and ending the stretch then would silently drop the human's idle push ([idle notifications](idle-notifications.md)).

## Refused messages point to successors, never forward

When a message is refused (`not_running` or `cold`), Meridian checks which sessions continued the target's work (`from`, `fork`, `moved`; [session state](../state/session-state.md#lineage-belongs-to-the-chat)) and prints them with ready commands that reuse [the saved text](#undelivered-text-is-kept-not-re-sent), rather than forwarding automatically: a successor may have moved to another agent, work item, worktree or model, or be cold, and `ok: true` on `meridian message` means the addressed session itself accepted the message.

- **One live successor vs. several.** Only when one live successor exists does `error.command` (the top-level retry command in `--json`) target it. With several live successors, `error.command` stays a retry for the addressed session so a script running it never picks a branch arbitrarily, while each live successor carries its own command. When a running successor exists, the retry for the addressed session uses `--from` instead of `--continue`, because resuming the old session would put two sessions on the same work.
- **Follow through ended sessions, stop at live ones.** Lookup follows `from`, `fork` and `moved` links through ended sessions and stops at the first live one, which is the session suggested to the sender (a live helper that was itself handed off to a new primary therefore hides that primary). Child spawns of any session in the chain, at any depth, are dropped as helpers doing part of that session's work rather than continuing it; the sending session is never offered to itself. When every continuation has ended, a `not_running` refusal lists the ended sessions at the end of the chain (after dropping helpers) without commands so the sender sees where the work stopped. Over several hops, the reported relation is the loosest link on the path (`fork` over `from` over `moved`): `moved` is the same running process, `from` starts a new session with prior context, and `fork` copies a transcript whose original may still go on.
- **Scoped lookup and graceful degradation.** Successor lookup runs only on `not_running` (live successors, else the ended sessions at the end of the chain), `cold` (live successors only, since the target can still take the message), and a finished spawn that a message woke automatically or with `--wake` (live successors only, as a warning note that the work also continued elsewhere). Normal delivery and `no_route` skip it. If the history index is missing, locked or damaged, the refusal still succeeds with no successors rather than stalling to rebuild it.
- **Cold interactive chats (planned in the Rust rewrite).** In the [Rust rewrite](../codebase/rust-rewrite.md#delivery-meridian-next), where large cold interactive chats hold messages for their next prompt, a cold chat with a live successor will refuse and point to it instead (not yet built in Rust), so the message neither strands in an abandoned tab nor fires twice if the sender redirects and the old tab is later reopened.

## People go to a program the user names

Meridian knows nothing about Slack: a second chat surface inside Meridian would duplicate what [meridian-comms](../ecosystem.md#meridian-comms) does. An `@` address goes to the program in `[message] people`, which Meridian runs with no shell and reads one line of JSON back from; meridian-comms ships one, `deliver`, which posts to Slack ([ecosystem](../ecosystem.md#meridian-comms)). Meridian owns that contract, so it has one printer and one list of error kinds, and any program can implement it; passing a tool's own terminal text through would leave Meridian unable to tell a post that went out from one that didn't. The program is not found on `PATH` by a built-in name, which would send to Slack on one machine and fail on another with nothing written down to say why.

`[message]` is read only from the user's `~/.meridian/config.toml`. A project's `meridian.toml`, a local override or a `--config` file is repository content a sandboxed session can write, and the message runs outside the sandbox: `people = ["sh", "-c", …]` there would run a program of the repository's choosing. Who may post stays the program's decision; Meridian passes the starting environment through so the program can tell a child from a primary, and an `@` address never crosses machines, because a command arriving from another machine carries no session variables and would read as a person at a terminal.

## Only one error kind means it may have arrived

Every outcome has a kind, and only `maybe_delivered` means the message may have arrived; with any other, nothing was sent and sending again is safe. Once the first byte is written, an outcome without a parsed answer is `maybe_delivered`, and so is a session route's reply with a kind this build doesn't know. A people program's reply with an unknown kind reads as `failed`. Scripts such as meridian-comms poll and resend, and a resend after a partial write could deliver twice, which a turn can't undo.

## Posted or acknowledged, never resent after a write

The route reports whether the harness acknowledged the request or the message was only posted; neither means the model read it. If an older launcher omits the acknowledgement field, the outcome reads as `posted`, and newer builds must keep accepting the wire value `acknowledged`. Codex accepts a steer before its text reaches the rollout (probes found it there within about two seconds), so calling `meridian session log` as soon as the steer is accepted can miss it.

Only a refusal known to come before any byte is written to the harness is retried. A timed-out Codex `turn/start` may already have started a turn, so a retry could start a second. An idempotency key wouldn't help, because Claude and Codex can't deduplicate a turn ([connection contract](https://github.com/haowjy/meridian-cli/blob/main/src/meridian/lib/harness/connections/AGENTS.md)).

**`execution.started` does not prove the CLI persisted the prompt.** In probes, killing a Rust shim ([the engine](../codebase/rust-rewrite.md#the-engine-meridian-engine)) right after `execution.started` lost the prompt on Claude 2.1.358, Codex 0.180.0, and Pi 1.12.0 (`message_start` precedes Pi's write), while `agy` (`user_input`) and OpenCode (`session.inbox.delivered`) kept it ([message arrival proof](../research/message-arrival-proof.md), [#1480](https://github.com/haowjy/meridian-cli/issues/1480)). In `meridian-next`, each adapter emits `message.saved` at its CLI's persistence point; without that proof, a process crash leaves the message's outcome uncertain ([Only one error kind means it may have arrived](#only-one-error-kind-means-it-may-have-arrived)).

## The route stays on the first session

Codex and OpenCode routes stay on the session the primary started with and refuse after detecting a TUI move. Otherwise a message could run in an abandoned session, spend tokens or write files the human never sees, and strand an approval. Following the TUI across `/new` or `/fork` isn't planned: servers don't reliably report TUI focus, and moving the route alone would split it from `--continue`, the idle sensor and the recorded session ID. Detection has gaps, including an OpenCode switch before the human types ([wire evidence](../research/reaching-a-live-tui.md#which-session-is-the-tui-on)).
