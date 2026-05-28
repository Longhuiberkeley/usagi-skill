# Usagi CLI reference

These are the **common** verbs. They change between releases, so **always confirm the
exact command, subcommands, and flags with `usagi --help` and `usagi <command> --help`
before relying on them.** When in doubt, the help output and the project's `USAGI.md`
win over this file.

## Commands

| Command | Purpose |
|---|---|
| `usagi init <path>` | Scaffold a new project: `main.lua` (with `_init`/`_update`/`_draw` stubs), `.luarc.json`, `.gitignore`, `meta/usagi.lua` (LSP type stubs), and `USAGI.md` (per-version API docs). |
| `usagi dev [path]` | **Live-reload development.** Code + assets reload on save without losing state. Lua errors show as an in-window red traceback overlay and on stderr. |
| `usagi run [path]` | Run once, no live reload. |
| `usagi export [path] [--target <t>]` | Package for distribution. Targets include `web`, `windows`, `macos`, `linux`; with no `--target`, builds all. Output goes to `export/`. |
| `usagi tools [path]` | Open the tools window: Jukebox (audio audition), TilePicker (find sprite indices), SaveInspector, ColorPalette. |
| `usagi font bake <font.ttf> <size>` | Bake a TTF into a pixel `font.png` atlas (use integer sizes). |
| `usagi update` | Fetch and install the latest engine release. |
| `usagi refresh` | Inside a project, regenerate `meta/usagi.lua`, `.luarc.json`, and `USAGI.md` to match the installed engine. Run after `usagi update`. |
| `usagi --version` | Print the installed version (use to detect installation). |
| `usagi --help` | Authoritative command/flag list for the installed version. |

## Running dev in the background (preferred)

`usagi dev` is long-lived — never run it in the foreground from the agent, since that
blocks the conversation. Launch it as a **background process** and keep it alive for the
whole session, then make edits that hot-reload into the running window. Tail the
process's **stderr** to catch Lua errors. If the agent harness can't background a
process, ask the user to run `usagi dev` in a separate terminal and leave it open.

`F5` in the game window hard-resets (re-runs `_init`).

## Debugging

- Set `USAGI_VERBOSE=1` in the environment for verbose engine logging.
- Use `gfx.text(...)` for on-screen debug values, gated behind `if usagi.IS_DEV then`.
- The built-in pause menu includes an input tester.
