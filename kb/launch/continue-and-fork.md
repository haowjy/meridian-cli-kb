# Continue, fork and `--from`

`--continue` resumes the same transcript; `--fork` branches it with identity-shaping inputs locked, so the branch keeps the source's prompt-cache prefix; `--fork-fresh` allows identity changes; `--from` starts a fresh session with prior output as reference material in the user turn. The last three default the new session's launch settings to what was chosen for the source ([below](#a-new-session-inherits-what-the-source-chose)). The flag contract is in meridian-cli `docs/reference/commands.md`; the override rules in the source checkout's `src/meridian/lib/launch/.context/CONTEXT.md`. Why per-run material sits in the user turn: [launch system](launch-system.md#the-system-prompt-depends-only-on-what-defines-the-conversation). Whether `--fork` actually preserves the cache, and so whether it and `--fork-fresh` should merge, is unmeasured ([#701](https://github.com/haowjy/meridian-cli/issues/701)).

## Continue replays the recorded launch

An exact continue starts from the recorded launch contract (task directory, work attachment, session identity and policy snapshot) instead of recomputing it from ambient configuration, and accepts only the overrides its entry point allows. It requires a new prompt: replaying the original task would resend completed work instead of saying what to do next. The conversation's settings and native identity come from the chat it continues ([native session binding](../state/native-session-binding.md#settings-belong-to-the-conversation)).

## Model on continue

A continue is constrained by its target, not frozen to its old model. An explicit `--model` is accepted with a warning about cache and cost; Mars revalidates it against the recorded harness's current targets and exclusions, and a literal canonical or provider pin keeps an alias from drifting. Non-routing policy and the original launch snapshot are unchanged, except that project-wide tool denies are refreshed from Mars on every continue and fork ([tool rule precedence](../permissions/tool-rule-precedence.md#continue-and-fork-pick-up-the-denies-in-force-now)).

A plain continue (no fork, no `--model`) runs the model the session last executed, read through the single model-observation writer, and falls back to the selection Meridian accepted at startup. A tracked session with neither must be continued with an explicit `--model`: guessing could silently change models mid-conversation. A recording failure is a coordination error and never switches the runtime model or replays the turn. Startup records the accepted selection against the same generation and attempt as the native session, and binds to the real native ID, not a provisional one.

On OpenCode, a plain continue sends no model, since the session keeps its own. OpenCode 2 applies an explicit `--model` to the resumed session; OpenCode 1 can't switch a resumed session's model, so the launch fails rather than run the old one. A failed creation or prompt finalizes the single launch attempt ([launch system](launch-system.md#a-harness-turn-runs-once)).

## A new session inherits what the source chose

`--fork`, `--fork-fresh` and `--from` default each launch setting to what was chosen explicitly for the source session (the first one, when `--from` is repeated): the flags typed for it (`-a`, `-a ""`, `-m`, `--harness`, `--effort`, `--approval`, `--sandbox`). Typed flags on the new launch win. The rule, the ways the three flags differ, and examples are taught in meridian-cli `docs/spawning.md` ("Pick up earlier work"). In code, `source_launch_settings` in `src/meridian/lib/launch/inherit.py` is the one reading of a source's settings, and `resolve_fork_launch` and `resolve_from_launch` serve both primaries and spawns; the ranking rule is in the source checkout's `src/meridian/lib/launch/.context/CONTEXT.md`.

**One rule, because per-path copies drifted.** Each path used to copy settings by hand, and the copies disagreed: `--from` carried effort, approval and sandbox while `--fork` dropped them, `-a` kept the source's model on a fork but dropped it on `--from`, and a primary `--continue` into a gone checkout silently ran from the project root while a spawn refused. What stays per path is what a transcript forces. A fork keeps its harness, its agent (no agent if the source ran without one) and its model whatever chose them, the last to keep the prompt cache. It runs in the source's checkout, because its transcript is full of that checkout's paths; if the checkout is gone it offers to relocate in a terminal and otherwise fails and prints the command that relocates it.

**Otherwise only explicit choices carry.** Apart from those fork pins, a value the source's profile or config supplied was never a request, so it re-resolves for the new session; the snapshot's per-field provenance tells the two apart, and a source with no provenance record counts as having chosen nothing. Without this, `spawn --from` a primary whose agent came from `[primary] agent` launched a second copy of that agent as a child. An inherited value keeps an `inherited` provenance, which counts as explicit, so a chain of `--from` launches carries it on.

**Mars ranks inherited values once.** Meridian sends them as `--inherited-*` with `--inherited-rank` and takes Mars's result and provenance. When Meridian also ranked them, any change to the rank had to be made in two places, and a source's looser sandbox or approval could have replaced the stricter one a new agent's profile sets. The rank is `above-profile` (the source's choices beat the agent's profile) unless a typed `-a` names an agent other than the source's, which puts the new agent's profile above them: the source's choices were made over its own agent's defaults, and a new agent brings its own. Mars skips an inherited model or harness that can't run here (an agy-only model on a spawn, say) with a warning instead of failing, and Meridian drops a value this build doesn't know with a warning.

**`--from` carries no skills; a fork carries the recorded list.** `--from` starts a new task, and skills typed for the old task don't belong to it. A fork continues a conversation built with its skills loaded, so it copies the source's full resolved skill list from the launch snapshot, but only when the agent that runs is the source's. Copying the whole list means nothing has to be recovered, so the snapshot needs no record of which skills were typed.

**The inputs are not a new stored record.** The launch policy snapshot is content-addressed and shared across launches, while the work item and task directory change mid-session and the prompt never inherits. The resolved session reference already joins the snapshot (who and how) with the session record (where and what for), so inheritance reads that. A new fact goes on the snapshot, which older builds read past; a spawn row with an unknown field fails older builds.

**Inheritance follows the project, not the machine.** A source in the same project (the same committed project ID, locally or on a saved remote `<machine>/<id>`) carries its launch settings, approval and sandbox included; a source in another project carries only its prompt reference, which names the source's work-item folder by path without attaching it. The remote machine sends the settings as values in its context reply, never its provenance or a task directory: a path there is never a directory here. A child `spawn --from` stays in its parent's task directory, since taking the source's would let a child of a lead in one worktree edit another worktree. A primary `--from` takes a local source's task directory and warns if it is gone. The work item joins only within the same [project identity](../state/project-identity.md), so another worktree of the repo joins ([catch-up](#catch-up-starts-from-recorded-state)).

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

Re-entry from the session picker is in [session browse](session-browse.md).
