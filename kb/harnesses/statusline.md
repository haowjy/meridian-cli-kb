# Statuslines

`meridian statusline` installs a footer that shows the model, context, quota and the Meridian chat or spawn ID in each harness that lets an outside program write one. Each harness exposes a different hook, so Meridian's support differs per harness. How to use it: the source checkout's `docs/statusline.md`. Where the code sits: `src/meridian/cli/.context/CONTEXT.md` and `src/meridian/lib/harness/projections/.context/CONTEXT.md` ("User settings").

## What each harness lets a statusline do

Read from each harness's docs and installed types at Claude Code 2.1.336, `agy` 1.5.23, Pi 1.7.0, Codex 0.173.0, OpenCode 2.4.4. Recheck after an upgrade.

| Harness | Hook | What Meridian does |
|---|---|---|
| Claude Code | `statusLine: {type: "command", command}` in `settings.json`; runs the command with session JSON on stdin and shows its stdout as a row above Claude's own footer | Points `statusLine` at `meridian statusline render --harness claude` |
| `agy` | The same `statusLine` shape in `~/.gemini/antigravity-cli/settings.json`; `stack_with_default: false`, the default, replaces `agy`'s own bar | Points `statusLine` at `meridian statusline render --harness agy` |
| Pi | No settings command. An extension calls `ctx.ui.setStatus(key, text)` to add text to the stock footer, or `ctx.ui.setFooter` to replace the whole footer | Installs an extension that adds only the Meridian ID with `setStatus` |
| Codex | `[tui].status_line` in `config.toml` is a list of 33 built-in item IDs; it takes no custom text or command, and `thread-id` is Codex's own ID | Reports it unsupported |
| OpenCode 2 | No `statusLine` command. A TSX TUI plugin adds content with `context.ui.slot`, for example appending to `home.footer.status` | Reports it unsupported |

**`padding` means different things.** On Claude Code it adds horizontal spacing; on `agy` it adds blank lines above the bar. Meridian writes only `type` and `command`, so neither is set.

**Pi stays additive.** `setFooter` would replace Pi's stock footer and give Meridian the job of redrawing everything Pi already shows, so the extension adds one keyed status instead. The segment list in `[statusline]` doesn't apply to it.

**Codex and OpenCode would need a different kind of code.** Codex's only route to custom content is an experimental MCP status-line provider: the person turns it on in `/experimental`, and the server returns a JSON UI tree rather than printed text. The request for a command item (openai/codex#20244) was closed as a duplicate of #17827. OpenCode's route is a JSX plugin loaded into its TUI process. Either one is a separate component that renders apart from the shared renderer.

## Finding the Meridian ID

The renderer prints `MERIDIAN_CHAT_ID` or `MERIDIAN_SPAWN_ID` from its own environment, which it inherits from a session Meridian launched. Neither harness puts Meridian's ID in the stdin JSON.

An interactive `agy` session lacks both variables. Its row is held by Meridian's plugin and MCP server, not by a launcher that could set them ([who owns an `agy` row](agy.md#who-owns-an-agy-row)). So for `agy` the renderer walks up its parent processes, up to six levels, to the `agy` process that has a `~/.meridian/agy/<pid>-<birth>/rows/` directory. It then reads the row named by the `conversation_id` that `agy` passes on stdin (`session_id` is an alias for it). The process birth time in the directory name keeps a reused PID from matching. Before the first conversation starts, `conversation_id` is empty, and the renderer takes the newest row in that directory.

## Render runs on every repaint

Both harnesses start the command again on each repaint: Claude after a 300 ms debounce, `agy` on every agent state change. Full CLI startup imports pydantic and cyclopts and loads project config, and that cost would show up on every redraw. So `entrypoint.py` sends `meridian statusline render` (without `-h`) to a renderer that uses only the standard library, before any of that loads. It reads `[statusline]` from the user config with `tomllib`. The same renderer draws the preview in `meridian statusline`, so the preview matches what the harness shows. The segment list is user-only config: the renderer never loads the project layers, and a repository can't change what a person's footer shows.

## Backups and uninstall

Install replaces the person's existing `statusLine`, which breaks the rule that launches only add missing entries to a harness's user settings (`src/meridian/lib/harness/AGENTS.md`). It does so only on an explicit `install`, and only after it has saved the previous value. That backup is written before the settings file changes, so a killed install can still be undone.

**One backup per settings file.** Backups live at `~/.meridian/statusline/backups/<sha256 of the resolved settings path>.json` and record that path. Claude's settings move with `CLAUDE_CONFIG_DIR`. A backup keyed by harness name would let a second install, under another config directory, overwrite the first directory's saved entry, or let uninstall restore one directory's entry into another.

**Uninstall changes only a file that still runs Meridian's command.** If the person has since replaced or removed the entry, restoring the backup would overwrite their newer choice. Uninstall leaves that file alone and deletes the stale backup. Pi's extension carries a managed header line for the same reason: install leaves a file without it alone, and uninstall deletes only a file with it.
