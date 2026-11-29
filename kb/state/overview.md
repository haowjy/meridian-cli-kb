# State system

Files are authoritative; SQLite indexes are disposable projections that can always be rebuilt. Reads may derive a view but never change state; repair paths make the durable changes. Contracts: the source checkout's `src/meridian/lib/state/AGENTS.md` and `.context/CONTEXT.md`.

`-C <path>`, or `--project <id>` for the folder this machine holds that project in, selects the project root ahead of an inherited `MERIDIAN_PROJECT_DIR` and the cwd ([choosing by ID](project-identity.md#choosing-a-project-by-its-id)). A spawn or chat ID needs no `-C`: it is [machine-wide](../launch/session-references.md#ids-are-machine-wide), and its claim under `~/.meridian/machine/ids/` names its runtime root; only IDs issued before claims still count per project. Package discovery can walk to an ancestor independently of [project identity](project-identity.md). Runtime roots under `~/.meridian/projects/` derive from identity; work items live in the separately configured context root because they are shared task artifacts.

- [Project identity](project-identity.md): committed vs ad-hoc identity, choosing a project by its ID, control sockets
- [Spawn identity and launches](spawn-launches.md) and [spawn outcome](spawn-outcome.md)
- [Session state](session-state.md) and [native session binding](native-session-binding.md)
- [Portable history](portable-history.md) and [native transcript reads](native-transcript-reads.md)
- [Durability and locking](durability-and-locking.md)
- [Work items and checkout links](work-items.md)
- [Saved machines](../machines.md): this machine's identity and the machines it can reach
- [Compatibility between builds](compatibility.md) and [per-operation cost](per-operation-cost.md)
