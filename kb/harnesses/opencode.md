# OpenCode

Meridian delivers the prompt, permissions and workspace grants to OpenCode through one reserved config agent projected at bind. Contract: the source checkout's `src/meridian/lib/harness/.context/CONTEXT.md`; config behavior: [OpenCode config semantics](../research/opencode-config-semantics.md).

## One config agent

A single config agent works across OpenCode 1 and 2. The alternatives don't: a v2 plugin hook is v2-only and depends on plugin loading, and session instruction entries are experimental and part of the v2 API. The agent's file is passed by reference, avoiding environment-string size limits, and its reserved name prefix avoids collisions, because OpenCode merges same-named agents across config documents. The agent replaces OpenCode's built-in base prompt; OpenCode's other instruction sources still apply.

Meridian selects the agent on every open and resume; why is in the harness `.context/CONTEXT.md`. A Meridian-created OpenCode 2 session can name an agent that doesn't exist outside Meridian: `opencode run --session` then fails, and the TUI switches to `build`.

The model has its own channel, because OpenCode 2 ignores an agent's model
 ([continue and fork](../launch/continue-and-fork.md#model-on-continue)). Permission rules stay on the agent.

## Managed primaries

A launch whose server or TUI can't start stops with the server's error. Opening plain OpenCode instead ran the session as OpenCode's own Build agent, without the agent's instructions or permission rules, and could send the first prompt twice.

The managed primary's model selection can't see an unsent choice made in the TUI, and its read-then-write over HTTP isn't atomic against a concurrent TUI submission. On OpenCode 1, a `meridian message` follows the last committed agent, not a TUI agent switch that hasn't produced a turn yet. The observer also carries messages ([messaging](../spawns/messaging.md#one-socket-for-every-primary)).

OpenCode lowers `ask` to native `deny` in spawns ([tool permissions](../permissions/tool-permissions.md#headless-ask)).

## Server protocol and storage (OpenCode 2.6.7)

Probed on `opencode serve --stdio --port 0` with `OPENCODE_PASSWORD`: the server reads HTTP Basic auth (`opencode:<password>`) from `OPENCODE_PASSWORD` and drops that variable from tool shells, prints its URL on stdout, and exits when stdin closes — killing its tool daemon and children without emitting a `session.execution.*` end event.

- **No session locking.** Two servers opening the same session corrupt its transcript and tool state; a bare CLI without `--standalone` uses the shared background service against the same database, so Meridian must keep one server per session, including any bare CLI on the same database.
- **No replay on the event stream.** Reconnecting `GET /api/event` sends only `server.connected`, and text deltas carry no offset. State recovery reads the session's HTTP endpoints and orders SSE events (`durable.seq`) against the `log.synced` sequence number returned by `GET /api/experimental/session/{id}/log?after=…`.
- **Stale background jobs outlive a dead server.** Jobs running when a server stops stay listed as `running` in every later server and cannot be cleared by cancelling them; ignore jobs whose `time.started` predates the current server.
- **Inbox and permissions traps.** `DELETE /api/session/{id}/inbox/{msgID}` returns 204 for unknown and already-delivered IDs alike (only `session.inbox.cancelled` or checking the inbox and transcript proves withdrawal), and a cancelled message ID runs again if reposted. On a permission request, replying `reject` with no `message` field interrupts the whole execution; replying `always` saves a project-wide allow rule.

The Rust engine adapter uses session instruction entries ([OpenCode config semantics](../research/opencode-config-semantics.md#permissions-and-session-instructions)) instead of a config agent so the bare CLI keeps the prompt on resume, and documents its full wire contract in the source checkout's `crates/meridian-engine/.context/clis.md` ("OpenCode").
