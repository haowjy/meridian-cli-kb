# Central hub

In the Rust rewrite, each machine's `meridian daemon` dials outbound over `wss://` to one central hub (a registry and untrusted relay), and locally trusted peers (approved out-of-band with `meridian hub trust`) speak end-to-end TLS 1.3 with `ML-DSA-87` keys inside hub-relayed circuits. This page holds the cross-cutting reasons behind that design and the external OS and proxy facts it rests on; wire details and directory contracts live in `crates/meridian/AGENTS.md` and `crates/meridian/src/hub/`. For Python Meridian's SSH peer forwarding, see [saved machines](machines.md).

## Why the hub does not distinguish a copied home from its original

Each daemon generates a fresh in-memory `instance_id` at startup. Reconnecting supersedes a stale socket cleanly, while repeated ping-pong between two running `instance_id`s for the same `machine_id` (a copied Meridian home directory) puts that machine into duplicate-identity quarantine until the hub owner runs `meridian hub unquarantine`.

When a home directory is copied, both homes share the same machine ID and signing key. If `meridian hub leave` revoked that key automatically, leaving from a copy would lock out an offline or asleep original — or a single machine whose stale socket is still open after a power loss — forcing every peer to re-trust the original with a new key.

Instead, `meridian hub leave` marks the machine as `left` without ending its key, and any later authenticated reconnect (`hello`) with that key restores it. The leaving home forgets its key and machine ID while keeping its chosen name, so rejoining creates a new identity that cannot collide with the original. Only `meridian hub revoke` ends a key, and only `meridian hub unquarantine` clears a duplicate-identity quarantine.

Tradeoff: revoked entries expire after 30 days, but `left` entries are kept indefinitely so an offline original can still reconnect without re-enrolling and being re-trusted by every peer. A stolen or given-away home therefore requires `meridian hub revoke` on the hub plus `meridian hub trust --remove` on each peer.

## Why the enrollment token never crosses the wire

A TLS-terminating reverse proxy (Cloudflare, Caddy, Tailscale) sees plaintext WebSocket frames, and `meridian hub join --token` on the command line is readable by other local accounts via `/proc/<pid>/cmdline` on stock Linux.

The joining machine derives `token_id` and `token_key` separately from the 32-byte secret via HMAC-SHA-256 and sends only `token_id` plus a per-connection `proof` (HMAC-SHA-256 with `token_key` over the signed `enroll` bytes, which bind the challenge nonce and the joining machine's identity). Neither derived value reveals the other, so a proxy or eavesdropper learns nothing that can enroll another key. To avoid exposing the secret in command arguments, `meridian hub join` reads it from a no-echo prompt or stdin when `--token` is omitted.

## Post-quantum TLS on the hub leg vs. between machines

- **Daemon-to-hub leg accepts hybrid `X25519MLKEM768`:** Probed with TLS 1.3 offering one post-quantum group at a time, `cloudflare.com` and `caddyserver.com` accept `X25519MLKEM768` and refuse `SecP256r1MLKEM768`, while `login.tailscale.com` accepts both. Accepting `X25519MLKEM768` keeps standard reverse proxies working while still refusing classical-only handshakes.
- **Peer-to-peer uses TLS 1.3 with raw `ML-DSA-87` keys and `ML-KEM-1024`:** Running standard TLS 1.3 (`TLS_AES_256_GCM_SHA384`, no resumption) over relayed circuits instead of encrypting messages to a static per-machine key gives forward secrecy (a stolen device key cannot decrypt earlier traffic recorded at the hub), ordering and replay protection, and lets each machine keep only one permanent signing key. The tradeoff is that any other client speaking this protocol needs a TLS library supporting raw `ML-DSA-87` keys and `ML-KEM-1024`.

## Why times cross the protocol as durations

Laptops and VMs routinely drift by hours (a VM eight hours ahead turns a two-hour `meridian hub drain --retire-at` into ten hours on peers). All protocol timestamps cross the wire as relative durations in seconds until or since an event, and each machine converts using its own clock.

## OS boundaries for user services and home repair

- **Linux logout without lingering:** `user@.service` uses `KillMode=mixed`, so logging out tears down the user slice and kills the daemon and any running agent shims, even when detached with `setsid`. Meridian warns on `meridian hub join` and `meridian hub status` with the `loginctl enable-linger` command rather than enabling lingering itself, because lingering keeps all of the user's background processes alive after logout, not only Meridian's.
- **Windows ACL repair and links:** `icacls /T` follows directory junctions and symbolic links even when `/L` is passed, changing permissions on files outside the Meridian home several levels deep. When Meridian refuses a home directory whose ACLs allow other accounts, the repair commands it prints walk directories without following links via PowerShell before calling `icacls` per directory, and begin with `takeown` in an administrator terminal when another account owns the home.
