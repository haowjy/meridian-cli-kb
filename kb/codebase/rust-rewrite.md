# The Rust rewrite

**Paused, and whether it will be finished is undecided.** Nothing here is a commitment. The released Meridian is Python, and Python keeps getting features.

**What exists.** meridian-cli's `main` holds a Rust build that installs beside Python as `meridian-next` and that nobody uses for daily work. The code is `crates/meridian-engine` (drives each harness) and `crates/meridian` (daemon, CLI, hub). It starts, messages, waits for, forks and attaches to spawns and chats in Claude, Codex, Pi, OpenCode and `agy`, delivers their reports, applies sandboxes, and connects machines through a [hub](../hub.md). Work items, contexts, the session log and search, config and doctor commands, hooks, moving Python's state over and the switch itself aren't built. One Rust piece is released and in use: the `meridian-sync` daemon ([context sync](../context-sync.md#rust-inside-meridian-cli)).

- [The engine, sandboxes and forks](rust-engine.md)
- [Delivery, chats, `attach --tui`, handoffs, and going back to the bare CLI](rust-delivery.md)

## Why it was started

- **Meridian doesn't own what it runs.** In Python, spawns, their processes, sessions and state are worked out after the fact from files, PIDs and leases. One long-lived process sees a child finish as it happens. That replaces a process start at each idle (0.65 s and 99 MB each) and state reads every second, and as the only writer of what has been delivered it removes the wait leases and the races around them.
- **Memory.** A Python process costs 90 to 100 MB in imports alone; 17 of them held 5.8 GB in one measurement. The Rust build's process beside a running agent measured about 0.5 to 0.6 MB, against 88 to 109 MB for Python's runner in the same test. Heap growth from an algorithm is a separate problem that a direct port would keep.
- **Upgrades crash running processes.** `uv tool install --force` can overwrite modules inside a live process's virtualenv, and a later lazy import then mixes versions ([#628](https://github.com/haowjy/meridian-cli/issues/628)). With Python, avoid upgrading while long-lived Meridian processes run.

## What the build assumes about scope

- **Still a wrapper.** A harness launched through Meridian behaves like the same harness launched by hand, plus coordination. Meridian may own what it created, never the conversation: a session stays a native session the bare harness can resume (root `AGENTS.md`, Design Constraints).
- **Roughly the same features.** Behavior may differ where a long-lived process does better, and features nobody uses can go.
- **What Python gets meanwhile.** Everything except huge behavior changes, which wait for the rewrite.
- **Permissions and sandboxes are designed here.** Python fixes only holes that go wrong in normal use. Every Python hole leaks the same way: a sandboxed session's caller identity comes from environment variables and config it can write or forge. A long-lived process can issue identity itself ([sandboxes](../permissions/sandbox-projection.md)).
- **State moves over once.** A migration converts it; Rust doesn't read Python's formats at run time. Not built.
- **Not ported:** Cursor and OpenCode V1. Their Python code stays until Python ends.
- **Test cuts need a second read.** A test marked "don't port" isn't safe to delete on that mark alone: reviewing the first deletions restored 20 Meridian tests and 12 Mars tests (identity binding, process signals, lock inheritance, interrupted-sync ownership, startup failure). Tests of `mars.lock` or on-disk layouts are format tests and stay.

## What Python leaves to it

These gaps in the Python build were put off because the rewrite would cover them. If it isn't finished, they come back:

- upgrades under running processes ([#628](https://github.com/haowjy/meridian-cli/issues/628)) and process-cleanup untangling ([#940](https://github.com/haowjy/meridian-cli/issues/940));
- the permission model behind sandbox holes ([sandboxes](../permissions/sandbox-projection.md#how-much-a-hole-matters-now));
- model fallback across providers. Mars resolves an alias to the newest matching model without checking that it's available, and the launch fallback chain only switches harnesses for that same model. A GLM alias resolves to z-ai on OpenRouter while the runnable copy is on opencode-go, and today that needs a locally pinned alias ([model resolution](../mars/model-resolution.md));
- holding a message for a large cold chat until its next prompt ([#1268](https://github.com/haowjy/meridian-cli/issues/1268)). Python refuses it; `meridian-next` holds it for chats ([delivery](rust-delivery.md)).

A static binary alone doesn't solve upgrades. Replacing it by rename protects running processes from a partial write; not re-executing through a mutable path stops a process switching versions mid-run; embedded assets prevent mixed versions; and versioned shared state lets old and new processes coexist ([compatibility](../state/compatibility.md)). Machine-wide chat and spawn IDs already exist in Python as the claim directory, an on-disk format the rewrite would port ([session references](../launch/session-references.md#ids-are-machine-wide)).

## Meridian as an MCP server

The one-tool shape shipped in the Python build as the sandbox escape: a single tool, `meridian`, whose input is the argument list after `meridian`, whose description says to start with `["-h"]`, and which runs the command without a shell. The CLI stays the only definition, so there is no second surface to keep in step, and one tool definition costs little context. How it works today and why: [sandboxes](../permissions/sandbox-projection.md#what-leaves-a-sandbox). Making the MCP server the per-session process is an idea nobody has decided on.

**What it would fix beyond the escape.**
- Identity. Today the caller is known from `MERIDIAN_*` environment variables, which break wherever a shell doesn't inherit them: a harness Meridian didn't launch, or a sandboxed shell. `agy` tags each MCP call's `_meta` with `antigravity.google/conversation_id`, `root_conversation_id` and, for its own subagents, `parent_conversation_id`. A server could read the caller from each call's `_meta` and pass it to the command as the session's variables. Whether Claude, Codex and OpenCode put a session ID in MCP `_meta` is unchecked.
- A per-session process. Meridian already runs one per session on some harnesses to watch it and deliver messages, such as the MCP server inside each `agy` process. In Python it costs about 90 MB; in Rust it would be small, so one MCP server per harness process, also serving the control socket, is affordable.

**What it doesn't fix.**
- MCP can't push text to the model, so each harness still needs a delivery route: hooks, Claude's cross-session inbox, app-server connections, `agy`'s watcher.
- One tool means one approval covers every command, spawns included.
- A tool call blocks the turn and dies at the client's deadline, so long waits stay checkpointed.
- The CLI remains the contract for people, scripts and `meridian-comms`.

**What to carry into the design.**
- One registry of operations, with typed inputs and outputs, from which the CLI and JSON surfaces (and the tool's allow-list, as the command table does today) are generated.
- The caller as an explicit input to every operation, resolved by each harness adapter from what that harness provides: MCP call data, environment variables or a hook payload. Not read from the environment deep in the code.
- One light process per session serving MCP and the control socket.
