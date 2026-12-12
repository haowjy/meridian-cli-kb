# Continue, fork and `--from`

`--continue` resumes the same transcript; `--fork` branches it with identity-shaping inputs locked, so the branch keeps the source's prompt-cache prefix; `--fork-fresh` allows identity changes; `--from` starts a fresh session with prior output as reference material in the user turn. The last three default the new session's launch settings to the source's ([below](#a-new-session-inherits-what-the-source-chose)). The flag contract is in meridian-cli `docs/reference/commands.md`; the override rules in the source checkout's `src/meridian/lib/launch/.context/CONTEXT.md`. Why per-run material sits in the user turn: [launch system](launch-system.md#the-system-prompt-depends-only-on-what-defines-the-conversation). Whether `--fork` actually preserves the cache, and so whether it and `--fork-fresh` should merge, is unmeasured ([#701](https://github.com/haowjy/meridian-cli/issues/701)).

## Continue replays the recorded launch

An exact continue starts from the recorded launch contract (task directory, work attachment, session identity and policy snapshot) instead of recomputing it from ambient configuration, and accepts only the overrides its entry point allows. It requires a new prompt: replaying the original task would resend completed work instead of saying what to do next. The conversation's settings and native identity come from the chat it continues ([native session binding](../state/native-session-binding.md#settings-belong-to-the-conversation)).

## Model on continue

A continue is constrained by its target, not frozen to its old model. An explicit `--model` is accepted with a warning about cache and cost; Mars revalidates it against the recorded harness's current targets and exclusions, and a literal canonical or provider pin keeps an alias from drifting. Non-routing policy and the original launch snapshot are unchanged, except that project-wide tool denies are refreshed from Mars on every continue and fork ([tool rule precedence](../permissions/tool-rule-precedence.md#continue-and-fork-pick-up-the-denies-in-force-now)).

A plain continue (no fork, no `--model`) runs the model the session last executed, read through the single model-observation writer, and falls back to the selection Meridian accepted at startup. A tracked session with neither must be continued with an explicit `--model`: guessing could silently change models mid-conversation. A recording failure is a coordination error and never switches the runtime model or replays the turn. Startup records the accepted selection against the same generation and attempt as the native session, and binds to the real native ID, not a provisional one.

OpenCode takes different model shapes for session creation and for prompts, and named-model resume is unsupported: it fails before startup rather than silently using the harness default. A failed creation or prompt finalizes the single launch attempt ([launch system](launch-system.md#a-harness-turn-runs-once)).

## A new session inherits what the source chose

> Not yet released: this is on `release/v0.38.0`. Installed builds through v0.37 copy settings per path, and their `--from` carries none.

`--fork`, `--fork-fresh` and `--from` default each launch setting to what the first local source chose explicitly; typed flags rank first, then a new `-a` agent's settings, then those inherited defaults, then config. The rule and the three ways the flags differ are taught in meridian-cli `docs/spawning.md` ("Pick up earlier work"); one function, `inherit_launch` in `src/meridian/lib/launch/inherit.py`, computes the defaults, and the policy resolver ranks them under an `inherited` provenance tier so a chain of `--from` launches still records where each value came from.

**One rule, because per-path copies drifted.** Each path used to copy settings by hand, and the copies disagreed: `--from` would have carried effort, approval and sandbox while `--fork` dropped them, `-a` kept the source's model on a fork but dropped it on `--from`, and a spawn fork kept the source's checkout while a primary fork didn't. What remains per path is what a transcript forces: a fork keeps its harness, needs its agent to exist, keeps a model even when the profile supplied it (the cache), and runs in the source's checkout, refusing a gone one, because its transcript is full of that checkout's paths.

**The inputs are not a new stored record.** The launch policy snapshot is content-addressed and shared across launches, while the work item and task directory change mid-session and the prompt never inherits. The resolved session reference already joins the snapshot (who and how) with the session record (where and what for), so inheritance reads that. If a new fact is needed, it goes on the snapshot, which older builds read past; a spawn row with an unknown field fails older builds.

**Only explicit choices carry.** A value the source's profile or config supplied was never a request, so it re-resolves for the new session; the snapshot's per-field provenance tells the two apart. Effort, approval and sandbox carry only when the source passed them. A source with no provenance record (older snapshots, rows the agy plugin made) carries agent and model only.

**A new `-a` ranks above the source, model included.** The owner's reasoning: the new agent brings its own defaults one layer above the source's, and typed flags still override both. To know which fields the new agent sets, `inherit_launch` asks Mars (`mars agents show NAME --json`, through `mars_agent_launch_defaults`) rather than reading the profile file. An agent's settings come from its frontmatter, its `[agents.NAME]` section in Mars config, and per-model `models:`/`model-policies` entries; a frontmatter reader missed the last two and let the source's values override an agent configured in `mars.toml`. Mars's `decided_by.layer` counts profile and overlay but not a project-wide `default_model`, which stays below inherited values. Meridian then drops the fields the agent declares and passes the rest at the command-line rank. Letting Mars take inherited values as its own layer below the profile would delete that field-by-field dropping, but it changes the Mars package contract ([#1343](https://github.com/haowjy/meridian-cli/issues/1343)).

**Requested skills are recovered by subtraction.** The snapshot records only the resolved skill list, which Mars builds as profile skills plus requested ones, so `inherit_launch` subtracts the recorded profile's skills. Snapshots written after the profile's `skills` field was dropped and before `load_skills` was recorded carry neither, so it also parses the recorded profile text. The loss: a skill passed with `--skills` that the profile also loads disappears, and a later `--from ... -a other` whose profile lacks it drops it. Recording requested skills in the snapshot fixes that, but old snapshots would still need the subtraction ([#1344](https://github.com/haowjy/meridian-cli/issues/1344)). agy primaries load primary skills from their synced plugin, so they skip inherited skills with a warning.

**Where it runs and what it joins.** A child `spawn --from` stays in its parent's task directory: taking the source's would let a child of a lead in one worktree edit another worktree. A primary `--from` takes the source's same-project directory and warns if it is gone. The work item joins only within the same [project identity](../state/project-identity.md), so another worktree of the repo joins and another repo gets the folder by path ([catch-up](#catch-up-starts-from-recorded-state)). A remote `<machine>/<id>` source carries no launch settings, only the prompt reference and its work folder: that took no code, and carrying approval and sandbox would let another machine's record set this machine's permissions. Whether it should is open ([#1338](https://github.com/haowjy/meridian-cli/issues/1338)).

**`--continue` stays a separate exact replay.** Continue reopens the same native session, so it replays the recorded setup (agent, extra arguments, loaded skills, tool rules, the model last run) to keep the prompt cache, and refuses flags that would change policy. `inherit_launch` produces defaults for a fresh setup that Mars re-resolves; routing continue through it would re-resolve skills and tools under a resumed transcript. A fork requested through MCP `spawn.continue` routes to the fork path, so continue replay has no fork mode.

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
