# Sandboxes and Meridian access

What a sandboxed session can reach of Meridian: the paths projected into its sandbox, the commands that leave it, and the checks on what it launches. Profile permissions are separate ([tool permissions](tool-permissions.md)). Mechanism per harness: meridian-cli `src/meridian/lib/harness/projections/.context/CONTEXT.md` ("User settings", "Claude", "Codex") and `docs/agent-profiles.md`; how the code keeps the "only what was authorized" constraint and where it falls short: `.context/design-constraints.md`.

## Purpose-scoped paths

A sandboxed child gets the current project's runtime and configured roots, plus the narrow access Meridian itself needs, never the whole `~/.meridian` home. Projecting all of it would give the child sibling projects' state and lock namespaces.

- **The exact project lock, not the lock directory.** Meridian materializes the project's lifetime lock before starting a sandboxed child, and nested processes open it read-only. Granting the shared directory would let the child create lock names for other projects.
- **Missing context roots are left out.** Codex's bind mount of a missing path can fail the whole execution namespace, including the commands that could diagnose it.
- **Cross-project maintenance is explicit** and gated at the library boundary, since optional global configuration and shared coordination may be unreachable from a child. An unreadable implicit user config is treated as absent with a warning; an explicitly requested one fails visibly.
- **No `~/.meridian` path grant for commands.** They leave the sandbox as processes instead (below). On Claude a path grant would also widen every sandboxed session's writable paths. `agy` is the exception: its watcher must run inside the sandbox, so `agy`'s settings grant read access to one subtree that holds no message text ([`agy`](../harnesses/agy.md#waking-an-idle-session)).

## What leaves a sandbox

Some Meridian commands can't work inside a harness sandbox. A detached `meridian spawn` worker must outlive the shell that started it, and the sandbox kills it at shell exit. `meridian message` needs control sockets, `ssh` and the people program. The inbox lives under `~/.meridian/machine/`, outside every project. Work lifecycle commands and `meridian notify` write the work store and send notifications, and a sandboxed lead needs both to run its own work. So those commands run outside the session's sandbox, unsandboxed and with network.

**One list decides which.** `OUTSIDE_SANDBOX_COMMANDS` (`lib/core/permission_policy.py`) holds `meridian spawn`, `message`, `inbox`, ten named `meridian work` subcommands and `meridian notify`. Codex's rules files, Claude's per-launch exclusions and user settings, `agy`'s MCP tool and the refusal texts that say what leaves are all derived from it. A list kept per harness would let a command leave on one harness and stay stuck on another.

**What stays inside, and why:**

- No `meridian *` grant, and none for the whole `work` group: a subcommand added later would inherit the escape without anyone deciding it.
- Root harness launches and `--continue` of a primary: a sandboxed session that starts an unsandboxed primary has escaped.
- `mars sync` and `mars check`: they rewrite project files, which the session's own sandbox decides about.
- `machine run`, `streaming serve`, `config set` and every other command.

**How each harness matches,** and why global options go after the command words (`meridian message cN -C <path>`, never `meridian -C <path> message`):

- **Codex** matches whole argv tokens from the start of the command, so `meridian work startx` doesn't match `meridian work start`.
- **Claude** excludes a command only when the whole Bash call is that one simple command: `cd … &&`, a pipe, `$()` or a `VAR=1` prefix keeps the whole call inside. Each exclusion ends in ` *` with a space, for the same token boundary. A spawn that stayed inside compares its sandbox identity with its launcher's (the PID namespace on Linux, Seatbelt on macOS) and refuses before creating state.
- **`agy`**: the MCP server runs outside `agy`'s sandbox, so its tool is the escape. It resolves the arguments with the CLI's own dispatch grammar and runs only the escaping commands, catalog commands marked `effect="none"` and help; everything else is refused before a subprocess starts. Prefix classification was ruled out: an unknown subcommand would inherit a read-only parent's permission. Some of those reads take a path (`qi graph --path`, `session log`, `--global`), and the tool still runs them: Codex's `read-only` sandbox and Claude's already let a session read the whole disk, so `agy` gains no reach the others lack.
- **OpenCode and Pi** have no sandbox to leave.

### The grants live in the user's harness settings

Every launch adds Meridian's grants to the harness's user-wide settings when they are missing: Codex's `~/.codex/rules/meridian*.rules`, Claude's `settings.json` allows and `sandbox.excludedCommands`, OpenCode's user permissions, and `agy`'s `settings.json` rule for its watcher. They are never project-specific, and nothing removes them. A session the person starts by hand runs Meridian's plugin, hooks and commands too, and a grant made per launch never reaches it; Codex has no per-launch rules layer at all. The cost is that each grant reaches every session of that harness, Meridian's own included. Since nothing cleans up, README's "Uninstalling" prompt lists every file Meridian writes outside a project, and a change that adds one adds it there.

- **A launch still carries its own grants.** Claude's `--settings` keeps the exclusions and allows the launch needs, so a broken or unwritable user file never costs a Meridian launch its `spawn done`.
- **The person's file keeps its bytes.** The edit splices the missing entries into the text, keeping comments, order, line endings and a BOM, and leaves a file it can't parse alone with a warning.
- **A Codex rules file's content never changes once a release has written it,** and a new grant gets a new file. Every launch rewrites a file whose bytes differ from what its own build would write, so if a newer build added a rule to an existing file, an older build still running would remove it at its next launch, the two would swap it back and forth, and a session started in between would lose the grant. Project rules were rejected: they depend on project trust, and Mars regenerates that directory.
- **Claude retries an allowed command outside the person's own sandbox.** In a sandbox Meridian sets up, `allowUnsandboxedCommands` is false and only the excluded commands leave. In a sandbox the person configured, or Claude's own under an unset profile, Claude defaults it to true, so any Meridian command the user settings allow can be retried outside without a prompt. This was accepted rather than narrowed: the allows are reads, help, `work path` and the escaping list, the same kind of set `agy`'s tool lets out.

**What an escaped command runs.** It must not load an executable an agent could have replaced. The launching build's optional `meridian` shim lives under the user home, not in a projected writable root; hooks and extensions call `meridian` by name, so a variable alone would miss them. Re-execution uses Python's `-P` to drop the working directory from the import path. `PYTHONPATH` and project configuration remain separate inputs.

## The boundary is the list; the rest are guardrails

An unsandboxed session can already read and write `~/.meridian`. A sandboxed one reaches past its sandbox only through what Meridian lets out: the escaping list, plus the reads, help and `work path` that Claude's retry and `agy`'s tool also run outside, and `agy`'s read-only watch subtree. The list is the part that writes and launches, so it is the boundary that matters, and a change that widens it widens what every sandboxed session of the user can do.

Checks that read the caller's environment are guardrails: a process running as the same user can unset the variables first (`env -u`). They make a confused or careless session fail loudly instead of silently shedding its limits, and nothing should rely on them as confinement ([#747](https://github.com/haowjy/meridian-cli/issues/747)).

- **The caller boundary.** A Meridian launch records its sandbox, network floor and spawn capability in the child's environment. A nested launch is refused when it lacks spawn capability, would run under a weaker sandbox or a wider network policy than the caller's (the harness-enforced policy, not the requested one), or passes native arguments that could replace resolved policy. Every path that launches a harness for a caller runs the same check: `spawn` create, continue, fork, the background worker and `streaming serve`, which once skipped it and let a `read-only` caller start a `workspace-write` child. The floor is enforced in the bind, the one step all of them pass, so a new launch path can't skip it.
- **Spawn capability gates the commands that need it, from the record.** Because the user-wide grants let every session's `meridian spawn` out, the CLI refuses a Meridian-launched session whose record says it may not spawn: `spawn`, `spawn cancel`, `work path`, and for a non-primary also `message` and `inbox`. `spawn collect` and `ack` stay exempt: they touch only the caller's own children, and Claude's spawn-watch hook runs `collect` on every idle. A primary started with no profile counts as able to spawn, since it is the person's own session.
- **A session Meridian didn't start has no record and isn't checked.** A plain sandboxed `codex` or `claude` can start a full-access agent through `meridian spawn`. The owner chose user-wide grants knowing this.
- **An unset Codex sandbox has a floor.** Codex then picks `workspace-write` or `read-only` from its own config and the project's trust, which Meridian doesn't read; a spawn records the narrowest (`read-only`, offline), so it can't start a full-access child. Details: the projections `.context/CONTEXT.md`, "Codex".
- **`machine run` refuses inside a Meridian session.** A real call arrives over SSH with no session variables, so a request run where they are set is a local process's word, and it could claim any caller, depth or floor. One refusal covers every field, where checking each limit against the environment would still have let the request claim another session's identity.

The guardrail compares only policy projected from Meridian-owned inputs. User harness configuration can widen real enforcement, and known widening settings are warned about without entering the comparison. Modelling user configuration exactly would track changing harness internals and fail open on any missed layer; treating every detected widening as allow-all could turn an offline caller's floor into an online one. Enforcing the caller's `subagents:` list alone wouldn't prevent escalation, because a permitted child can itself have a weaker sandbox; membership enforcement is separate ([#742](https://github.com/haowjy/meridian-cli/issues/742)).

> [!FLAG] **Needs human review**: the code refuses a less-confined child, as above, but whether a sandboxed spawner should be allowed one, and which network inputs the comparison takes, has not been decided. Flagged 2026-11-07; restated 2026-11-29.

## Repository content chooses nothing that runs outside

An escaped command reads configuration, and a sandboxed session can write any file in its project. So a setting that decides what an escaped command runs is read only from the user's own config: command hooks ([hooks](../hooks.md#command-hooks-come-only-from-user-config)), `[message] people` ([messaging](../spawns/messaging.md#people-go-to-a-program-the-user-names)) and the inbox router ([built-in agents](../mars/built-in-agents.md)). A project's `meridian.toml`, `meridian.local.toml` or a `--config` file can't supply them. One case is open: a project config can still point the work store, which `work start` and `work done` write from outside the sandbox, at any directory ([#1168](https://github.com/haowjy/meridian-cli/issues/1168)).

## How much a hole matters now

For now the owner wants sandbox holes filed, not fixed (2026-11-29: "don't overindex on the sandbox stuff... it's fine if there are holes right now"; "we can think more deeply about the proper model in the rust rewrite"). The model is to be redesigned in the Rust rewrite, so patching it here buys little. A hole found goes into an issue and doesn't block work or start its own change. Fix one at once only when it breaks normal use, such as lost data or wrong output. Open ones: [#1168](https://github.com/haowjy/meridian-cli/issues/1168) (work store path), [#1146](https://github.com/haowjy/meridian-cli/issues/1146) (`agy`'s watch subtree lists conversation IDs and its locks can be held by another session), [#747](https://github.com/haowjy/meridian-cli/issues/747) (an escaped command can write any of Meridian's runtime state), and the unchecked plain sessions above.

## Network policy

Shell network access is separate from built-in web tools. With no explicit mode, read-only and workspace-write sandboxes default offline, full access defaults online, and an unset or native-default sandbox leaves the harness in charge. Network policy is a portable Mars profile field, so it isn't duplicated in harness overrides and host sets merge across layers ([permission sets](tool-permissions.md#permission-sets-add-across-layers)). Mars resolves it once and the bundle carries mode and host sets together, so an unset mode can still carry denies. Unsupported or partial enforcement is reported, and a sandbox that can't express a requested host set fails closed.
