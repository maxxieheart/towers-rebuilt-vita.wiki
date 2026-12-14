# 6. Level by level

[Home](Home) · previous: [How The Two Towers works inside](How-The-Two-Towers-works-inside) · next: [What the port adds](What-the-port-adds)

The game has 14 missions. Each is listed here by its file name (the same in every note, log line and test), with its
mission number, what is special about it, and the bugs found in it. Speeds are frames a second on the real Vita in
normal play.

| Mission | File | Short description |
|---|---|---|
| 0 | 00ISUL1 | The prologue on the slopes of Mount Doom, played as Isildur |
| 1 | 01WEAT1 | Weathertop, night, the Ringwraiths |
| 2 | 02GATE2 | The Gates of Moria and the Watcher in the lake (portals) |
| 3 | 04BALIN1 | Balin's Tomb and the cave troll (ShowSector) |
| 4 | 13AMON1 | Amon Hen, the Uruk-hai, Lurtz (portals) |
| 5 | 14FANG2 | Fangorn Forest (portals) |
| 6 | 16ROHAN2 | A burning Rohan village: villagers, a barn, the executioner (portals) |
| 7 | 16ROHAN1 | Rohan village fighting in the open (portals) |
| 8 | 16ROHAN3 | The road, the warg riders (ShowSector) |
| 9 | 17TOP1 | Helm's Deep, on the wall: ladders |
| 10 | 18HOLE1 | Helm's Deep, the gate and the catapults |
| 11 | 20YARD1 | Helm's Deep, the courtyard and its barricade |
| 12 | 21ORTH1 | The secret mission: the Tower of Orthanc |
| 13 | 21ORTH2 | The Saruman scene at the top (a cut-scene level) |

The game also hides the PS2-only level 98NLC ("New Line Zoo"), a hall with every character in it; the port uses it
as its character viewer.

## 00ISUL1: the prologue

- The camera's placement was measured in the original's memory: 21.4 behind and 11.1 above Isildur.
- Up to 30 screens' worth of smoke and fire overdraw in its first seconds (about 0.5 ms each on the Vita).
- Used as the standard test for character skinning speed: full CPU 17.7 fps, CPU + GPU 27.4–30.5, all on the GPU 44.8
  after the `int()` rounding fix.

## 01WEAT1: Weathertop

- The torch must be relit at the fire after ten swings.
- One heat haze. One placed "propObj" box looks like a leftover marker.

## 02GATE2: the Gates of Moria

- **The Watcher**: block its arms, hit it while it is stunned, shoot when it rises. The death menu's "Try Again" belongs
  to this boss in the original.
- The swamp lake is near-opaque blue-grey with reflections at about half strength; its waves are 0.3 high.
- The only fixed point lights placed in any level are here. Snow falls; not compared with the original yet.
- **Portals: 3.** The camera often slips round the end of a doorway into the next sector without crossing it (5.6). The
  overhanging rock over the ravine went missing; fixed by also walking from the hero's sector. Some camera angles also
  lose that rock **in the original**: compare before changing.
- A half-second stall once at the same ravine spot on the Vita, cause not yet known.

## 04BALIN1: Balin's Tomb

- **No portals: ShowSector** switches off sectors 3 and 4 during the troll fight. Seen past the room's edge, they showed
  as a bright blue hole until the background became the fog colour.
- **A checkpoint** the port added: the level has a prepared second start (`TrigMissionStart`, respawn id 1) that no
  script ever chooses. The port chooses it after the cave troll's film (`delayExpander_2nd`).
- Two long "slow frames" (8–12 s) are its films. Explosions are the heaviest moments.

## 13AMON1: Amon Hen

- **A time limit** to reach Frodo; if the hero dawdles, the losing scene `CinLose` plays.
- **The oil archers**:
  - The bags never lit: the projectile-type test was inverted and "projectile landed" (message `0x13`) was never sent.
  - Fires did no damage: the damage box's trigger corners did not move with it.
  - Bags floated in the air after a throw: a bag taken off a bone keeps its parent; the Xbox only draws it through the
    bone.
  - Heroes take half damage from oil fires, a port choice made on request (Uruks take full).
- **Portals: 5** (plus the always-drawn Sector07).
- A mid-level film (Boromir) is followed by a cut-scene; the ending is a cut-scene of Frodo leaving, then a film.
- One shader per case took it from 40.6 to 59.7 fps.

## 14FANG2: Fangorn

- **Portals: 10.** The "Default" sector must always be drawn, or the hollow log showed black.
- Leaves are "nearest, no mips" and blocky up close, as on the Xbox. Hanging moss must not be back-face culled, and its
  cut-outs need alpha > 0.
- Its opening cut-scene is at 25°, not 45° (the cut-scene's field of view).
- Turned far round with the look-round camera, the scenery simply ends in places.

## 16ROHAN2: the burning village

- **Portals: 19**, the most of any level.
- **Win conditions found by the automatic play-through:**
  - Break the fence and `bar_propObj19` within about 10 s, or three villagers burn.
  - The old man is freed by breaking `cine_roof`, which lies under the hero: only downward blows reach it.
  - `villagerObj10` falls out of the world from the start.
- **The barn door**: after Gandalf blasts it, its flat picture (which belongs to an outdoor sector) must stay hidden.
  Only the portal walk hides it, which is why the walk is not made looser.
- **The executioner** (Raj) froze on his blow's last frame until a script's one-off animation counted as the state's own.
- **The opening** throws carts and a wheel at the gate (`propCreate` finds props, not actors).
- **Heat haze**: 2 at the start, 14 more later. On the Vita the haze over the burning roof smeared into a box until it
  was faded with view movement and cut to 35% strength.
- **A checkpoint** the port added: its unused second start, chosen at the quad at the village's edge (`delayExpander`).
- The first big Vita speed-up was measured here: 3,395 draws → about 150.

## 16ROHAN1: Rohan village in the open

- **Portals: 6.** Its ground went black from a high camera (the walk's depth limit; fixed by drawing everything when no
  sector's box holds the camera).
- Eight props at the origin look like templates or markers; which flag hides them is unknown.
- Three heat hazes.

## 16ROHAN3: the road

- **ShowSector** switches off sectors 3 and 6 a few seconds in.
- **A checkpoint** the port added: `trigMissionStartObj2` (respawn id 1) is the warg fight with Sharku. It is chosen
  when the warg riders (named "DrNick" and "Krusty" in the data) are dead (`delayExpanderObj3_____2`).

## 17TOP1: on the wall

- Lost when more than 11 orcs stand on the wall for 20 s: kick the ladders down early.
- The HUD must be reset before the level's objects are made, or the wall meter's maximum (11) is wiped to 0 and the level
  is lost after 38 s.

## 18HOLE1: the gate and the catapults

- Lost when the gate falls (60,000 points of damage); won by breaking three catapults.
- **The heaviest level on the Vita**: about 41 fps average, up to 1,349 draws a frame, explosions covering up to 84 screens.
  The port's log now keeps its slowest 10 seconds to find out what to make cheaper.
- It once froze after ten levels on the Vita (a helper thread starved by a wait loop that never slept).
- 270 weapons of enemies still waiting in spawner pools floated, drawn for nothing, until they were hidden.
- A script asks to turn toward "the one who struck" after a shove, when there is none. The original does the same; the
  port logs it once.

## 20YARD1: the courtyard

- Lost when the barricade breaks (120,000 points).
- Lens drops (rain on the camera) cost 7 fps on the Vita until they reused the last shown picture.
- Its script adds to a field that was never set (`self.damage = self.damage + hit`): an original bug, kept.

## 21ORTH1: the Tower of Orthanc

- The only see-through batches of any level (a 600-high column, alpha 0.675). The shiny floor must write depth or shadows
  vanish.
- Ends with status 6: straight on to the Saruman scene.
- Also the floor of the port's Survival mode (with its story triggers stopped).

## 21ORTH2: the Saruman scene

- A short cut-scene level (11 objects): Saruman on the top of the tower. **There is no fight**, in the original too: with
  nobody pressing anything the original also plays the scene and ends the level after about a minute, then shows the
  results.
- After it the port once **closed itself** (back to the LiveArea): a line meant for automatic test runs treated the
  last level as the end of the run. In play the game now goes on to the results, as the original does.
