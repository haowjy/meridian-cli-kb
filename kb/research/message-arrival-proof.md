# Message Arrival Proof by CLI

What proves that a coding CLI has persisted an incoming message so it survives process death (`SIGKILL`), both for headless spawns and for interactive TUIs.

Measured on 2026-12-28 on Linux (and macOS for headless Claude and Codex) against Claude Code 2.1.358, Codex 0.180.0, Pi 1.12.0 (plus Pi 1.10.0 RPC mode on Windows for named pipes), `agy` 1.6.4, and OpenCode 2.6.7. `SIGKILL` leaves the OS page cache intact, so these results cover process crashes rather than power loss. Recheck after upgrading any of these CLIs.

## Headless spawns

An accepted response (`queued`, `turn/start` reply, `turn/steer` reply, Pi's response) or an execution-start event (`started`, `turn/started`, `message_start`) does **not** prove the CLI saved the prompt, except on OpenCode.

| CLI | Does not prove persistence (saved / tries on `SIGKILL`) | Proves persistence (saved / tries on `SIGKILL`) | Notes |
|---|---|---|---|
| Claude Code 2.1.358 | `queued` (0/10), `started` (0/20 new, 0/20 resumed, 0/20 joined), `init` (0/10), events of an already-running reply (0/20) | First model event of a reply that began (`message_start`) after `started` for that ID (20/20 on real API), or `result` (40/40, covers failed API calls) | Real-API margin only; see below |
| Codex 0.180.0 | `turn/start` reply (0/20), `turn/steer` reply (0/13), `turn/started` (0/20 new, 0/20 resumed), events of a running reply (0/20) | `item/started` of the `userMessage` item carrying our `clientId` (20/20 new, 20/20 resumed, 20/20 joined; 40/40 with an instant local model) | Same on Linux and macOS |
| Pi 1.12.0 | Accepted (0/10), `agent_start` (0/10), user `message_start` (0/5) | User `message_end` (Pi writes synchronously there) or first model event (5/5) | `message_start` is milliseconds before the write |
| `agy` 1.6.4 | Before `init` (0/12), `init` (0/10) | `user_input` step (10/10) | |
| OpenCode 2.6.7 | — | Accepted in inbox (10/10), `session.inbox.delivered` (5/5) | Accepted messages stay in the inbox until withdrawn |

ACP agents were not probed for persistence timing; adapters treat the first activity after a prompt as arrival.

### Claude Code details

- **Model call starts before disk write.** For a starting message, Claude emits `queued`, `started`, and `init`, sends the API request around `init`, and writes the transcript about 0.1 s later. Against an instant local fake model, killing at the first model event lost 40 of 40 messages and at the first tool call lost 20 of 20. Against the real API, network latency gave at least a 0.37–0.49 s margin (20/20 saved on Linux and macOS). A fast local model or gateway answering within 0.1 s breaks this rule.
- **Failed model calls emit no `stream_event`.** A 400 error produces `queued`, `started`, `init`, a synthetic `assistant` error line, `result`, and `command_lifecycle cancelled`, with the message saved (40/40 at `result`). Counting `result` avoids resending a saved message after a failed call.
- **Joined messages.** Claude admits a mid-turn message at a tool boundary; a message sent during streamed text waits for the next turn (`result` arrives before its `started`). Events of the already-running reply prove nothing (0/20).
- **`CLAUDE_CODE_EAGER_FLUSH=1`** (undocumented environment variable, tested with the local fake model) moves the starting-message write to at or before `init` (60/60 saved at `init` and first model event), but does not cover joined messages (16/20 saved on Linux, 10/20 on macOS).
- **Exact post-death transcript check.** If a process is confirmed dead, the transcript is exact: a starting message is `type: "user"` with our `uuid`, and a message joined at a tool boundary is `type: "attachment"` (`attachment.type: "queued_command"`) with `attachment.source_uuid`. Searching for message text is wrong: Claude writes the text with no ID into a `queue-operation` record even when the message is lost (42 cases).
- **Early-killed new conversations cannot resume.** A new Claude conversation killed before persistence fails resume (`No conversation found`, 30/30) even if its `.jsonl` file already exists. A new Codex thread killed early leaves either no rollout (`no rollout found`) or an empty rollout (`failed to read session metadata`).

### Closing pipes vs. `SIGKILL`

Closing stdin, stdout, and stderr without `SIGKILL` let Claude finish the turn and save in every trial. Codex exited in about 0.3 s and saved most starting messages (4/6 right after stdin write), but lost steered messages answered by `turn/steer` (1/13 saved during a tool, 0/7 during text). Closing pipes followed 20 ms later by `SIGKILL` still lost 20/20 Codex messages at the `turn/start` reply (5/8 saved on resumed threads).

## Interactive TUIs (chats)

Probed on Linux against real TUIs in tmux (same CLI versions as above) to measure arrival proof, submit-vs-Enter races, and held-message injection that preserves the prompt cache.

| TUI | Arrival proof | Held-message path (preserves cached prefix) | Key traps |
|---|---|---|---|
| Claude Code 2.1.358 (mod) | First `session.append` (`door: "response"`) in that turn, or `turn.complete` | Mod `prompt.submit` hook when `origin.kind == "composer"`; proven by `session.append` (`door: "hook-context"`) | `turn.start` precedes disk write (0/8 saved up to +69 ms; 5/5 from +86 ms). `/clear` or `/resume` moves a queued submit into the new session. Esc on a running turn drops queued submits and blocks later submits until the user sends input, but "no" at a permission prompt does not stop a queued submit. Mod has no socket API and needs a child relay (`$.process.open`). |
| Pi 1.12.0 (extension) | Delivery ID present in `ctx.sessionManager.getEntries()` at `context`, `agent_settled`, or `session_shutdown` | `before_agent_start` returning `{message}` | `message_end` extension handlers run *before* Pi writes the entry (0/20 saved on `kill -9` in `message_end`; 20/20 at `context`). Between Enter and `agent_start`, `isIdle()` is true and the box is empty: if any `input` handler awaits, an offer accepted in that gap drops the user's prompt (5/5 lost); noting user input synchronously in an early-loaded `-e` `input` handler avoids this. `/reload` is refused during a run, so reloads do not leave deliveries unknown. Windows named pipes (`net.createConnection`) work on Pi 1.10.0. |
| `agy` 1.6.4 (hooks and `send-message`) | Hook injection: end of the step's text in `transcript_full.jsonl` at `PostInvocation` or `Stop` (steps under 48,000 bytes; 60,000 is cut). Outside send: row in transcript. | `PreInvocation` hook (skip compaction: `lastUserInput == "/compact"` with no following `CHECKPOINT`) | `agy agentapi send-message` wakes an idle TUI or joins a running turn while leaving drafts intact, using `ANTIGRAVITY_LS_ADDRESS` and `ANTIGRAVITY_CSRF_TOKEN` (exposed only in `run_command` shells, not hooks or MCP). Accepted `send-message` calls persist in `brain/<id>/.system_generated/messages/` across `kill -9`, Esc, and `/quit`, so a missing transcript row does not prove non-arrival. Sending to a non-focused conversation runs off screen; `presence/<conversation>.lock` held by the `agy` PID identifies the focused conversation. A read-only transcript silently drops appends while the DB keeps the text, so a missing hook row proves non-arrival only when the file opens, is at least as long as at handoff, and contains a later row of the same execution (`PLANNER_RESPONSE` or `ERROR_MESSAGE`). |
| Codex 0.180.0 (`app-server`) | `userMessage` item with our `clientId` (same as headless) | Proxy fills `additionalContext` (`untrusted`, one key per message) on the TUI's prompt; proven in rollout file (no wire event) | `turn/start` joins a turn the user just started (18/41 TUI races, 60/120 two-client races) and returns the user's turn ID. `thread/queue/add` followed immediately by `thread/queue/delete` is atomic "start if idle" (0/161 races joined; `deleted: true` means not started, `deleted: false` means started). Wait about 250 ms after `turn/completed`: the TUI sends Tab-queued user messages 2–6 ms after completion, which a queue entry otherwise beats. Leftover queue entries persist across restarts and run automatically on plain `codex resume`. |
| OpenCode 2.6.7 (HTTP server) | `session.inbox.delivered` with our message ID | `synthetic` with `resume: false` and a `description`, posted only while idle | Both `delivery: "steer"` and `delivery: "queue"` join an execution the user just started (7/55 and 8/55 TUI races); only a gate proxy serializing TUI and daemon requests prevented joins (0/62). `resume: false` does not hold during a running execution: posted mid-turn, it triggers another model call inside that execution. The TUI attaches with `opencode --server <url>` and `OPENCODE_PASSWORD` (there is no `opencode attach` subcommand). |

Neither Codex nor OpenCode exposes an unsubmitted draft to another client, and in both TUIs an approval prompt raised by an injected turn captures keys the user is typing (`y`, Enter).
