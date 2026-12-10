# Tool rule precedence and project-wide denies

How a tool call is decided when several rules match it, and how a project-wide deny joins an agent's own rules. User-facing behavior: Mars `docs/config/mars-toml.md` ("Project-wide tool rules"), meridian-cli `docs/reference/agent-profile.md` ("Project-wide tool rules") and `docs/upgrading.md`. How harnesses enforce rules at all: [tool permissions](tool-permissions.md).

## The chosen rule: strictest match, narrowness never matters

For a tool call, take every rule whose key matches it. Any `deny` denies; otherwise any `ask` asks; otherwise any `allow` runs. With no matching rule, `'*'` decides, and without `'*'`, `approval` does. How narrow a key is never matters. This is Claude Code's own order and Codex's rules engine's, written in Mars's `tools:` grammar.

The reason: a rule should mean the same on every harness and be readable from its keys alone. Before it, precedence was decided in four places (Mars's `resolve_by_specificity`, and Meridian's Pi, Codex and OpenCode projections) with three meanings of "narrower": fewer native tools, scoped beats unscoped, longer literal. Claude has no "narrower" at all, so one profile gave different answers per harness: `bash(git *): deny` with `bash(git status *): allow` denied `git status` on Claude and allowed it everywhere else. "Narrower wins" was ruled out outright because the harnesses don't share it.

OpenCode's ordered list (last match wins) was rejected for the place project rules would have to sit in it. With agent rules last, any profile's `bash: allow` overrides a project-wide scoped deny; with project rules last, a project-wide allow overrides every profile deny.

What the rule costs, accepted without exception:

- "Only these Bash commands" is a whole-policy allowlist (`'*': deny` plus the allows, and `skill: allow` on Claude); `bash: deny` beside scoped allows turns Bash off.
- An exception inside a deny can't be written; write narrower denies. Claude never honored it anyway.
- "No edits, but writes are fine" can't be written, because `edit` covers `write`. Two of four harnesses can't tell them apart, and a Claude write replaces a whole file, so the form never protected existing files.

If confining one tool while others follow `approval` turns out to matter, the smallest fix is a second default key for "calls to this tool no other rule matches"; it keeps the rule intact because it applies only when nothing else matches.

Every harness applies it: each compile asks one set of helpers in `lib/core/tools.py` rather than ranking rules itself, and Pi and Codex decide a call with one shared evaluator (meridian-cli `src/meridian/lib/core/.context/permission-policy.md`). Meridian's own command grants (completion, read commands, `meridian spawn`) sit in a tier above the rules on Pi, Codex and OpenCode, because a profile `bash: deny` would otherwise stop an agent from running `meridian spawn done`. Claude checks every deny and ask before any allow, so there a matching deny or ask still wins (below).

## Project-wide rules restrict every agent and widen none

`[settings.tools]` in the user config, `mars.toml` or `mars.local.toml` applies to every agent and to a launch with no agent. It takes `deny`, `ask` and `allow`. A package can't ship `[settings]`, so no installed package adds or removes one. `mars check`, `mars init` and the plugin build pass an empty map: those preview or build a package for other projects, which don't get this project's settings.

**Sources merge by key, most specific wins:** user config < `mars.toml` < `mars.local.toml` < `[agents.<name>.tools]`. Unlike `network-deny` hosts, denies don't add across files: a committed `mars.toml` can replace a user-config deny by naming its exact key, and the owner accepted that. A profile's own `tools:` map is not in this chain: its rules never replace a project-wide rule; both apply. `[agents.<name>.tools]` is the user's own edit of one named agent, so it is the one source that replaces a key on either side; that is how one agent is exempted. No value removes a key, so an exemption is spelled `allow`, which also pre-approves the call.

**A project-wide `allow` will never add a tool to an allowlist agent.** `allow` means both "don't prompt" and "on the allowlist"; a project-wide line is written for the first meaning, and giving it the second would hand a shell to a reviewer written without one. Claude agrees: a settings allow doesn't add a tool to a subagent whose `tools:` omits it. `'*'` is rejected in `[settings.tools]`: a project-wide `'*': deny` would turn every agent into an allowlist, and `approval` already decides unmatched calls.

A project-wide `ask` joins every agent, except that on an allowlist agent it asks only where the agent allows; an `ask` is a refusal in a headless spawn, so a project `ask` Mars can't compare with an agent's scoped allow refuses that allow in spawns. Only an agent's own profile and overlay rules can lift Meridian's platform `task` deny: a project-wide line is written for every agent and widens none. Exact behavior: Mars `docs/config/mars-toml.md`, "Project-wide tool rules".

## Mars records what the keys prove covered

An allow or ask that a stricter rule covers never applies. Mars keeps it in the agent's rules and the launch bundle with no native spelling, a `covered_by` naming the stricter rule, and a note, and `mars validate` prints it at `info` (`tool-rule-covered`); Meridian reads `covered_by` and never infers cover from a missing native name. Keeping the rule, rather than dropping it, lets the dry run and reports say why a rule the author wrote does nothing.

"Covers" (`tool_cover::relation` in mars-schema) must never guess, because a wrong answer hides a rule that should apply. It proves cover only for an unscoped key over its capability and the capabilities it covers (`edit` over `write` and `notebook`, `web` over `web_search` and `web_fetch`), an MCP server over its tools, and a Bash literal ending in one `*` over patterns starting with that literal. Any other `*`, any `?` (a wildcard only on OpenCode), and any two different path patterns are left unrecorded: Pi and Claude anchor and normalize paths differently, and Claude's `*` doesn't cross `/`. Each harness then matches the real call, and strictest-wins decides it.

A project-wide deny a target's native files can't carry is a lost restriction and prints by default.

## Continue and fork pick up the denies in force now

A continue replays the launch snapshot ([continue and fork](../launch/continue-and-fork.md)), but a deny added after a session started must hold when it resumes. The snapshot keeps the agent's own rules (profile and overlay); on a continue or fork Meridian sends them back to Mars (`--agent-tool-rules`), which applies the current `[settings.tools]` and returns the session's rules. Mars alone decides how project rules join; Meridian applies the result. So continue and fork need a working Mars and fail without one, and removing a project deny lifts it on the next continue. A snapshot written by an older build, whose rules carry no capability, can't be sent; it keeps all its rules and gains the current project-wide denies. Mechanism: meridian-cli `src/meridian/lib/core/.context/permission-policy.md`.

## An older Mars ignores these keys silently

A Mars before 0.29.0 ignores `[settings.tools]` and map entries in `[agents.<name>.tools]` without a word, so the deny does nothing there. `min_mars_version` is no guard: only `mars validate` checks it, not `mars sync` or `mars build launch-bundle` ([mars-agents #343](https://github.com/haowjy/mars-agents/issues/343)). Mars doesn't warn when `[settings.tools]` sits beside an unset or old `min_mars_version`: the warning would point users at a check `mars sync` doesn't run.

## Pattern matching, not precedence, is the weak point

`bash(pkill -f *)` matches a command starting with `pkill -f`; `pkill -9 -f x`, `sudo pkill -f x` and `sh -c 'pkill -f x'` don't match on Pi or Codex, and Claude unwraps only some wrappers. A broader key such as `bash(pkill *)` covers more. These rules stop accidents ([Codex shell rules](tool-permissions.md#codex-shell-rules-are-an-accident-guard)).

On Claude under `approval: auto` or `never`, an unscoped project-wide `bash` deny removes the tool and every `Bash(meridian ...)` grant with it, so the agent loses `meridian spawn done` and `spawn rearm`; the dry run reports it, as for a profile `bash: deny`. Mars doesn't reject or warn: whether the gap applies depends on harness and approval, both per launch, and Mars doesn't know Meridian's commands. A Claude `PreToolUse` hook letting completion commands through ahead of the deny would close it for profiles too.
