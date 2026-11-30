# Saved machines

Any command runs on a saved machine as if typed there: `meridian <command> --machine <name>`, or a reference `<name>/<id>` that says where the command runs, such as `meridian spawn cancel minibox/p12` or `meridian message minibox/c2041 "…"`. Its output streams back as it arrives; the exit status comes back too (255 becomes 254 so SSH failures stay distinct). The command surface is in meridian-cli `docs/commands.md` ("Machines"); the call, its failure split, the caller's limits and the recorded `PATH` are in the source checkout's `src/meridian/lib/machines/AGENTS.md`; where `main` decides to forward and what commands declare are in `src/meridian/cli/AGENTS.md`; the identity file, the saved list and their locks are in `src/meridian/lib/state/.context/CONTEXT.md`. This page holds the reasons that span them.

## Plain SSH, peer to peer

The owner chose plain SSH between peers: no Meridian daemon listens for other machines, there is no shared key file, and Tailscale is one way to be reachable, not a requirement. There is no ping and no held-open link, so a call either works or says the machine can't be reached. The model is herdr's saved machines (an SSH target saved under a name and reached with plain `ssh`), copied without depending on herdr. The list of machines lives in Meridian, not in [meridian-comms](ecosystem.md#meridian-comms), which calls the same commands on each saved machine and needs no link of its own.

Each call is a new connection. Measured from a Linux desktop to a Mac mini on the same tailnet, a new connection took 0.22 s and a read about 0.63 s, small against meridian-comms' 30 s poll, so nothing reuses connections. SSH's own reuse (`ControlMaster`) would leave an `ssh` connected after Meridian exits; a user who wants it sets it in `~/.ssh/config`, and Meridian's calls use it.

The other side runs `meridian machine run`, with the request on stdin and nothing the user typed on the remote command line, so no remote shell parses it. That is also why a call isn't a plain `ssh host meridian …`: that would put typed words on a remote command line, and the caller couldn't tell a command that was never sent, which is safe to run again, from one that may have run. `machine run` prints a ready line before it reads the request, and an acceptance or refusal after checking it. No written request bytes, or an explicit refusal, means nothing ran; a lost acceptance can leave a command running. `machine run` reads the default `~/.meridian`, because a command run over SSH doesn't read a `MERIDIAN_HOME` set in a shell profile.

## Any command crosses

The owner asked for one rule with no restrictions: with `--machine` naming another machine, run the command there; otherwise run it here. A list of the commands that may cross, each forwarding from inside its own handler, was tried first and dropped: every new command needed a decision about the list, each forwarding call site carried its own copy of several duties (finding the machine, checking the caller's role, reading stdin, a time limit, what a lost answer means), and starting, continuing or cancelling an agent on another machine still meant logging in there.

The reasons the list had are each covered by a general rule instead:

- **The result has to come back.** `spawn wait`, `spawn show` and `spawn report show`, each with `--machine M`, bring it back, and a forwarded `--bg` spawn prints the `spawn wait` that waits for it, because nothing tells the caller when it finishes.
- **A command run over SSH has no project.** It runs in the project its IDs name, or is refused ([below](#a-command-there-has-no-project-unless-something-names-one)).
- **A session's reach must not grow by going through another machine.** Its limits go with the command ([below](#the-caller-is-as-bound-there-as-here)).
- **A stream has the command's lifetime.** Foreground spawns and long-running commands stream over SSH without an hour limit or an output cap. On a dropped connection the receiver watches stdout for hangup, not stdin EOF: a command may have finished reading input and still be working. It hangs the child's group up, waits for shutdown and cancels a foreground spawn. `--bg` is the form that survives a drop. Any command a person types with all three standard fds on a terminal and no session variables uses terminal attachment, which is what lets a primary launch and `session browse` cross.

The decision is made once, in `main`, after parsing and before anything is prepared. Forwarding from inside a handler ran after bootstrap, autosync and repairs had already run on the calling machine, for a command that ran elsewhere.

Options cross as typed unless they name the caller's words: `--prompt-file` and `--reason-file` carry their text, not a file to open on the receiving machine. A relative path beside a remote `-C` or `--project` is ambiguous and asks for an absolute path instead. `-f` prefers the receiver's own path, then the same file in its copy of a named context, then an absolute-path copy labelled with its source machine. Relative references never fall back to a copy: the caller cannot know the receiver's task folder, and guessing can send the wrong file silently. A work-context lookup waits for a proved join; kb and other named contexts need no join. Other paths, including `-C` and `--config`, remain the receiver's. The caller can already run anything on it through SSH with the same keys, so refusing an option such as `--yes` or `--harness` protected nothing; what bounds a session is its limits.

### Only a target reference moves the command

A reference says where the command runs only when the command acts on that session: `spawn show`'s IDs, `session log`'s reference, `message`'s address, `--continue` and `--fork`. Those are marked `Target` on the parameter. A reference the command resolves while running here stays plain. `spawn --from M/p1` takes context from a session there and must not move the spawn. `inbox offer`'s session is plain because the offer runs on the machine that holds the message and tells a session elsewhere with an ordinary cross-machine message ([offer](inbox.md#an-offer-grants-nothing-and-runs-where-the-message-is)). The marker sits where the parameter is declared, so a new command decides it once, where it names its arguments. `Carried` marks caller-authored files, separately from `Stdin`, whose `-` reads here. One forwarding module reads all markers; the command-tree lint checks that markers are textual and catalog descriptors cover the registered tree in both directions. Carried texts travel through an unnamed descriptor, not a named staging folder or an environment variable (one variable has a much smaller limit than the request). Re-entry retains it; harnesses and background workers do not.

### A person's terminal crosses, not the harness

A person typing with all three standard fds on a terminal and no session variables gets a
terminal on the saved machine. Primary harnesses and session browse run entirely there;
only the screen, keys and window size cross. This keeps harness sign-in, native sessions
and Codex/OpenCode loopback backends together on that machine. A pipeline or a Stdin
parameter `-` uses streams instead: text input must not also be the command's keyboard.

The PTY launcher holds early keys through the handshake and restores the local terminal
when SSH is reaped. On the receiving side, the command owns the foreground process group,
so Ctrl-C reaches it rather than machine run. Closing the connection sends SIGHUP to the
command's group; its unreaped leader keeps the group ID safe until escalation. Only TERM
and COLORTERM cross, with a checked character set and a terminfo fallback; the recorded
PATH stays in use because a login shell may not find OpenCode.

### Reading another session's context

A plain session reference is read on the machine in front of its ID, even when the command itself runs elsewhere. The same context reader resolves a local ID with `locate()` or asks the named machine for that same context; it returns the session's machine, kind, project and work-item facts without exposing its transcript. This keeps commands such as `spawn --from` and `inbox offer` from maintaining separate local and remote lookup paths. A bare ID always means the command's machine; it is never searched across peers, since machine-local counters can collide. A request sent from another machine may make this one read to a third machine, but cannot forward an action or make a further hop.

### Joining an inherited work item

An inherited work item crosses machines only when its identity is proved, not because a slug happens to match. The source provides its project, work-root path, slug and a git commit. The joining machine attaches only if that project's work root is the same clone and contains the commit; it syncs once and checks again if needed. Otherwise the launch proceeds without an inherited item and explains why. A typed `--work` remains an explicit choice of the destination machine's copy. See [work items](state/work-items.md#joining-a-work-item-across-machines).

### Startup preparation is not the command's effect

Startup requirements do not say whether a command changes state: `message` delivers and
`spawn wait` consumes a report unless given `--no-observe`. Delivery uncertainty follows
what the command does, not what startup prepares. A read-only startup path cannot make a
lost message safe to repeat.

### A command there has no project unless something names one

A command run over SSH starts in the user's home directory, and that directory's project is never the one the caller meant. Run there as typed, a write would create state for that home directory. So a command that takes a spawn or chat ID runs in the project the ID's [claim](launch/session-references.md#ids-are-machine-wide) names, with no `-C`: `spawn cancel M/p1`, `message M/c2041` and `spawn --continue M/p1` find their project the way `--continue` already found it locally, by re-running under `-C <that project>`. A command that needs a project and names none (`spawn`, `work start`, `init`) is refused with "add `-C <a path on that machine>` or `--project <id>`". An ID issued before claims, or a selector such as `@latest`, fails instead of finding a different session in the wrong project.

The refusal and the re-entry run in `main` on the machine called, before bootstrap. A guard where every command resolves its project (`lib/ops/runtime.py`) can't do it: a read resolves a claimed ID by its claim only when no project is current, so refusing "no project" there would refuse exactly the reads that work, and a write has already created state in the home directory before any reference is resolved.

A project is shown beside an ID in listings and message headers, never typed as part of a reference ([why](launch/session-references.md#ids-are-machine-wide)). To name a project there, `--project <id>` is carried as typed and the machine called finds its own folder for that ID, since paths differ from machine to machine ([choosing by ID](state/project-identity.md#choosing-a-project-by-its-id)).

### The caller is as bound there as here

A sandboxed or nested session's `meridian spawn` and `meridian message` already run outside its sandbox on its own machine, bounded by its spawn depth and its caller boundary (spawn capability, sandbox and network floor). The command it sends carries the same limits, so doing the same on another machine with the user's SSH keys adds no new kind of reach, and Meridian needs no separate rule for sandboxed callers.

- **The limits are the variables `env_registry` marks `caller_limit`.** `machine run` installs whatever the mark lists, so adding a limit is one registry entry, and there is no second list to fall out of step. A limit it can't read refuses the request: dropped, it would leave the command less bound than its caller.
- **Depth continues from the caller's, and the lower `max_depth` of the two machines binds,** so a child can't reach deeper by calling a machine configured more loosely.
- **The session's kind comes from its spawn record on the calling side, not its environment,** as it does locally: a child can't claim to be a primary across machines any more than here. The inbox decides on the far side who may take from that kind, so a child can't `inbox take` on another machine.
- **The caller boundary gets the far machine's own PID namespace.** The caller's means nothing there, and with none, the check for "inside the launcher's sandbox" answers "can't tell", which would add the hint that the caller may be inside its sandbox to every message and inbox error there.
- **Run locally from a session, `machine run` refuses.** A real call arrives over SSH with no session variables, so a request piped in where they are set is a local process's word and could claim any caller or shed any limit. The refusal is a guardrail, not the boundary ([sandboxes](permissions/sandbox-projection.md#the-boundary-is-the-list-the-rest-are-guardrails)).
- **An `@` address is refused on the machine called.** A command arriving from another machine carries no session variables, and the people program reads that as a person at a terminal who may post, so a child that may not post could post by going through another machine ([messaging](spawns/messaging.md#people-go-to-a-program-the-user-names)).

These limits travel with the typed caller in request v3. An unknown caller field or limit
refuses the request rather than running a command with a dropped bound. The v2 receiver
keeps older callers' meaning until 0.31; v1, which trusted a role check on the calling side,
is no longer read.

## What SSH gives a command

SSH gives a command the system `PATH`. Harness installers add their directories to `PATH` in shell startup files, often below the line that returns early for a non-interactive shell, so a command sent over SSH doesn't find the harness a person at a terminal there would. So when a person types `meridian` at a terminal (human output, stdin and stdout both terminals, no session variables, not inside a project's virtual environment), Meridian records that `PATH`, and a command sent from another machine runs with it. Only a person's command records. Recording every run would let an agent's `PATH`, or a worktree's `uv run`, decide where a later forwarded command finds its harness. With no record, a launch that finds no harness says to type `meridian` once in a terminal there; `machine status` lists which harnesses each machine's `PATH` has. `ssh -t host meridian …` passes every one of those tests, so it replaces the record with SSH's bare `PATH`, and commands sent there find no harness until a `meridian` typed in a login shell records it again ([#1185](https://github.com/haowjy/meridian-cli/issues/1185)).

Probed on the owner's machines:

- On the Linux desktop (homebox) and the Mac mini (minibox), SSH's `PATH` lacks `~/.local/bin`, so no harness was found until a typed `meridian` recorded the terminal's `PATH`. On the Raspberry Pi, SSH's default `PATH` already found `opencode`.
- On macOS over SSH the login keychain is locked (`security show-keychain-info` says "User interaction is not allowed"), but `claude` reports `loggedIn: true` and got an account answer, and `codex` ran a spawn to success. Whether a full Claude turn completes there over SSH is unconfirmed: the probe's account was at its usage limit.

## A machine's ID and its name

Every comparison between machines compares a 12-hex-character ID, written once to `~/.meridian/machine.json` and never changed, because a new ID makes every machine that saved this one refuse it. The name is how the ID is written in `<machine>/<id>`. It is computed once from the login and hostname and stored, because on macOS the hostname can change by itself (a Bonjour conflict turns `minibox` into `minibox-2`), and a name recomputed on every call would rename the machine under every peer. After that only `machine rename` changes it, keeping the old names so a reference written with one still means this machine.

Every machine saves another under that machine's own name, with no local label. A message says who sent it as `<machine>/<chat>`, and the receiver replies to that, so both sides have to agree on the name; the ID is what keeps them agreeing after a rename.

The identity has its own file. In `config.toml`, which people sync between machines, it would give two machines one name. In `machines.json`, the saved list a user might copy to another machine, it would travel. Inside `~/.meridian/machine/`, beside the ID claims, it would be lost with that directory, and deleting that directory is meant to be recoverable: the claims are seeded again from the runtime roots, but a lost ID can't be. Because it sits under `get_user_home()`, a different `MERIDIAN_HOME` is a different machine.

## One protocol before the streams

The caller sends only request v3. Supporting an older request as a fallback would require
every new capability to decide whether it needs v3, and terminal mode must be chosen before
the ready line reveals the receiver's versions. A machine without v3 is refused before any
request byte; update it before calling it. The receiver keeps the v2 path separately until
0.31 for older callers and refuses unknown v3 fields instead of silently losing meaning.

Only internally issued reads and messages buffer output with deadlines and caps. Forwarded commands
leave the bytes to SSH after acceptance, so a long generation needs neither a fixed hour
limit nor a Meridian framing protocol. A silent network drop can remain unnoticed by the
receiver while its TCP connection stays open; the near-side error names how to list, resume
or cancel the session without claiming it already stopped.

### A project crosses by identity, not by path

An unnamed project follows the caller's committed project ID to the saved machine's one
main checkout, after any Target session's owning project. The folder path itself cannot
cross: worktree names and branches need not match between machines. Reads use the main
checkout, but a launch whose task folder is in a linked worktree needs an explicit
`--task-dir` there (a folder in no project, or a subfolder of a main checkout, is not refused). This includes a task folder inherited from a session or work item;
`--task-dir .` makes choosing the receiving main checkout deliberate.

A printed launch remains the person's command, even across machines. Its script stays on
the receiving machine with that command's PATH, and its SSH line uses the target saved on
the caller. This lets Antigravity stay person-started without making the person reconstruct
the launch. [Antigravity](harnesses/agy.md) explains that boundary.
