# 3. Testing on the Vita and in Vita3K

[Home](Home) · previous: [Porting to the PS Vita](Porting-to-the-PS-Vita) · next: [Porting from the discs](Porting-from-the-discs)

This chapter is the everyday loop: build, install, play, read the log, look at a screenshot, fix, repeat.

## 3.1 Building

From the project folder, in Git Bash:

```sh
export PATH=/c/msys64/ucrt64/bin:$PATH VITASDK=/c/vitasdk
cmake --build build/pc          # the PC game (lotr.exe) and the PC tools
cmake --build build/vita        # the Vita game (lotr.self) and the test app
cmake --build build/vita --target LOTR.vpk    # the full package with bubble, LiveArea, manual, trophies
```

- After a merge that adds source files, run `cmake build/pc` and `cmake build/vita` once: the source lists are
  collected by `GLOB`.
- For a clean build of the last commit (without your uncommitted changes), use a separate git worktree with its own
  build folder.
- The bubble, LiveArea, trophy pictures and manual are made from the player's own disc into `build/vita/sce_sys`
  (`tools/vita_livearea.py`, `tools/vita_trophies.py`, `tools/vita_manual.py`), never into git.

## 3.2 The real Vita over SSH

The Vita runs **ssh-vita** as a background service, reached as the host `vita`. It has its own small shell (not bash):

```sh
ssh -o BatchMode=yes vita '<command>'            # one command
scp lotr.self vita:ux0:app/LOTR00002/eboot.bin   # copy a file
ssh -T vita 'screenshot -' > shot.bmp            # a screenshot of whatever is on screen
ssh vita 'sha256sum ux0:app/LOTR00002/eboot.bin' # check what is installed
ssh vita 'ps'                                    # what runs
ssh vita 'launch LOTR00002' / 'kill LOTR00002'   # start or close the game
ssh vita 'press Cross 150'                       # press a button
```

Things learned the hard way:

- **Use `BatchMode=yes`**, so a key problem fails at once instead of waiting at a password prompt.
- **If it times out, the Vita is asleep or off Wi-Fi.** Wake it, or retry for a minute or two: Wi-Fi sometimes drops
  for a while and comes back by itself.
- **Look before you act**: `ps` shows what runs. Never close a game while it loads or saves.
- **Keep-awake** (`awake on/off/status`) is one shared setting. The timed form replaces a permanent "on" and lets the
  Vita sleep afterwards; switch it off at the end only if it was off before.
- **Its `grep` knows no `\|`** ("this or that"): it finds nothing and says nothing. Use one pattern per `grep`. A
  watcher waiting for `int.mp4 playing\|makingof.mp4 playing` never fired.

## 3.3 Installing

| What changed | How to install |
|---|---|
| Only the program | `scp build/vita/lotr.self vita:ux0:app/LOTR00002/eboot.bin`, then compare `sha256sum` on both sides |
| Bubble, LiveArea, manual or trophies | Copy `LOTR.vpk` to the card (e.g. `ux0:data/lotr-install/`) and install it with VitaShell |
| The LiveArea never appeared | Delete the bubble, install the VPK fresh (saves in `ux0:data` stay) |
| Trophy pictures should change | Raise `trophyset-version` in `tools/vita_trophies.py`, rebuild the VPK, install |

Never copy `build/vita/eboot.bin` (the test app) over the game: it crashes at start.

**Build the Vita version right before copying** and check that `build/vita/lotr.self` is newer than the last changed
source file; after the start, the log's `built` line must show that time. Once only the PC version was rebuilt after a
change, the Vita got the program from before it, and the tester found the "fixed" bug still there.

**Big folders over Wi-Fi** (a whole data folder, gigabytes): `scp -r` breaks off when the connection resets, and
ssh-vita's scp can hang after the last byte of a large file without ever returning. Copy file by file instead: skip
files whose size on the Vita (`stat`) already matches, run each `scp` in the background and stop it once the Vita's
copy has the full size. Long `ssh vita "stat a; stat b; ..."` chains can fail ("exec request failed"): ask in batches
or one file at a time. A test with other data goes into a new folder beside the real one, and the two are swapped by
renaming (`mv`), never by deleting; keep `eboot.bin.bak` and `game.txt.bak` while a test program or test settings are
in place, and put everything back afterwards.

## 3.4 The game log

The test build writes `ux0:data/lotr/game-log.txt` and keeps the one before as `game-log-previous.txt`. **After a crash
and a restart, the crash's log is the previous one.** Fetch it with `scp vita:ux0:data/lotr/game-log.txt .`

What the log tells:

| Line | Meaning |
|---|---|
| `The Two Towers (port), built <date>` | which build is running: check this first |
| `LEVEL n: mission file m <file>, hero h ...; loaded in s` | a level started |
| `LOAD STEPS (ms): ...` / `LOAD TEXTURES: ...` | where loading time went |
| `memory with the level loaded` / `after the level was freed` / `2 s after the level was freed` | C heap and vitaGL's free RAM / VRAM |
| `SLOW <level> frame n (s in): ms; game, level, characters, particles, other, end; the hero at x y z` | one frame over 50 ms: which part took the time, and where the hero stood |
| `memory then: ...` | added to a SLOW line over 0.2 s |
| `back in the level from the menu: ...` | memory after Options / the shop |
| `FPS <level> ...: fps after the first 3 s, slowest second, up to N draws, characters` | the level's summary when it ends |
| `ms a frame: game, level, characters, particles, other drawing, end of frame` | average cost of each part |
| `late frames: N of M, by the processor A, the graphics chip B` | who caused the frames that missed 60 fps |
| `the slowest 10 s (s in): TIME ...` | the full breakdown of the level's slowest 10 seconds |
| `front end: textures loaded (ms, of it ms reading the file)` | how long a menu took to open |
| `trophy n: already unlocked` | the start-up re-send of earned trophies |
| `Script: Expected a ... (command n, object)` / `Script Error: ...` | a script did something odd; often the original does it too |

Things to know:

- **A log line written during play costs the Vita about 50 ms** (the card is slow). Lines in play are kept rare: the
  slowest 10 s are kept in memory and written when the level ends.
- **A film or a cut-scene shows up as one very long "frame"**, because it runs inside a game step. A 6-second SLOW line
  next to `film ... playing` is a skipped film, not a freeze.
- **A log that just stops is not always a crash.** The PS button puts the game in the background and its log stops.
  A real crash leaves a `psp2core-*.psp2dmp` file in `ux0:data`.
- **Release builds write no log at all.** To read logs again, install a test build.
- **A crash dump's name holds the time of the crash** (`psp2core-<Unix time>-...`), and dumps stay until deleted.
  Compare it with `date` on the Vita before blaming the build that is running now.
- **A wait in a menu shows as the time between two lines.** Options from a level's pause menu once took 1.2 s from
  `screen 6 -> 5` to `front end: 4 3D figures ...`: the heroes being read again (chapter 2.6). A long SLOW line right
  after `frame counter on` was the memory card waking up.

## 3.5 Screenshots

- `ssh -T vita 'screenshot -'` gives a BMP of the screen, about one a second. It can show slices of several frames
  (tearing), even a black band across, when the screen changes while it is read (a menu switching, a film); a paused
  game gives a clean picture. **Take a second one before calling it a fault.**
- **To catch a moment** the tester brings about (a film's subtitle line), take pictures in a loop as fast as possible
  once they say they start it, or poll the log every 2 s for its start line (`film video/obint.mp4 playing`) and then
  take pictures for 30 s.
- It fails ("no valid framebuffer", or an empty file) when the screen is off or no game is running. `screen on` helps
  in the first case.
- Take a screenshot at once when something looks wrong, then read the log: the SLOW lines' hero position is often the
  only way to find where the picture was taken.

## 3.6 Crash dumps

`ux0:data/psp2core-<time>-<id>-eboot.bin.psp2dmp` files are gzip'd ELF:

- `THREAD_INFO`'s stop reason `0x30004` is a data abort.
- `MODULE_INFO` gives the text base; subtracting the ELF's base gives the offset into the program
  (e.g. `0x81027000 = 0x81000000 + 0x27000`).
- The level-change crash was found this way: `level_view_free → world_gl_free → gfx_gl_texture_free → glDeleteTextures`.

## 3.7 Automatic runs on the Vita

`ux0:data/lotr/game.txt` holds words that change how the test build starts (one per line or space-separated), e.g.
`auto novideo level-seconds 30` plays every level by itself for 30 seconds each; `level 7 hero 2` starts a level
directly; `LOTR_xxx=value` sets a test switch (chapter 8). **Reset `game.txt` afterwards**, and remember: automatic
runs skip films and menus and the hero cannot die, so they do not show what a player sees.

## 3.8 Vita3K, the emulator

Vita3K runs the same package on the PC (`tools/vita/run_vita3k.ps1`). It is useful for crashes at start-up, menu flows
and quick checks, but:

- **It hides real-hardware GPU bugs.** The skinning spikes and the `int()` rounding drew fine there.
- **It crashes for reasons of its own.** Random stops at level changes after weather or water levels (1 run in 4–7),
  crashes when textures are freed (a read violation at `0xFFFFFFFFFFFFFFFF`), haze and screen copies that took it
  down in 11 of 12 runs. Waiting for the graphics chip (`glFinish`) before freeing made it *worse*. **Confirm on the
  real Vita before changing code because of a Vita3K crash.**
- **Its memory numbers are meaningless** (2,030 MB free).
- **`glReadPixels` does not work** (the self-check says "unknown").
- **Input:** `sceCtrlPeekBufferPositiveExt2` returns nothing; keys only arrive while its window really has focus
  (`-Focus`). W A S D is the left stick.
- **It fakes the film decoder's memory**, so films played there long before they did on the console.
- **Its speed follows the PC's load**; its OpenGL back end does not run the app.
- **Check that the log you read is fresh**: an old log from an earlier run looks just like a new one.

## 3.9 Comparing with the original game

`tools/original/run.sh <folder> <pad script> <seconds> [mission]` runs the original (recompiled) game without a window,
presses buttons from a script (`<from ms> <to ms> <BUTTON>`, `SHOT` for a picture, `A@4` = only on screen 4) and saves
pictures. `tools/original/hold.py` pins the hero at a position so the camera stays put. The original's camera can be
read from its memory (pointer `0x43B164`, position +0x50, target +0x40) and given to the port with `LOTR_CAM`, so both
pictures are taken from the same spot.

Traps: the standard start script presses Start to skip the opening film; when jumping straight into a level that press
pauses the game. Use only the menu presses (`@4`) then. Also, the original's PC recompilation has render faults of its
own: no fire light on the ground, no snow, solid bushes in Fangorn. Do not copy those.

**Numbers instead of pictures.** With `TT_POSLOG=500` set before `run.sh`, the original writes the hero's position
(`[POS] <ms> x y z`) and the player camera's position, look-at point and kind (`[CAM] ... type <n>`) every half second
of game time into `<folder>/twotowers_log.txt`; the port's `-log-hero` prints the same each second. Fights never go the
same way twice, so pictures of two runs drift apart: compare the camera **at moments when the hero stands on the same
spot** in both (right after the opening scene is best). Hard difficulty in the original: export
`TT_POKE8=1BB2A4:<mission>,4AB69C:2` and call `run.sh` without the mission argument (it would overwrite the variable).
In the port: `LOTR_DIFFICULTY=0..3`. Some views only happen in some places: the death view (5.4) needs open sky above
the hero, so a death under a roof shows nothing to compare.

## 3.10 What a player sees comes first

Automatic runs and comparisons cannot replace a normal start with the screen and sound checked. Before saying something
works, start the game the normal way, look and listen. When a player reports a problem, ask: which level, which hero,
what happened just before (a menu? a film? a checkpoint?), and does it stay or go away?
