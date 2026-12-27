# Skills

`skills.load` gives an agent a skill from its first turn; `skills.available` points it at a skill it can load later. Mars lowers a portable skill schema to each harness ([skill compilation](https://github.com/haowjy/mars-agents/blob/main/docs/config/skill-compilation.md)); Meridian composes the loaded skills into the prompt on every harness. Delivery rules: meridian-cli `src/meridian/lib/launch/.context/CONTEXT.md`.

## Discovery and loading are separate axes

`model-invocable` controls whether a model can discover a skill, and `user-invocable` whether a human can start it; neither decides whether a profile loads it. So an author marks a role-specific skill `model-invocable: false` and lists it in the Agents that should have it.

A harness gets in the way: it has one skill list for all its Agents, so a skill hidden there can't be loaded by the Agent that lists it either (Claude Code drops it from a subagent's preload and says nothing). From Mars 0.51, a harness's copy leaves such a skill loadable while an Agent there lists it as available, or loads it and has its own file in that harness. The cost is that other Agents in that harness see it too. `.mars/` keeps the author's value, so Meridian Flow, whose skill lists are per Agent, honours it exactly.

A user-level Agent never opens a project's skill this way: the copy's checksum is in the committed `mars.lock`, so one person's setup would change everyone's lock. The answer also ignores local edits and stray files for the same reason. The rule in full: [skill compilation](https://github.com/haowjy/mars-agents/blob/main/docs/config/skill-compilation.md#model-invocable).

## Variants are chosen by harness, once

A package can supply a harness-specific body while keeping the base skill's metadata. Selection is by harness, not model, so variants don't multiply with model aliases; text for one model goes in `append_instructions` instead ([launch bundle](launch-bundle.md#added-instructions)), which adds a few lines without a second body to maintain. Mars picks the body once for both native projection and the launch bundle, Meridian never picks again, and an exact continue reuses the recorded snapshot. A variant whose frontmatter can't be read is never installed as it is, because it would replace the whole skill file and lose the base's restrictions, such as `model-invocable: false`. In the project's own skill it stops the sync, since the author can fix it; in a dependency it is a warning and the harness gets the base text. Falling back to the last good install instead would need saved state and has no answer on a first install.

Mars still indexes model-variant directories and warns about their layout without selecting them, which can suggest support that doesn't exist.

## Lost fields

Where a harness has no native equivalent for a field (Codex has no `user-invocable`), lowering records the loss. Most skill-field losses print only under `--verbose`, because they give a target no extra access. A `model-invocable: false` that OpenCode or Antigravity cannot express prints by default, since the model can still pick the skill. This follows the lost-restriction invariant in mars-agents' root `AGENTS.md`.
