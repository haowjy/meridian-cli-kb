# Claude

Claude sessions share a store for a config root. Selecting the newest file or a similar directory slug can select another concurrent conversation; Meridian uses the recorded store and exact ID ([native session binding](../state/native-session-binding.md)). Messaging a Claude primary goes through its cross-session inbox ([messaging](../spawns/messaging.md#claude-primaries-use-claudes-cross-session-inbox)).

## Reading transcripts

Tracked reads use the recorded store and ID, independent of the caller's working directory. A missing store is unbound rather than a reason to search ambient roots.

## TUI trampoline

A `/tui fullscreen` successor inferred from prompt history is diagnostic only. A nearby unrelated chat can satisfy the same prompt check, so it cannot prove ownership or replace the entry binding. Resuming Claude in print mode to probe it was rejected because it performs model work and is not deterministic.

## Launch-owned SessionStart journal and current chat

Claude's launch-owned observations distinguish the entry session from later TUI switches. A switch updates the current chat without rebinding the entry; a later continuation selects that current chat and checks its exact transcript. An observed session may not have a readable transcript yet. A disabled hook, full journal or killed launcher can leave a switch unobserved; the last accepted observation remains authoritative. See the source checkout's `src/meridian/lib/launch/native_run.py`.

The journal reader accepts only the launch nonce and child PID, preventing a nested Claude from publishing into its parent's run. It advances its cursor after each durable observation: advancing the entire batch first could lose a switch, while replaying already published observations could transiently rewind the current chat.

## The spawn's prompt-cache TTL follows its mode

Meridian sets `CLAUDE_CODE_PROMPT_CACHE_TTL=5m` for a non-interactive spawn whose effective mode is `subagent`: its profile says `mode: subagent`, or it has no profile or no `mode` ([effective mode](../launch/launch-system.md#effective-mode-decides-lifetime-and-spawning)). Claude counts `claude -p` as a main conversation, so on a subscription a short-lived agent would otherwise write the pricier one-hour cache; no quota saving has been measured, and the price is a rebuild for a child that waits past five minutes.

A spawn whose profile says `mode: primary` gets no override and keeps whatever its environment or Claude resolves, an hour in subscription usage. These roles orchestrate for hours and idle past five minutes waiting on children, and a wake after the TTL re-caches the whole context: one 2.4-hour orchestrator spawn rebuilt it 13 times, 3.25M tokens. The TTL keys on `mode` rather than a second profile field because `mode` already marks the long-lived roles ([effective mode](../launch/launch-system.md#effective-mode-decides-lifetime-and-spawning)). Keepwarm pings can't help a spawned orchestrator either: idle automation runs only for primaries ([idle notifications](../spawns/idle-notifications.md#primaries-only)), so the cache lifetime is the only lever there.

Claude reapplies its `settings.json` environment after launch, so an entry there decides the value in either case. Settings and precedence: meridian-cli `docs/harness-integration.md#claude-prompt-caching`; provider lifetimes: [retention research](../research/prompt-cache-retention.md).

## Waits are a small share of Claude usage

Every Claude transcript on homebox over 28 days to mid-November 2026 (6,435 sessions) put cache rebuilds after a wait at 3–4% of input-side usage and cache reads at 80%. Each turn re-reads the whole context, so usage follows turn count times context size: 45% of spend was on responses carrying 200k tokens or more, and the weeks that hit the weekly limit were the weeks with the most responses, mostly from coders. A change to cache lifetimes or waits can't move the weekly limit much; fewer turns or smaller contexts can. Compacting earlier is the open lever: Claude's `autoCompactWindow` is set to 500,000 for the large models, and a profile's `autocompact_pct` sets a spawn's threshold, but whether an earlier threshold saves usage once the compaction and the lost context are counted is unmeasured.

At API prices a five-minute cache write costs 1.25× input and a one-hour write 2×, so moving every spawn to the hour would cost about 2.8% more overall. How the subscription's weekly limit weighs the two writes is unknown, and it decides whether the forced five-minute TTL above should exist.

In five-minute spawns, 979 of 1,237 rebuilds came from a foreground command (a test run, a `sleep` loop) blocking past the TTL. Capping foreground commands doesn't fix this:

- `BASH_MAX_TIMEOUT_MS` is a hard limit. A command Claude can't move to the background (anything starting with `sleep`) is killed at it, and an agent told "max 4 minutes" wrapped its own 12-minute verification in `timeout 235`, killed it and started over.
- `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` (undocumented) moves a command to the background without killing it, and a command up to about nine minutes then returns to a warm cache. It pays only if the agent takes fewer than about five responses between the move and the command finishing, since each costs a tenth of the context; spawned agents took 7–11, mostly polling, and re-ran the moved command 9% of the time. Meridian doesn't set it; homebox's `~/.meridian/config.toml` sets it to 270,000 ms under `[env]` as a local trial, kept only if measured agents average under five responses per move.

## No profile field reaches a native Claude subagent

Claude launches its own subagents, under `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL`. A profile that Mars emits as a native agent never passes through a Meridian launch ([native agent emission](../mars/package-management.md#targets)), so no profile field sets its cache lifetime: a long-lived native subagent keeps the five-minute default and rebuilds after an idle gap. Routing the role through Meridian is what makes a launch-time policy reach it.
