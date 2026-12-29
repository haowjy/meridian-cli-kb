# Skills

`skills.load` gives an agent a skill from its first turn; `skills.available` points it at a skill it can load later. Mars lowers a portable skill schema to each harness ([skill compilation](https://github.com/haowjy/mars-agents/blob/main/docs/config/skill-compilation.md)); Meridian composes the loaded skills into the prompt on every harness. Delivery rules: meridian-cli `src/meridian/lib/launch/.context/CONTEXT.md`.

## Discovery and loading are separate axes

`model-invocable` controls whether a model can discover a skill, and `user-invocable` whether a human can start it; neither decides whether a profile loads it. So an author marks a role-specific skill `model-invocable: false` and lists it in the Agents or skills that should have it.

A harness gets in the way: it has one skill list for all its Agents, so a skill hidden there can't be loaded by the Agent or skill that names it either (Claude Code drops it from a subagent's preload and says nothing). A harness's copy leaves such a skill loadable while an Agent there lists it as available or loads it and has its own file in that harness, or while an invocable skill or Agent reaches it through `skills.load` or `skills.available`. The cost is that other Agents in that harness see it too. Skill reachability starts from a skill's declared `model-invocable` and `user-invocable` values rather than whether the harness can enforce hiding, so harnesses that cannot hide a skill still report lost-restriction warnings. `.mars/` keeps the author's value, so Meridian Flow, whose skill lists are per Agent, honors it exactly.

A user-level Agent or skill never opens a project's hidden skill this way: the copy's checksum is in the committed `mars.lock`, so one person's setup would change everyone's lock. Project hidden skills are evaluated only over the project graph (installed and displaced project items), and local edits and stray files are ignored for the same reason. The rule in full: [skill compilation](https://github.com/haowjy/mars-agents/blob/main/docs/config/skill-compilation.md#model-invocable).

## Skill-declared companions

A skill can declare its own `skills` (`load` and `available`, or a bare list for `load`) and `subagents`, mirroring an Agent profile ([skill compilation](https://github.com/haowjy/mars-agents/blob/main/docs/config/skill-compilation.md#skills-and-subagents)). Reusing the profile's schema avoids a second concept for skill dependencies and keeps launch bundles at version 5: older launchers consume the expanded lists without breaking.

At launch time, Mars follows `skills.load` transitively from the Agent's `skills.load` and any `--skill` flags, pulling in each loaded skill's direct `skills.available` and `subagents`. Skills in `skills.available` are not expanded at launch so unactivated companions don't bloat the first turn. Pure `load` cycles are an error in `mars check` and a warning in `mars sync` and `mars validate`, broken deterministically at runtime; Mars leaves skill `subagents` unvalidated just as it does for Agent `subagents`, since subagents are never auto-installed.

External CLI harnesses freeze skill catalogs at launch and cannot auto-inline a skill's `skills.load` companions when that skill is invoked mid-session. Mars strips `skills` and `subagents` from native harness copies and prepends a one-line load directive to a compiled native `SKILL.md` when its direct `skills.load` is non-empty, omitting any `skills.available` note because reachable `available` companions stay loadable for the skill's prose to reference. `.mars/skills/` and launch-bundle bodies never get that line: Meridian CLI and Meridian Flow inline loaded skills directly.

User overlays in `mars.toml` take precedence over skill declarations: dropping a skill under `[agents.<name>.skills]` stops expansion at that skill so a loaded skill cannot pull it back in, and `[agents.<name>] subagents` applies after skill-declared subagents so `subagents = []` still disables spawning.

## Variants are chosen by harness, once

A package can supply a harness-specific body while keeping the base skill's metadata. Selection is by harness, not model, so variants don't multiply with model aliases; text for one model goes in `append_instructions` instead ([launch bundle](launch-bundle.md#added-instructions)), which adds a few lines without a second body to maintain. Mars picks the body once for both native projection and the launch bundle, Meridian never picks again, and an exact continue reuses the recorded snapshot. A variant whose frontmatter can't be read is never installed as it is, because it would replace the whole skill file and lose the base's restrictions, such as `model-invocable: false`. In the project's own skill it stops the sync, since the author can fix it; in a dependency it is a warning and the harness gets the base text. Falling back to the last good install instead would need saved state and has no answer on a first install.

Mars still indexes model-variant directories and warns about their layout without selecting them, which can suggest support that doesn't exist.

## Lost fields

Where a harness has no native equivalent for a field (Codex has no `user-invocable`), lowering records the loss. Most skill-field losses print only under `--verbose`, because they give a target no extra access. A `model-invocable: false` that OpenCode or Antigravity cannot express prints by default, since the model can still pick the skill. This follows the lost-restriction invariant in mars-agents' root `AGENTS.md`.
