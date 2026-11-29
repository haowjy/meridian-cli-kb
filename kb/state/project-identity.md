# Project identity

Committed identity (`[project].id` in `meridian.toml`) survives moves and is shared by clones; an ad-hoc identity is derived from the canonical path and Meridian writes nothing into the directory. Reads never mint either kind. Contract: the source checkout's `src/meridian/lib/state/.context/CONTEXT.md`.

- **No ancestor search.** Searching parent directories for an identity risks silently joining the wrong project; deriving every identity from its path would split clones and break moves.
- **Initializing a scratch directory starts a new identity.** Adopting the ad-hoc state would mean coordinating its live sessions, pending operations and crash recovery across the switch. The global listing keeps the shadowed ad-hoc state discoverable so it can be pruned.
- **A committed ID may have several parts joined by `/` (`team/app`),** so its runtime root nests under `~/.meridian/projects/`, and the ID is the root's whole path below `projects/`. Reading only the root's last directory (`app`) gave another project's valid-looking ID; `state/runtime_root.runtime_root_project_id` is the one reading of it.
- **Global pruning is explicit.** Its activity check uses several signals: the hourly origin-file touch alone leaves a gap near its boundary.

Control sockets use a short per-user path for the same reason projects can move: runtime paths can exceed the Unix socket limit (`src/meridian/lib/streaming/.context/CONTEXT.md`).

## Choosing a project by its ID

`--project <id>` (from 0.29.0) is `-C <the folder this machine holds that project in>`: it turns into a project root once, and from there the command is what `-C` makes it, so nothing downstream learns a second way to name a project. How to use it, and what each refusal says: the source checkout's `docs/commands.md` ("Choosing a project"). The record and the reader: `src/meridian/lib/state/.context/CONTEXT.md`.

- **A flag of its own, not `-C <id>`.** `mellow-hollow-brood` is a valid folder name and `team/app` a valid ID, so `-C` would have to guess which it was given.
- **An ID is looked up only on the machine that runs the command.** Choosing by ID is something a machine does for its own projects. With `--machine M` the whole command runs on M, carried as typed, so M finds its own folder and no machine resolves another's paths. An older build on M rejects `--project` as an unknown option before anything runs.
- **Every command finds the folder, reads included.** Letting state-only commands (`spawn list`, `session log`) go from the ID straight to `~/.meridian/projects/<id>/` would keep them working when the folder is gone or duplicated, but `--project` would then mean two things and every command would need a second path through its code with a runtime root and no project root. The owner chose one way to do it. What it gives up is small: a spawn or chat is already found from anywhere by its own ID, so only listings of a project with no usable folder lose out. If those listings turn out to be missed, that is the case for adding the second path.
- **Naming the project you are already in moves nothing.** In a worktree, or in a session that inherited its project, `--project <its own id>` changes neither the working directory nor `MERIDIAN_PROJECT_DIR`, so a relative `-f notes/x.md` still reads from where the caller is. The project still counts as named, as with `-C`, so the checks that ask whether the user named a project (a [call from another machine](../machines.md#a-command-there-has-no-project-unless-something-names-one), `--continue` into another project, [legacy IDs](../launch/session-references.md#ids-are-machine-wide)) answer the same for both spellings.

### The record is a hint; the folder decides

A committed project's ID lives in `meridian.toml`, which names no folder, and clones and worktrees share it. So every command that reads or writes a project's state, run in its folder, records that folder: one write-once file per folder under `~/.meridian/projects/<id>/roots/`. An ad-hoc project already had `origin.json` for its one folder.

- **One file per folder, not one list.** A list is read, changed and written back: without a lock, two sessions starting in two worktrees at once lose one folder; with one, every command takes it. A write-once file per folder has neither problem.
- **Plain files, not symbolic links.** A link from inside a runtime root to a whole repository would be followed by any walk of the runtime root (the size and activity scans, an archive).
- **Not a scan of spawn rows.** Every row already carries the folder it ran in, but reading them all costs every `--project` command time that grows with history: 0.23 s for 1912 rows, with projects on the owner's machine holding nearly 4000.
- **A recorded folder counts only while it exists and its own config still gives the ID** (for an ad-hoc project: the folder still has no project marker and its path still hashes to the ID). Nothing deletes an entry except pruning the whole runtime root, so moved and deleted checkouts, a folder reused for another project, and a runtime root copied from another machine leave entries that would otherwise send a command to the wrong place. Measured while designing it, 16 of the 29 committed projects with state on the owner's machine had only deleted folders behind them, mostly `/tmp` probes.
- **Writing the record never fails the command.** It runs on every read's startup, where an exception would drop the command's project root or fail a spawn, so any path it can't store (a read-only home, a path that isn't UTF-8) is skipped with a warning and stays reachable by `-C`.
- **A project is known by ID only after a command has run in its folder under a build that records.** A pruned record and a clone Meridian never ran in look the same to the lookup, so the `not_found` refusal never says the project doesn't exist.

### Which folder wins

- **A git linked worktree is never chosen.** Agents work in worktrees passed as `--task-dir`, which leaves the project root at the main checkout, so a project with one checkout and any number of worktrees resolves to the checkout, also for starting a session; a feature branch's config never wins silently. The cost: a layout whose every checkout is a worktree of a bare repository always needs `-C`. It is uncommon, and the refusal lists the worktrees.
- **A worktree whose link is dead** (its `.git` file names a git directory that is gone, as after its main checkout moved) is skipped like a missing folder: git can't use it either. Treated as a checkout, it would win the lookup and run the command in the stale worktree, or tie with the real checkout as a false `ambiguous`.
- **Two clones are refused, for every command.** Unlike a worktree, neither clone is subordinate to the other, and they can be on different branches with different config: picking one, by recency or otherwise, would run the command against a branch the caller may not mean. `-C` picks.

The owner has asked for a display name for people, shown beside the ID and never used to resolve anything; it is not built yet. Its default is the folder name of the root `--project` would pick, so a worktree's folder name is never shown when a checkout is known.
