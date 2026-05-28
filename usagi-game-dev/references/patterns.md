# Usagi code patterns

Reload-friendly idioms for structuring a game. The recurring rule: **mutable state lives
in the `State` global (set in `_init`)** so it survives hot-reload; file-scope `local`s
get re-bound on every save.

## Scene switching (title / gameplay / game-over)

Usagi has no scene system — use a table of scene modules. Each scene file returns a table
with `update(dt)`, `draw()`, and optional `init()` / `close()`.

```lua
local scenes = {
  menu = require("scenes.menu"),
  game = require("scenes.game"),
  over = require("scenes.game_over"),
}

function SwitchScene(key) State.pending_scene = key end

function _init()
  State = { current_scene = "menu", pending_scene = nil }
end

function _update(dt)
  if State.pending_scene then
    local cur = scenes[State.current_scene]
    if cur and cur.close then cur.close() end
    State.current_scene = State.pending_scene
    State.pending_scene = nil
    if scenes[State.current_scene].init then scenes[State.current_scene].init() end
  end
  scenes[State.current_scene].update(dt)
end

function _draw()
  gfx.clear(gfx.COLOR_BLACK)
  scenes[State.current_scene].draw()
end
```

## Entity arrays (enemies, bullets, particles)

Keep entities in plain arrays on `State`. **Iterate backwards when removing** so indices
stay valid.

```lua
function _init()
  State = { player = { x = 160, y = 90 }, enemies = {}, spawn_timer = 0 }
end

function _update(dt)
  State.spawn_timer -= dt
  if State.spawn_timer <= 0 then
    table.insert(State.enemies, { x = math.random(320), y = 0, hp = 3 })
    State.spawn_timer = 2
  end
  for i = #State.enemies, 1, -1 do          -- backwards
    local e = State.enemies[i]
    e.y += 50 * dt
    if e.y > 180 then table.remove(State.enemies, i) end
  end
end

function _draw()
  for _, e in ipairs(State.enemies) do gfx.spr(2, e.x, e.y) end
end
```

## Collision

```lua
-- AABB overlap
if util.rect_overlap({ x=ax, y=ay, w=aw, h=ah }, { x=bx, y=by, w=bw, h=bh }) then
  -- hit
end

-- Mouse over a button
local mx, my = input.mouse()
if util.point_in_rect({ x=mx, y=my }, { x=bx, y=by, w=bw, h=bh }) then
  -- hover
end

-- Pixel-color collision: gfx.get_px reads the PREVIOUS frame, so draw walls first.
local _, _, _, idx = gfx.get_px(x, y)
if idx == WALL_COLOR then end
```

## Sprite animation

```lua
local ANIM_SPEED = 0.1          -- file-scope CONSTANT is fine (not mutated at runtime)

function _init()
  State = { x = 100, y = 100, frame = 1, frame_timer = 0 }
end

function _update(dt)
  State.frame_timer += dt
  if State.frame_timer >= ANIM_SPEED then
    State.frame_timer -= ANIM_SPEED
    State.frame += 1
    if State.frame > 4 then State.frame = 1 end
  end
end

function _draw() gfx.spr(State.frame, State.x, State.y) end
```

## Save / load

Requires `game_id` in `_config`. Save data is JSON, namespaced per game.

```lua
function _config() return { name = "My Game", game_id = "com.you.mygame" } end

local function save_game()
  usagi.save({ score = State.score, level = State.level })
end

function _init()
  local data = usagi.load() or { score = 0, level = 1 }
  State = { score = data.score, level = data.level }
end
```

## Common pitfalls

1. **File-scope `local` resets on reload.** Mutable values belong in `State` (set in
   `_init`). File-scope `local CONSTANT = ...` is fine because you never mutate it.
2. **Sprite index is 1-based.** `gfx.spr(1, ...)` is the top-left cell (unlike PICO-8).
3. **`gfx.get_px` reads the last frame.** Draw the thing you're testing against first.
4. **Color constants are palette slots.** With a custom `palette.png`, `gfx.COLOR_RED`
   (slot 9) may not be red — define your own color table.
5. **SFX vs music are separate systems.** `.wav` → `sfx/` (loaded); `.ogg` → `music/`
   (streamed). Don't mix them up.
6. **Compound assignment** (`+=`, `-=`, …) is preprocessed sugar; avoid it inside a
   single-line `if cond then x += 1 end` (preprocessor limitation) — use a block form.
