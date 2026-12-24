# Launch bundle

Mars resolves package content, routing and portable tool policy into a launch bundle; Meridian applies the returned policy and composes its own prompt from the selected profile, loaded skills and per-run context. Mars owns capability-to-native tool names; Meridian owns harness permission mechanisms ([tool permissions](../permissions/tool-permissions.md)). Field handling: the source checkout's `src/meridian/lib/launch/bundle_adapter.py` and `docs/reference/agent-profile.md`.

## Every field is applied, reported or deliberately unread

A silently dropped field makes a profile look like it works when it doesn't. So each bundle field is applied, reported as unsupported, or left unread with a stated reason in `bundle_adapter.py`. The bundle's precomposed prompt and scaffold slots are deliberately unread so there is one instruction surface; per-run prompt files stay with Meridian.

## Added instructions

`append_instructions` is text a person or package adds to the prompt for every run, a model, an agent, or an agent on one model. Mars works out which texts apply, in the shared schema crate, so Meridian Flow gets the same answer through WASM; Meridian only places them. How to set it: `docs/reference/agent-profile.md`, "Your own instructions".

- **Matching text to a model shares one path with approval and sandbox.** Three attempts at a cleverer match for text (by resolved model, one entry per file, one name per run) each let a run take another alias's looser permissions. So an agent's entry named by alias applies only when that alias is launched, though a full model ID names the same model; the gap is mars-agents #615. A change there needs its launch bundles compared with the last release.
- **A model alias's own text follows the model that runs,** by alias or full ID, since it grants nothing.
- **A changed text must be sent to a resumed Codex thread.** Codex ignores new `developerInstructions` on resume and fork until it compacts. How Meridian tracks what the thread holds: `src/meridian/lib/harness/.context/codex-managed-primary.md`.

## `harness-overrides` passes native config through

`harness-overrides.<harness>` carries target-native configuration beside portable policy, without claiming its keys mean anything on other harnesses. Codex applies it (`src/meridian/lib/harness/projections/native_config.py`); other harnesses report it unsupported. Meridian reserves the settings it owns, such as model, sandbox and approval, so passthrough can't undo compiled policy. A Codex override can still change other settings, including providers and MCP commands, so a package carrying one is trusted like a hook. Native configuration never goes into model instructions.

## Other fields

- **Compaction thresholds** project to each harness's native token or percentage setting.
- **One owner per native setting.** When several projections contribute to one native configuration they compose through one owner: two projections writing the same environment variable lost one contribution.
- **`tools.mcp` names permissions, not servers.** Passing the names as server configuration would configure nothing. Per-launch MCP server injection isn't built; it would need real server definitions in the bundle.
