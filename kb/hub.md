# Central hub

Reasons behind cross-cutting choices in the Rust central hub (`meridian hub`) and the external OS and proxy facts they rest on. Wire details and directory contracts live in `crates/meridian/AGENTS.md` and `crates/meridian/src/hub/`. For Python Meridian's SSH peer forwarding, see [saved machines](machines.md).

## Why the hub does not distinguish a copied home from its original

When a Meridian home directory is copied, both homes hold the same machine ID and signing key. Guessing which home is the original — from whether a second instance is connected, was recently driven out, or was previously unquarantined — locks out the original whenever it is offline or asleep when the copy leaves: revoking the shared key forces every peer to re-trust the original. The same heuristic also misfires on a single machine that loses power and reconnects while the hub still holds its old socket, or that was once unquarantined and later leaves for good.

Instead, `hub leave` marks the machine as left without ending its key, and any later valid `hello` with that key restores it. The leaving home forgets its key and machine ID while keeping its chosen name, so rejoining creates a new identity that cannot collide with the original. Only `hub revoke` ends a key, and only `hub unquarantine` ends a duplicate-identity quarantine.

Tradeoff: `left` entries do not expire after 30 days like revoked tombstones, or an offline original could be lost; and a stolen or given-away home requires `hub revoke` on the hub plus `hub trust --remove` on each peer.

## Why the enrollment token never crosses the wire

A TLS-terminating reverse proxy (Cloudflare, Caddy, Tailscale) sees plaintext WebSocket frames, and `--token` passed on the command line is readable by other local accounts via `/proc/<pid>/cmdline` on stock Linux.

The joining machine derives `token_id` and `token_key` separately from the 32-byte secret via HMAC-SHA-256 and sends only `token_id` plus a per-connection `proof` (HMAC-SHA-256 with `token_key` over the signed `enroll` bytes). Neither derived value reveals the other, so a proxy or eavesdropper learns nothing that can enroll another key. Omitting `--token` prompts without echo or reads one line from stdin.

## Post-quantum TLS on the hub leg vs. between machines

- **Hub leg accepts hybrid `X25519MLKEM768`:** Probed with TLS 1.3 offering one post-quantum group at a time, `cloudflare.com` and `caddyserver.com` accept `X25519MLKEM768` and refuse `SecP256r1MLKEM768` (`login.tailscale.com` accepts both; `github.com` refuses both). Accepting `X25519MLKEM768` keeps standard reverse proxies working while still refusing non-post-quantum handshakes.
- **Peer-to-peer uses TLS 1.3 with raw `ML-DSA-87` keys and `ML-KEM-1024`:** Running standard TLS 1.3 (`TLS_AES_256_GCM_SHA384`, no resumption) over hub-relayed circuits instead of custom encrypted envelopes gives forward secrecy (a stolen device key cannot decrypt earlier traffic recorded at the hub), ordering and replay protection, and one permanent key per machine instead of two. The tradeoff is that any other client speaking this protocol must have a TLS library supporting raw `ML-DSA-87` keys and `ML-KEM-1024`.

## Why times cross the protocol as durations

Laptops and VMs routinely drift by hours (a VM eight hours ahead turns a two-hour `drain --retire-at` into ten hours on peers). Sending `retires_in`, `seen_ago`, and `ago` as seconds until or since lets each machine convert using its own clock.

## OS boundaries for user services and home repair

- **Linux logout without lingering:** `user@.service` uses `KillMode=mixed`, so logging out tears down the user slice and kills the daemon along with its `setsid`'d agent shims. Meridian warns on `hub join` and `hub status` with the `loginctl enable-linger` command rather than enabling lingering itself, because lingering changes the user's whole account.
- **Windows ACL repair and links:** `icacls /T` follows directory junctions and symbolic links even when `/L` is passed, changing permissions on files outside the Meridian home several levels deep. Repair commands walk directories without following links (via PowerShell) before calling `icacls` per directory, and start with `takeown` in an administrator terminal when another account owns the home.
