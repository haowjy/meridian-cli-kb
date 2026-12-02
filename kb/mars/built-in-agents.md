# Built-in agents

Meridian ships agent profiles of its own in its wheel, in meridian-cli `src/meridian/mars/agents/`. An agent that a Meridian feature runs, or that Meridian offers every session, has to exist wherever that Meridian is installed and has to match the code that calls it. A profile in a prompt package such as meridian-base meets neither: every directory that runs it needs a `mars.toml` with a dependency on that package, and the package is versioned apart from Meridian.

There are four:

- **`inbox-router`**, which the meridian-comms router spawns ([ecosystem](../ecosystem.md#meridian-comms)). It is `model-invocable: false`, so no session is offered it.
- **`explorer`, `session-miner` and `web-researcher`**, the default subagents. A session that may spawn and has no `subagents:` list, including `meridian` with no profile, is told about them and `meridian spawn subagents` lists them. Without them a fresh install with no prompt packages gave a primary nothing to delegate to. Who may spawn: [launch system](../launch/launch-system.md#effective-mode-decides-lifetime-and-spawning).

## Which defaults, and why they carry no model

The defaults are the domain-agnostic roles any session needs: reading files and history, quoting past sessions, and checking outside facts. Each is read-only and denies editing and asking the user. A `reviewer` stays in meridian-dev-workflow because review is code-specific. There is no `subagent` profile because `meridian spawn` with no `-a` already starts a general profileless child, and the guidance says so.

The defaults set no `model`. A model ID in the wheel would break the agent when its provider retires the ID, until the user noticed and set one; without one, a default runs on the user's `default_model` or an `[agents.<name>]` Mars overlay, else the harness's own default. `inbox-router` does pin a model, because the router runs unattended and its harness choice depends on how the model is paid for ([settings](#settings)); when the provider retires that ID, the router fails until the user sets a model.

The guidance line names the three defaults and their roles as static text, so building a prompt reads no catalog. When a package replaces one with a different role or hides it, `meridian spawn subagents` shows the live catalog while the line still names the default.

## How Mars finds one

Mars resolves every agent name, in this order: the project's packages, the user's packages, then Meridian's bundle directory, which Meridian passes to every by-name call as `--provided-root`. Lookups read the bundle directory in place, as `agents/<name>.md` and `skills/<name>/SKILL.md`, and never read an installed copy of it. The built-in layer answers only when no installed agent has the name, and a name Mars renamed on a collision (`<name>__<source>`) stays an error rather than falling through to the built-in. Contract: mars-agents `docs/cli/commands.md`, "Provided content".

Meridian keeps no agent lookup of its own. It parses the profile file Mars chose, because a second lookup could choose a different file than the one that runs (meridian-cli `src/meridian/lib/catalog/.context/CONTEXT.md`, "Agent profiles").

Separately, every `meridian mars` sync hands Mars the same directory as a host layer, so in a project with a target no Meridian runner launches (`.agy` today), sync installs each built-in that nothing else provides into `.mars/agents/` and `.agy/agents/`. That copy is for the harness's own sessions, which find agents only on disk ([package management](package-management.md)). Meridian's lookups still read the wheel.

A package or user agent with a built-in's name wins, at lookup and at sync. That is the normal case for the defaults, since meridian-base and meridian-dev-workflow ship their own `explorer`, `session-miner` and `web-researcher`, so Mars (0.45.1 and later) reports the yield as `info[provided-shadowed]`, which `mars validate` and `mars sync --verbose` show, rather than a warning on every sync.

What this costs:

- A project or user agent named `inbox-router` replaces the hardened profile, and the router's settings still apply to it. That is the user's own install, so Meridian lets it win.
- A built-in agent gets none of a package's `[package.tools]` denies. Each built-in denies what it must itself.

## Why it is read in place

Lookups read the bundle directory instead of an installed copy in the user's Mars store (`mars provide`), because an installed copy makes the agent's existence depend on a shared store that other processes rewrite. The copy could be missing because another sync held the lock, because an interrupted sync left its journal, because Mars refused the whole bundle over one bad entry, or because an older Mars ignored it. Two Meridian versions sharing one Mars root would also overwrite each other's copy. Reading the bundle directory at lookup time removes every one of those failures.

Two other designs were passed over. Passing the profile's path to Mars on each launch (`--agent-file`) let Meridian choose the file, which is the second lookup described above. A second package root would have needed a `mars.toml` and a `.mars/` layout inside the wheel. Meridian's own skills are read in place the same way (meridian-cli `src/meridian/lib/catalog/.context/CONTEXT.md`).

## Settings

A built-in agent's model, harness and effort are set in the section of the feature that runs it: `[inbox.router]` sits beside the rest of `[inbox]` in `~/.meridian/config.toml`, where a user configuring the inbox looks. The section is user-only. The router reads messages written by strangers, so a project file that a sandboxed session can write must not choose its model or harness. Precedence and keys: meridian-cli `docs/reference/configuration.md`, "The inbox router". The default subagents have no section of their own; they take model settings like any agent.

One generic `[agents.<name>]` table in Meridian's config was ruled out because an older Meridian refuses `[agents]` in its config files, and per-agent overlays already live in Mars config. Naming the section in the profile's frontmatter was ruled out because any package profile could then claim a user-only section.

## Adding one

A built-in agent is one profile file in `src/meridian/mars/agents/`; that directory holds profiles only, so an `AGENTS.md` placed there would be read as an agent. A new default subagent also joins `DEFAULT_BUILTIN_SUBAGENTS` and the guidance line that names the defaults. Most built-in agents need no settings. One that does gets a row in `AGENT_ROUTING_SECTIONS` (meridian-cli `src/meridian/lib/config/agent_routing.py`), and its section goes in `USER_ONLY_SECTIONS`.
