# Prompts

Every prompt sent so far while building the low-poly racing game ([index.html](index.html)), in order, with the commit that contains its result. Prompts are quoted verbatim, typos included.

| # | Prompt (short) | Commit |
|---|----------------|--------|
| 1 | Starter: low-poly Three.js racer, no external assets | `dcc4fde` |
| 2 | Normal map for surface detail | `58bb56a` |
| 3 | Soft shadows to ground objects | `b9deef7` |
| 4 | Ambient occlusion in corners | `3993a73` |
| 5 | Volumetric light through light fog | `4e4d7e2` |
| 6 | Bloom on emissive surfaces only | `8f23d98` |
| 7 | ACES tone mapping, balance exposure, run smoothly | `be2b8e9` |
| 8 | Remove blue/white barricades and starting gate | `c504ac1` |
| 9 | Dense forest on both sides, culling, light trees | `c62ba98` |
| 10 | Fill prompts.md with all prompts and commit hashes | `c62ba98` |
| 11 | New assets get all earlier treatments; remove cones, kerbs, gravel; add bushes and wooden fence | `adf533a` |
| 12 | Log every delta in prompts.md | `adf533a` |
| 13 | Remove lap/time/last/best HUD and bottom-left control tips | `9eaf780` |
| 14 | Camera only half as far back at full speed | `68a4db7` |
| 15 | Real mountains (not cones), same-style sky, memory-light | `f07b0f5` |
| 16 | Mountains too many: back to sparse peaks; clouds stay | `f07b0f5` |
| 17 | Linear start-to-finish road, no flags, slow-mo + green WINNER on finish | _not committed yet_ |
| 18 | Road keeps bending past the finish (no hard stop); tidy memory/GC | _not committed yet_ |

---

## 1. Starter game

**Commit:** `dcc4fdebc40e8c3efdc1b014dac9074bb7f14b85` (`dcc4fde`) — "sonnet5.5/0.65"

````text
I am building a 3D low-poly car racing game starter using Three.js with NO external assets (no external .glb/.gltf models, textures, or audio files). Everything must be created procedurally using Three.js geometries and materials.

Think step by step first, briefly outlining your architecture and physics approach, then provide complete, runnable starter code (a single self-contained HTML file using ES modules / Three.js via CDN so I can open or serve it easily and see it work right away).

Requirements for the starter:
1. Low-Poly Car (Polygons Only):
   - Build a recognizable car out of basic/low-poly geometries (chassis/body, cabin, wheels that spin and steer on the front axle, headlights/taillights).
   - Use flat-shaded or crisp low-poly materials with distinct colors so orientation and turning are easy to read.

2. Racing Track & Environment:
   - Create a closed circuit/loop track with straights and turns, clear lane/edge markers or barriers/kerbs, and simple low-poly surroundings (ground plane, low-poly trees/cones/pillars along the outside) for depth perception.

3. Arcade/Sim-Lite Car Physics:
   - Controls: W/Up to accelerate, S/Down or Space to brake/reverse, A/Left and D/Right to steer, and R to reset the car cleanly onto the track if stuck.
   - Include forward velocity, drag/rolling resistance, steering responsiveness tied to speed, and basic lateral grip/drift feel so corners feel fun rather than robotic.
   - Keep track boundaries or collision/off-road slowdown working reliably so the car cannot just clip infinitely into empty void.

4. Camera & Minimal HUD:
   - Smooth third-person chase camera behind and slightly above the car that looks ahead of the vehicle.
   - Lightweight on-screen HUD showing current speed, lap counter / lap time, and control hints.

5. Clean Structure & Tunable Constants:
   - Put key tuning values (max speed, acceleration, turn speed, grip, camera lag) in a clearly labeled config object at the top so I can easily experiment.
   - Use a delta-time game loop (`dt` clamped) so movement is consistent across frame rates.

Keep the code clean, well-commented, and free of placeholders or missing imports.
````

## 2. Normal map

**Commit:** `58bb56a5d6fe87af69bb8e314b14a0d149c1e6ba` (`58bb56a`) — "normal maps for surface detail/0.84"

```text
Normal the map for surface detail
```

## 3. Soft shadows

**Commit:** `b9deef73dd876f9828ee0094430bec6bb45e21bc` (`b9deef7`) — "soft shadows to ground object/1.01"

```text
Soft shadows to ground objects
```

## 4. Ambient occlusion

**Commit:** `3993a73bd20a2ad2b1479e362b07e64b63f6293d` (`3993a73`) — "ambient occlusion/1.17"

```text
ambient occlusion in corners
```

## 5. Volumetric light

**Commit:** `4e4d7e22fadc6ac140324b0c0df89eba2588a54b` (`4e4d7e2`) — "volumetric light through light fog/1.45"

```text
VOLUMETRIC LIGHT THROUGH LIGHT FOG
```

## 6. Selective bloom

**Commit:** `8f23d98c20b9cc22af86ac5d9097da367654a588` (`8f23d98`) — "boom on emmisive surfaces only/1.66"

```text
boom on emmisive surfaces only
```

## 7. ACES tone mapping and performance

**Commit:** `be2b8e948a6ccf8dd3738ff55b01f04a2a7288de` (`be2b8e9`) — "ACES tone mapping, then balance exposure. keep it running smoothly in the browser/1.91"

```text
ACES tone mapping, then balance exposure. keep it running smoothly in the browser
```

## 8. Street style: remove barricades and gate

**Commit:** `c504ac1f5a2c21243b1c18c9aa2054195d74bd1e` (`c504ac1`) — "remove the blue white barricades, and the starting gate, this game is more of street style and not formula style racing/2.10"

```text
remove the blue white barricades, and the starting gate, this game is more of street style and not formula style racing
```

## 9. Dense forest

**Commit:** `c62ba98bd43ec23cc9f97100bb16677ab28071dc` (`c62ba98`) — "2.90" (same commit as #10; its subject is only a cost number)

```text
the surrounding should be a forest with a lot of dense tree, i must not be able to see the horizon on either sides because of the dense forest. ensure there is proper memory management that means vanish the trees that aren't in my camera. the trees themselves have no collision since the barricade alone will prevent me from going to the forest. ensure they are as light as possible. it will also help with rays of lights going through the trees.
```

## 10. This file

**Commit:** `c62ba98bd43ec23cc9f97100bb16677ab28071dc` (`c62ba98`) — "2.90"

```text
can you fill the prompts.md will all the prompts i hit so far, and with commit hash
```

## 11. Treat new assets like everything else; swap kerbs/gravel for bushes and a fence

**Commit:** `adf533ace9bf3ad8d82da2e9bfbf1ff99ea119a7` (`adf533a`) — "4EUR" (same commit as #12)

**Delta:** removed the traffic cones, red/white kerbs and gravel run-off (and their gravel normal map and config). Added chunked, streamed bushes covering the strip beside the road (no collision) and a wooden post-and-rail fence at the boundary (the only collision). Introduced a shared chunk-field system that now also drives the forest. Standing rule: every new asset gets all earlier prompts applied.

```text
from now onwards, any new asset you add, ensure all the previous prompts are applied to it. now remove the contes and the red/white stripe pavements and the race course mud, and add bushes to cover those tracks, add a wooden fence o. the busehs dont need any collision or anything since the fence alone has the collision
```

## 12. Log every delta

**Commit:** `adf533ace9bf3ad8d82da2e9bfbf1ff99ea119a7` (`adf533a`) — "4EUR"

**Delta:** this file now gets updated after every change: new prompt text, a one-line summary of what changed, and the commit hash once known.

```text
for every delta fill the prompt.md
```

## 13. Strip the lap HUD and control tips

**Commit:** `9eaf7801a510a10c8df173eb258adda379df5ff5` (`9eaf780`) — "4.32"

**Delta:** removed the top-left LAP / TIME / LAST / BEST box and the bottom-left control-tips box from the HUD. Since nothing displays lap data any more, the lap-counting code (checkpoints, timers, lap toasts, `fmtTime`) was removed too. The HUD now shows speed (plus the "OFF ROAD" / "WRONG WAY" warning and the reset toast). The checkered start line stays as road decoration.

```text
remove, LAP TIME LAST BEST, remove the control tip on the bottom left.
```

## 14. Camera distance at full speed

**Commit:** `68a4db7daafd714893415679377df8f67c9cfeef` (`68a4db7`) — "4.65"

**Delta:** measured the chase camera at about 20 m behind the car at full speed (9.5 m base + 3.5 m speed stretch + ~7 m of follow lag). Replaced `speedStretch` with `distanceAtMaxSpeed` (10.5) and added `lagCompensation` (0.9), which leads the camera target by the car's velocity so the follow lag no longer pushes the camera back. It now sits at about 10 m at full speed, about half the old distance, and still eases through corners and speed changes.

```text
when i reach full speed, the camera is very very far away back, i only want it to be half of the current far away when full speed is achieved
```

## 15. Mountains, sky and clouds

**Commit:** `f07b0f5` — "5.76" (shared with #16).

**Delta:** replaced the 18 cone "mountains" with two layered ridged-noise ranges (rock, forest and snow tones, baked haze and valley darkening, rock normal map), each cut into 8 sectors that are frustum-culled. Added a faceted low-poly gradient sky dome that follows the camera, and one instanced mesh of low-poly clouds that drifts slowly. All of it is visual-only (no collision), built once with shared materials and no per-frame allocation. The far plane moved to 2000 and the sun glow sprite to 1600 so both sit inside the sky.

```text
can you ensure the mountains are not just triangles, again, they dont need any collision or anything since car will never reach there, keep memory managment in mind. also the sky, keep it the same style, it doesnt need any collision management or anything that an actual object requires. its only for visual. keep memory management in mind so that the game continues running smoothly
```

## 16. Fewer mountains

**Commit:** `f07b0f5` — "5.76" (shared with #15).

**Delta:** #15's continuous mountain ranges walled in the whole map, so they are gone. Back to 18 isolated peaks at the original positions and sizes (650-900 m out, 90-210 m tall), but each is still a jagged peak with ridged slopes, rock/forest/snow colours, baked haze and the rock normal map, instead of a plain cone. They are built from 6 shared shapes (about 200 triangles each) as 18 separately culled meshes. The sky dome and clouds are unchanged. `CONFIG.backdrop.ranges` and `sectors` are replaced by `CONFIG.backdrop.mountains`.

```text
there are way too many mountains, its like the eniter map is border by mountain. keep the mountain like before. the clouds are decent
```

## 17. Linear road, finish with slow-mo WINNER

**Commit:** not committed yet.

**Delta:** the track is no longer a loop. The spline is open (start to finish, about 1.2 km) with no wrap-around in the physics, the road strips, the fence or the AO decals. The checkered start line is gone, and no finish flag was added. Both ends of the road are closed by a wooden cross fence (`CONFIG.track.endCap`) with a forest wall behind it, so the car can't leave and the horizon stays hidden. The cross fences reuse the fence instance mesh and the wall uses the forest chunk streaming, so there is no extra per-frame cost. The car starts a few metres past the start end. Crossing `FINISH_INDEX` (`CONFIG.track.finishRunOut` samples before the road end) ends the race: input is ignored, the car auto-brakes, time eases down to `CONFIG.finish.slowMo` (0.25) and a big green GTA-style "WINNER" (Impact, black outline) fades in. R after the finish restarts at the start.

```text
I dont want the map to be circuit, keep it linear style with a start and a finish. remove the starting flag and finishing flag since the forests wont have those. when the player finishes, just slow mo and write winner in green like in gta
```

## 18. Road bends on past the finish; memory and garbage collection

**Commit:** not committed yet.

**Delta:** the finish is now a control point of the route (`CONFIG.track.finishPoint`) and the road carries on past it as an S-bend (5 extra points, about 300 m, `samples` 600 to 800) that swings away from the start and fades into forest and fog, so the finish no longer looks like a dead end. The old end fence and forest wall still close the far end of the road but sit about 300 m behind the bend, out of sight, and the car brakes to a stop long before them. Nothing extra is placed after the bend. Memory and garbage collection: chunk builds now reuse one set of scratch arrays instead of allocating new ones, per-instance position and shape objects are written into reused buffers, the chunk scan reuses its candidate list and no longer allocates `[distance, chunk]` pairs, `readInput()` returns one reused object, and a freed chunk drops its instance buffers so both the GPU and JS sides can be collected. Shared geometries, materials and textures are still created once and never disposed.

```text
though the finish is present, i can see the forest just ending in the front with an end fence, keep the road a bit bent there and so that player feels there is more of a road in the front and not a hard stop, but the player wont really go ahed since the race has ended. so you dont need to fill any obstacles after the road bend, but make sure it looks like a continous bend. ensure that memory is managed and garbage is collectedto have the best performance
```
