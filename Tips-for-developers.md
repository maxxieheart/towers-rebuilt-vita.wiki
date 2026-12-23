# 8. Tips for developers

[Home](Home) · previous: [What the port adds](What-the-port-adds) · next: [Function index](Function-index)

What to know before changing the port: the rules it follows, the test switches, and how its bugs were hunted.

## 8.1 Before you start

1. Read the project's [README](https://github.com/maxxieheart/towers-rebuilt-vita#readme), this wiki's [home page](Home)
   and [`docs/code-tour.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/docs/code-tour.md).
2. Build both the PC and the Vita version (chapter 3). After pulling changes that add source files, run `cmake build/pc`
   and `cmake build/vita` once: the source lists are collected by `GLOB`.
3. Most bugs can be reproduced on the PC build first, which is much faster than the Vita (8.3).

## 8.2 The rules the port follows

- **No game data, no original code, nothing made from the game in git.** Tool output goes to `out/` or `build/`.
- **Keep the original's behaviour**; document its quirks; mark the port's own additions as such in comments.
- **Check every change against the original**: the oracle tests for game logic, pictures of the original for looks
  (chapter 1.4).
- **Confirm on the real Vita** before calling something fixed; Vita3K hides some faults and has others of its own.
- **Write down why**: each fix's commit message says what was wrong, why, how it was checked, with numbers.

## 8.3 Running the PC build for tests

The PC build is the fastest way to reproduce nearly everything. A typical test run:

```sh
LOTR_HIDDEN_WINDOW=1 LOTR_NO_SOUND=1 LOTR_SKIP_CINEMATICS=10 LOTR_FIXED_STEP=33 \
  build/pc/lotr.exe disc -auto -novideo -mute -level 7 -hero 2 -levels 1 -level-seconds 30 -log-hero -shots <folder>
```

**Never open windows** during tests: `LOTR_HIDDEN_WINDOW=1` for the PC game. The original's runner hides its window by
itself.

Command-line words (also usable in the Vita's `game.txt`):

| Word | Does |
|---|---|
| `-level N` | start straight in mission N (0–13) |
| `-hero H` | 1 Aragorn, 2 Legolas, 3 Gimli, 4 Isildur |
| `-auto` | play by itself (the hero cannot die) |
| `-levels N` | stop after N levels (also ends the program after the last one, test runs only) |
| `-level-seconds S` | end each level as won after S seconds |
| `-max-frames N` | stop after N loop frames |
| `-novideo`, `-mute` | no films, no sound |
| `-log-hero` | the hero's position, camera and sector in the log every 30 frames (`LOTR_LOG_EVERY`) |
| `-shots <folder>` | where pictures go |

Test switches (environment variables, or `LOTR_X=value` lines in `game.txt` on the Vita):

| Switch | Does |
|---|---|
| `LOTR_FIXED_STEP=33` | the same game steps every run (repeatable) |
| `LOTR_SHOT_EVERY=N` | a picture every N frames |
| `LOTR_SKIP_CINEMATICS=N` | skip cut-scenes after N frames |
| `LOTR_AT="frame,x,y,z;..."` (+ `LOTR_AT_ONCE=1`, `LOTR_STAND=1`) | put the hero at a place at a frame, keep him standing |
| `LOTR_CAM="frame,px,py,pz,tx,ty,tz,fov;..."` | look from a place at a point (the start sector is the floor under the camera) |
| `LOTR_STICKS="lx,ly,rx,ry,from,to"` | hold the sticks |
| `LOTR_PRESS="frame:hexbuttons,..."` | press pad buttons (game numbering: Start 0x2, A 0x1000, B 0x4000, down 0x8) for 4 frames; frames count loop frames from when the level runs; use it **without** `-auto` |
| `LOTR_TRIGGER="frame,object;..."` | fire an object's OnTrigger |
| `LOTR_BREAK="frame,object;..."` | deal an object its health |
| `LOTR_FIND=name` / `#type` / `@x,y` | list matching objects with positions every 300 frames |
| `LOTR_RESPAWN=id` | start at a checkpoint |
| `LOTR_CHEATS=hex` | switch cheats rows on (1 = invulnerable) |
| `LOTR_NO_PORTALS=1` | draw every sector, no portal walk: the reference for "is something missing?" |
| `LOTR_HAZE_VITA=1` | the Vita's heat haze method on the PC |
| `LOTR_LEAVE=letters` | leave parts out, to measure their cost |
| `LOTR_TROPHIES=1` | count trophies in skipped test levels too |
| `LOTR_BUSY=ms` | waste time each frame (tests the frame-rate option) |

For the menus: the words `select` (straight to the map, everything open) and `shop` (straight to the shop);
`LOTR_MENU_PRESS="frame:hexbuttons,..."` presses buttons in the menus (frames counted from the program's start);
`LOTR_MENU_SHOT_EVERY=N` takes a picture of the menus every N frames. `build/pc/fe_view.exe <disc>/xbox --screen N
--frames F --shot f.bmp` draws one menu screen on its own at the Vita's size: `--screen 9 --results-demo` the results
with counts, `--level-up` the same while levelling up, `--screen 10` the shop.

Remember that **two runs are only comparable if they take the same path**: with `-auto` and `LOTR_FIXED_STEP` they do,
but a different camera or a cheat can change what happens. Compare frames by their content, not only by number.

## 8.4 Hunting a picture bug ("something is missing / black / wrong")

1. **Get the place.** Take a screenshot at once (`ssh -T vita 'screenshot -'`), then the log: the nearest `SLOW` line
   or `-log-hero` line gives the hero's position. Ask which level and hero, and what happened just before (a menu? a
   film? a checkpoint?).
2. **Reproduce on the PC** with `LOTR_AT` at that place (and `LOTR_CAM` for the camera if needed).
3. **Ask the reference questions**, in order:
   - Does it look right with `LOTR_NO_PORTALS=1`? If yes, it is the portal walk or ShowSector (chapter 5.6).
   - Does it look right with `LOTR_HAZE_VITA=1` off/on? (For smears over fires.)
   - Is it the same in the original? Run `tools/original/run.sh` with `hold.py` at the same place. **If the original
     does it too, leave it.**
4. **Measure, do not eyeball.** Small Python scripts that count black pixels, or the mean difference between two
   pictures, over hundreds of frames, turned vague reports into numbers (e.g. 149 → 5 frames).
5. **Instrument temporarily.** Add log lines marked `/* TEMP */` and remove them with
   `sed -i '/TEMP \*\//d' <files>` afterwards. **Careful:** a line that held real code *and* a TEMP marker is deleted
   whole. After removing, check `git diff` and restore any file that had only test changes with `git checkout -- <file>`.
6. **Fix, then check ordinary play did not change**: the same automatic run with and without the fix, comparing
   pictures frame by frame.
7. **A page drawn wider than it was made**: everything on it must follow the same rule - the background picture, the
   pieces drawn over it, the effects started at their places, any 3D figure. When the shop's and the results' pieces
   moved one way and the picture another, the white knots in the picture slid out from under the grade columns (up to
   90 pixels); only the player noticed. Draw the screen alone with `fe_view` and look at what the picture itself shows.

## 8.5 Hunting a speed problem

- The level summary's `ms a frame` and `late frames ... by the processor / the graphics chip` say which side to look at.
- The slowest 10 seconds' `TIME` lines (written when the level ends) split the level drawing into sky, scenery, lights,
  props, plants and water, and give draws, characters and particles at that moment.
- `LOTR_LEAVE` switches parts off; measure each part by its absence.
- **Remember the Vita is not the PC**: off-screen passes and cache tricks that help the PC can hurt the Vita. The lists
  of what helped and what did not are in chapter 2.4.
- One-off stalls of half a second at a level's first visit to a place may be the shader compiler or a first upload;
  check whether they repeat.

## 8.6 Hunting a crash

- On the Vita: is there a new `psp2core-*.psp2dmp` in `ux0:data`? If not, it may have been a freeze (then the log just
  stops) or the PS button.
- After a restart the crash's log is `game-log-previous.txt`.
- A clean exit after a "game ends" line is the program choosing to stop, not a crash (the Orthanc case).
- In Vita3K, a read violation at `0xFFFFFFFFFFFFFFFF` while freeing textures is usually the emulator's own weakness.
  Confirm on the real Vita before changing code.

## 8.7 Reading a player's report

- Players report what they see: "black boxes", "textures not loaded", "it went back to the LiveArea". Ask the one or two
  questions that decide the cause (which level and hero, where, after what: a menu, a film, a checkpoint?), then look.
- **Read the log first** (a test build's `game-log.txt`; release builds write none).
- **A fix tested only on the PC is not yet a fix on the Vita.** Say what was checked where.

## 8.8 Things not to try again

- A quarter-size off-screen pass for explosions (slower on the Vita).
- `glFinish()` before freeing a level or menu to cure Vita3K crashes (worse).
- Keeping a 1 × 1 white texture for the whole run (Vita3K went down after every level 1 or 2).
- Walking the portals from every sector whose box holds the camera (brings back Rohan 2's blasted barn door).
- Ignoring the portals' depth limit (same reason).
- Clearing to a bright colour (holes show).
- 8-bit water waves (zigzags and ripples that never die).
- Assuming Vita3K's memory numbers mean anything.

## 8.9 Useful one-liners

```sh
git log --oneline -S"<text>" -- <file>             # which commit added or removed a text
git log -L<from>,<to>:<file>                       # history of a few lines
python tools/hook_list.py                          # hooks nobody fills
python tools/vita_trophies.py --check <TROPHY.TRP> # what a trophy pack holds
ssh vita 'sha256sum ux0:app/LOTR00002/eboot.bin'   # which program is installed
ssh vita 'ls -l ux0:data/' | grep psp2dmp          # crash dumps
TT_POSLOG=500 bash tools/original/run.sh <dir> <pad> 72 <mission>   # the original's hero and camera, in numbers
```

To read what a level's scripts do, dump them (`tools/formats/luadump.py`) and search for an object's name, its
`OnTrigger` or `OnAnimStateEnter`, and the `PUSHINT.s <n>` before each `LIBCALL` (n is the binding number; its name is
in the bindings table, e.g. 250 `ShowSector`, 38 `SetMotionState`, 28 `SetTarget`).

## 8.10 Finding what was ported but never connected

A part can match the original exactly in the oracle and still do nothing in the game, because the line that hands it
to the rest of the game was never written. A player then notices something missing (the bow's target glow sat at the
hero's feet; heads never turned; smoke never drifted; arrows never set off triggers). Look for these on purpose:

- `python tools/hook_list.py`: every hook in a `*Hooks` set that the code calls and nothing fills.
- **Single function pointers with a do-nothing default** are invisible to that tool (`pfx_hook_wind = no_wind`): scan
  for every file-level function pointer and check that something assigns it.
- **Finished functions nobody calls** (`player_camera_has_cut` existed, matched the original, and was never called).
- For each gap, read what the original does at that call (the recompiled C, `sub_<address>`), then decide: missing
  (connect it, test it), done another way (name where), or harmless (vibration: the Vita has none; dev-only switches).
  Groups can be checked in parallel; check every finding against the code before acting on it.
- Then look at the result in the original and the port side by side (3.9): pictures for looks, the `[POS]` / `[CAM]`
  numbers for the camera.

The audit for version 1.8 found 16 real gaps this way; the rest of the list is written down in that version's
commit as harmless or done elsewhere.

## 8.11 Keeping the notes useful

- Each fix goes into the commit message (what was wrong, why, how checked, numbers), and lasting findings into the right
  file in `docs/` (`verification.md` for checks, `vita-testing.md` for console measurements, `renderer.md`, ...).
- Rename only with evidence, and record renames in `docs/naming.md`.
- Keep this wiki in step when something here becomes untrue.
