# Launch bundle

Mars resolves package content, routing and portable tool policy into a launch bundle; Meridian applies the returned policy and composes its own prompt from the selected profile, loaded skills and per-run context. Mars owns capability-to-native tool names; Meridian owns harness permission mechanisms ([tool permissions](../permissions/tool-permissions.md)). Field handling: meridian-cli `src/meridian/lib/launch/bundle_adapter.py` and `docs/reference/agent-profile.md`.

## Every field is applied, reported or deliberately unread

A silently dropped field makes a profile look like it works when it doesn't. So each bundle field is applied, reported as unsupported, or left unread with a stated reason in `bundle_adapter.py`. The bundle's precomposed prompt and scaffold slots are deliberately unread so there is one instruction surface; per-run prompt files stay with Meridian.

## One set of types, one version

A launcher written in Rust reads the bundle with `mars_schema::launch_bundle::read`, in the mars-agents crate `crates/mars-schema`, whose types are the ones Mars prints. A launcher that copies the structs by hand drops any field its copy lacks without a word: without `append_instructions`, for example, agents run without instructions their config asks for. The function is for launchers such as the [Rust rewrite](../codebase/rust-rewrite.md) of Meridian; the Python Meridian reads the JSON itself.

The bundle's `version` rises only when an older launcher would get the launch wrong or couldn't read the bundle, such as a new restriction it would ignore. Python Meridian and `launch_bundle::read` each accept a single version, so every rise stops launches until the launcher is updated; a rise for an informative field would cost that for nothing. The cases: mars-agents [`docs/cli/json-output.md`](https://github.com/haowjy/mars-agents/blob/main/docs/cli/json-output.md) and the comment on `LAUNCH_BUNDLE_VERSION`.

## Added instructions

`append_instructions` is text a person or package adds to the prompt for every run, a model, an agent, or an agent on one model. Mars works out which texts apply, in the shared schema crate, so Meridian Flow gets the same answer through WASM; Meridian only places them. How to set it: meridian-cli `docs/reference/agent-profile.md`, "Your own instructions".

- **Text and permissions share one match.** An agent's text for a model is matched by the same rules as its approval and sandbox ([which settings a launch takes](model-resolution.md#one-model-has-one-set-of-settings)), so changing how text is matched also changes what an agent may do. Matching text separately let a launch by one alias take another alias's looser permissions. Before releasing a change to the match, compare the launch bundles it gives with the last release's.
- **A model alias's own text follows the model that runs,** by alias or full ID, since it grants nothing. A launch that names a provider gets it only from aliases that fit that provider.
- **A changed text must be sent to a resumed Codex thread.** Codex ignores new `developerInstructions` on resume and fork until it compacts. How Meridian tracks what the thread holds: `src/meridian/lib/harness/.context/codex-managed-primary.md`.

## `harness-overrides` passes native config through

`harness-overrides.<harness>` carries target-native configuration beside portable policy, without claiming its keys mean anything on other harnesses. Codex applies it (`src/meridian/lib/harness/projections/native_config.py`); other harnesses report it unsupported. Meridian reserves the settings it owns, such as model, sandbox and approval, so passthrough can't undo compiled policy. A Codex override can still change other settings, including providers and MCP commands, so a package carrying one is trusted like a hook. Native configuration never goes into model instructions.

## Other fields

- **Compaction thresholds** project to each harness's native token or percentage setting.
- **One owner per native setting.** When several projections contribute to one native configuration they compose through one owner: two projections writing the same environment variable lost one contribution.
- **`tools.mcp` names permissions, not servers.** Passing the names as server configuration would configure nothing. Per-launch MCP server injection isn't built; it would need real server definitions in the bundle.

## What Mars reads at launch vs. only at sync

Mars reads `mars.toml`, `mars.local.toml`, and—whenever its local install record `.mars/machine.lock` is missing or incomplete—`mars.lock` anew at every launch, not only during `mars sync`. Only what Mars installs into `.mars/` waits for a sync.

- **Read at every launch:** `[agents.*]`, `[models.*]`, and `[settings]` (apart from the sync-only keys below). Because these control an agent's sandbox, network, tools, CLI, model, and added instructions, a sandboxed agent that can edit `mars.toml` in a checkout can widen the next launch's permissions without running `mars sync`.
- **Read only at `mars sync`:** `package`, `plugin`, `dependencies`, `local-dependencies`, `overrides`, `skills`, `settings.managed_root`, `settings.meridian`, and `settings.native_agents` / `native-agents`. (`settings.min_mars_version` is checked at launch, but can only make an older Mars refuse.)

Because `mars.toml` stays writable for git operations, `meridian-next` tracks those launch-read sections plus any unknown table (failing closed so new Mars keys cannot slip past) once a `workspace-write` agent has worked in a project. After a change to any tracked section or unknown table, terminal launches that use a Mars profile or `--skills` show what changed and ask the owner to confirm; non-terminal or agent-requested launches are refused until the owner runs `meridian-next config confirm`. A live test verifies that changing any sync-only key does not change what the `mars` binary produces at launch (meridian-cli `crates/meridian/.context/launch-inputs.md`, `docs/sandboxing.md`).
