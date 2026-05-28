# Usagi API reference

A snapshot of the Lua API, organized for quick lookup. **The authoritative reference for
the installed engine version is the `USAGI.md` file written into every project by
`usagi init` / `usagi refresh`** — read that when a signature looks off or when you're on
a newer release than this snapshot.

Contents: [Callbacks](#callbacks) · [gfx](#gfx) · [input](#input) · [sfx](#sfx) ·
[music](#music) · [usagi](#usagi) · [effect](#effect) · [util](#util) · [Constants](#constants)

---

## Callbacks

Define these as **globals** in `main.lua`. Call order: `_config` → `_init` → then every
frame `_update(dt)` → `_draw(dt)`.

```lua
function _config()
  -- Optional. Runs once before the window opens. Must return a table.
  return {
    name = "My Game",          -- window title + export filename
    game_id = "com.you.mygame",-- reverse-DNS namespace for save data
    sprite_size = 16,          -- sprite cell size (default 16)
    game_width = 320,          -- default 320
    game_height = 180,         -- default 180
    pixel_perfect = false,     -- integer-only scaling (default false)
    pause_menu = true,         -- built-in pause overlay (default true)
    icon = 1,                  -- 1-based sprite index used as window icon
  }
end

function _init()
  -- Runs once at startup AND on F5 reset. Put ALL mutable state here.
  State = { score = 0, player = { x = 160, y = 90, hp = 3 } }
end

function _update(dt) -- dt = seconds since last frame. Game logic here.
end

function _draw(dt)   -- after _update each frame. Start with gfx.clear().
end
```

---

## gfx

Coordinates are game-space pixels; `(0,0)` is top-left. Colors are palette slot indices
`1..16` (see [Constants](#constants)).

### Shapes

```lua
gfx.clear(color)                                -- fill the whole screen
gfx.px(x, y, color)                             -- single pixel
gfx.get_px(x, y)                                -- returns r, g, b, palette_index (reads LAST frame)

gfx.rect(x, y, w, h, color)                     -- 1px outline
gfx.rect_fill(x, y, w, h, color)                -- filled
gfx.rect_ex(x, y, w, h, thickness, color)       -- custom stroke width

gfx.circ(x, y, r, color)                        -- 1px outline circle
gfx.circ_fill(x, y, r, color)                   -- filled circle
gfx.circ_ex(x, y, r, thickness, color)          -- custom stroke

gfx.line(x1, y1, x2, y2, color)                 -- 1px line
gfx.line_ex(x1, y1, x2, y2, thickness, color)   -- custom thickness

gfx.tri(x1, y1, x2, y2, x3, y3, color)          -- outline triangle
gfx.tri_fill(x1, y1, x2, y2, x3, y3, color)     -- filled (winding auto-corrected)
```

### Sprites

Read from `sprites.png` in cells of `sprite_size` (default 16×16). **Index 1 = top-left
cell**, left-to-right, top-to-bottom (1-based — unlike PICO-8's 0-based).

```lua
gfx.spr(index, x, y)
gfx.spr_ex(index, x, y, flip_x, flip_y, rotation, tint, alpha)  -- all args required
gfx.sspr(sx, sy, sw, sh, dx, dy)                 -- draw a pixel-rect subset at native size
gfx.sspr_ex(sx, sy, sw, sh, dx, dy, dw, dh, flip_x, flip_y, rotation, tint, alpha)
gfx.get_spr_px(index, x, y)                      -- read a pixel from the sprite sheet
```

`spr_ex` args: `flip_x`/`flip_y` (bool), `rotation` (radians, pivots around center; use
`math.rad(deg)`), `tint` (palette color multiplied over the sprite — `gfx.COLOR_TRUE_WHITE`
means no change), `alpha` (0.0–1.0). There is no scale arg on `spr` — use `sspr_ex` with
`dw`/`dh` to scale.

### Text

```lua
gfx.text(text, x, y, color)                      -- bundled 5x7 monogram font, or font.png override
gfx.text_ex(text, x, y, scale, rotation, color, alpha)
usagi.measure_text(text)                         -- returns width, height (no rendering); good for centering
```

### Shaders (advanced)

```lua
gfx.shader_set(name)                             -- activate a GLSL post-shader from shaders/
gfx.shader_uniform(name, value)                  -- set a uniform
```

---

## input

### Virtual actions (keyboard + gamepad, unified)

```lua
input.pressed(action)    -- true on the first frame active
input.held(action)       -- true every frame while held
input.released(action)   -- true on the release frame
```

Actions: `input.LEFT`, `input.RIGHT`, `input.UP`, `input.DOWN`, `input.BTN1`,
`input.BTN2`, `input.BTN3`.

### Mouse

```lua
input.mouse()                  -- returns x, y in game-space
input.mouse_held(button)
input.mouse_pressed(button)
input.mouse_released(button)
input.mouse_scroll()           -- scroll delta (can be fractional; test > 0 / < 0, not == 1)
input.set_mouse_visible(bool)
input.mouse_visible()
```

Buttons: `input.MOUSE_LEFT`, `input.MOUSE_RIGHT`, `input.MOUSE_MIDDLE`.

### Raw keyboard (prefer actions for gameplay)

```lua
input.key_held(key)  input.key_pressed(key)  input.key_released(key)
```

Keys: `input.KEY_A`..`KEY_Z`, `KEY_0`..`KEY_9`, `KEY_F1`..`KEY_F12`, `KEY_SPACE`,
`KEY_ENTER`, `KEY_ESCAPE`, `KEY_TAB`, `KEY_BACKSPACE`, `KEY_DELETE`, arrow keys
(`KEY_LEFT`/`RIGHT`/`UP`/`DOWN`), modifiers (`KEY_LSHIFT`/`RSHIFT`/`LCTRL`/`RCTRL`/
`LALT`/`RALT`), and punctuation (`KEY_BACKTICK`, `KEY_MINUS`, `KEY_EQUAL`, `KEY_LBRACKET`,
`KEY_RBRACKET`, `KEY_BACKSLASH`, `KEY_SEMICOLON`, `KEY_APOSTROPHE`, `KEY_COMMA`,
`KEY_PERIOD`, `KEY_SLASH`).

### Metadata (for control glyphs)

```lua
input.mapping_for(action)   -- human-readable binding label for the active device
input.last_source()         -- input.SOURCE_KEYBOARD or input.SOURCE_GAMEPAD
```

---

## sfx

Sound effects load fully into memory. Drop files in `sfx/`; the filename stem is the name.
Supported: `.wav`, `.ogg`, `.mp3`.

```lua
sfx.play(name)                          -- play sfx/<name> once
sfx.play_ex(name, volume, pitch, pan)   -- volume 0..1, pitch 0.5..2.0, pan -1..1
```

---

## music

Streamed from disk; one track at a time. Drop files in `music/` (**`.ogg` recommended**).
All calls work from `_init`, so title music can start immediately.

```lua
music.play(name)                                 -- once
music.loop(name)                                 -- loop forever
music.stop()
music.play_ex(name, volume, pitch, pan, loop)
music.mutate(volume, pitch, pan)                 -- modulate the playing track (replace semantics, no stacking)
```

No getters by design — track your own values if you tween volume/pitch/pan.

---

## usagi

```lua
usagi.GAME_W           -- render width  (320 default)
usagi.GAME_H           -- render height (180 default)
usagi.SPRITE_SIZE      -- active sprite cell size
usagi.PLATFORM         -- "web" | "macos" | "linux" | "windows" | "unknown"
usagi.IS_DEV           -- true under `usagi dev`; false under `usagi run` / export
usagi.elapsed          -- frame-stable seconds since session start

usagi.measure_text(text)              -- width, height in pixels (no rendering)

usagi.save(table)                     -- serialize table as JSON, namespaced by game_id
usagi.load()                          -- previously saved table, or nil

usagi.read_json(path)                 -- read data/<path> as JSON -> Lua table
usagi.read_text(path)                 -- read data/<path> as UTF-8 string
usagi.to_json(t)                      -- Lua table -> JSON string

usagi.menu_item(label, callback)      -- add a custom pause-menu entry
usagi.clear_menu_items()

usagi.toggle_fullscreen()  usagi.is_fullscreen()  usagi.quit()
usagi.dump(t)                         -- pretty-print a table (debugging)
```

**Data loading:** put JSON/text in `data/`; read with `usagi.read_json("levels/01.json")`
(paths relative to `data/`, forward slashes). Hot-reloads like Lua, and is baked into exports.

---

## effect

One-shot screen effects; the engine handles timing and decay. Spam-calling is safe. Timers
pause while the pause overlay is open. Stacking: longest duration wins, latest magnitude wins.

```lua
effect.hitstop(time)                 -- freeze _update for `time` seconds
effect.screen_shake(time, intensity) -- shake up to `intensity` px for `time` seconds
effect.flash(time, color)            -- full-screen color overlay fading over `time`
effect.slow_mo(time, scale)          -- multiply _update dt by scale (<1 = slower) for `time`
effect.stop()                        -- end all running effects now
```

---

## util

Pure Lua helpers; no engine state.

```lua
-- Scalar
util.clamp(v, lo, hi)    util.sign(v)    util.round(v)
util.approach(current, target, max_delta)
util.lerp(a, b, t)       util.wrap(v, lo, hi)
util.flash(t, hz)        -- boolean toggling hz times/sec
util.remap(v, a1, a2, b1, b2)

-- Vectors ({x, y} tables)
util.vec_normalize(v)    util.vec_dist(a, b)    util.vec_dist_sq(a, b)
util.vec_from_angle(angle, len)

-- Geometry
util.point_in_rect(p, r)       -- p={x,y}, r={x,y,w,h}
util.point_in_circ(p, c)       -- c={x,y,r}
util.rect_overlap(a, b)        -- both {x,y,w,h}
util.circ_overlap(a, b)        -- both {x,y,r}
util.circ_rect_overlap(c, r)
```

---

## Constants

### Colors (palette slot indices, 1-based; default PICO-8 palette)

With a custom `palette.png`, slot N may differ — define your own color table if you
override the palette.

| Constant | Slot | Default RGB | | Constant | Slot | Default RGB |
|---|---|---|---|---|---|---|
| `gfx.COLOR_BLACK` | 1 | 0,0,0 | | `gfx.COLOR_RED` | 9 | 255,0,77 |
| `gfx.COLOR_DARK_BLUE` | 2 | 29,43,83 | | `gfx.COLOR_ORANGE` | 10 | 255,163,0 |
| `gfx.COLOR_DARK_PURPLE` | 3 | 126,37,83 | | `gfx.COLOR_YELLOW` | 11 | 255,236,39 |
| `gfx.COLOR_DARK_GREEN` | 4 | 0,135,81 | | `gfx.COLOR_GREEN` | 12 | 0,228,54 |
| `gfx.COLOR_BROWN` | 5 | 171,82,54 | | `gfx.COLOR_BLUE` | 13 | 41,173,255 |
| `gfx.COLOR_DARK_GRAY` | 6 | 95,87,79 | | `gfx.COLOR_INDIGO` | 14 | 131,118,156 |
| `gfx.COLOR_LIGHT_GRAY` | 7 | 194,195,199 | | `gfx.COLOR_PINK` | 15 | 255,119,168 |
| `gfx.COLOR_WHITE` | 8 | 255,241,232 | | `gfx.COLOR_PEACH` | 16 | 255,204,170 |

`gfx.COLOR_TRUE_WHITE` is pure 255,255,255 (off-palette; the identity tint for `spr_ex`).

### Input

Actions: `input.LEFT`, `input.RIGHT`, `input.UP`, `input.DOWN`, `input.BTN1`,
`input.BTN2`, `input.BTN3`. Sources: `input.SOURCE_KEYBOARD`, `input.SOURCE_GAMEPAD`.
Mouse buttons: `input.MOUSE_LEFT`, `input.MOUSE_RIGHT`, `input.MOUSE_MIDDLE`.
