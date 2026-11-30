# Compatibility between builds

Different Meridian builds share state: a long-running primary survives an upgrade, and synced configuration reaches machines on different versions. The policy itself is in meridian-cli `docs/releasing.md#compatibility-and-versioning`; this page holds its reasons.

## New builds read old data; old builds refuse new data

A deprecation lasts one minor release: long enough for machines sharing configuration to upgrade, short enough to bound compatibility code. Refusing unknown data stops a default substituted on parse failure from looking valid and later overwriting the original. Scripts consume JSON output fields, so removing one is a compatibility change too.

## Removing a reader sends users to the older build

When a deprecation ends, the upgrade code goes with it: the new build no longer migrates that shape, so it doesn't carry a second reader nobody exercises. The data it can no longer read stays on disk, is skipped in listings with one line naming the repair, and is refused on a direct read; the repair is the previous minor's own `doctor`, run before upgrading. Reintroducing an upgrader would undo the removal, and refusing the whole store would make an untouched project unusable. A disposable index rebuilds in a new namespace, because a projection the older build cached could keep showing an upgraded copy of a row the new build refuses. The upgrade note names the exact command ([spawn launches](spawn-launches.md#rows-this-build-cant-read-are-quarantined-not-guessed)).

## A machine call sends only the newest request

Between machines, a new caller sends only its newest request version and refuses a receiver that lacks it before writing any request byte; the receiver keeps reading the previous version for one minor release. A fallback to the older request would need every new capability to decide whether it can run without it, and a person's terminal call picks its mode before the receiver says which versions it reads. The cost is that a machine must be updated before a newer one can call it ([saved machines](../machines.md#one-protocol-before-the-streams)).

## Integer format versions only where another build reads

A version field nobody checks promises handling that doesn't exist, so it is deleted. Mars's `requires-meridian` check when the environment version is absent is unresolved ([mars-agents #178](https://github.com/haowjy/mars-agents/issues/178)).

## Readers learn a version one release before writers write it

An older reader rejects a field whose version it doesn't know; shipping the reader first keeps the new writer from breaking it.

## Version checks guard decisions and mutations, not blind appends

A blind append interprets no prior rows, so checking every existing row adds no safety and costs a full read per append (0.25 s at 40,000 rows). Legacy checks are scoped to the affected chat, so one unsupported row doesn't block every command.

## Rebuildable indexes

An index's file name carries every input format it depends on, forcing a rebuild when any interpretation changes. Rows in an unsupported format version are skipped and recorded, so later sessions stay reachable instead of the index freezing at the first unknown row. A row that fails validation is different: it is quarantined, and can still fail the index closed until doctor migrates it ([portable history](portable-history.md#open)). See [portable history](portable-history.md#indexes).

## Idle state treats an unknown file as absent

Idle files are short-lived. Refusing one after an upgrade would disable idle handling; treating it as absent loses at most the current stretch.
