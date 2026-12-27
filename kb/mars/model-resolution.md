# Model resolution

Mars owns model aliases and harness routing; Meridian takes the route from the launch bundle and never guesses a harness from a model name. Package authors can then change model vocabulary without a Meridian release, and a model-name prefix proves neither harness support nor account readiness. Contracts: mars-agents `src/routing/AGENTS.md` and `src/models/AGENTS.md`; meridian-cli `src/meridian/lib/catalog/AGENTS.md` and `docs/reference/configuration.md`, "Mars-owned config".

## Possible, Curated and Selection stay separate

- **Possible** is a view derived from discovered harness and model evidence, not a second persisted catalog.
- **Curated** applies authored display choices to that view. It shapes only the human `models list`, never alias resolution, sync or routing.
- **Selection** chooses the runtime route from support and auth evidence plus authored policy, and never reads Curated.

The commands split the same way: `models list` is the human inventory, `models aliases` the alias definitions, `models catalog` raw provider data, `models resolve` an explanation of alias resolution, and the launch bundle makes the final routing decision. A list entry, an alias's preferred harness or a catalog row alone doesn't establish a runnable route, so machine consumers never read the curated list as an alias inventory. Preview and launch routing share evidence and one candidate evaluator so they can't disagree. A fixed harness is the caller's choice, not proof its model is available, and a confirmed match can outrank a passthrough candidate whose evidence is unknown. An explicit harness narrows routing but grants no permission and establishes no support or auth.

## The native model ID comes from the route

One canonical model can need different native IDs: provider-qualified for OpenCode, bare for Codex. Mars supplies the value for the selected harness, and every native model boundary uses it.

## A model is optional

With no managed model the harness picks its default, and a stronger harness override can clear an incompatible model. Older snapshots record absence as an empty string; a placeholder token would instead be sent to the harness as an override.

## One model has one set of settings

An agent's `models` entries and `match = { alias = ... }` rules apply when the model is launched by its full ID, not only by the alias they name. Otherwise an agent limited to `read-only` on a model loses that limit when someone types the ID, and nothing says so. The rules in full: mars-agents [`docs/config/schema-v1.md`](https://github.com/haowjy/mars-agents/blob/main/docs/config/schema-v1.md#model-policies), "Model policies".

- **What the alias itself sets applies too:** `default_effort`, compaction and `harness`, each from the first alias by name that sets it. The cost is that a launch by ID can move to another harness, and so to another provider's bill. That harness is only tried first: it never changes which model a fallback picks.
- **Looser settings apply too.** An agent behaves the same whichever name its model is launched by. The cost is that a launch by ID can get more access than the agent's own settings give.
- **Several aliases of one model follow the usual rule order.** A looser entry for an alias can therefore win over a stricter one for the ID that comes after it. Applying neither alias's settings, with a warning, would be worse: a `read-only` restriction would disappear because a second alias of the model exists, even one that sets nothing.
- **A launch by an alias takes that alias's settings and those written for the ID,** never those written for another alias of the same model, so two aliases can give one model different permissions.
- **A rule that names a provider applies only at that provider; one that names none applies at any.** When the launch names no provider, Mars compares such a rule with the model's known providers, so a restriction written as `openai/...` isn't skipped because the launch left out the prefix.

## Policies and fallback

Model and harness selection decide where a launch runs; execution policy decides how. Project-wide operational settings load from configuration files, while per-launch policy resolves separately for each launch (ladder: meridian-cli `src/meridian/lib/config/AGENTS.md` and `docs/reference/configuration.md`, "Mars-owned config"). Model policies refine execution settings for a matched model. A matching profile model-policy rule beats the profile's top-level value, or a top-level effort would disable the profile's own per-model rules; overlay scalars sit above both, and CLI and environment overrides beat all of them. Project-specific agent policy belongs in Mars overlays, not in generated agent files, which the next package update replaces. An empty overlay doesn't erase profile rules.

Fallback covers harness availability before launch, never failures after: an authentication or capacity failure after launch needs an explicit alternative route. Enabled targets bound routing before availability and auth checks. Concrete profile rules supply backup candidates in order, independently of which settings rule matched, so changing the primary model can't hide earlier backups; glob and `no-fallback` rules don't, and an explicit model request disables fallback.

An alias's texts (`description`, `note`, `prompting`) merge across layers separately from its routing fields, so a user can pin `model` in their own config and keep the package's descriptions as the package improves them. A description copied into config freezes it: later package wording never shows, and agents choosing a model read the stale text ([what a delegating agent sees](../launch/spawn-subagents.md)). Rules: mars-agents `docs/config/mars-toml.md`, "Merge Precedence".

Each harness lowers the resolved effort to what it supports and reports what it can't do. Current adaptive-thinking Claude models kept reasoning in every tested configuration, so presenting an "off" switch as working would mislead ([tool permissions](../permissions/tool-permissions.md)).

## A reviewer avoids its spawner's lab

A profile with `cross-family: lab` (today `reviewer`, `prompt-reviewer` and `design-lead`) skips its default model when that model comes from the same lab as the session spawning it, and takes the first runnable backup from another lab (with none, the default stays), so a review doesn't share the blind spots of the model whose work it reads. Rules and precedence: meridian-cli `docs/reference/agent-profile.md#cross-family`.

- **The test is the lab, not the exact model.** One model is recorded under several IDs (route prefixes such as `opencode-go/`, effort suffixes such as `-medium`), so an exact comparison would miss silently and leave the review on its spawner's own model; sibling models from one lab also share training. The lab is the prefix of models.dev's `canonical_model_id`, with Mars's ID-prefix rule as the fallback, so there is no second rule list to keep.
- **The key is a list of categories, `lab` its only one,** so other kinds of diversity can join later; Mars warns about and ignores a category it doesn't know, so a package written for a newer Mars still loads. It isn't named `cross-provider` because Mars already uses "provider" for the route that serves a model (`provider_order`, OpenRouter, `opencode-go`).
- **It compares against the spawner only.** Two reviewers of one change spawned by the same lead would land on the same model, and the spawner may not be the model that wrote the code, so a second reviewer or a re-review on another lab is passed `-m` by the lead (the `agent-staffing` skill says when). There is no per-spawn `--cross-family` flag for now: `-m` already overrides the choice for one spawn.

## Refresh and caching

Catalog refresh and harness probes are separate concerns under the same flags. `--no-refresh-models` uses cached data but doesn't promise no subprocess runs, since capability or auth checks may still run. `MARS_OFFLINE` differs from skipping probes: offline can make a probe unavailable even with a stale cache. A Meridian dry run asks for cache-only resolution, under its own cache key, so a cache-only failure can't suppress a later refresh. Spawns don't expose Mars's refresh controls as flags.

## Agent profiles and prompting guidance

A profile combines instructions with launch defaults; a caller can override its model and keep its role and skills. Hiding a profile from model-facing discovery doesn't stop anyone naming it on the CLI. Prompting guidance (`meridian mars models prompting`) resolves an agent through the same policy as launch before looking up its model's guidance, because a shallow duplicate resolver could advise on a model that routing later replaces. Agent names are tried before aliases because callers usually ask about the agent they're about to spawn. Guidance is on demand, not added to every launch prompt.
