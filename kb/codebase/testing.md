# Testing

See the source checkout's `tests/AGENTS.md` and `tests/.context/CONTEXT.md` for test rules and helpers. Synchronize on the condition the assertion observes: persisted state and in-memory API state can lead one another. A runner may still write after its harness exits; wait for every writer before removing a spawn directory. Patches in the test interpreter do not reach child interpreters. A test helper is bound by the same read restrictions as the code it tests. A test mode needs a positive assertion that it reached subprocesses, or a silently disabled mode produces better-looking results; at `sitecustomize` time `sys.argv[0]` is `-m` for `python -m`, so gating instrumentation on the entry-point name misses those children. Running real builds and probes: [verifying changes](verifying-changes.md).

## Race tests must go red against the split implementation

A race test is evidence only if it fails against plausible broken interleavings. A free-running lock/read test missed one broken order in 20 runs; explicitly coordinating the interleaving made the failure reproducible. Use a controlled seam when the race window is too small to hit reliably.

## Stateful simulation finds protocol-ordering bugs code review misses

When an adapter has to rebuild state after a dropped connection from replies and events arriving on separate connections, hand-written tests and code reviews find broken event orders one at a time. A stateful property test against a simulated server — generating random server actions, out-of-order event and reply arrivals, disconnects, clock regressions, interrupts and permission answers — finds whole classes of ordering bugs automatically.

- **Check invariants after every step, not only once quiet.** End-of-run comparisons miss wrong intermediate states, such as a session reported idle while a background job's result is still on its way into the next execution.
- **Keep the simulation faithful to real server quirks.** Add each server quirk (such as OpenCode's location-wide MCP forms with `sessionID: "global"` that outlive a parent execution, backward wall-clock steps in timestamp-prefixed IDs, or HTTP 400 rejections) to the simulator before fixing the adapter, so the test reproduces it.
- **Prove every guard by removing it.** If deleting a recovery rule causes no failure at high case counts, either the rule is needless or the simulator does not exercise the order it guards against.

How `meridian-engine` runs these (`crates/meridian-engine/tests/recovery/`): the source checkout's `crates/meridian-engine/AGENTS.md`.

## Cold index builds inside a test deadline: a flake class

Cold index construction once consumed a descendant query's two-second deadline, producing unknown instead of blocked. Build before starting the query deadline; some tests also warm the index to keep setup out of their own wall-clock bounds. See [portable history](../state/portable-history.md#indexes).

Fake time does not eliminate a real deadline in a polling helper; scheduler starvation can still fail the test. Synchronize on the event and investigate product behavior before attributing a timeout to the test.

A process shim must stay alive to receive the input its real counterpart expects; otherwise a connection test races the shim's exit. A fake executable must become observable before teardown, since process creation doesn't prove the shim ran: for argument logging or fixed output, a POSIX `sh` shim and a bounded wait for its observation avoid racing interpreter startup.

## Bounded waits in Rust tests

Wait helpers in `crates/meridian/tests/support/` and `crates/meridian-engine/tests/support/` cap subprocess line reads, exits, and command runs at two minutes and report what was waited for at the caller's line (`no line within` or `still runs`), rather than relying on a whole-job CI timeout that hides where the hang occurred. In `meridian-engine` tests, an expired wait aborts the test binary because blocking pipe reads cannot be woken.

One rare Rust CI failure remains unexplained and didn't reproduce under load: an unreachable daemon in `remote_spawn::a_spawn_runs_once_and_reports_once_whatever_is_killed_and_nobody_waits_for_ever`. Keep the CI log if it recurs, and add no product workaround without a captured fault.

**A test that hangs now and then can be a product fault that only slow machines meet.** The hang of `agy_chats::a_prompt_that_agy_saves_after_its_hook_brings_the_person_back` was one: `agy` goes on without its hook after half a second, and a client that was late never heard of that turn (fixed in #1576). About 37,000 repeats on a loaded machine had not shown it. What did was making the suspected orders happen from outside: `SIGSTOP` on a process that the test itself started, and `SIGCONT` once the other side has moved on. That needs no delays in the product's code.
