# Spawn and chat references

A reference's shape decides whether it names a spawn (`pN`), a chat (`cN`), a selector or a native session ID. The grammar and per-command behavior are in meridian-cli `docs/spawning.md` ("Spawn references") and `src/meridian/cli/.context/CONTEXT.md`.

## One resolver; each command takes a projection

`parse_ref()` (`lib/core/refs.py`) is the one place a string becomes a kind, and `locate()` (`lib/ops/locate.py`) the one place a reference becomes a row. Every command that names one session to read, signal or resume goes through it, so they all take the same forms and fail with the same not-found and ambiguity errors. A command then takes the projection it needs (the run to act on, the session to resume, the transcript to read, the `--from` payload; the list is the module docstring of `locate.py`) and never classifies the string again. A new command that takes a session reference becomes one more user of an existing projection.

The projections differ on purpose, because they answer different questions with different miss rules: reading accepts an untracked native ID and history fallbacks, resuming refuses a session in another project and re-runs under `-C`, acting on a run names a chat's live occupant, and `message` refuses selectors and native IDs because an address names a session by ID, not by state. Two other shapes lost for that reason. A `SessionRef` type wrapping `locate()` would be a second name for what it already returns, and every caller would still need its projection. One resolved-session object carrying agent, chat, work item, transcript and resume data would have to compute, or fail, every projection for a command that needs one, and the miss rules would end up as flags on it.

A harness's own session ID that Meridian reads out of a file (`session log --file`) is never a reference: it goes through `locate_native()`, which skips `parse_ref()`. A transcript whose session ID is `inbox` or `p1` would otherwise be refused as a message address or bound to an unrelated spawn's record.

Some commands take an ID and match its text instead of resolving it, because what they name isn't a session row: `session archive` and `restore` name history records, which outlive the rows `locate()` reads; `telemetry --spawn` filters stored events, which also outlive rows; `spawn ack` and `collect --exclude` name entries in the caller's own owed list; `idle --session` is a harness hook's key. Others do it with no such reason: `spawn stats` (a chat ID, a typo or another project's ID prints zero runs and exits 0), `session relocate` (only a chat ID in the current project), and `spawn report search --spawn`, which resolves but lacks the `Target` marker, so `--spawn mini/p3` fails where `report show --spawn mini/p3` runs on `mini`. These three are inconsistencies, not choices; fixing each changes what an existing command accepts or prints, so it waits for the owner's approval.

## A located session keeps the project it was found in

`locate()` returns the runtime root and project root it found the session in, and for a claimed ID that is often not the project the command runs in. Every projection carries those roots on to whatever reads the session's rows, reports, children or config next. Dropping them and falling back to the invoking project's root is a whole bug class, not one bug: `session export --include-spawns` of a chat from another project listed no child reports because it scanned the invoking project's spawns, export from a directory with no Meridian state lost its metadata block, and an archived snapshot of another project's spawn was looked up under the invoking project's `history.archive.destination`. When a projection lacks the root, carry it; don't locate the same string a second time from the invoking project. Where no owning project is known, pass none rather than the invoking one.

A command Meridian prints for the reader to run follows the same rule. `command_for_reader` (`lib/machines/caller.py`) alone decides `-C`: it adds `-C <project>` unless the project is the one the command runs in and the user didn't name it with `-C`, `--project` or a claim's re-run, the only case where the reader's shell is known to be there. A hint about another project printed without it runs in the reader's project; a call site appending `-C` itself printed it twice once `command_for_reader` started adding it. The contract: `src/meridian/lib/machines/AGENTS.md`.

## A missing chat or spawn is an error

A missing tracked ID never falls through to an untracked native session: otherwise a mistyped chat ID could resume a different conversation. Untracked native IDs are accepted only where operating on a session Meridian never saw makes sense. Tracked references need an exact recorded binding ([native session binding](../state/native-session-binding.md)).

Reads may use historical fallbacks that resuming refuses: showing an old transcript is less risky than resuming the wrong session.

## A spawn names itself; a chat names its occupant

A spawn reference names that exact spawn, even when another run later occupies its chat. For spawn actions, a chat reference names the run currently occupying the chat, otherwise its own latest linked session, never a child. Resolving to the newest spawn in the chat's family could make `cancel` act on an unrelated child. Following a native `/resume` is best effort.

`--from` a chat uses that chat's transcript. `--from` a primary's spawn renders that session under its chat ID, with the named spawn's own status and report, so a handoff block reads the same whichever ID the caller passed.

## Chat IDs are the name Meridian speaks

Guidance, handoffs and `--from` blocks name a session by chat ID; spawn IDs are still accepted as input everywhere. A chat ID changes after Claude's `/clear`, and the messaging guidance already says so; the owner judged that warning enough, so Meridian builds nothing around `/clear` (no extra ID fields, no telling agents to pass spawn IDs instead).

## IDs are machine-wide

A spawn or chat ID names one session on the whole machine, so a bare ID works from any project and in `--from`, `spawn show`, `session log` or `meridian message` without `-C`. Issuing an ID creates its claim: a symlink under `~/.meridian/machine/ids/` that points at the runtime root the ID was issued for. A lookup is one `readlink`, and the symlink's exclusive create is the only authority on which numbers are taken. Mechanism and the allocation rules: the source checkout's `src/meridian/lib/state/.context/CONTEXT.md` ("Machine-wide IDs") and `src/meridian/lib/ops/.context/CONTEXT.md`.

A claim is not a registry. A registry of projects was turned down for [context sync](../context-sync.md), [telemetry](../telemetry.md) and [messaging](../spawns/messaging.md), each time because it has to be refreshed and can go stale. The allocator writes a claim once, as the act of issuing the ID, and nothing ever updates it: a pruned project leaves its claims pointing at nothing, which only records the numbers as used. The claim directory is an on-disk format, not a Python detail, so the [Rust rewrite](../codebase/rust-rewrite.md) ports it and has nothing to renumber.

Listing the running sessions of every project (`spawn list --global`) keeps no list of projects either. It opens each root whose lifetime lock a live session holds, which reads authority and adds no state, and also the roots of claims from the last two minutes, because a spawn reports running up to about half a second before its runner takes the lock; two minutes is a wide margin over that.

IDs issued before claims existed keep their numbers and still count per project. Those IDs are written into prompts, work documents and file names, and renumbering would break every such reference. An unclaimed ID below the lowest claim is looked up in the current project, so from another project it needs `-C <path>` or `--project <id>`, and from it a bare old ID can quietly name a different session. Above the lowest claim, an ID with no claim is no such ID. Project-qualified IDs (`meridian-cli/p41`) were passed over: they lengthen every ID, and a project ID is shared by every clone, so it still doesn't name one session across machines. On another machine, `<machine>/<id>` names a session ([machines](../machines.md)).

A name that works everywhere doesn't make sessions in different projects parent and child. Parent, owner, children, owed results and observation records stay inside one runtime root, and the caller's spawn ID counts as the caller only in its own root. Otherwise an old `p41` in one project, continuing a session in another, would become the parent there of a spawn that project's own `p41` never started. Toward another project a session is a sender, not a parent; `--continue` into another project re-runs itself under `-C`, so the launch gets that project's identity and the caller gets no child.

## Ownership starts with the session

Each session generation links to its spawn when it starts, and a run becomes the chat's owner only then: publishing ownership earlier would make every failed launch path undo it. The chat lifetime lock prevents simultaneous continues, and until the new session starts a chat reference still names the previous owner. An exact continue reserves its row against its target chat, so an early failure doesn't name the caller's conversation.

Linking at start replaced reader-side scans for missing links, which cost about 0.9 s per miss on a project with 2,750 spawns. Older chats that were never linked stay addressable by spawn ID.
