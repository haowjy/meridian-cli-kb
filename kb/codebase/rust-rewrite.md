# The Rust rewrite

meridian-cli is to be rewritten in Rust; the project invariants in the root `AGENTS.md` hold through it. It has no settled design yet. Its first piece has shipped: the `meridian-sync` daemon ([context sync](../context-sync.md#rust-inside-meridian-cli)), which then folds into the one `meridian` binary. Two problems motivate the rewrite:

- **Memory.** The Python import floor is about 90 MB per process, so concurrent Meridian processes multiply the baseline. Algorithmic heap growth is a separate problem that a direct port of the same algorithm would keep.
- **Upgrades crash running processes.** `uv tool install --force` can overwrite modules inside a live process's virtualenv, and a later lazy import then mixes versions ([#628](https://github.com/haowjy/meridian-cli/issues/628)). Until the rewrite, avoid upgrading while long-lived Meridian processes run.

A static binary alone doesn't solve upgrades. Points the design will need to weigh: replacing the binary by rename protects running processes from partial replacement; not re-executing through a mutable path stops a process switching versions mid-run; embedded or versioned assets prevent mixed versions; and versioned shared state lets old and new processes coexist ([compatibility](../state/compatibility.md)). Process-cleanup untangling is deferred to it too ([#940](https://github.com/haowjy/meridian-cli/issues/940)). Machine-wide chat and spawn IDs were built ahead of it as the claim directory, an on-disk format the rewrite ports; its state migration has no IDs to renumber ([session references](../launch/session-references.md#ids-are-machine-wide)). The planned `meridian dashboard` is built in Python knowing the rewrite replaces it, so it keeps one JSON contract shared with the CLI's `--json` ([session views](../session-views.md#the-dashboard-chosen-not-built)). Model fallback chains are deferred to it too. Mars resolves an auto-resolve alias to the newest matching catalog model by release date without checking availability, and the launch fallback chain only switches harnesses for that same model. When the chosen provider is unavailable there is no path to another provider serving the same model — a GLM alias resolves to z-ai on OpenRouter while the runnable copy is on opencode-go, and today that needs a locally pinned alias. Fallback that picks an available provider across models is rewrite work ([model resolution](../mars/model-resolution.md)).

## Meridian as an MCP server

The one-tool shape shipped in the Python build as the sandbox escape: a single tool, `meridian`, whose input is the argument list after `meridian`, whose description says to start with `["-h"]`, and which runs the command without a shell. The CLI stays the only definition, so there is no second surface to keep in step, and one tool definition costs little context. How it works today and why: [sandboxes](../permissions/sandbox-projection.md#what-leaves-a-sandbox). The rewrite may go further and make the MCP server the per-session process; that is an idea for the design, not a decision.

**What it would fix beyond the escape.**
- Identity. Today the caller is known from `MERIDIAN_*` environment variables, which break wherever a shell doesn't inherit them: a harness Meridian didn't launch, or a sandboxed shell. `agy` tags each MCP call's `_meta` with `antigravity.google/conversation_id`, `root_conversation_id` and, for its own subagents, `parent_conversation_id`. A server could read the caller from each call's `_meta` and pass it to the command as the session's variables. Whether Claude, Codex and OpenCode put a session ID in MCP `_meta` is unchecked.
- A per-session process. Meridian already runs one per session on some harnesses to watch it and deliver messages, such as the MCP server inside each `agy` process. In Python it costs about 90 MB; in Rust it would be small, so one MCP server per harness process, also serving the control socket, is affordable.

**What it doesn't fix.**
- MCP can't push text to the model, so each harness still needs a delivery route: hooks, Claude's session inbox, app-server connections, `agy`'s watcher.
- One tool means one approval covers every command, spawns included.
- A tool call blocks the turn and dies at the client's deadline, so long waits stay checkpointed.
- The CLI remains the contract for people, scripts and `meridian-comms`.

**What to carry into the design.**
- One registry of operations, with typed inputs and outputs, from which the CLI and JSON surfaces (and the tool's allow-list, as the command table does today) are generated.
- The caller as an explicit input to every operation, resolved by each harness adapter from what that harness provides: MCP call data, environment variables or a hook payload. Not read from the environment deep in the code.
- One light process per session serving MCP and the control socket.
