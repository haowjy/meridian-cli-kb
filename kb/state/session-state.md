# Session state

A chat's native key names its harness, store and session; how it is bound and why it never silently changes is in [native session binding](native-session-binding.md). Contract: the source checkout's `src/meridian/lib/state/.context/CONTEXT.md`.

## `sessions.jsonl` is one global journal

All chats in a runtime append to one authoritative session journal; the SQLite indexes are disposable projections. Scoped reads avoid decoding unrelated chats but still read the whole file, so their I/O grows with project history ([per-operation cost](per-operation-cost.md)).

- **A prefilter may over-select, never under-select.** It can include extra rows but must not drop a row the decoded predicate selects. A multi-chat read is one pass: one scan per chat made bulk operations scale with chat count.
- **Shorten the holder, don't widen the wait.** A busy index must not answer from a stale projection that could omit a new spawn, so the fix for contention is shorter lock holds by writers, not a longer reader wait. Lock-free projection depends on newline-committed appends and atomic replacement by the only rewriter.

### Per-chat journals: chosen, not built

Splitting the journal per chat is the accepted fix for global scans and writer contention ([#418](https://github.com/haowjy/meridian-cli/issues/418)). The split must absorb writes from older builds without losing or duplicating events. It keeps append-only journals, because consumers read events; per-chat state files would add a derived schema and a read-modify-write on every update. A global offset index would keep the shared writer lock. Absorbing old writes on every read would add locking and deadlock risk, and ignoring them loses facts.

## Lineage belongs to the chat

Every ID-changing continuation—a `--fork` copy (`fork`), a `--from` handoff (`from`), or an in-process session switch (`moved`)—is recorded only on the newer chat's start event in `sessions.jsonl`, and later starts of that chat (`--continue`) preserve those fields. Nothing is written back into the ended chat. To find which sessions continued a chat (used when `meridian message` refuses a target; [messaging](../spawns/messaging.md#refused-messages-point-to-successors-never-forward)), Meridian reads the disposable history index, which is rebuilt from `sessions.jsonl` and indexes all three kinds for both primaries and spawns (contract: `src/meridian/lib/state/.context/history.md`).

- **`moved` is not recorded on `/resume` when the harness reports it.** Switching an open TUI to an older session with `/resume` opens unrelated work rather than continuing the previous chat. Claude's native `/fork` inside the same process records `moved` because that process left the old chat. Pi's exit record does not say how an observed session was opened, so a Pi `/resume` into a session Meridian never saw still counts as a move.
- **Cross-project and cross-machine boundaries.** Cross-machine `--from` is not recorded on the source machine: reading a remote session stays read-only, and a reverse pointer would turn a read into a write and break the rule that a remote call never reaches a third machine. A local `--from` across projects is recorded on the newer session only when the source chat has a [machine-wide ID](../launch/session-references.md#ids-are-machine-wide) (an older per-project ID could name a different chat in the new project). Python's per-project history index finds successors only within the same project; `meridian-next` (not released) indexes `from`, `fork`, and `moved` (`moved_from` on the journal line, recorded only when the CLI distinguishes a new conversation from `/resume`—so `/clear` after `attach --tui` is tracked too) across all projects on its machine-wide index ([delivery](../codebase/rust-rewrite.md#delivery-meridian-next), [messaging](../spawns/messaging.md#refused-messages-point-to-successors-never-forward)).
- **`session browse` is primary-only.** Its lineage view filters the shared index to `fork` and `from` edges between primaries, leaving out spawns and in-process `/clear` moves so the picker shows conversation branches ([session browse](../launch/session-browse.md)).

## A later start closes abandoned generations

A later accepted start of the same chat closes earlier unstopped generations in the replay fold. Without that, a generation abandoned by a crash blocks history capture forever. Capture takes liveness from actual owners instead: it defers while one can still write and retries when it stops. This depends on start writers holding the chat lock, so a new start proves the previous launcher released it. The fix repaired the fold rather than relaxing capture's check: a relaxed check hides wrong state while other readers still depend on it.
