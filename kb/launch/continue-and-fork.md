# Continue, fork and `--from`

`--continue` resumes the same transcript; `--fork` branches it while keeping the source's model, agent and checkout fixed, so the branch keeps the source's prompt-cache prefix where the harness supports it; `--fork-fresh` lets those inputs change (and so can lose the cache prefix); `--from` starts a fresh session with prior output as reference material in the user turn. `--fork`, `--fork-fresh` and `--from` default the new session's launch settings to the source's explicit choices ([below](#a-new-session-inherits-what-the-source-chose)). The flag contract is in meridian-cli `docs/reference/commands.md`; which flags may override those defaults is in the source checkout's `src/meridian/lib/launch/.context/CONTEXT.md`. Measured fork cache behavior differs by harness — Claude and OpenCode get a cache hit on the parent's cache while resumable Codex forks and `agy` forks get a cache miss ([#701](https://github.com/haowjy/meridian-cli/issues/701), [fork cache measurements](../research/prompt-cache-retention.md#does-a-fork-read-the-parents-cache)).

Forking a parent mid-tool-call succeeds without altering the parent's transcript on Claude, Codex, OpenCode and Pi, but Claude and Codex inject a synthetic failure result for the unfinished call ("the session ended" on Claude; "the user interrupted the previous turn on purpose" on Codex), and Pi leaves the call unanswered (`No result provided`). Because the child sees a synthetic failure result, a child forked from a still-running parent must state in its first user message that the parent is still running that call. Claude and Codex also silently ignore a changed system prompt on a fork (`--append-system-prompt` and `developerInstructions`), so fork-specific instructions belong in the first user message.

## Continue replays the recorded launch

An exact continue starts from the recorded launch contract (task directory, work attachment, session identity and policy snapshot) instead of recomputing it from ambient configuration, and accepts only the overrides its entry point allows. It requires a new prompt: replaying the original task would resend completed work instead of saying what to do next. The conversation's settings and native identity come from the chat it continues ([native session binding](../state/native-session-binding.md#settings-belong-to-the-conversation)).

## Model on continue

A continue is constrained by its target, not frozen to its old model. An explicit `--model` is accepted with a warning about cache and cost; Mars revalidates it against the recorded harness's current targets and exclusions, and a literal canonical or provider pin keeps an alias from drifting. Non-routing policy and the original launch snapshot are unchanged, except that project-wide tool denies are refreshed from Mars on every continue and fork ([tool rule precedence](../permissions/tool-rule-precedence.md#continue-and-fork-pick-up-the-denies-in-force-now)).

A plain continue (no fork, no `--model`) runs the model the session last executed, read through the single model-observation writer, and falls back to the selection Meridian accepted at startup. A tracked session with neither must be continued with an explicit `--model`: guessing could silently change models mid-conversation. A recording failure is a coordination error and never switches the runtime model or replays the turn. Startup records the accepted selection against the same generation and attempt as the native session, and binds to the real native ID, not a provisional one.

On OpenCode, a plain continue sends no model, since the session keeps its own. OpenCode 2 applies an explicit `--model` to the resumed session; OpenCode 1 can't switch a resumed session's model, so the launch fails rather than run the old one. A failed creation or prompt finalizes the single launch attempt ([launch system](launch-system.md#a-harness-turn-runs-once)).

## A new session inherits what the source chose

`--fork`, `--fork-fresh` and `--from` default each launch setting to what was chosen explicitly for the source session, and flags typed on the new launch win. What each flag carries, with examples, is taught in meridian-cli `docs/spawning.md` ("Pick up earlier work"); the ranking and the code that applies it are in the source checkout's `src/meridian/lib/launch/.context/CONTEXT.md`. This section keeps the reasons.

**One reading of the source, shared by every path.** `source_launch_settings` in `src/meridian/lib/launch/inherit.py` reads a source's settings for all three flags, and `resolve_fork_launch` and `resolve_from_launch` serve both primaries and spawns. A copy of the rule per path drifts: the same setting ends up carried by `--from` and dropped by `--fork`, or a primary falls back to the project root where a spawn refuses. A path differs only where a transcript forces it. A fork keeps the source's harness, because the transcript lives there, and its agent (none if the source ran without one) and model, whether a typed flag, a profile or config chose them, because changing either loses the prompt cache. A fork also runs in the source's checkout, because its transcript is full of that checkout's paths. When that checkout is gone, Meridian offers to relocate the fork in a terminal; otherwise the launch fails and prints the relocate command.

**Otherwise only explicit choices carry.** Apart from what a fork keeps, a value the source's profile or config supplied was never a request, so it re-resolves for the new session. The launch snapshot records each field's provenance (whether it was typed, or came from a profile or config), which tells the two apart; a source with no provenance record counts as having chosen nothing. Take a primary whose agent came from `[primary] agent`: if that agent carried, `spawn --from` that primary would launch a second copy of the same agent as its child. An inherited value is recorded with `inherited` provenance, which counts as explicit, so a chain of `--from` launches carries it on.

**Mars ranks inherited values.** Mars owns policy precedence, so Meridian passes the inherited values to it and takes its result. A second ranking in Meridian would have to change in step with Mars's. Where the two disagreed, a source's looser sandbox or approval could replace the stricter one a new agent's profile sets. The source's choices rank above the profile of the source's agent, because they were made over that profile's defaults. A typed `-a` naming a different agent puts that agent's profile above the source's choices, because a new agent brings its own defaults.

**`--from` carries no skills; a fork re-expands the requested list.** `--from` starts a new task, and skills typed for the old task don't belong to it. A fork continues a conversation built with its skills loaded, so it carries the source's unexpanded requested skill list from the launch snapshot (falling back to the expanded list for older snapshots), and only when the agent that runs is the source's. Forwarding the requested list lets Mars re-expand [skill-declared companions](../mars/skills.md#skill-declared-companions) against the current skill graph instead of pinning transitive companions a skill has since dropped.

**The inputs are not a new stored record.** The launch policy snapshot is content-addressed and shared across launches, while the work item and task directory change mid-session and the prompt never inherits. The resolved session reference already joins the snapshot (who and how) with the session record (where and what for), so inheritance reads that. A new fact goes on the snapshot, which older builds read past; a spawn row with an unknown field fails older builds.

**Inheritance follows the project, not the machine.** A source in the same project carries its launch settings, approval and sandbox included, whether it is local or on a saved remote `<machine>/<id>` (what counts as the same project is under "Pick up earlier work" in `docs/spawning.md`). A source in another project carries only its reference block in the prompt, which names the source's work-item folder by path without attaching it. A remote machine sends the settings as plain values in its reply, never their provenance or a task directory: a path there is never a directory here. A child `spawn --from` stays in its parent's task directory, since taking the source's would let a child of a lead in one worktree edit another worktree. A primary `--from` takes a local source's task directory and warns if it is gone. The work item joins only within the same [project identity](../state/project-identity.md), so another worktree of the repo joins ([catch-up](#catch-up-starts-from-recorded-state)).

**`--continue` stays a separate exact replay.** Continue reopens the same native session, so it replays the recorded setup (agent, extra arguments, loaded skills, tool rules, the model last run) to keep the prompt cache, and refuses flags that would change policy other than `--model` (the list is under "Exact continue" in the launch `.context/CONTEXT.md`). The inheritance path produces defaults for a fresh setup that Mars re-resolves; routing continue through it would re-resolve skills and tools under a resumed transcript. A fork requested through MCP `spawn.continue` routes to the fork path, so continue replay has no fork mode.

## Catch-up starts from recorded state

A `--from` block shows the source's report when it has one. Without a report (a primary
session, or a run that died early) it prints catch-up steps instead: read the work item's
recorded state, then the tail of the old session's `session log`, then search that
session only for what is still missing. Leads resumed with only a transcript pointer each
needed a hand-built transcript digest of 50–240 KB to catch up, while what they needed
was in their recorded state and the last few turns. A digest was ruled out on that
count: most of its tokens repeat what the state already says. The steps only work if the
recorded state is current, which is what the [idle state reminder](../spawns/idle-notifications.md#state-reminder)
is for.

A handoff command is printed for a person to run, so it carries no `-C`: the lead's project
is the folder it runs in, and a lead in another project gets `cd <other project> && meridian
-a AGENT --from cN`. `-C` is for an agent's own shell, where an inherited
`MERIDIAN_PROJECT_DIR` wins over `cd`. The ID is [machine-wide](session-references.md#ids-are-machine-wide),
so the new lead reads the origin's report and log from its own project. A work item belongs to
one project, so `--from` attaches the origin's item only in that project; from another project
the prior-session block names the item's folder by absolute path instead, and only after
checking that the origin's recorded checkout still holds the origin's project (a moved
project's old path can hold another one). The bundled `handoff__meridian` skill carries the
command.

**In `meridian-next` (not released):** `--from` delivers the prior-session block to a chat as a 7-day held message with the person's first prompt rather than starting an automatic turn, carries only the reference block from a remote source (no inherited settings even in the same project), and refuses `spawn --from` when neither an agent nor a harness is chosen ([handoffs](../codebase/rust-delivery.md#handoffs---from)).

Re-entry from the session picker is in [session browse](session-browse.md).
