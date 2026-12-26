# Which item gets a name

Packages, the project, the user level and a host such as Meridian can all ship an item with the same name. Mars installs one of them, chosen by one order for agents, skills, hooks and MCP servers. This page says how it chooses, what a reference to the name then means, and why.

This is how Mars 0.54.0 and later behave. Meridian pins the Mars it installs in meridian-cli `pyproject.toml`; while that pin is older, `meridian mars` still renames both agents or skills to `<name>__<package>` when two packages clash.

User guide: mars-agents [`docs/packages.md`](https://github.com/haowjy/mars-agents/blob/main/docs/packages.md#when-two-packages-ship-the-same-name). Mechanism, and the clashes that still fail: mars-agents [`docs/internals/conflicts.md`](https://github.com/haowjy/mars-agents/blob/main/docs/internals/conflicts.md#naming-collisions).

## One name installs one item

The [layer order](#one-layer-order) decides first. Inside a layer, the package nearest the project wins (one in `mars.toml` before one that only another package depends on), then the one listed first in `mars.toml`, then the source name that sorts first. The winner is installed under its plain name and the others are left out.

- **Why not rename both:** it kept each package's agents on the skill they were written with, but nobody had chosen the new names. A project agent that named `planning` pointed at nothing, and a project's own `planning` never reached the packages' agents.
- **Why not stop with an error:** a package update that adds a name another package already ships would block the sync.
- **Why picking one is acceptable:** the first sync that leaves out a different copy from the same layer warns, naming the winner and the copy left out. Between two packages in `mars.toml`, the user picks the winner by listing it first, or keeps both agents or skills with `rename`.

Mars doesn't warn when both copies would install the same content. It compares them after applying each package's `[package.tools]` rules and any renames, because one file can install with different tool restrictions from two packages. Comparing the source files would drop a restriction without a warning.

The cost is that a package's agent can run with another package's skill of the same name, written for something else. A package update can also change which copy is installed, when a package earlier in the order starts shipping the name.

## One layer order

Every kind of item (agents, skills, hooks, MCP servers) is ranked by one order of layers, best first:

1. the project's own items: `.mars-src`, and [agent files adopted in place](#agent-files-adopted-in-place);
2. the user level's own items, `~/.mars/.mars-src`;
3. a host's bundle (Meridian's built-ins);
4. the project's packages;
5. the user level's packages.

There is one order because each extra rule had to be kept in step with the others. When the order covered agents only, it was enforced in five places (local-item replacement, the yield pass, path claims, launch lookup, and lock recording), each with exceptions to match the rest, and they drifted apart. The places in the order are deliberate product choices: the host above packages so that Meridian's built-in agents run by default even when a package ships the same names, and only the user's own items (not their installed packages) above the host. The accepted cost: a personal agent overrides a team's committed package of the same name in every project. There is no setting to reorder the layers. One fixed order is what lets a launch reuse sync's choice ([below](#launch-reads-syncs-winner)); `spawn.builtin_agents = false` in Meridian's config takes its [default subagents](built-in-agents.md#turning-the-defaults-off) out, and copying an agent into `~/.mars/.mars-src` puts it above them.

While a host is present, names ending in `__<host>` (such as `*__meridian`) belong to it: the project's own item with such a name fails the sync, and a package's or the user level's is skipped with a warning (`reserved-host-suffix`). Mechanism: mars-agents `src/sync/AGENTS.md`.

## Launch reads sync's winner

`mars build launch-bundle`, `mars agents` and `mars skills` serve the item the last sync recorded, rather than ranking the layers again. A second ranking at launch could pick a different file than the one sync wrote into `.claude/agents/`, so Claude and `meridian spawn` would run different agents. A winner that came from the host is read from the bundle in place, so a Meridian upgrade takes effect without a sync. A name no sync recorded falls back to the bundle. That leaves one gap, a project last synced by another Meridian build; Meridian closes it by syncing before launch ([built-in agents](built-in-agents.md#how-mars-finds-one)).

## Agent files adopted in place

Mars stamps every target agent file it writes with `# managed by mars` (inside Markdown frontmatter, or line 1 of Codex TOML). An agent file without the stamp and without a lock record, in a target that `mars.toml` names, is the project's own: Mars adopts it in place as a top-ranked item, copies it into `.mars/` and the project's other targets, serves it to launches, and never moves or rewrites it. So a hand-written `.claude/agents/explorer.md` runs in both Claude and `meridian spawn`. The stamp, not a missing lock record, proves Mars wrote a file, because records get lost: `machine.lock` isn't committed, `.mars/` can be deleted, a clone starts without it, a sync can be killed. Judged by lock records alone, each of those turned Mars's own files into frozen project items. Files an older Mars wrote are stamped on the next sync; until then a file listed in Mars's `info/exclude` block also counts as Mars's.

## What a reference gets after a rename

An agent that lists `planning` in `skills:` or `subagents:` gets the installed `planning`, whichever packages the agent and the item came from. Only a `rename` in `mars.toml` changes that. An agent from the renamed item's own package follows the rename. Any other agent keeps the plain name while something is installed under it, and follows the renamed copy only when nothing is. So renaming one package's `planning` to keep both copies doesn't move the project's own agents onto the renamed one.

For the agents of the project and its packages, "installed" counts only what the project supplies, never what the user level or a host adds. `mars.lock` is committed and records each agent after its references are rewritten. If one person's `~/.mars` or a host could change that text, the lock would differ by machine and `mars sync --frozen` would fail for teammates.

**`mars rename` refuses instead of guessing.** It acts only when the item at that path is still the one the last sync installed, and only when no other item has the new name. Otherwise it leaves `mars.toml` unchanged, and when the item is out of date it says to sync first. A name such as `foo__q` may be one an older Mars made up or a package's real filename; working out which one was meant renamed the wrong item. A file at the new path that Mars doesn't manage should stop it too, but some cases still get through ([mars-agents #648](https://github.com/haowjy/mars-agents/issues/648)).

## An agent's name is its filename

`agents/foo.md` is `foo` in every harness, command and config key; Mars ignores `name:` in its frontmatter. When `name:` set the native filename, two agents with the same `name:` overwrote each other's Claude or Codex file on every sync, and one agent could be `foo` to Meridian and `coder` in Claude. So `[agents.<name>]` and `fanout` entries take the filename. Mars 0.53 and 0.54 name the native files differently where the two disagree, so a team upgrades together. Details: mars-agents [`docs/config/agent-profiles.md`](https://github.com/haowjy/mars-agents/blob/main/docs/config/agent-profiles.md#name).

## Leaving out an MCP server

`exclude` drops an agent, skill or hook by name or path, but an MCP server only by its path, `mcp/<directory>`. A bare name that also matched servers would change what existing configs run: `exclude = ["github"]`, written to drop a package's skill, would drop its `github` server too, and another package's `github` server, with a different command, would take its place.

## `mars.lock` keeps the package item a host displaces

When a host's item or the user's own `~/.mars/.mars-src` item wins over a project package's, `machine.lock` records the winner, and `mars.lock` still records the package's item, with only its `.mars/` output. The second record looks redundant, but without it `mars sync --frozen` fails on a machine that doesn't have the host: that machine installs the package's item and finds no record of it.

It doesn't record the package's files in harness directories, because this machine never wrote them, and filling them in would take a second lowering pass just for the lock. So `mars.lock` still differs between a machine with the host and one without, and `mars sync --frozen` can pass and yet rewrite it ([mars-agents #645](https://github.com/haowjy/mars-agents/issues/645)).

Related: [package management](package-management.md), [built-in agents](built-in-agents.md), [skills](skills.md).
