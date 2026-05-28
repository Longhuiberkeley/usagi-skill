# Usagi game-dev skill

A portable [agent skill](https://opencode.ai/docs/skills/) for building 2D pixel-art games
with the [Usagi engine](https://usagiengine.com/) using AI coding agents. One `SKILL.md`
folder that loads unmodified in **Claude Code, OpenCode, Codex CLI, Gemini CLI**, and any
other tool that supports the `SKILL.md` standard.

[Usagi](https://usagiengine.com/) is a deliberately small engine: you write **Lua 5.5**;
it gives you **hot-reload**, a built-in pause menu, and **one-command export** to
Linux/macOS/Windows/Web. Defaults are 320×180, a 16-color PICO-8 palette, and a single
`sprites.png` atlas.

## What this skill does

- **Drives a live split-screen preview loop.** The agent launches `usagi dev` in the
  **background** and edits files that hot-reload instantly, so you keep the game window
  next to your chat and watch changes land while you talk to the agent. There's a
  fallback for harnesses that can't background a process: you run `usagi dev` yourself
  and the agent only edits files.
- **Knows the engine's core ideas and workflow** — the constraints, the
  `_config`/`_init`/`_update`/`_draw` lifecycle, the "state lives in a global so it
  survives reload" rule, and a six-phase path from idea to shipped build.
- **Discovers exact CLI syntax at runtime.** Rather than hardcoding commands that drift
  between releases, the agent runs `usagi --help` and reads the project's generated
  `USAGI.md` for the authoritative, version-correct API.
- **Knows it can't see the screen.** It treats *you* as its eyes, watches the dev
  process's stderr for Lua errors, and asks what you see instead of guessing.

## Install

The skill is the `usagi-game-dev/` folder. Copy or symlink it into your tool's skills
directory:

| Tool | Location |
|---|---|
| **Claude Code** | `~/.claude/skills/usagi-game-dev/` (global) or `.claude/skills/usagi-game-dev/` (per-project) |
| **OpenCode** | `.opencode/skills/usagi-game-dev/` (per-project) or your global OpenCode config dir |
| **Codex CLI** | your Codex skills directory (see Codex docs) |
| **Any SKILL.md-compatible tool** | that tool's skills directory |

```sh
# Example: install into Claude Code globally
git clone https://github.com/Longhuiberkeley/usagi-skill.git
cp -r usagi-skill/usagi-game-dev ~/.claude/skills/
# or symlink so `git pull` keeps it current:
ln -s "$PWD/usagi-skill/usagi-game-dev" ~/.claude/skills/usagi-game-dev
```

You'll also need the engine itself:

```sh
# macOS / Linux
curl -fsSL https://usagiengine.com/install.sh | sh
# Windows (PowerShell)
irm https://usagiengine.com/install.ps1 | iex
```

## Usage

Once installed, the skill activates when you mention Usagi or ask to make a small pixel-art
game. A good kickoff prompt:

> Let's make a tiny Usagi game — a one-screen arcade dodger. Scaffold it, run it live in
> the background, and I'll watch the window while we iterate.

The agent will scaffold with `usagi init`, start `usagi dev` in the background, and edit
code in small steps that hot-reload into the window beside your chat.

## Layout

```
usagi-game-dev/
  SKILL.md              # core: concept, golden rules, live-preview loop, workflow, cheatsheet
  references/
    api.md              # full Lua API (gfx/input/sfx/music/usagi/effect/util/constants)
    cli.md              # common CLI verbs (always re-confirmed via `usagi --help`)
    patterns.md         # scene switching, entity arrays, collision, animation, save/load
```

## Credits & license

- The **Usagi engine** is by [Brett Chalupa](https://usagiengine.com/) —
  [source & examples](https://github.com/brettchalupa/usagi). This repo is an
  independent, unofficial skill; engine facts here are synthesized from the official docs,
  and the agent always defers to `usagi --help` and the project's `USAGI.md` for the
  installed version.
- This skill is released under the [MIT License](LICENSE).
