# Launch system

A launch is prepared once and then bound: preparation resolves policy and composes content, and binding (unrelated to [native session binding](../state/native-session-binding.md)) supplies per-run values and can run for a preview. One composition path serves preview and execution, so the two can't drift. Contracts: the source checkout's `src/meridian/lib/launch/AGENTS.md` and `.context/CONTEXT.md`, which also cover exact continue, prompt placement, skill delivery, task directories and the child environment. Managed Codex approval requests: `src/meridian/lib/harness/.context/CONTEXT.md`.

## Composition by meaning

Content is classified by meaning (system instructions, task context, the user's request) before any harness-specific projection, so each adapter picks its native channels without composition depending on harness identity: native file-injection channels can give the same content different meanings across harnesses. Each piece of content has one delivery path. A second, capability-gated channel let conditions and fixes drift from the first; check content at the artifact the harness actually reads, and that it arrives once.

## Authority root and task directory

The authority root selects project configuration and context; the task directory selects the checkout and the anchor for relative references. Keeping them separate lets an agent work in a nested directory or worktree without changing which project's configuration governs it ([work items](../state/work-items.md#checkout-pins)).

A spawn's harness shell still starts in the project root, so the harness loads that project's Mars-generated skills, settings and `AGENTS.md`. When the task directory is elsewhere, the spawn's `# Meridian spawn` block says so in one line beside the task directory link: relative paths and plain `git` there read the project root, not the task directory. Spawns told only the link read the wrong tree: in an audit of 48 explorer spawns with a separate task directory, 19 also read the shared checkout. The line names the shell's directory and the link rather than printing the task directory's resolved path, which goes stale after `meridian task-dir` or a work switch.

Relative `-f` references resolve from the task directory, with no per-file fallback: a fallback would make the chosen file depend on what happens to exist on the machine. `kb:` references resolve inside the project authority's configured KB and must stay within its root, so working in another checkout doesn't redirect KB lookup.

## Headless deny is checked before the row exists

A spawn's headless deny policy is checked during preparation, before a background spawn creates a row and worker: checking only in the worker delays an actionable refusal and leaves a transient row for callers to wait on. Bind checks persisted worker requests too, since those may not have passed through preparation.

## A harness turn runs once

A terminal error, transport failure, timeout, guardrail or identity failure finalizes the launch; nothing replays the turn. In an audit, 21 of 22 retrying lineages failed and 63 of 64 retried attempts failed; retries also hid the real cause (often a quota error) and could repeat tool calls or native session creation. Readiness polling before the turn is separate and allowed, because it is idempotent.

## The system prompt depends only on what defines the conversation

Per-run values go in the first user turn so sibling runs share the system prefix and its prompt cache, and so prior reports, which can carry untrusted text, never gain the system prompt's authority. A primary's identity and goal stay in system guidance because a continue replays no user turn. Placement rules: `src/meridian/lib/launch/.context/CONTEXT.md`.

## Skills and guidance

- **Delegation guidance follows capability.** Spawn guidance, with a pointer to the agent inventory (`meridian spawn subagents`), is injected for profiles that can delegate; what the inventory shows and why: [what a delegating agent sees](spawn-subagents.md). An opt-in skill alone was repeatedly not loaded; injecting it everywhere would waste leaf agents' context.
- **Packages name capabilities; Meridian maps them to commands.** Prompt packages are also used by runtimes with app tools and no shell, so Meridian syntax inside them would make their guidance unportable. Meridian's own operations guidance ships with the CLI so commands and advice change together.
- **Lead-only skills go to leads.** Meridian's lead skills (handoff, work, notify, messaging and the like) are listed for a root launch, and for a spawn whose effective mode is `primary` ([below](#effective-mode-decides-lifetime-and-spawning)). A root launch is the user's own session, so it gets them even when its profile sets `mode: subagent`.
- **Pi keeps native skill and context discovery** for available skills and project instructions. Ambient Pi extensions stay separately controlled, because they run code and can conflict with Meridian's managed extensions.

## Effective mode decides lifetime and spawning

Each launch resolves one value, `SpawnAccess(mode, offer)` (`resolve_spawn_access` in meridian-cli `src/meridian/lib/launch/policies.py`), and everything that depends on who the session is reads it: the caller boundary, spawn guidance, shell grants, lead skills, Claude's cache TTL and the `meridian` MCP tool's description. When four places derived this separately they disagreed: `meridian` with no profile was allowed to spawn by the CLI, but its prompt told it only to preview with `--dry-run` and its OpenCode and Pi shells lacked the spawn grants. Separate booleans for "may spawn" and "has a `subagents:` list" also allowed a state that can't exist, so the offer is one field.

- **`mode`.** An explicit profile `mode` is trusted at every launch. Without one, or without a profile, the launch decides: a root launch (`meridian`, `meridian -a X`) is `primary`, a spawn is `subagent`. A profile that sets `mode: subagent` therefore stays a subagent when the user starts it directly; letting every root launch spawn would make `mode: subagent` mean two things.
- **Spawning.** An explicit `harness-overrides.meridian-cli.capabilities.spawn` wins either way, including over skill-declared subagents. Otherwise an effective `primary` may spawn, and a `subagent` (including a profile-less `--skills` spawn) may spawn only when its effective `subagents` list is non-empty; caller sandbox, network, depth and workspace floors still bound what it can start. A session running as a named agent whose profile is neither recorded in the launch snapshot nor resolvable from Mars may not spawn: its limits are unknown, unlike a session started with no agent. `meridian-next` enforces these same spawn-access rules for profile and `--skills` launches (reading `mode` and `capabilities.spawn` from the installed `.mars/` profile through `mars_schema`), except a launch with only `--harness` (no agent and no skills) may still spawn because it invokes neither Mars nor a profile ([Rust rewrite](../codebase/rust-rewrite.md#sandboxes-and-limits-meridian-next)).
- **Who sets `subagents`.** Mars computes the effective `subagents` list once—merging the profile's `subagents` with those declared by loaded skills ([skill-declared companions](../mars/skills.md#skill-declared-companions)), then applying the user's `[agents.<name>] subagents` overlays in Mars config—and sends it in the [launch bundle](../mars/launch-bundle.md) (or `mars agents show` where no bundle is built). Meridian never merges Mars config itself, so the two cannot disagree about a permission. The launch snapshot stores the list beside the profile so `--continue` and `meridian spawn subagents` preserve skill-declared subagents even on a profile-less `--skills` launch. There is no one-off `--allow-spawn` flag on `meridian spawn`, because a flag would let a spawning agent grant a child more scope than the user configured in Mars; for the same reason, a package (`[package.agents.<name>]`) cannot set `subagents` for another package's agent.
- **The offer.** A session that may spawn is offered its `subagents:` list (`declared`), or the [built-in defaults](../mars/built-in-agents.md) when it has none (`builtin`). With no list and the defaults [turned off](../mars/built-in-agents.md#turning-the-defaults-off), the offer is `all`: the prompt points at `meridian spawn subagents --all`, because the bare command shows the declared list or the defaults and would list nothing. Every spawning session is told to omit `-a` for a general bounded task. `meridian spawn subagents` reports the same value as `source`, and a session that may not spawn gets an empty list with `empty: "cannot_spawn"`.

Profile fields: meridian-cli `docs/reference/agent-profile.md`, `mode` and "Platform rules"; configuring `subagents`: `docs/agents.md`, "Let an agent start other agents"; snapshot replay and enforcement: `src/meridian/lib/launch/.context/permissions-platform.md` and [sandboxes](../permissions/sandbox-projection.md#the-boundary-is-the-command-table-the-rest-are-guardrails).

`mode` also marks lifetime: `primary` is a long-lived orchestrator, `subagent` a short-lived worker. On Claude a spawn keeps the session's prompt-cache TTL only when its effective mode is `primary` ([Claude](../harnesses/claude.md#the-spawns-prompt-cache-ttl-follows-its-mode)). A separate Mars field for the cache preference would restate `mode` and add a concept to the bundle schema; reusing it means a profile that declares `mode: primary` for its skills also gets the longer cache and pays the write premium.

Mars's static listings (`mars agents`, `meridian spawn subagents --all`) still report `subagent` for a profile with no `mode`, since they don't know how it will be launched. The launch snapshot leaves an unset `mode` out rather than writing `null`: an older build reads a missing key as `subagent` and can still continue the session after a rollback, while a `null` made it fail.

Continue, fork and `--from`: [continue and fork](continue-and-fork.md).
