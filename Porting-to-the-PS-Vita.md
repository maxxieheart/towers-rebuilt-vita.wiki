# 2. Porting to the PS Vita

[Home](Home) · previous: [How this port was made](How-this-port-was-made) · next: [Testing on the Vita](Testing-on-the-Vita)

Everything here was learned on a real PS Vita (firmware 3.60, HENkaku Ensō) and checked with numbers. Most of it applies
to any 3D homebrew port that uses vitaGL.

## 2.1 The machine in one paragraph

The Vita has a four-core ARM Cortex-A9 CPU, of which a game can use cores 0, 1 and 2 freely and core 3 only with help
from a plugin. Its graphics chip is a PowerVR SGX543MP4+, a "tile-based" chip: it is good at filling pixels, but every
separate draw call costs CPU time and every change of state is expensive. Memory is split into normal RAM, video RAM
(CDRAM) and "physically contiguous" RAM. This port runs the CPU at 444 MHz, the graphics chip at 222 MHz and, since it
gave 10–15% more frames where the graphics chip is the limit, the graphics memory bus at 166 MHz instead of 111.

**The main lesson about speed:** the number of things drawn matters more than their size. The Xbox version issues
about 700 draw calls a frame. An earlier port held a steady 30 frames a second on the Vita with up to 366 draws.

## 2.2 vitaGL: the OpenGL layer, and its traps

vitaGL lets the port use OpenGL ES 2.0-style calls and GLSL shaders on the Vita. It works well, but these traps cost days:

### Memory pools

- **vitaGL can take all of the physically contiguous memory** by default. The film player then found none and no film
  ever played on the real Vita (error `0x80024309`, 1 MB asked). The fix: start vitaGL without a contiguous pool
  (`vglInitWithCustomThreshold(..)` in `plat_vita_gl.c`, logged as "vitaGL started (with smaller memory pools)").
  The film player now takes plain main memory.
- **The free-memory numbers vitaGL reports mean nothing in Vita3K** (it shows 2030 MB); only the real console's numbers
  count. On the Vita a level leaves about 45–55 MB of graphics memory free.
- **Freed memory comes back late.** vitaGL frees textures still used by frames in flight only after the graphics chip
  is done with them. A memory reading taken right after freeing a level shows ~13 MB less than one taken 2 seconds
  later. The log therefore measures again 2 s after a level is freed.

### Textures

- **Never upload textures smaller than 16 pixels on a side**, and never upload DXT mip levels below 4 × 4. Such
  uploads damaged vitaGL's memory pool. The damage showed up later as a crash in `glDeleteTextures` at a level change
  (a data abort, code `0x30004`, in the crash dump). Small plain textures are now enlarged by copying whole pixels; DXT
  chains stop at their last level of at least 4 × 4.
- **DXT mip levels race each other.** Each level goes to the graphics chip through an asynchronous transfer, and the next
  level reallocates the texture's memory, copying and freeing the old block while the previous transfer may still be
  writing into it. The fix is `sceGxmTransferFinish()` before every mip level after the first (`gfx_gl.c`). It did not
  slow loading (Amon Hen's upload: 0.20 s against 0.18).
- **Keep DXT compressed.** The Vita's graphics chip reads S3TC/DXT directly, so the Xbox textures upload unchanged at
  4 bits a pixel. Xbox textures are swizzled (Morton order) and are unswizzled once at load.
- **Create off-screen render targets once, for the whole program.** Freeing and re-creating them per level crashed
  vitaGL's garbage collector (an earlier port) and Vita3K (this one). The reflection picture, the water slope texture
  and the shared vertex buffers live from start to end and are freed 15 frames before vitaGL shuts down.
- **Do not free a picture still on screen in the same frame you upload the next one.** The loading screen's textures
  are freed 15 frames before the next level loads; freeing them right before, or keeping them while loading, took
  Vita3K down every time.

### Reading the screen back is slow

- vitaGL's copy of the frame being drawn **waits for the graphics chip**: 12 ms a frame for the heat haze
  (Rohan 2: 37 fps with it, 60 without), and a CPU copy for the cut-scene blur took 80 ms (cut-scenes at 14 fps).
- The answer is to **reuse the last picture shown**: vitaGL keeps the displayed frame's memory, and a texture can be
  pointed straight at it (`blur_gl_shown()`, using `sceGxmTextureInitLinear`). Blur and haze now cost almost nothing.
- The catch: that picture already contains last frame's effect, so anything that moves trails copies of itself. The
  haze samples each point where it was in the last frame's view, fades at the grid's edge, uses only 35% strength, and
  fades out where the view moved more than 12 pixels.

## 2.3 Shaders and the Vita's shader compiler

- **Shaders are compiled at run time** by `libshacccg.suprx`, which the player must place in `ur0:data/`. Without it the
  screen stays black or the app closes. Compiling takes time (the test app's 95 shaders took about 36 s in Vita3K),
  so programs are **compiled once per run and kept**. Compiling them per level or per character took Vita3K down.
- **`int()` rounds to nearest-even on the Vita's GPU** where GLSL should truncate: `int(3.5)` is 4. The bone index
  `int(a_bw.x + 0.5)` therefore picked the wrong bone row for every odd register, and characters tore into spikes on the
  real Vita only. `int(floor(x + 0.5))` fixed it (128 of 256 probes wrong before, 0 after). GPU skinning then ran at
  44.8 fps in the prologue against 30.5 with CPU help.
- **The compiler once ignored a sign.** One shader used both `a_pos - u_eye` and `u_eye - a_pos`; the compiler treated
  them as the same, and the water was lit from the wrong side. Write the same expression both times.
- **Half-float RGBA16F texels came back in another channel order** than written, whatever order was tried.
- **There is no constant blend colour**: the one draw that used it folds its colour into the fragment shader.
- **Low-precision pixel shaders are a free win.** Wrapping vitaGL's `shark_compile_shader_extended` to compile pixel
  shaders in low precision gave Amon Hen 51.5 → 56.8 fps, the prologue 51.7 → 57.0, Balin's Tomb 54.4 → 58.5, with no
  visible difference.
- **One shader per case beats one shader with branches.** One general shader with per-pixel branches and `discard`
  made the chip shade the sky under everything. Splitting it into one shader per case took Amon Hen from 40.6 to
  59.7 fps (Fangorn and Rohan 3 to 59.9). Solid surfaces also lost their `discard`.
- **When a shader misbehaves only on the console, test it alone with known inputs.** The spikes were first blamed on
  the uniform buffer, table sizes, junk in an unused register and bones in a texture. The decisive test was identity
  bones with weight 1, which still drew spikes. Never allow a tolerance of 1 in such a probe: it hides a one-row shift.

## 2.4 Speed: what helped and what did not

Measured on the real Vita, frames a second unless said otherwise:

| Change | Result |
|---|---|
| Level geometry joined into one draw per texture/light-map/flags state (strips joined with degenerate triangles) | Rohan 2: 3,395 draws → about 150, 19 ms → 1.6 ms; 30.1 → 59.8 fps. Gates of Moria 41.9 → 59.8 |
| All particle pictures on one texture sheet | Rohan 2: 606 particle draws → 8; particles 4.8 → 2.5 ms |
| Particle sprites cut to an eight-sided outline | a fifth less area to fill |
| One shader per case instead of branches + `discard` | Amon Hen 40.6 → 59.7 |
| Low-precision pixel shaders | +4 to +5 fps in three levels |
| GPU memory bus 111 → 166 MHz | +10–15% where the graphics chip is the limit |
| Shadow volumes indexed and drawn together after all solids | prologue 52.3 → 59.7, Hornburg walls 48.3 → 53.5 |
| Helper threads (bone matrices, shadow volumes, rain, particles) | Helm's Deep levels: 44.3 → 52.8, 46.7 → 53.2, 42.9 → 52.4 |
| Main game thread tied to core 0 | late frames caused by the CPU: Gates 47 → 7, Deeping Wall 114 → 38 |
| NEON for the water ripple map | 4.35 → 1.66 ms a step |
| Single-precision floats in particle code | Rohan 2: game 5.6 → 4.7 ms, late frames 10.7% → 3.5% |
| Not drawing weapons of enemies still waiting in spawner pools | 270 of 304 weapons in the Deeping Wall were invisible anyway |
| Reusing the last shown picture for haze / blur / lens drops | haze 37 → 60, cut-scene blur 14 → 50–60, Hornburg courtyard 52.1 → 59.6 |

And what did **not** help:

- **A quarter-size off-screen pass for explosions:** twice as fast on the PC, *slower* on the Vita (Deeping Wall 45 →
  37). The screen's drawing has to be split and its depth kept. It was removed; do not try it again.
- **Cache-friendly walks over all objects:** big gains on the PC (`world_update` 1.11 → 0.39 s), none on the Vita (all
  levels within 1 fps).
- **`-O3` on the skinning loop:** no change.

**How to measure:** switch parts off one at a time for a second or two each, over several rounds, and compare; measure
with the vblank wait off so the numbers are not rounded to 16.7 ms steps. The game log splits each frame into game,
level, characters, particles, other drawing and end of frame. It also counts which frames were late because of the CPU
and which because of the graphics chip (chapter 3).

## 2.5 Threads and cores

- **Use cores 1 and 2 for helpers**; core 3 accepts threads only with a plugin, so a core that refuses is left out.
- **Tie the main thread to core 0.** Left free, it moved onto a helper's core and that helper never got its turn.
- **A thread that spins without sleeping can freeze the game.** The Deeping Wall froze after ten levels: the picture
  stopped, the sound went on. The main thread had the helpers' priority and no core of its own, and the wait loop never
  slept. The wait now sleeps 50 µs after 2,000 checks.
- **The sound mixer has its own core (2); file reads for streamed sound have their own thread.** Reading from the memory
  card takes about 6 ms per 0.1 s of a stream, often 10, sometimes 30–40 (0.9 s while a level loads). Never hold the
  mixer's lock during a read.

## 2.6 Loading and the memory card

- The memory card (or SD2Vita adapter) is the limit. Loading reads 16 MB of level file, 25 MB of sharper textures and
  2 MB of sounds in Amon Hen, at about 7–8 MB/s in total when several files are read at once.
- Reading the sharper textures **on another core while the level loads** cut the Gates' texture step from 6.0 to 3.6 s.
- Total load times: 2.1 s (the Saruman scene) to about 10 s (Gates, Amon Hen).
- Reading the 11 MB main-menu file took 0.9 s every time a menu opened. It is now kept in memory after the first read
  (the C heap has 128 MB and peaks at about 35–47 MB).
- Two places still read it again, about 1.2 s each: the hero choice after the shop (its 3D heroes, which the shop had
  replaced with its own), and Options opened from a level's pause menu when that level was started from the hero
  choice. The second was a one-frame leftover: the first frame of a menu after a level drew the last screen shown
  before it, and drawing the hero choice loaded its heroes. Now the heroes come from the kept file (`figures_from` in
  `fe_gl.c`), and the last screen is forgotten when a level starts (`fe_gl_free`). Whoever hands `fe_gl_load` the file
  must keep it until `fe_gl_free` (the test tools `fe_view` and `vita_test` do).
- **The card wakes up slowly.** After a quiet while, writing a one-byte file (`FPS.CFG`, when SELECT switches the
  frame counter) stood the game still for 1.9 s; the same write a moment later took no time. The small settings files
  (`FPS.CFG`, `SETTINGS.CFG`) are now written by a thread of their own (`plat_save_write_later` in `plat_vita.c`: the
  newest of each name, through a `.tmp` file and a rename like the saves). The saved games themselves are still
  written at once, while the game shows that it is saving.
- Packing the sharper textures with zlib would shrink Amon Hen's from 25 to 16 MB (about a second faster per level),
  at the cost of converting and re-copying all of them. This was tested on the PC but not done.

## 2.7 Films

- The 38 films are Bink on the discs and became **H.264 MP4** (420 MB instead of 1.7 GB), which the Vita decodes in
  hardware (`sceAvPlayer`).
- The player needs its own memory (see 2.2) and **patience**: it gave up after 30 frames before; the real Vita needs up
  to several seconds to start. It now waits up to 8 s, and 0.3 s after the last picture.
- Vita3K fakes the decoder's memory, so films played there long before they played on the console.
- **The story's films** have a wide picture between bars (lines 66 to 411 of 480): on the Vita they are enlarged to the
  screen's width, the bars cut off, and their subtitles use the whole width. **The logos, the interviews, the
  making-of and the attract film** fill the 4:3 frame and are shown in the middle with black sides (the list `full[]`
  in `play_film`, `main.c`); their subtitles keep the Xbox's box inside the picture, 32 units from its edges
  (`hud_subs_draw_in`). Before, a long line of an interview ran out over the black sides.

## 2.8 Sound

- The game's sound is mixed by the port (48 voices, a limiter), on core 2: 6.2% of that core on average, 11.1% at
  most.
- Effects are decoded from the Xbox's ADPCM wave banks at level load; music and speech are **streamed** from the card.
- A skill-meter chime once played on all 48 voices at once after loading a saved game, because the "perfect" duration
  was 0. If a sound sounds metallic or grinding, count the voices.

## 2.9 Input

- **L and R arrive twice** on a Vita: through `sceCtrlPeekBufferPositive` and through the Ext2 call's L1/R1. Make the
  Ext2 call only on a PS TV (`sceKernelIsPSVitaTV`).
- **The rear touch pad triggered moves by accident** (the jump back) and is off by default (`back-touch` in game.txt
  turns it on).
- The game only runs from a stick value of 0.9, so the port counts the stick as full from 0.85.

## 2.10 Packaging: VPK, bubble, LiveArea, manual, trophies

- **Two title ids:** the test app is `LOTR00001` (`LOTRTest.vpk`), the game `LOTR00002` (`LOTR.vpk`). The game's program
  is `build/vita/lotr.self`. **`build/vita/eboot.bin` belongs to the test app**: copying it over the game's
  `eboot.bin` made the game crash at start.
- **Quick updates swap only the program** (`ux0:app/LOTR00002/eboot.bin`); check with `sha256sum` that the copy is
  right. Pictures (bubble, LiveArea, manual, trophies) need a **full VPK install** with VitaShell.
- **The LiveArea only appears on a fresh install.** An app first installed without one never gets one from a VPK
  installed over it: `ur0:appmeta/<id>/livearea` and the app database row stay missing. Delete the bubble and install
  fresh; the saves in `ux0:data` stay.
- **Homebrew trophies** need the NoTrpDrm plugin and an unencrypted `TROPHY.TRP` (version 2, magic `DC A2 4D 00`,
  SHA-1 at 0x1c; `tools/vita_trophies.py` writes it). The trophy set-up dialog (`sceNpTrophySetupDialogInit`) must run
  before any unlock, otherwise every unlock returns `0x80551612` (setup required). Keep swapping buffers with
  `vglSwapBuffers(GL_TRUE)` while it shows, so the system can draw it.
- **To replace trophy pictures already installed, raise the trophy pack's version** (`trophyset-version`); the system
  keeps an installed set otherwise. On start, the game re-sends every trophy it has earned. The Vita answers
  `0x8055160F` for one it already has (logged as "already unlocked") and `0x80551610` for the platinum, which only the
  system itself awards.
- **The manual** (the LiveArea's Manual button) is a set of 960 × 544 pages of 256 colours in `sce_sys/manual/`.
- **Save files:** `sceIoRename` does not replace an existing file. Write `<name>.tmp`, remove the old file, then rename;
  a complete leftover `.tmp` is picked up on the next read.
- **A VitaSDK tool crash:** `vita-elf-create` crashed without a message when the code segment ended just before a 64 KB
  boundary. `tools/vita/text_gap.ld` pads the code by 8 KB when less than 8 KB would be left.
- **Release builds** (`-DLOTR_RELEASE=ON`) write no log and ignore test words in `game.txt`. Test builds log everything.

## 2.11 Design lessons

- **Do not emulate Direct3D 8 or the Xbox's command stream.** Replaying it costs CPU time the Vita does not have. Port
  the drawing code onto one small GLSL 1.00 renderer instead: static vertex buffers built once per level, one streaming
  buffer for particles and 2D.
- **Batch the 2D layer** into one buffer upload per frame. One upload per box dropped Vita3K from 56 to 46 fps.
- **Do not draw what cannot be seen, even if the original does**: the Vita has less to spare than an Xbox.
