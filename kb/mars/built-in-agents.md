# Built-in agents

Meridian ships agent profiles of its own in its wheel, in meridian-cli `src/meridian/mars/agents/`. Today there is one, `inbox-router`, which the meridian-comms router spawns ([ecosystem](../ecosystem.md#meridian-comms)). An agent that a Meridian feature runs has to exist wherever that Meridian is installed, and has to match the code that calls it. A profile in a prompt package such as meridian-base meets neither: every directory that runs it needs a `mars.toml` with a dependency on that package, and the package is versioned apart from Meridian.

## How Mars finds one

Mars resolves every agent name, in this order: the project's packages, the user's packages, then Meridian's bundle directory, which Meridian passes to every by-name call as `--provided-root`. Mars reads the bundle directory in place at lookup time, as `agents/<name>.md` and `skills/<name>/SKILL.md`. Nothing is installed or recorded. The built-in layer answers only when no installed agent has the name, and a name Mars renamed on a collision (`<name>__<source>`) stays an error rather than falling through to the built-in. Contract: mars-agents `docs/cli/commands.md`, "Provided content".

Meridian keeps no agent lookup of its own. It parses the profile file Mars chose, because a second lookup could choose a different file than the one that runs (meridian-cli `src/meridian/lib/catalog/.context/CONTEXT.md`, "Agent profiles").

What this costs:

- A project or user agent named `inbox-router` replaces the hardened profile, and the router's settings still apply to it. That is the user's own install, so Meridian lets it win.
- A built-in agent gets none of a package's `[package.tools]` denies. The router denies every tool itself.
- The wheel carries a model ID in the profile's frontmatter, so the agent runs with no configuration. When the provider retires that ID, the agent fails until the user sets a model.

## Why it is read in place

Installing the profile into the user's Mars root with `mars provide`, as `meridian mars sync` still does for Meridian's skills, would make the agent's existence depend on a shared store that other processes rewrite. The copy could be missing because another sync held the lock, because an interrupted sync left its journal, because Mars refused the whole bundle over one bad entry, or because an older Mars ignored it. Two Meridian versions sharing one Mars root would also overwrite each other's copy. Reading the bundle directory at lookup time removes every one of those failures.

Two other designs were passed over. Passing the profile's path to Mars on each launch (`--agent-file`) let Meridian choose the file, which is the second lookup described above. A second fallback root would have needed a `mars.toml` and a `.mars/` layout inside the wheel, and the one fallback slot already holds the user's packages.

## Settings

A built-in agent's model, harness and effort are set in the section of the feature that runs it: `[inbox.router]` sits beside the rest of `[inbox]` in `~/.meridian/config.toml`, where a user configuring the inbox looks. The section is user-only. The router reads messages written by strangers, so a project file that a sandboxed session can write must not choose its model or harness. Precedence and keys: meridian-cli `docs/configuration.md`, "The inbox router".

One generic `[agents.<name>]` table was ruled out because an older Meridian refuses `[agents]` in its config files, and per-agent overlays already live in Mars config. Naming the section in the profile's frontmatter was ruled out because any package profile could then claim a user-only section.

## Adding one

A second built-in agent is one profile file in `src/meridian/mars/agents/`; that directory holds profiles only, so an `AGENTS.md` placed there would be read as an agent. Most built-in agents need no settings. One that does gets a row in `AGENT_ROUTING_SECTIONS` (meridian-cli `src/meridian/lib/config/agent_routing.py`), and its section goes in `USER_ONLY_SECTIONS`.

## Not settled

Mars 0.41.0 moved its user level to `~/.mars` and deprecated `--fallback-root` and `mars provide`. Meridian 0.28.1 still passes `~/.meridian/mars/` as `--fallback-root`. Moving Meridian to the new user level is in progress. Its design keeps the lookup order above, with the user level as an automatic layer that Meridian no longer passes.
