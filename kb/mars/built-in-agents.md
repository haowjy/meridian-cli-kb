# Built-in agents

Meridian ships agent profiles of its own in its wheel, in meridian-cli `src/meridian/mars/agents/`. An agent that a Meridian feature runs, or that Meridian offers every session, has to exist wherever that Meridian is installed and has to match the code that calls it. A profile in a prompt package such as meridian-base meets neither: every directory that runs it needs a `mars.toml` with a dependency on that package, and the package is versioned apart from Meridian.

There are four:

- **`inbox-router`**, which the meridian-comms router spawns ([ecosystem](../ecosystem.md#meridian-comms)). It is `model-invocable: false`, so no session is offered it.
- **`explorer`, `session-miner` and `web-researcher`**, the default subagents. A session that may spawn and has no `subagents:` list, including `meridian` with no profile, is told about them and `meridian spawn subagents` lists them, unless the user [turned them off](#turning-the-defaults-off). Without them a fresh install with no prompt packages gave a primary nothing to delegate to. Who may spawn: [launch system](../launch/launch-system.md#effective-mode-decides-lifetime-and-spawning).

## Which defaults, and why they carry no model

The defaults are the domain-agnostic roles any session needs: reading files and history, quoting past sessions, and checking outside facts. Each is read-only and denies editing and asking the user. A `reviewer` stays in meridian-dev-workflow because review is code-specific. There is no `subagent` profile because `meridian spawn` with no `-a` already starts a general profileless child, and the guidance says so.

The defaults set no `model`. A model ID in the wheel would break the agent when its provider retires the ID, until the user noticed and set one; without one, a default runs on the user's `default_model` or an `[agents.<name>]` Mars overlay, else the harness's own default. `inbox-router` does pin a model, because the router runs unattended and its harness choice depends on how the model is paid for ([settings](#settings)); when the provider retires that ID, the router fails until the user sets a model.

The guidance line names the three defaults and their roles as static text, so building a prompt reads no catalog. When a package replaces one with a different role or hides it, `meridian spawn subagents` shows the live catalog while the line still names the default.

## How Mars finds one

Meridian hands Mars its bundle directory: every sync passes it as a host layer (`--provided-root HOST@VERSION=DIR`), and every by-name lookup passes it as `--provided-root`. Mars ranks the built-ins with every other item in its [one layer order](item-names.md#one-layer-order): the project's own items and the user's own `~/.mars/.mars-src` items beat a built-in of the same name, and a built-in beats any package's. meridian-base and meridian-dev-workflow ship their own `explorer`, `session-miner` and `web-researcher`, so projects that use them run the model-less built-ins unless `spawn.builtin_agents = false`. A package agent yielding to a built-in is `Info`, not a warning on every sync. Every target that gets native agent files (`[settings.native_agents]`, and `.agy` always) gets the winning built-in, so a harness's own subagents run the same file as `meridian spawn`.

A launch serves the winner the last sync recorded; when that winner is a built-in, Mars reads it from the bundle directory in place, so a Meridian upgrade changes the profile at once. Meridian keeps no agent lookup of its own. It parses the profile file Mars chose, because a second lookup could choose a different file than the one that runs (meridian-cli `src/meridian/lib/catalog/.context/CONTEXT.md`, "Agent profiles").

**Meridian syncs before a launch when the record is stale.** Reading sync's winner means a project last synced by another Meridian build, by a plain `mars sync`, or before `spawn.builtin_agents` changed, would serve the wrong agent. So before every launch in a project except a `--dry-run` preview, Meridian compares the `[dependencies._provided-meridian]` row of `.mars/machine.lock` with what it would pass now (bundle path, version, exclusions) and runs `meridian mars sync` once when they differ or the row is missing (`host_sync_needed` in meridian-cli `src/meridian/lib/catalog/mars_cli.py`). An up-to-date project costs one file read and no subprocess. A failed sync doesn't stop the launch: it becomes the `mars_sync_failed` launch warning, and the launch runs with what the last sync recorded. Meridian refuses a Mars older than 0.55.12 (`MARS_MIN_VERSION` in `mars_cli.py`), because an older one ignores `[agents.<name>] subagents` (letting an agent keep spawn permission after the user empties its list), and before 0.54.0 also named native agent files by `name:` instead of [their filename](item-names.md#an-agents-name-is-its-filename).

What this costs:

- A project or user agent named `inbox-router` replaces the hardened profile, and the router's settings still apply to it. That is the user's own install, so Meridian lets it win. A package's `inbox-router` loses to the built-in.
- A built-in agent gets none of a package's `[package.tools]` denies. Each built-in denies what it must itself.

## Why it is read in place

Lookups read the bundle directory instead of an installed copy in the user's Mars store (what the removed `mars provide` staged), because an installed copy makes the agent's existence depend on a shared store that other processes rewrite. The copy could be missing because another sync held the lock, because an interrupted sync left its journal, because Mars refused the whole bundle over one bad entry, or because an older Mars ignored it. Two Meridian versions sharing one Mars root would also overwrite each other's copy. Reading the bundle directory at lookup time removes every one of those failures.

Two other designs were passed over. Passing the profile's path to Mars on each launch (`--agent-file`) let Meridian choose the file, which is the second lookup described above. A second package root would have needed a `mars.toml` and a `.mars/` layout inside the wheel. Meridian's own skills are read in place the same way (meridian-cli `src/meridian/lib/catalog/.context/CONTEXT.md`).

## Turning the defaults off

`spawn.builtin_agents = false` hides `explorer`, `session-miner` and `web-researcher` for a user who doesn't want sessions offered a second set beside their own agents. How to set it and what it does: meridian-cli `docs/reference/configuration.md`, "Built-in agents". It is a Meridian setting, so it lives in Meridian's config, under `[spawn]` because `meridian.toml` rejects an `[agents]` table, and it works in the project file too, since a team may want it off for one repository. It is not called `allow_builtin_agents`, which `[harness.<h>]` already uses for a harness's own subagent feature. `inbox-router` is never hidden: meridian-comms launches it by name, and hiding it would break the inbox.

**Mars excludes; the bundle path never changes.** With the setting off, every by-name lookup and every sync passes Mars `--exclude-provided` for each of the three, beside the same `--provided-root`. A sync records the list with the bundle's path in `.mars/machine.lock`, so a plain `mars sync` run without Meridian keeps them out. The first design gave Mars a filtered copy of the bundle under `~/.meridian/cache/` instead. Mars records the bundle path in `machine.lock` as permanent, so wiping the cache and running a plain `mars sync` removed `inbox-router`, every Meridian skill and the agy hook from `.agy/`. Having Meridian delete the three agents' installed files after a sync fails too, because Mars owns those files and a plain sync puts them back.

**Changing the key runs a sync.** `meridian config set` or `reset` of `spawn.builtin_agents` runs `meridian mars sync`, so the native agent files in the project's harness directories follow the setting at once. Without the sync, files installed under the old value stay until some later sync, and a plain `mars sync` in between keeps doing what the old value allowed. The sync's result is a text line, or a warning when it fails; the command's JSON stays the edit itself. A hand edit or `MERIDIAN_SPAWN_BUILTIN_AGENTS` runs no sync at that moment; the next launch in the project sees that the exclusions `machine.lock` records differ and syncs then. Which keys trigger it: `_MARS_SYNC_KEYS` in meridian-cli `src/meridian/lib/ops/config.py`.

Which config each caller reads the setting from (a launch's snapshot, `meridian mars --root` or `--user`) is in meridian-cli `src/meridian/lib/catalog/.context/CONTEXT.md`, "Agent profiles".

## Settings

A built-in agent's model, harness and effort are set in the section of the feature that runs it: `[inbox.router]` sits beside the rest of `[inbox]` in `~/.meridian/config.toml`, where a user configuring the inbox looks. The section is user-only. The router reads messages written by strangers, so a project file that a sandboxed session can write must not choose its model or harness. Precedence and keys: meridian-cli `docs/reference/configuration.md`, "The inbox router". The default subagents have no section of their own; they take model settings like any agent.

One generic `[agents.<name>]` table in Meridian's config was ruled out because an older Meridian refuses `[agents]` in its config files, and per-agent overlays already live in Mars config. Naming the section in the profile's frontmatter was ruled out because any package profile could then claim a user-only section.

## Adding one

A built-in agent is one profile file in `src/meridian/mars/agents/`; that directory holds profiles only, so an `AGENTS.md` placed there would be read as an agent. A new default subagent also joins `DEFAULT_BUILTIN_SUBAGENTS` and the guidance line that names the defaults. Most built-in agents need no settings. One that does gets a row in `AGENT_ROUTING_SECTIONS` (meridian-cli `src/meridian/lib/config/agent_routing.py`), and its section goes in `USER_ONLY_SECTIONS`.
