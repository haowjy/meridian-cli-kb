# Standing orders

`meridian standing` prints the standing orders that apply to the calling agent on this project, then its work item. The spawn guidance tells every session to run it at start and after a compaction or `work switch`, in place of separate `work show` and `context` lookups. How to write orders and what the command prints: meridian-cli `docs/work.md`, "Standing orders". Where the pointer sits in the prompt: meridian-cli `src/meridian/lib/launch/.context/CONTEXT.md`.

## The slice no other layer holds

Each existing layer has the wrong audience for a rule about one agent on one project. `AGENTS.md` loads for every agent; a Mars agent body applies in every project; the KB records why the product is the way it is, not how an agent should work here; `~/.context/MACHINE/` covers one machine across all projects. A standing order is what would belong in `AGENTS.md` or an agent body if the audience were right, held to the same bar: a mistake made twice, or a fact no file shows. Explanations still go to `.context/` or the KB.

Orders are kept apart from work items on disk. Work artifacts change every session and standing files almost never, so mixing them makes a heap where the rare rule is lost.

## Files a command reads, never prompt text

The order text and the work goal never enter a system prompt; the prompt carries one line naming the command. Pasting the output in would be `AGENTS.md` again with a narrower audience, and it would go stale: the work item changes with every `work switch`, an order edited mid-session wouldn't reach a running agent, and per-run text in the system prompt breaks the shared prompt-cache prefix of sibling spawns ([launch system](launch-system.md#the-system-prompt-depends-only-on-what-defines-the-conversation)). The cost is one tool call per session, and an agent that skips the call never sees its orders.

There is no command that writes an order. Files are edited by hand, so adding one takes deliberate effort; a write command would make adding cheap, and the store would fill up like a memory dump.

Because every session runs it at start, its speed matters: `standing` builds the work block without the session tables `work show` prints, which on a large project scan a `sessions.jsonl` of over 100 MB.

## Two roots, one layout

Both roots hold `project.md` (every agent) and `agents/<agent>.md` (one profile). The shared root is the context named `standing` (`[context.standing]` in `meridian.toml`), so it syncs to every machine as any git context does and can sit in the same repo as the work items. The local root is `~/.meridian/context/<project id>/standing/`, for facts about one machine such as paths and installed tools, which shouldn't need a shared repo.

A named context was chosen because contexts already resolve by name, are cloned and synced by the daemon, follow `meridian.local.toml` overrides, and mean "git-backed, outside the repo, never auto-loaded". The name `standing` is the only new thing. A side effect accepted with it: the launch projects the shared root into the harness workspace like every context, so an agent asked to edit an order can write it. The local root is not projected; a sandboxed agent reads it only through the command.

Rejected, with the fact that ruled each out:

- **A repo `.context/standing/`.** Meridian would own a path inside every user's repo, orders would differ per branch and worktree until merged, and "which checkout" would become a question. Meridian reads nothing from a repo's `.context/`.
- **A directory under the work or KB root.** Work churns and the KB has another job, and it would tie orders to another context's remote.
- **`~/.meridian/projects/<id>/standing/`.** That tree is runtime state (rows, locks, counters), and `doctor --prune --global` deletes orphaned project directories. `~/.meridian/context/<id>/` is already where local-source `work` and `kb` live: hand-written context for this project on this machine.

Standing files are not a secret store: every agent on the project can read both roots.

## Who "me" is

The agent is the `agent` field of the caller's own spawn row. Primaries have rows in every harness, and the field survives `--continue` and `--fork`. The chat's session record can't answer it, because a chat can hold several runs, and `MERIDIAN_AGENT` is the default-selection setting, not the running profile. With no caller (a person at a terminal, a `-C` call) or an empty field, only the `project.md` files apply. A caller row that is torn or from a newer build reads as no row, so `standing` and `work show` still succeed ([spawn launches](../state/spawn-launches.md#rows-this-build-cant-read-are-quarantined-not-guessed)).

The pointer to `meridian spawn subagents` prints only when the launch recorded that the session may spawn. A launch by a build that recorded nothing gets no line rather than a second derivation of spawn access from the profile ([effective mode](launch-system.md#effective-mode-decides-lifetime-and-spawning)).
