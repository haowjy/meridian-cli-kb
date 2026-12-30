# Central hub

**Only in the Rust build**, which isn't in use ([the Rust rewrite](codebase/rust-rewrite.md)): each machine's `meridian daemon` dials outbound over `wss://` to one central hub (a registry and untrusted relay), and locally trusted peers (approved out-of-band with `meridian hub trust`) speak end-to-end TLS 1.3 with `ML-DSA-87` keys inside hub-relayed circuits. Wire details and directory contracts live in `crates/meridian/AGENTS.md` and `crates/meridian/src/hub/`. For Python Meridian's SSH peer forwarding, see [saved machines](machines.md).

## Why the hub does not distinguish a copied home from its original

Each daemon generates a fresh in-memory `instance_id` at startup. Reconnecting supersedes a stale socket cleanly, while repeated ping-pong between two running `instance_id`s for the same `machine_id` (a copied Meridian home directory) puts that machine into duplicate-identity quarantine until the hub owner runs `meridian hub unquarantine`.

When a home directory is copied, both homes share the same machine ID and signing key. If `meridian hub leave` revoked that key automatically, leaving from a copy would lock out an offline or asleep original, forcing every peer to re-trust the original with a new key.

Instead, `meridian hub leave` marks the machine as `left` without ending its key, and any later authenticated reconnect (`hello`) with that key restores the machine's active registration. The leaving home forgets its key and machine ID while keeping its chosen name, so rejoining creates a new identity that cannot collide with the original. Only `meridian hub revoke` ends a key, and only `meridian hub unquarantine` clears a duplicate-identity quarantine.

Tradeoff: revoked entries expire after 30 days, but `left` entries stay in the hub registry indefinitely so an offline original can still reconnect without re-enrolling and being re-trusted by every peer. Because leaving does not end a key, a stolen or given-away home requires `meridian hub revoke` on the hub plus `meridian hub trust --remove` on each peer.

## Why the enrollment token never crosses the wire

A TLS-terminating reverse proxy (Cloudflare, Caddy, Tailscale) sees plaintext WebSocket frames, and `meridian hub join --token` on the command line is readable by other local accounts via `/proc/<pid>/cmdline` on stock Linux.

The joining machine derives `token_id` and `token_key` separately from the 32-byte secret via HMAC-SHA-256; the hub stores only `(token_id, token_key)` and never the secret. On `enroll`, the joining machine sends only `token_id` plus a per-connection `proof` (HMAC-SHA-256 with `token_key` over the signed `enroll` bytes, which bind the challenge nonce and the joining machine's identity). `token_id` does not reveal `token_key` and `proof` is bound to that one connection and identity, so a proxy or eavesdropper learns nothing that can enroll another key. To avoid exposing the secret in command arguments, `meridian hub join` reads it from a no-echo prompt or stdin when `--token` is omitted.

## Post-quantum TLS on the hub leg vs. between machines

- **Daemon-to-hub leg accepts hybrid `X25519MLKEM768`:** Probed with TLS 1.3 offering one post-quantum group at a time, `cloudflare.com` and `caddyserver.com` accept `X25519MLKEM768` and refuse `SecP256r1MLKEM768`, while `login.tailscale.com` accepts both. Accepting hybrid `X25519MLKEM768` keeps standard reverse proxies working while still refusing classical-only handshakes.
- **Peer-to-peer uses TLS 1.3 with raw `ML-DSA-87` keys and `ML-KEM-1024`:** Running standard TLS 1.3 (`TLS_AES_256_GCM_SHA384`, no resumption) over relayed circuits instead of encrypting messages to a static per-machine key gives forward secrecy (a stolen device key cannot decrypt earlier traffic recorded at the hub), ordering and replay protection, and lets each machine keep only one permanent signing key. The tradeoff is that any other client speaking this protocol needs a TLS library supporting raw `ML-DSA-87` keys and `ML-KEM-1024`.

## Why a trusted sandbox starts nothing on other machines by default

A sandbox is there so that work in it can't touch your own machine. If its agents could start agents on the desktop, whoever took over the sandbox could run programs there. So they can only look and send notes, unless the desktop's owner sets `hub.sandbox_may_spawn`. The existing limits (`hub.remote_access`, `hub.remote_sandbox_ceiling`) couldn't do this, because they hold for every machine and would stop the owner's laptop too.

## Why `hub trust --all` asks once about a list

The hub may show a machine of an attacker's. `--all` therefore lists each machine with its fingerprint, warns, and sends back exactly what it showed: ID, name and key. The daemon refuses whatever the hub changed meanwhile. The name counts too, since a machine is addressed by it later. No option skips the question; a script trusts one machine with `--fingerprint`.

## Why times cross the protocol as durations

Laptops and VMs routinely drift by hours (a VM eight hours ahead turns a two-hour `meridian hub drain --retire-at` into ten hours on peers). All protocol timestamps cross the wire as relative durations in seconds until or since an event, and each machine converts using its own clock.

## Why remote spawns use a random start key instead of handles

Handles (`p7`) are counted per machine, so restoring a machine from a backup reuses them, and when a machine's owner continues a thread after a remote assignment ends, the owner's new work keeps the same handle. If two machines named a remote spawn by its handle, a late message, cancel, or state update could land on the owner's newer work or report that work as the old spawn's.

Instead, every cross-machine operation for a remote spawn names it by the random key of its start and by nothing else. Before a machine's owner starts a new process in a thread that ran for another machine, the daemon snapshots how the remote start stood so only that snapshot goes out as its report or in answer to a reconnect check (`remote.known`), and requests aimed at the finished start are refused with `superseded`. A cancel or reconnect check for an unknown start returns `never_started` and records that key in memory as refused so a late `remote.start` never runs, while transient or per-machine capacity refusals return `not_now` without recording a refusal so the caller retries later.

## Why remote state updates carry a target sequence and general lists omit local threads

`remote.report` carries both intermediate state news while a spawn runs (pushed when it begins waiting for a permission or resumes) and the final report when it ends. Meanwhile, the asking machine sends `remote.known` after either machine reconnects or restarts, and `meridian live` queries `thread.list_summary` on demand over separate circuits. Arrival order therefore does not show which state is newer, and a slow list response could overwrite a fresher status or resurrect a finished spawn.

Each `ThreadState` carries a monotonic `sequence` assigned by the target daemon. On each new connection, the asking machine resets its last-seen sequence for that target so a restarted or restored target's first word wins rather than losing to a higher number from before the restart. The asking machine also drops any row from another machine's general list (`thread.list_summary`) whose start already has a local thread here. Only the final `remote.report` ends the thread on the asking machine; intermediate news is never journaled.

## Why remote spawns run under the target's login-shell environment

Forwarding the caller's environment would leak credentials and secrets across machines, while a user-service daemon's own environment lacks user `PATH` entries. For a remote launch (and locally when a sandboxed agent starts a child spawn), the target daemon looks up the user's login shell in the OS user database and runs it with a minimal clean base environment to capture the target's `PATH` and tools without forwarding caller secrets. Tradeoff: programs added only in interactive shell startup files (such as `.zshrc`) are not found on `PATH`—an owner can name them with `--program`, whereas a sandboxed agent cannot pass `--program` or `--arg` and needs them in login-shell startup files (`.profile` or `.zprofile`).

## Why cross-machine sandboxed grants require a confirmed `project.id`

When a sandboxed agent starts a child spawn on another machine, its filesystem grants travel as relative paths under `project_root` (never local absolute paths), matched on the target by `project.id` in `meridian.toml`. Because a `workspace-write` agent can edit `meridian.toml`, it could change `project.id` to point a remote child spawn at a different project on another machine. Once a `workspace-write` agent has worked in a checkout, a new or changed `project.id` blocks sandboxed agents in that checkout from spawning on other machines, and blocks remote sandboxed agents from spawning into that checkout. Confirmations are tracked per machine, so the owner must confirm (with `meridian-next config confirm`, or inline during a terminal launch in that checkout) on every machine whose checkout's `project.id` changed (see `docs/sandboxing.md` and `crates/meridian/.context/launch-inputs.md`).

## OS boundaries for user services and home repair

- **Linux logout without lingering:** `user@.service` uses `KillMode=mixed`, so logging out tears down the user slice and kills the daemon and any running agent shims, even when detached with `setsid`. Meridian warns on `meridian hub join` and `meridian hub status` with the `loginctl enable-linger` command rather than enabling lingering itself, because lingering keeps all of the user's background processes alive after logout, not only Meridian's.
- **Windows ACL repair for `hub/device.key` and private home:** `icacls /T` follows directory junctions and symbolic links even when `/L` is passed, changing permissions on files outside the Meridian home several levels deep. When Meridian refuses a home directory whose ACLs allow other accounts to read private files such as `hub/device.key`, the repair commands it prints walk directories without following links via PowerShell before calling `icacls` per directory, and begin with `takeown` in an administrator terminal when another account owns the home.
