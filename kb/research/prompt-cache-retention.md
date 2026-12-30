# Prompt-Cache Retention by Harness

How long each harness's provider keeps the prompt cache warm while a session
sits idle. Antigravity's section has its own date. Checked 2026-10-08 against Codex CLI `rust-v0.161.0`, OpenCode
`v1.18.34`, Pi 1.1.0 and the OpenAI and Anthropic prompt-caching docs. Pi's
`openai-codex`, `xai` and `deepseek` providers, and the ChatGPT backend, were
checked 2026-10-13; the backend's idle window was probed 2026-10-14.

**Cache policy depends on authentication and provider, not a universal idle
TTL.** Project-provided evidence from 2026-10-20 records indefinite retention
and cache hits on resumption for signed-in Codex and Work. API-key use is
separate: supported Responses API models offer a 30-minute default or a
12-hour option. Neither is the rationale for Meridian's child-completion
window or caller wait checkpoint.

Meridian's fixed 1800-second signed-in Codex idle warning is a known divergence,
tracked separately in [#707](https://github.com/haowjy/meridian-cli/issues/707).
The completion handshake does not change idle-warning policy. Do not infer
third-party clients' guarantees merely from their sharing an authentication
endpoint; their applicability still needs checking.


| Harness | Idle retention by default | Can the user extend it? | Source |
|---|---|---|---|
| Claude Code | 1 h or 5 min, chosen per request bucket (main conversation vs. everything else). Each transcript cache write records `ephemeral_1h_input_tokens` or `ephemeral_5m_input_tokens`, so the TTL can be read from the transcript instead of assumed. | `CLAUDE_CODE_PROMPT_CACHE_TTL` (env, Claude Code 2.1.242+) or the `promptCacheTtl` setting chooses the main-conversation TTL; `claude -p` counts as a main conversation, 1 h by default on subscription usage. Built-in subagents use `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL`. | Claude Code transcripts; [Claude Code prompt caching](https://code.claude.com/docs/en/prompt-caching#choose-the-ttl-yourself) |
| Pi | **5 min** (short retention) on Anthropic. Other providers differ; see [Pi providers](#pi-providers). | `PI_CACHE_RETENTION=long` → Anthropic `cache_control.ttl: "1h"`, OpenAI `prompt_cache_retention: "24h"`. Not on the `openai-codex` provider: Pi 1.1.0's `openai-codex-responses.js` sends only `prompt_cache_key` and ignores the variable. | Pi `docs/environment-variables.md`; `packages/ai/test/cache-retention.test.ts`; installed Pi 1.1.0 |
| Codex CLI | Signed-in Codex: indefinite retention on resumption per the OpenAI statement. API-key sessions follow the API contract. | No Codex retention setting was found in the inspected `rust-v0.161.0` schema; API capability is not proof of a CLI setting. | OpenAI statement; inspected Codex source |
| OpenCode | Anthropic: **5 min**. It sends `cache_control: {type: "ephemeral"}` without a `ttl` (`packages/llm/src/cache-policy.ts:40-41`). OpenAI-compatible routes get no inline cache hints and rely on provider defaults. | No built-in config key. The internal `CachePolicy.ttlSeconds` needs caller or plugin code. | `anomalyco/opencode` at `v1.18.34` |

## OpenAI retention, which Codex inherits

This is the **public OpenAI API** contract (API-key auth):

| Models | Default | Option |
|---|---|---|
| GPT-5.6 and later | `prompt_cache_options.ttl: "30m"` by default | `"12h"` in the Responses API; these are minimum lifetimes, not deletion deadlines |
| Earlier models (`gpt-5.5`, `gpt-5.4`, `gpt-5.1-codex*`, `gpt-5-codex`, `gpt-4.1`, …) | Depends on the organization: `24h` without Zero Data Retention, `in_memory` (about 5–10 min idle, up to 1 h) with ZDR | `prompt_cache_retention: "24h"`: usually about 30 min, up to 24 h; no separate cache-write charge |

API lifetime options rechecked 2026-10-21: [OpenAI prompt-caching guide, cache lifetime](https://developers.openai.com/api/docs/guides/prompt-caching#cache-lifetime).

### ChatGPT backend (Codex and Pi's `openai-codex`)

ChatGPT-auth Codex sessions and Pi's `openai-codex` provider call
`https://chatgpt.com/backend-api`, not the public API. OpenCode's `openai`
provider reaches the same backend when it authenticates with a ChatGPT account
(OAuth), as it does on this machine. **The 30-minute GPT-5.6 TTL above is not
established for this endpoint.**

- The backend caches automatically. Cache affinity comes from the Responses
  `session-id` header and `prompt_cache_key` (OpenAI Codex `codex-rs/core/src/client.rs`).
- It rejects the public API's cache controls. The Codex issue tracker records
  `Unknown parameter: 'prompt_cache_retention'` on
  `chatgpt.com/backend-api/codex/responses/compact`
  ([openai/codex#17809](https://github.com/openai/codex/issues/17809)), and
  `prompt_cache_options` is reported unsupported as well.
- The OpenAI statement establishes indefinite retention for
  signed-in Codex and Work. It does not by itself establish the same contract
  for every third-party client using this endpoint.
- Pi's 5-minute WebSocket idle expiry on this provider is connection pooling,
  not cache lifetime.

The former 1800-second estimate must not be used as signed-in Codex's cache
contract. Earlier third-party-client probes did not establish a TTL: the Pi
run had unexplained misses, and the OpenCode run reused prefixes between
sessions, confounding idle duration. They do not override the signed-in
product statement or settle its applicability to Pi and OpenCode.

#### Measured idle window (2026-10-14)

A new third-party-client measurement needs distinct
prefixes or serial runs so one request cannot refresh another gap's entry.
See [this discussion of the OpenAI statement](https://www.reddit.com/r/codex/comments/1xb9prz/caching_upgraded_massively/). The signed-in product statement was
not independently reverified during this capture; the API options above were. Meridian's operational choice is
[completion hold](../spawns/completion-hold.md).

**Measured 25 December 2026, signed-in Codex 0.180.0 (`gpt-6.1-terra`, low):** 16 of 16
conversations hit after idle gaps of 4, 10, 25, 35 and 60 minutes (four each from 25 up), and
resuming in a new process read the same cache as a process kept open. Nothing past 60 minutes was
run. Real history on this machine showed about 75% hits at 30 to 60 minutes, so this is a good
night, not a guarantee.

## Antigravity

Checked 2026-11-23 against `agy` 1.5.15, its changelog, the antigravity-cli issue tracker
and the owner's own `agy` transcripts; the controlled probe below ran on 2026-11-24 on `agy` 1.5.16. `agy` sessions run Gemini models through Google's
own backend, not the public Gemini API.

**No published TTL, and the window moves with server changes.** `agy` has no cache
setting and its changelog through 1.5.15 never mentions a lifetime; its cache-related
entries only keep the prompt's start stable between calls (fixed load order for rules and
skills, tool declarations kept across compaction).

Neon is `gemini-4-neon`, run at effort levels (Medium, High, XHigh) that cache differently.

- Before 18 Nov one user measured about 98% hits on Neon, including one after a
  212-second gap.
- On 18 Nov a server-side regression cut Neon's window to about 25 seconds, start of call
  to start of call: 85% hits within 15 s, 34% at 30–60 s, near 0 past 2 minutes, measured
  independently on Linux, macOS and Windows. Gemini 4 Hydrogen kept about 90% at the same
  gaps ([antigravity-cli#1665](https://github.com/google-antigravity/antigravity-cli/issues/1665)).
- On 21 Nov a server change enlarged Neon's cache pool. Afterwards Neon High reached 84%
  and Medium 80%, while XHigh reached 45% and alternated between 0% and 99% on calls
  12–51 s apart, which looks like calls landing on servers that don't share a cache rather
  than a short TTL ([antigravity-cli#1720](https://github.com/google-antigravity/antigravity-cli/issues/1720), open).

**Since the 21 Nov change, Neon holds across idle gaps of at least 25 minutes.** One
of the owner's `agy` conversations on 23 Nov (264 model calls over five hours) hit the
cache on every call after an idle gap: 18 calls after 3–8-minute gaps on Neon Medium, 7
after 15-minute gaps and 4 after 19–25-minute gaps on Neon High, each 96–99% of input
cached once the conversation had grown past its first few calls. The misses were the
conversation's first call, one call 90 seconds in whose cause the transcript doesn't show,
and the first call after a switch from Medium to High: a model switch starts a new cache.
No gap longer than 25 minutes was seen, so the window's upper end is unknown, and this is
one conversation on one account; XHigh's split-server misses (above) were not tested.
Read hits from the transcript's `source: MODEL` lines: `cache_read_tokens` is the cached
part and `input_tokens` the uncached rest.

**The window depends on the model: Neon Medium held past an hour of idle, flash-low did not.**
A controlled probe ran two TUI sessions side by side on one Google AI Pro account, each a
~57k-token conversation, warmed with a call 51–53 s after the last, then left idle 55 minutes,
prompted, and left idle 65 minutes more. Neon Medium hit 96% on both returns, the same share
as the warm call. `gemini-3.8-flash-low` missed completely on both (0 of ~57k cached, the same
prefix as its warm call), so its window lies somewhere between 53 seconds and 55 minutes. The
65-minute Neon gap follows the 55-minute call, which would have refreshed the entry, so it is
not one 120-minute wait; Neon's upper end is still unknown. One run each, on one account.

**On 25 December it held about 10 minutes, not an hour.** Separate ~40k-token conversations
on `agy` 1.6.4 with `gemini-4-neon-high`, each left idle once and resumed: hits 2 of 2 at 4
minutes, 2 of 2 at 10, 1 of 4 at 25, 0 of 4 at 35 and 0 of 4 at 60. At 30 minutes, 2 of 3
resumed conversations and 1 of 3 kept-open ones hit, so keeping `agy` open doesn't keep its
cache. A miss reads nothing, and 5 of 56 calls within a minute of the last one also missed fully
or partly. One account, one night, High only: Medium, which held in November, was not rerun.
Plan on 10 minutes and treat the November figures as an older server state.

**2026-12-20..26 audit across 567 real `agy` sessions (23,493 Gemini calls):** natural
non-reminder cache hit rates stayed 87–90% through 20 minutes and ~79% through 30 minutes
(human returns 86–99% through 30 minutes). The 600 s / `warn_minutes = 3` default triggered
premature 7-minute `compact-now` compactions.

Meridian reads the session's latest model from its transcript at each turn end and estimates
30 minutes (1800 s) for Gemini models and 5 minutes (300 s) for everything else;
`[harness.agy.idle] ttl_seconds` overrides it for every model (meridian-cli
`docs/harnesses.md`, "Idle notices and keepwarm"). `agy` defaults `warn_minutes` to 5 (warning
at 25 minutes on Gemini) and `compact_min_tokens` to 200,000. The `gemini-3.8-flash-low` miss
above is shorter than the Gemini estimate.

## Anthropic retention, which OpenCode and Pi inherit

The default `ephemeral` cache lives 5 minutes. `ttl: "1h"` extends it to an
hour at a higher cache-write price
([Anthropic prompt-caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#what-is-the-cache-lifetime)).

## Pi providers

Pi routes each provider through a shared adapter, so `PI_CACHE_RETENTION=long`
can change the outgoing payload without changing the provider's cache. In the
table, "unknown" means the provider publishes no usable idle TTL. It does not
mean the provider has no cache.

| Provider (model seen) | Caching | Documented lifetime | Effect of `PI_CACHE_RETENTION=long` |
|---|---|---|---|
| `anthropic` | `cache_control` | 5 min, or 1 h with `ttl: "1h"` | Sends `ttl: "1h"` |
| `openai` | Automatic prefix cache | See [OpenAI retention](#openai-retention-which-codex-inherits) | Sends `prompt_cache_retention: "24h"` (usually about 30 min) |
| `openai-codex` (`gpt-6-astra`) | Automatic, ChatGPT backend; Pi sends only `prompt_cache_key` plus affinity headers | Unknown ([ChatGPT backend](#chatgpt-backend-codex-and-pis-openai-codex)) | None; the Codex adapter never reads the variable |
| `xai` (`grok-4.7`) | Automatic prefix cache, through Pi's OpenAI Responses adapter; `prompt_cache_key` from the session ID | **Best effort, no TTL.** Entries "can be evicted at any time due to server load or restarts" ([xAI prompt-caching FAQ, 2026-05-10](https://docs.x.ai/developers/advanced-api-usage/prompt-caching/best-practices)) | Pi adds `prompt_cache_retention: "24h"`, which xAI does not document; no evidence of a 24 h xAI cache |
| `deepseek` (`deepseek-flash`) | Automatic disk cache, on for everyone, through Pi's OpenAI Chat Completions adapter | **Best effort, usually a few hours to a few days**, then cleared ([DeepSeek context caching](https://api-docs.deepseek.com/guides/kv_cache/)) | Pi adds `prompt_cache_key` and `prompt_cache_retention: "24h"`; DeepSeek lists both as "Not supported" on its Responses API, so no DeepSeek TTL follows |

Pi sources: [`providers/xai.ts`](https://github.com/earendil-works/pi/blob/main/packages/ai/src/providers/xai.ts),
[`providers/deepseek.ts`](https://github.com/earendil-works/pi/blob/main/packages/ai/src/providers/deepseek.ts),
[`providers/openai-codex.ts`](https://github.com/earendil-works/pi/blob/main/packages/ai/src/providers/openai-codex.ts),
[`api/openai-responses.ts`](https://github.com/earendil-works/pi/blob/main/packages/ai/src/api/openai-responses.ts),
[`api/openai-completions.ts`](https://github.com/earendil-works/pi/blob/main/packages/ai/src/api/openai-completions.ts),
[`api/openai-codex-responses.ts`](https://github.com/earendil-works/pi/blob/main/packages/ai/src/api/openai-codex-responses.ts).

## Does a package change break an open session's cache?

These results come from changing installed skills and agents under open sessions and checking the next turn's cache reads. They were measured on 2026-12-29 with Antigravity 1.6.5, OpenCode 2.6.7, Pi 1.12.0 and Claude Code 2.1.358, in a scratch project, by spawn p26974.

| App | What breaks the cache |
|---|---|
| Antigravity | A changed skill description, or an added skill. For an agent that can spawn subagents, also any agent's description, or an added agent. The same holds while the session runs and after `--continue`. |
| OpenCode | A change to the body of its own agent, unless Meridian's prompt override supplies that body. Other agents' descriptions break it partly. |
| Pi, Claude Code | Nothing tested. |

- **Cost:** each break costs one fully uncached turn. After that the cache is warm again.
- **What doesn't break it:**
  - rewriting a file with identical bytes;
  - a change that only appends to what the app already sent.

Meridian 0.46 acts on this. A launch started by hand asks before changing installed packages while another session in the project is still warm. It also reads, from each app's definition in `lib/harness/`, whether that app loses its cache on a skill or agent change. See `docs/reference/configuration.md` "Package updates at launch".

## Meridian policy

See [idle TTL detection](../spawns/idle-notifications.md#cache-ttl) and [idle notifications](../spawns/idle-notifications.md) for Meridian's use of these facts, and [Claude's spawn TTL](../harnesses/claude.md#the-spawns-prompt-cache-ttl-follows-its-mode) for the one policy Meridian sets from them.

## Does the compaction request read the cache?

A compaction is cheap only when its request shares the session's cached prefix.
That depends on how the harness builds the request, not on the provider.

| Harness | Compaction request | Measured cache read |
|---|---|---|
| Claude Code | normal request plus an appended instruction | warm: ≈ `0.1·C + 20k` uncached (Haiku probes; 19.3k uncached on a real primary) |
| Codex | V2 remote compaction appends `CompactionTrigger` to the normal prefix | warm: c ≈ 0.114 (n = 160 local rollouts) |
| OpenCode 2.x | session system prompt, tool snapshot and older native messages (all but the newest 15,000 tokens), then the summary instruction | warm: 93–99.8% of input cached (11 rows with usage, `openai` and `opencode-go`) |
| OpenCode 1.x | compaction agent, empty system prompt, no tools, history flattened into one user message | cold: about 0% on every provider (109 rows, 2026-02 → 2026-10) |
| Pi (1.2.0) | own `SUMMARIZATION_SYSTEM_PROMPT`, no tools, conversation in one user message, `cacheRetention: "none"`, fresh routing id | cold: c = 1 on `openai-codex` |

OpenCode 1.x and 2.x store compactions in different tables (`message` versus `session_message`). Pi’s in-context compaction is tracked at [pi#10577](https://github.com/earendil-works/pi/pull/10577).

## Does a fork read the parent's cache?

Probed 2026-12-27 on Linux (Claude Code 2.1.358, Codex 0.180.0, OpenCode 2.6.7, Pi 1.11.0, `agy` 1.6.4, Grok 1.0.104) by comparing a fork's first model call against a plain resume of the same warm parent.

| Harness | Fork mechanism | First-turn cache | Why |
|---|---|---|---|
| Claude Code | `--resume <id> --fork-session` | **cache hit** (whole parent, including mid-tool-call forks and headless forks of a TUI chat: 62,824 / 65,842 tokens on 2.1.358 Haiku even without the TUI's hooks and MCP server) | Replays the conversation's recorded prompt snapshot (`--system-prompt-snapshot`, default on) and appends changes (cwd, effort, deferred MCP tools, date) at the end; a cache miss occurs when the snapshot is disabled, the tool list changes (for example with `ENABLE_TOOL_SEARCH=false`), or the TUI switched models with `/model` without Meridian knowing |
| OpenCode 2.6.7 | `POST /api/session/:id/fork` (and `opencode acp` `session/fork`) | **cache hit** (matches resume) | Copies history with the same prefix; no per-session cache key splits it |
| Codex 0.180.0 | `thread/fork` (saved) | **cache miss** in all probes, for both spawn and chat forks (at most the system and tool prefix was cached: e.g. 8,832 / 15,150 tokens) | Sends the new thread ID as `prompt_cache_key`, `session-id` and `thread-id`. A local proxy that rewrote all three fields to the parent's ID produced a cache hit. Ephemeral forks (`ephemeral: true`) reuse the parent's key and get a cache hit, but are not saved or resumable |
| Pi 1.11.0 | `--fork` / RPC `clone` / `fork` | **cache hit** on DeepSeek; new cache key on `openai-responses` | DeepSeek caches by prefix; Pi's `openai-responses` adapter sets `prompt_cache_key` to the new session ID (OpenAI hit rate not measured live) |
| Antigravity (`agy` 1.6.4) | `agy acp` `session/fork`, TUI `/fork` | **cache miss** (0 cached on first call; cache hit from second call) | Cause not established |
| Grok 1.0.104 | ACP `_x.ai/session/fork` | **partial miss** (median 10,240 cached vs 21,376 on resume; 11,497 uncached vs 113) | Cause not established |

## Pi cache warming

Pi 0.86.0 added cost-aware prompt-cache warming (`cacheWarming`: `off`,
`streaming` (the default), or `idle`). A refresh replays the last request with
`maxTokens: 1`. It does not conflict with Meridian's idle timeline today:

- With the default `streaming`, warming stops when the agent run settles.
- Pi warms only models whose catalog declares a `promptCache` lifetime. In Pi
  1.2.0 the OpenAI and `openai-codex` entries declare none, so they are never
  warmed. Anthropic declares 300 s and 3600 s.
- With `idle`, refreshes are scheduled at 90% of the TTL but stop at a fixed
  30-minute idle horizon. Under the `PI_CACHE_RETENTION=long` Meridian sets,
  the first refresh would fall at 54 min, so it never fires.
- A refresh emits none of the events Meridian's extension listens to.

Only a short-retention Anthropic Pi session with `cacheWarming: idle` could
get warmed past Meridian's schedule, which would make its warning premature.
If Pi starts declaring OpenAI lifetimes, or a user adds `modelOverrides.promptCache`,
re-check this. The lightest fix would be for the Pi extension to pass the
effective warming decision into `idle arm`.

Recheck this page when Codex, OpenCode, Pi or `agy` releases a new version, when a
provider changes its cache-lifetime docs, or when signed-in product guarantees
are clarified for third-party clients.
