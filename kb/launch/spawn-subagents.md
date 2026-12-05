# What a delegating agent sees

`meridian spawn subagents` is what an agent reads before it spawns: the agents it is offered, the model each runs on, and the backups a launch would try. How to read its output: meridian-cli `docs/agents.md`, "See your agents and pick a model for one run". Who is offered which agents: [launch system](launch-system.md#effective-mode-decides-lifetime-and-spawning).

## What the output is for

The owner's goals for this output, which any change to it is judged against:

- **The fewest calls before a spawn.** The usual case gets everything up front: picking an agent, knowing its model, and swapping to a backup after an outage take no call beyond the list.
- **The least context and the fewest choices**, while leaving enough for the agent to pick a sensible other model on its own.
- **Show what the caller can do, in the form it passes**: each agent name is an `-a` value and each model an `-m` value.
- **Defaults, not walls.** The list is curated, and a closing line leads to everything else. An agent's model list is a set of aliases over a far larger runnable set; `-m` takes any model a harness here runs unless something explicitly restricts it, and the output says so.
- **Progressive disclosure.** The list, then `spawn subagents NAME` (one agent's whole list: on-request entries and when to pick each, why an entry can't run, how to brief the model), then `--all`, `mars models aliases` and `mars models list`. Each layer ends in a pointer to the next and repeats none of it, except that `NAME` keeps each entry's description, because failure messages send agents straight there.
- **Easy to retune.** One formatter over Mars's model rows, with no fallback or role logic of Meridian's own.

## How the list meets them

Each agent line shows its running model and the backups that can run, in launch order. Alias names mean nothing to a model that hasn't been told what they are, so one key under the list says what each named model is for, from `[models.NAME]` `description` and `note`. Printing the descriptions per agent would repeat each text once per agent that lists the model, and a pointer to `mars models aliases` would cost a call that returns every alias. The key's size is the user's: long descriptions in config are paid on every read, and none are cut, because the caveat often sits at the end.

Left to `NAME`: on-request entries, because choosing one needs that agent's `when`, and offering escalation models on every read works against launching on the configured model; `prompting`, for now, because it is used when writing one brief and would add about 40% to the key; harness and effort, which the owner said the list doesn't need; and entries that can't run, which the caller can't use.

Meridian works out nothing about routing. Mars's `list --json` carries each agent's `models` rows, from the same walk `mars agents show` uses, and Meridian's JSON passes them through unfiltered. The text is one filter over those rows, so a change to what the list shows touches the formatter in meridian-cli `src/meridian/lib/ops/spawn/models.py` and nothing in Mars. Repeating the alias texts in every JSON row is the price of one row type for `list` and `show`; a separate alias table would be a second shape for both projects to keep in step.

`runs` in the list comes from cached data and `NAME` probes, so a listed backup can still fail at launch; the failure message points at `NAME`.
