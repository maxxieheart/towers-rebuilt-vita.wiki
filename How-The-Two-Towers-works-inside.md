# 5. How The Two Towers works inside

[Home](Home) · previous: [Porting from the discs](Porting-from-the-discs) · next: [Level by level](Level-by-level)

What the engine (Stormfront Studios, 2002) does, in the order a level runs. Addresses are the Xbox program's.

## 5.1 A level is a bundle

- Each level is one file per hero: `02gate2.bfa` (Aragorn), `.bfg` (Gimli), `.bfi` (Isildur), `.bfl` (Legolas). The
  "mission file" number (0–13) picks the level; the hero picks the file.
- A bundle holds the world (sectors, geometry, light maps), textures, characters and animations, cut-scenes ("bard"),
  particle effects, sounds, the HUD's pictures, databases (enemies, weapons, upgrades) and **the Lua script heap**.
- **Order matters while loading.** `ClHud::initialize` runs *before* the objects are created on the Xbox. The port once
  ran it after the first script triggers, wiping what they set: the Hornburg walls' wall meter maximum went from 11 to 0
  and the level was lost after 38 seconds.

## 5.2 Objects, names and messages

- Everything in a level is an object with a **name** (e.g. `aragornHero7424794`, `sector_3rd2`, `trigCapacitorFrodoEnding`).
  Scripts never hold pointers: they always refer to objects by name.
- Objects talk through a **message queue** (`MSG_*`): triggers, hits, deaths, animation-state callbacks, "projectile
  landed", "killing blow", and so on. Many messages are deferred to the next tick.
- **Script objects** get events (`OnTrigger`, `OnAnimStateEnter`, `OnBrainStateEnter`, `OnCinematicEnd`, ...: 25 in all).
  An object's handler table is the Lua global with the object's name.
- **Logic is wired from small parts**: trigger boxes, "expanders" (one trigger fans out to many), delays, capacitors and
  AND/OR gates, spawners. A level's story is chains of these. For example, the end of a level is an `EndLevel` object
  (`EndMission 140`, result 1 = won, 5 = lost, 6 = go on to mission 13) at the end of a chain, usually after a
  cut-scene's `OnCinematicEnd`. There is no other win/lose code.

## 5.3 Characters: brains, animation machines and services

- Every character has an **animation machine** and a **brain machine**, both data-driven state machines defined by the
  level's scripts (`OnInitAnimMachine`, `OnInitBrainMachine`). **Inputs** (`INP_*`: take damage, knock down, facing the
  attacker, ...) drive transitions; entering and leaving states calls back into the script.
- The 7th value of `OnAnimStateEnter` is "the other object" (e.g. who struck). After a **shove** the original leaves it
  empty, so some scripts' requests (`SetMotionState(nil)`) do nothing in the original too. The port logs it once.
- **Services** are small timed jobs (rotate to, move to, follow, damage boxes ...) requested by brains and scripts and
  run each tick from a pool. The pool was once never started in the real game, only by a test, and filled up level by
  level.
- **Damage** comes from "damage boxes": a weapon's swing, an oil fire, a blast. Boxes have a kind (fire = 7, oil = 0x0c,
  ...) and a rate. A fire's box must move with its trigger corners: moving only its position did no damage at all.
- **"On screen" matters for gameplay.** Bit 15 of an object's flags is set by the *drawing*. Without it every blow used
  the off-screen rule and no gate, cart or barricade could be hit.
- **Animation time** is passed in whole milliseconds. At 60 fps that made everything 4% slow, so the port carries the
  fractions over (a deliberate deviation for 60 fps).
- **A script's one-off animation must count as the state's own**, or its "ended" message is never heard. Rohan 2's
  executioner froze on the last frame of his blow until this was fixed.
- **Quaternions**: the game's quaternion-to-matrix code (`0x2ca60`) is the transpose of the textbook one, and a rotation
  key's top bit negates the whole quaternion, not only w. Getting either wrong bends every joint (2,532 of 4,802
  animations had misplaced joints).

## 5.4 Cameras

- The game camera (`GameCamera`) runs **camera modules** (behind the hero, path cameras, fixed "prison" cameras, ...)
  and blends between them with transitions. Script objects (`cameraObj`) switch modules.
- The camera has a **sector**: the floor under it at the start, then updated each time it crosses a portal
  (`isPortalCollision`, `0x43b00`). Path and plane cameras carry their sector along their path. The drawing starts
  from this sector (5.6), so a wrong sector means missing pieces of the level.
- **The stick steers by the camera.** If the camera's heading is not filled in, the stick steers by the compass.
- Cut-scenes ask for their own field of view (`fov_want`, applied at `0xe3060`): Fangorn's opening is at 25°, not 45°.
- On the Vita's wider screen the prologue camera shows 72° across where a 4:3 TV showed 58°. The camera's placement was
  measured from the original's memory (21.4 behind and 11.1 above Isildur).
- **After a hard cut** to a script camera, the stick keeps the heading it had before (`ClPlayer::cameraHasCut`,
  `0x97e10`) until the stick is moved clearly; without it the hero turns mid-run at every cut.
- A timed double-tread camera sends its script **trigger 11** when it reaches its end; scripts can wait for it.
- The levels' camera objects use these kinds (from a run of all 14): "prison" (1, a camera kept inside an area, the
  most common), anchored (4), tread and double tread on rails (5, 6), the boss camera (12), the clamped spline (13,
  Weathertop); besides them the game's own cut-scene camera (16) and death views (18, 20).
- **The death view** (`0x69130`): only when nothing is in the way 30 units above the hero (under a roof the game goes
  straight to the menu). For 10 seconds the clock slows from half speed to a stop, the HUD goes, the burning Eye film
  fades in over the hero (`0xe94e0`, its alpha), then the mission is lost and the menu shows over the Eye.

## 5.5 Cut-scenes ("bard")

- Cut-scenes are played by `ClBard`: orders that move a camera along keys, create actors, put things in hands, play
  animations and sounds, and finally call `OnCinematicEnd`.
- They do a lot of real work: in the 14 Aragorn levels, cut-scenes create 528 characters, hand out 1,094 items and place
  120 objects (including the Deeping Wall's gate).
- **Hand numbers**: 0 is the left hand, 1 the right (the port had them swapped in all 1,040 orders; Saruman's staff in
  the last scene showed it).
- `propCreate` finds a level **prop** by name, not an actor: Rohan 2's opening throws carts and a wheel at the gate.
- A cut-scene's camera has its own sector, taken from its data.
- The port's skip button runs a cut-scene to its end without drawing, so everything it does still happens.

## 5.6 The world: sectors, portals and ShowSector

This part caused the most "missing scenery" bugs, so it is described in detail.

**The pieces:**

- A level's world is split into **sectors** (areas). Each sector holds **leaves** (octree boxes), and each leaf holds
  **batches** (triangle strips with one texture). Each sector has a bounding box.
- Lighting is simple: texture × light map (or × vertex colour); Xbox colours are exactly twice the PS2's.
- Nothing is culled by facing: the "two-sided" flag never matters because back-face culling is a debug option nothing
  turns on. With culling, half of Fangorn's hanging moss went missing.
- Cut-outs (leaves, moss, fences) use **alpha > 0** with no blending, and each texture has its own filter (many
  "nearest, no mips"). Smoothing them gave see-through edges and white halos.

**Two kinds of levels:**

1. **Levels with portals** (Gates of Moria 3, Amon Hen 5, Fangorn 10, Rohan 1 6, Rohan 2 19 portals). A portal is a
   doorway between two sectors. The original draws (`0x45430 → 0x44ac0`) from the camera's sector outward through the
   portals the camera can see through, narrowing the view at each one. Each portal also carries a **depth** (how many
   steps further the walk may go): almost always 1. Every level's last sector ("Default", plus Amon Hen's Sector07) has
   no portal leading to it and is always drawn whole.
2. **Levels without portals** (e.g. Balin's Tomb, Rohan 3, Helm's Deep, Orthanc) instead let the **scripts switch whole
   sectors off and on** (`ShowSector`, binding at `0xb4220`, setter `0x43f70`). Balin's Tomb switches off sectors 3 and 4
   (the parts outside the troll's room); Rohan 3 switches off 3 and 6 a few seconds in (draws 1,977 → 607).

**What the port learned, the hard way:**

- **The level data's walk depth assumes a camera near the ground.** From a camera high above everything, the walk stopped
  one sector too early and the ground beyond was left out: black. The port draws every sector whole when **no sector's
  box holds the camera at all** (Rohan village: 149 of 220 high views had black before, 5 after).
- **The camera can be in one sector's space while its recorded sector is another.** At the Gates of Moria the camera
  behind Gimli went round the end of a doorway into the next sector without crossing it. The port also walks from **the
  hero's own sector** (the floor under him) when the camera is inside that sector's box.
- **Do not simply walk from every sector whose box holds the camera.** Outdoor boxes are huge and overlap. In Rohan 2 this
  brought back the picture of the barn door after Gandalf blasted it. Its picture belongs to an outdoor sector, and only
  the portal walk hides it.
- **Do not ignore the depth limit** either, for the same reason, even though it costs almost nothing.
- **What shows where nothing is drawn is the background.** It was light blue, so any switched-off sector seen from the
  wrong angle showed as a bright hole in a dark room. It is now the level's fog colour (black without fog). Outdoor
  levels draw a sky box over all of it anyway.
- **Some gaps are the original's own.** With the original pinned at the Gates of Moria, some camera angles also drop the
  overhanging rock, exactly as the port does. Check the original before "fixing" a gap.

## 5.7 Lighting characters

- Sun + a fill light (the sun turned 150°, 0.4 of its colour) + the 2 nearest point lights + ambient, all from the world
  header. Items held in a hand get no point lights.
- **The ground colour tints characters** (0.2–1, from the light map under them); without it everyone was in full light.
- Lights stay fixed in the world when a character turns; only the shine uses the view direction.
- **Shadows** are stencil volumes from a separate shadow mesh (633 of 677 models); how much light a shadow keeps varies
  by level (0.80 down to 0.35).
- Frodo wearing the Ring (+0x110 bit 18) is drawn only as a shine.

## 5.8 Water

- Water patches carry their own meshes (all 1,110 in the 14 levels). Colour = bytes / 128 × sun colour; the Gates' lake
  is opaque, Rohan's 0.5, Fangorn's 0.8.
- Waves: vertices rise by the wave height × one of 7 tables of 32 waves. A `float[32]` uniform corrupted memory under
  vitaGL / Vita3K, so the waves are done on the CPU.
- Procedural water (Fangorn, the Gates, Rohan 1/3, Helm's Deep) is a 128 × 128 ripple height map stepped 30 times a
  second; drops are 2 units across.
- Reflections: a 256 × 256 picture of the mirrored sky; each character is mirrored about its own water height and only
  the part above water. The lake is drawn after the characters, so it hides what is in it.
- Characters wade, ripple and splash only if their surface height (+0x2c0) is set; it was 0 for everyone at first.

## 5.9 Effects

- **Particles**: 18,328 effect definitions over the discs; 442 effects are placed in the levels and were at first never
  drawn (wrong list, wrong "seen" test). Fires and explosions give light only if the light hook is connected.
- **Heat haze** (`HeatHaze(object, base width, top width, height, split x, split z)`): a camera-facing trapezoid grid that
  samples a copy of the screen, inner points wobbling by 0.05 × one of 11 sines. At most 10 at once. Rohan 2 has 2 from
  the start plus 14 turned on later. On the Vita, see chapter 2 (the last shown picture, 35% strength).
- **Decals, weapon trails, burning, stuck arrows, lens drops, rain and snow** are all in the engine; snow presence at the
  Gates has not been compared with the original.
- **Motion blur in cut-scenes**: the last frame laid over the new one at 0.2 + 0.8 × amount.

## 5.10 The HUD and the front end

- HUD pictures and fonts come from each level's bundle; the menus' pictures from `UI/*.BFF` (`mainmenu.BFF` is 11 MB).
- Menus are screens with numbers: 1 map, 4 main menu, 5 options, 6 play, 9 results, 10 shop. The pause menu's Options
  and shop keep the level loaded underneath.
- The game's own texts include a checkpoint line, "Try Again" (string `0x9c`), used at the Gates of Moria boss.
