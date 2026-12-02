# Troubleshooting

Recovery for failures that span subsystems. User-facing recipes are in meridian-cli `docs/troubleshooting.md` and `docs/debugging.md`; upgrade-specific failures (the Codex shell-rule hook refusing a launch, the idle limit and `spawn rearm`) are in `docs/upgrading.md`.

## Doctor and pruning

Doctor scans the current project by default; cross-project maintenance is explicit because it can be expensive and can touch paths a nested sandbox can't reach. Prune advice appears only when stale artifacts exist, not when the remaining sessions are live. Pruning must protect active state, so it selects by stored status ([spawn outcome](../state/spawn-outcome.md#select-by-stored-status-report-by-derived-status), [project identity](../state/project-identity.md)). Nested `doctor --kill-orphans` skips the reaper, which only runs in a root process. Commands: meridian-cli `docs/commands.md`.

## A spawn shows `crashed`

The runner died without writing an outcome, left no durable report, and no cancel was requested: a hard kill, OOM, host reboot, or a crash while extracting the report. The kernel freed its `launch.lock`, so every reader derives `crashed` (with a durable report it would derive `succeeded`, with a cancel request `cancelled`) ([spawn outcome](../state/spawn-outcome.md)). Until something persists it, `state.json` still says `running`; plain `meridian doctor` lists it under `dead_spawns_unfinalized`. The next `--continue`, `spawn cancel`, `meridian doctor --kill-orphans`, or the background repair of a later primary launch writes the outcome and sweeps leftover process scopes.

What survives depends on when the runner died: killed mid-turn leaves only the harness's native transcript; killed while finalizing may leave a complete or partial `report.md`. The in-memory attempt facts are lost either way. Read the transcript with `meridian session log pN --tail 30`; an unbound chat has no transcript to recover ([native transcript reads](../state/native-transcript-reads.md)). Salvage `report.md`, then relaunch or `--continue`.

## A primary, its harness and its spawns vanish together

Usually the host ran out of memory inside the tmux pane's systemd scope. With systemd's default `OOMPolicy=stop`, the kernel's OOM kill of one process (often a large browser started by an agent) makes systemd stop the whole scope: the launcher, the TUI and every spawn from that pane get SIGTERM, and leftovers SIGKILL about 90 s later. Primary launchers handle SIGTERM and SIGHUP and record `cancelled` (143 or 129) with a session stop, if finalization finishes before the SIGKILL.

Check with `journalctl --user -b | grep -iE 'oom|tmux-spawn'` and `journalctl -k -b | grep -i 'out of memory'`. `meridian --continue cN` resumes the chat; the new start closes the old generation, and capture of the crashed run is retried when the resumed run stops ([session state](../state/session-state.md#a-later-start-closes-abandoned-generations)).

To contain it, give pane scopes `OOMPolicy=continue` (machine configuration, not something Meridian sets), close browser sessions when done, and cap the browser's own memory. If `systemd-oomd` is active it kills whole cgroups regardless of `OOMPolicy`.

## A managed primary's launcher died

A Codex or OpenCode `kind: primary` spawn shows `crashed`, and the TUI may show app-server connection errors. The launcher was SIGKILLed, OOM-killed or crashed (SIGTERM and SIGHUP make it finalize `cancelled` itself). Guardians normally stop the backend group and send the TUI one SIGTERM, so nothing is left running; launcher death before the TUI exits is the defect to diagnose. Read `primary_meta.json` and the latest `launches/<n>/stderr.log` under `~/.meridian/projects/<project-id>/spawns/pN/`. `meridian doctor --kill-orphans` persists the outcome and terminates recorded scopes, or the PIDs in `primary_meta.json` when none were recorded, checking each PID's birth time ([primaries](../launch/primaries.md#repair-and-cleanup)).

## A child was cancelled though nobody cancelled it

Its parent closed: `spawn done` or a reply to the idle-limit ask cancels running descendants and stops local background tasks, and a dead parent backend cancels them too ([completion hold](../spawns/completion-hold.md#a-close-takes-what-it-started)). `meridian spawn show <parent>` tells these apart: a dead parent shows `failed` with `backend_dead_while_awaiting_done`. A job that must outlive its spawn runs detached; a parent that still needs a child runs `spawn rearm --reason "..."` when asked.

## `pre_init_failed`

The spawn failed before the harness started, often before a spawn directory existed. Read the line above the error first: it usually names the cause. A common one is `[spawn] deny_headless_harnesses` in `meridian.toml` blocking a headless Claude spawn. Check work-item state (`meridian work show`) and config (`meridian config show`) before suspecting the harness or provider.

## Spawns on Pi, Codex or OpenCode fail with `/usr/bin/env: 'node'`

A harness launched from a session gets that session's `PATH`, and Pi, Codex and OpenCode find `node` (and OpenCode itself) only through directories a login shell adds. So a lead in a terminal whose `PATH` lacks those directories fails to spawn on those three, while other harnesses may still work. Compare `echo $PATH` in the lead's shell with a login shell's. A terminal manager that keeps a server, such as herdr, gives every terminal the environment its server started with, and an ordinary restart keeps it. The fix is a server restart with a fresh environment from a login shell, done by the person: stopping that server ends every session in it, so an agent never does. The machine note `~/.context/MACHINE/herdr.md` has the command. The same gap over SSH is handled by the recorded `PATH` ([saved machines](../machines.md#what-ssh-gives-a-command)).

## `work_task_dir_missing`

A work item's `task_dir` no longer exists (typically a worktree removed after merge) and the project-root fallback is missing too; normally a stale `task_dir` only warns and falls back. Restore the directory, reassign it with `meridian work start <slug> --task-dir <path>`, or pass `--task-dir` on the spawn. A running agent's `task` link falls back to the project root silently, since a link can't carry a warning; if an agent edited the project root instead of its worktree, `meridian work task-dir` still prints the recorded path ([work items](../state/work-items.md#checkout-pins)).

## "Spawn state quarantined"

The line names a spawn row this build can't read. Most are rows from 0.29 or earlier whose upgrade code was removed: v2 rows and rows from the early native-history build. Listings skip them and a direct read refuses them; nothing rewrites them. Repair them with the older build in that project, `uvx --from meridian-cli==0.29.15 meridian doctor`, and if this build had already built its history index, run `meridian session index rebuild --metadata-only` afterwards ([spawn launches](../state/spawn-launches.md#rows-this-build-cant-read-are-quarantined-not-guessed)). A quarantined row of any other shape still fails the index closed ([#530](https://github.com/haowjy/meridian-cli/issues/530)).
