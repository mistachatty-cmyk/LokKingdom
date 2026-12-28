<!-- LOK-DEPLOYMENT-APPROVAL:START -->
## Deployment approval - read on every visit

Eric's current rule (2026-11-29), for every AI: build and test, then ask for confirmation before deploying the finished batch. Read [DEPLOYMENT_POLICY.md](DEPLOYMENT_POLICY.md) before work and again before publishing. No production/preview deployments, promotions, release tags or publishing workflows without fresh, explicit approval for this batch. Earlier permission does not carry forward. "Continue", "push" and "merge" do not mean "deploy". Coordinate updates as a group; keep automatic deployments off. This rule supersedes older shipping instructions. This policy-only rollout authorizes GitHub notes/guards, not an app deployment.
<!-- LOK-DEPLOYMENT-APPROVAL:END -->

# CLAUDE.md

This file is read automatically by Claude Code at the start of every
session in this repo. Keep it current as the project evolves.

## What this is

LokRealm — a zero-dependency ASCII/text-rendered 3D engine. The world
is a grid, rendered with one raycast per screen column (Wolfenstein-
style DDA), and every visible surface is a colored monospace character
instead of a textured pixel. No Three.js, no 3D models, no build step.

Inspired by the "walkable ASCII city in one HTML file" trend, built
from scratch as a small, expandable foundation rather than a demo.

## Ground rules for this repo

- **Single-file delivery is intentional.** `index.html` contains all
  HTML/CSS/JS inline. Don't split it into a bundler-based project
  (webpack/vite/etc.) unless explicitly asked — the whole point is
  zero build step, paste-anywhere portability.
- **Zero-Drain**: no paid infra, no new backend services. If a feature
  needs persistence later, prefer localStorage or a free-tier option
  already used elsewhere in the Lok ecosystem (Supabase) rather than
  standing up something new.
- **No external asset dependencies** (no image/font/sound files fetched
  from a CDN) unless a step in the roadmap below explicitly calls for
  it. The engine's whole aesthetic depends on being self-contained.
- Keep functions small and named by what they do (`castRay`, `render`,
  `update`) — this file is meant to stay readable top-to-bottom as a
  single script, not split into modules.

## Architecture (current state)

- `MAP`: array of strings, one char per tile. `.` = empty, digits =
  wall materials.
- `MATERIALS`: per-material height multiplier + two colors (N/S faces
  vs E/W faces) for cheap directional lighting.
- `castRay()`: grid DDA raycast, one call per screen column, returns
  hit distance / which face / material id.
- `SPRITES` / `SPRITE_GLYPHS`: billboarded objects (trees, an NPC)
  projected into screen space, depth-tested per column against the
  wall pass so they're hidden correctly behind walls.
- **Person rig (`npc`/`diligy` sprites only)**: `humanoidSilhouette()`
  builds a `[subRows][cols]` grid of palette-key strings from proportions
  (head/shoulder/waist/leg fractions) plus boolean opts (`hasHat`/
  `hasPack`/`hasSpear`/`hasAxe`/`hasPickaxe`/`hasArmor`) — `PERSON_ROLE_OPTS`
  maps an NPC's `role` (from `NPC_ARCHETYPES`/`DILIGY_ARCHETYPES`) to a set
  of these. `viewBucket(playerX, playerY, spr)` compares the bearing from
  the NPC to the player against the NPC's own `facing` (radians, kept in
  sync with its current walk direction by `updateNpcs()`) to pick
  `"front"`/`"side"`/`"back"`, mirroring one authored "side" shape instead
  of needing separate left/right art — this is what makes e.g. a
  herbalist's pack invisible from the front, centered from the back. A
  small `performance.now()`-driven idle bob (phase-shifted per NPC by its
  own position, so a group doesn't bob in lockstep) is layered on top.
  `personPalette(npc)` derives the rig's colors from the NPC's own
  `archetype.color` plus a race-based head tone (skin for human, a
  lighter green for Diligy, who are chlorophyll-based). `drawPersonRig()`
  packs two vertical "pixels" per character cell via `▀`/`▄` half-block
  glyphs (`paintCell()`, using the `bgGrid`/`spanFor()` background-color
  channel added alongside `chGrid`/`colGrid` for this) — doubling a rig's
  effective vertical resolution so a rounded head or tapered leg reads as
  a shape instead of a stair-stepped blob. **`spriteStyle`** (`"enhanced"`
  default, or `"classic"`, `T` key, persisted to `localStorage`) toggles
  the whole person rig off in favor of the original flat `SPRITE_GLYPHS`
  row(s) — a deliberate A/B comparison, not a performance mode. Only
  `npc`/`diligy` sprites are affected either way; every other sprite type
  (trees, rocks, signs, etc.) always renders through `SPRITE_GLYPHS`
  exactly as before, wind-sway included.
- `interact()` / `nearestSprite()`: `F` (or Space, or the mobile action
  button) acts on the *nearest interactable* sprite, not just the nearest
  sprite — `nearestSprite(max, filter)` takes an optional predicate, and
  `interact()` passes `INTERACTABLE_TYPES` (tree/pine/oak/birch/autumn,
  npc, diligy, sign, well, rootspire, seedling). This matters because a
  generated world can seed hundreds of decorative sprites (flowers, in
  particular); without the filter, a flower standing between the player
  and a tree they're facing would win the distance check and silently
  swallow the keypress, making a real tree look unchoppable. A decorative
  sprite has no `interact()` branch and never will on its own — give it
  one by adding its type to `INTERACTABLE_TYPES` too.
- `render()`: builds a `[ROWS][COLS]` character+color grid, then
  flattens it into one run-length-encoded HTML string (grouping
  consecutive same-color runs into a single `<span>`) written to a
  `<pre>` element once per frame.
- `update()`: WASD/arrow movement with axis-separated collision
  (slides along walls instead of stopping dead), Q/E keyboard turn,
  pointer-lock mouse look, plus touch (virtual joystick + drag-to-look)
  and gyroscope (tilt-to-look) input — see "Input" below.

## Input

Desktop: `W A S D` / arrow keys to move, `Q`/`E` to turn, click the
canvas then move the mouse to look (pointer lock). `T` toggles the
`npc`/`diligy` sprite render style between `enhanced` (shaped rig) and
`classic` (original flat glyph) — see "Person rig" above.

Touch (shown only on `pointer: coarse` devices via CSS media query):
dual dynamic joysticks, both positioned via inline `left`/`top` set in
`onTouchStart` (not fixed in CSS) so each spawns right where you touch
down rather than sitting in a fixed corner. Left half of the screen is
`joystickTouchId`/`joyDX`/`joyDY`, driving forward/back/strafe the same
way WASD does. Right half is `lookTouchId`/`lookJoyDX`/`lookJoyDY`,
applied in `update()` as a continuous rate (`LOOK_TURN_SPEED`,
`LOOK_PITCH_SPEED`) rather than a 1:1 drag — hold it deflected and it
keeps turning, like a real analog stick, matching the deliberate L=move
R=look convention (never swap this without being asked; it's the
universal mobile/console FPS layout). Both sticks are tracked by touch
`identifier` so they work simultaneously as two fingers.

iOS Safari can occasionally fail to deliver `touchend`/`touchcancel`
for a touch, permanently orphaning `joystickTouchId`/`lookTouchId` so
no new real touch can ever match it (this was a real shipped bug — see
git log). `releaseStaleTouches()` cross-checks both ids against the
browser's own live `e.touches` on every `touchstart`/`touchmove` and
releases anything no longer actually present; don't remove this.

Gyro: a button (touch devices only) requests `DeviceOrientationEvent`
permission (required gesture-gated on iOS Safari), then toggles fully
on/off on each tap (`startGyro()`/`stopGyro()`) — steers look by
tilting the device, tilt measured relative to whatever angle the
device was held at when gyro was (re-)enabled (recalibrated every time
you turn it on), not absolute compass heading, since raw compass data
is unreliable across devices/browsers. Yaw and pitch are both
proportional to current tilt-from-neutral (bounded, self-centering),
never accumulated over time — an earlier accumulating-rate version let
any incidental tilt (e.g. a thumb reaching for the joystick) silently
spin the player away over a few seconds. **The right (look) stick
always takes priority over gyro while actively held** — `update()`
only applies gyro's angle/pitch when `lookTouchId === null` — and
`gyroBaseAngle` is continuously resynced to the current angle while the
stick is held, so gyro resumes smoothly (no snap) the moment you let
go. A second button, "Invert Gyro", flips the tilt-to-pitch sign
(`gyroInverted`, defaults to `true`) — most gyro-look implementations
default to inverted (tilt back = look down), so that's the shipped
default here too; it only affects gyro pitch, not stick/mouse look.

A yellow on-screen debug HUD (`#debug-hud`, touch devices only, open with `?debug`) shows
live touch-event counts and both sticks'/gyro's current state — keep it
working; it's what actually diagnosed the orphaned-touch bug above when
a phone couldn't be debugged any other way.

## How to run / test

No build step. Open `index.html` directly in a browser, or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

There's no test suite yet — verify changes by playing the map and
checking the FPS counter (open with `?debug`, top-left HUD) doesn't regress. For touch/
gyro input specifically, test in a real mobile browser (or Chrome
DevTools device toolbar for touch simulation — it can't simulate
`deviceorientation` events, so gyro needs a real device).

## Deployment

Deploys to Vercel as a static site (`vercel.json` sets `framework:
null` so Vercel doesn't try to detect/build a framework) — `index.html`
at the repo root is served as-is, no build command needed.

## Implemented living-world systems

- Deterministic 48x48 seeded generation with connected roads, wilderness,
  village prefabs, and the preserved Whisper Maze landmark.
- Layered terrain rendering: seeded grassland, forest floor, meadows, dirt,
  water, and roads use their own floor glyphs/colors; sky and world shading
  respond to the simulated day/night clock. Flora has pines, oaks, birches,
  autumn trees, bushes, rocks, flowers, reeds, scale variation, and light wind.
- Separate ground and collision layers, local saves, and portable world export.
- Four named NPCs with roles, scheduled wandering, dialogue, quests, and trade.
- Axe/tree harvesting, inventory, minimap, main/pause UI, and a paint editor.
- Neutral player **Freehold** construction: harvest wood, claim clear dry
  land, then place persisted cottages, palisade segments and roads. The
  structure records use `chunkKey:"0,0"` already so construction data has a
  migration path when chunk streaming lands. PACK opens the builder on touch.
- `BUILDING_BLUEPRINTS`, `STRUCTURES`, `HEIGHTS`, and `CELL_META` are the
  semantic architecture layer. Human and Diligy buildings retain roof,
  facade-feature, race, settlement, condition, and variable-height data.
- `SETTLEMENTS`, `RACES`, `SETTLEMENT_KINDS`, `PEOPLE`, and `FACTIONS` are the
  simulation layer. Hearthmere models human households, children, maturation,
  migration, production, housing, care, and safety. Verdanthold models Diligy
  cooperative growth through helpers, seedlings, sunlight, water, nutrients,
  nursery capacity, and root links. Inspect/advance it with the `J` ledger.
- Each race has six population stages. Stage changes can construct semantic
  buildings; weekly exchange develops the initial Human–Diligy relationship.
- `ELEVATION`, `WATER`, `WATER_SOURCES`, and `BASE_GROUND` are the shallow-water
  sandbox. `simulateWater()` runs at a capped 0.12-second step and flows water
  only through non-wall cells. Keep it small-grid and browser-native:
  `wkwan/flo` is Rust/Vulkan and explicitly not web-ready, so it is reference
  material rather than a dependency or integration target.

## Roadmap (priority order)

1. Deterministic neighboring chunk streaming with small saved edit deltas
2. Prefab rotation, sockets, weighted village grammar, bridges, and road grades
3. NPC memory, relationships, needs, occupations, and data-driven dialogue nodes
4. Variable terrain elevation, stairs, and then progressive voxel capabilities
5. World JSON import plus editor undo/redo and prefab placement
6. Multiple biomes and an urban prefab/generation catalog
7. ~~Sprite animation frames~~ — done for `npc`/`diligy`: idle bob +
   front/side/back view-bucketing via a shaped rig (see "Person rig"
   above), toggle with `T`. Still open: seasonal/day-night palettes, and
   a real walk cycle (legs alternating mid-stride) once needed.
8. Swap `<pre>` + spans for `<canvas>` + `fillText` if color count or
   frame size makes DOM spans a measured bottleneck (don't do this
   preemptively — only if profiling shows it's needed)
9. ~~Mobile touch controls (virtual joystick + drag-to-look)~~ — done
10. Sound via WebAudio, kept inline (no external audio files)

See `docs/WORLD_SCALE_PLAN.md` before changing generation or persistence: the
48×48 map is explicitly the starter chunk, not the intended world limit.

When picking up work here, default to the next unchecked roadmap item
unless told otherwise.
