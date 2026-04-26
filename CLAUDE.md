# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`overlord.html` — a single-file, self-contained 3D browser game ("OVERLORD — Awakened"). No build step, no dependencies beyond a CDN. Open directly in a browser (`file://` works).

## Architecture

Everything lives in one HTML file with three `<script>` blocks in strict order:

1. **Boot script** (before Three.js CDN) — defines `startGame()`, `window.onerror`, and the Enter-key listener. Uses `window._gs = true` as the flag to signal game start. The Tab key camera-cycle handler also lives here via a closure over IIFE variables.
2. **Three.js CDN** — `https://unpkg.com/three@0.160.0/build/three.min.js` with an `onerror` that surfaces load failures on-screen.
3. **Game script** — all game logic in an IIFE. Checks `window._gs` in the update loop (not in event handlers) to avoid pointer-lock timing bugs.

## Critical patterns

**Never gate game start on pointer lock.** `requestPointerLock()` returns `undefined` in many browsers; wrap in `tryLock()` which uses `try/catch`.

**Use `var` everywhere** — avoids scoping edge cases in inline script context.

**Sound** is Web Audio API only — `tone(freq, dur, type, gain)` and `noise(dur, gain, cutoff)`. No external audio files.

**`pressedCode(k)`** is edge-triggered (via `prevK` diff). Use it for all one-shot abilities. Polling `K[code]` directly is only correct for held actions (beam, flight up/down).

**Character rotation** — `player.group.rotation.y = camYaw` (NOT `camYaw + Math.PI`). The figure's default +Z face direction matches the camera-forward direction.

**Pre-allocated vectors** — `_fwd`, `_camTgt`, `_htP/_htTo/_htProj` (findHitTarget), `_ebEnd` (eye beam) exist to avoid per-frame GC pressure. Add new ones at module scope rather than inside functions.

## Player controls

| Key | Action |
|---|---|
| WASD / Arrows | Move |
| Mouse | Look |
| Space | Jump (double) / Hover hold |
| Shift | Blink (`doBlink`) |
| LMB | Plasma punch (`doPunch`) |
| RMB hold | Dual eye laser + auto-aim (`P.beam`, `autoAim`) |
| Q | Ground/aerial slam (`doSlam`) |
| E | Telekinesis lift / hurl (`doLift`) |
| R | Time fracture — slow enemies (`doTime`) |
| F | Flight toggle — Space=up, Ctrl=down (`doFly`) |
| G | Gravity well (`doGrav`) |
| X | Regenerate HP (`doRegen`) |
| TAB | Toggle camera: Third Person ↔ First Person |
| P / Esc | Pause |

## Key globals

| Variable | Purpose |
|---|---|
| `W` | World half-size (600); player/entity clamped to `±W` |
| `P` | Player state — hp, en, rage, pos, vel, all cooldowns (`blinkCD`, `slamCD`, `liftCD`, `timeCD`, `gravCD`, `regenCD`), active timers (`timeT`, `regenT`), flags |
| `player` | `buildFig` result for the hero |
| `aura` | `PointLight` attached to `player.group`; color set to red during beam, green during regen, blue otherwise |
| `enemies[]` | Active enemy objects (`entityType:'enemy'`) |
| `peds[]` | Pedestrian objects (`entityType:'ped'`) |
| `bullets[]` | All in-flight projectiles |
| `particles[]` | Short-lived `spawnP` meshes; capped at 140 active |
| `destructibles[]` | Cars (`entityType:'car'`) |
| `shocks[]` | Expanding `RingGeometry` shockwaves |
| `bldBounds[]` | Building footprints `{x1,x2,z1,z2,h}` for player collision |
| `camYaw` / `camPitch` | Camera orbit angles; `autoAim()` mutates these during beam fire |
| `camMode` | 0 = Third Person, 1 = First Person |
| `CAM[]` | Camera preset array `{n, d, fov, pd}` — only two entries |

## Entity system

All damageable entities carry `dead`, `hp`, `hitT`, `entityType`. `findHitTarget(origin, dir, maxD)` uses pre-allocated vectors and routes damage:

```
kind === 'enemy'  → damageEnemy()
kind === 'ped'    → damagePed()
kind === 'car'    → damageCar()
```

Telekinesis: `lifted:true` → position managed by `P.held` loop. `throwVel:Vector3` → entity treated as projectile with gravity, deals splash on landing.

## Eye laser system

RMB fires two red `CylinderGeometry` beams (`eyeBeamL`, `eyeBeamR`) from world-space eye positions computed each frame:

```js
ec = Math.cos(camYaw); es = Math.sin(camYaw);
leftEye  = (P.pos.x - 0.15*ec + 0.36*es,  P.pos.y+2.6,  P.pos.z + 0.15*es + 0.36*ec)
rightEye = (P.pos.x + 0.15*ec + 0.36*es,  P.pos.y+2.6,  P.pos.z - 0.15*es + 0.36*ec)
```

Both beams converge at the `findHitTarget` hit point (or 350 units forward). `placeEyeBeam(mesh, sx,sy,sz, ex,ey,ez)` handles positioning and orientation. The old blue `beam` mesh is kept but permanently hidden.

## Auto-aim (`autoAim(dt)`)

Called every frame while `P.beam` is true. Finds the highest-scoring enemy (dot product with camera forward, distance-weighted, within 110 units and 75° cone). Smoothly lerps `camYaw` at 5×/s and `camPitch` at 4×/s toward the target — feels magnetic, not instant.

## Camera system

`updateCamera(dt)` must receive `dt` — it uses frame-rate-independent lerp (`Math.min(1, speed*dt)`). Third-person lerps at 16×; first-person snaps at 30×. First-person hides `player.group` and looks along the full pitch+yaw direction. The legacy `camDist` variable is gone; use `CAM[camMode].d`.

## Terrain

`terrainY(x, z)` is authoritative ground height (sine-wave formula). No mesh raycasting. Terrain rises outside city radius 180.

## Enemy types

| Type | HP | Speed | Fire rate | Notes |
|---|---|---|---|---|
| soldier | 20 | 4.5 | 1.4s | single bullet |
| swat | 35 | 5.0 | 1.0s | single bullet |
| mech | 120 | 2.6 | 1.8s | 3-spread burst, has glow light |
| sniper | 25 | 3.0 | 2.4s | 60-unit range |
| titan | 300 | 1.8 | 2.4s | scale 2×, has glow light |

## Wanted / spawn

`P.wanted` 0–5 float. Decays 0.04/s. Star tier indexes into `STYPES[]`. Max active enemies = `8 + floor(wanted)*4`.

## Figure builder

`buildFig(col, scale)` → `{ group, body, head, eyeL, eyeR, armL, armR, legL, legR }`. Eye materials on the hero are separate `MeshBasicMaterial` instances so they can be recolored independently (blue → red on beam, green on regen).
