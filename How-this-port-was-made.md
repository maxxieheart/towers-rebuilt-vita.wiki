# 1. How this port was made

[Home](Home) · next: [Porting to the PS Vita](Porting-to-the-PS-Vita)

This chapter is the overview. The later chapters go into each part in depth.

## 1.1 What kind of port this is

There are three common ways to bring an old console game to a new machine:

| Way | What it means | Why it was not (or was) chosen here |
|---|---|---|
| **Emulation** | Run the original program on a pretend copy of the old console | The Vita is far too slow to pretend to be an Xbox or a PS2 at full speed |
| **Static recompilation** | Translate every machine instruction of the original into C automatically | A PC version made this way exists (it is called TooTawersRecomp in this project), but it needs a 4 GB pretend address space, catches hardware access with page faults and copies the Xbox's floating-point unit. None of that fits a 32-bit ARM handheld at playable speed |
| **Rewrite** | Read the original program and write the same game again as readable C, function by function | **This port.** Slow to make, but the result is small, fast and can be changed |

So *The Towers Rebuilt* is a **rewrite in C**. Every function of the game was read in the original program and written
again, with names, comments and the original's address beside it. It is not a decompiler dump: the code is meant to be
read and changed by people.

## 1.2 The ingredients

The project started with:

- **The PS2 disc.** Its main program (`SLUS_205.78`) still carries the developer's **symbol table**: the real names of
  4,716 functions and of their classes, e.g. `ClDecalManager::tick(int)`. This is what made the project possible at
  all: it turns a wall of machine code into a map with street names.
- **The Xbox disc.** Its program (`Default.xbe`) has no names, but it is the same game built from the same source code,
  with a Direct3D 8 renderer instead of the PS2's very unusual graphics chip. Its textures are also in DXT format,
  which the Vita's graphics chip reads natively.
- **A recompiled PC version of the Xbox game** (TooTawersRecomp, by another community project). It cannot become the
  Vita port, but it is used as **the oracle** (see below): a way to run single functions of the *original* game on a PC
  and compare them with the port.
- **Ghidra** (a free reverse-engineering tool), the VitaSDK compiler, vitaGL (an OpenGL layer for the Vita) and Python
  for all the conversion tools.
- **An earlier port** made the same way, whose layout, tools and rules were reused.

The rule from day one: **the port is for personal use and no game data goes into git.** Every player supplies their
own discs; the tools turn them into the files the port needs.

## 1.3 The plan, and how it went

The first plan had five phases over 3–4 months:

| Phase | Plan | What really happened |
|---|---|---|
| 0 | Tools, Ghidra projects, file formats, find the scripts, match PS2 and Xbox functions | Took about a week. The big early finding: the scripts are stock **Lua 4.0** bytecode, but frozen as a memory image, with a modified virtual machine (see chapter 4) |
| 1 | Engine core: files, bundles, objects, messages, collision, Lua and its 500 bindings | Done, each part checked against the oracle |
| 2 | Combat, AI, heroes, upgrades | Done in parallel with 3 |
| 3 | Renderer (Direct3D 8 to OpenGL), sound, films, input | The renderer was written once for both the PC and the Vita |
| 4 | Vita back end, speed, a full play-through of every level | Took the most iterations: the real Vita behaved differently from the emulator in many ways (chapter 2) |

After the story was playable on the Vita, work moved to looks and speed, then to features the original never had
(chapter 7), and finally to a public release (v1.0, then v1.5 together with another developer's fork).

## 1.4 The oracle: checking against the original

This is the single most important idea of the project.

- A function counts as **done only when it gives the same results as the original** on many inputs: random ones and
  real ones taken from the levels.
- The **oracle** is the recompiled Xbox program with a small patch: instead of starting the game, its `main()` hands
  over to a test program. The test loads a real level's data into the pretend Xbox memory, calls one *original*
  function with chosen inputs, reads back the result and the memory, then runs the port's version on a copy and
  compares them, field by field.
- Typical sizes: the Lua virtual machine was checked on about 119,000 calls, the Lua interface on 3.36 million calls,
  the animation machines on about 141,000 transitions, the brain controller on about 436,000 frames, all with
  "0 different" as the goal.
- Where no exact twin exists (for example drawing), the check is **headless over all game data**: every level loaded,
  every script started, every texture decoded, with the count of errors as the result.
- Later a second kind of oracle joined: **pictures of the original game** (`tools/original/run.sh`). It runs the
  original without a window, drives its controller from a script, jumps to any level and saves screenshots. The port is
  then placed at the same spot with the same camera and the two pictures are compared. In its first hour it found
  faults that weeks of function checks had missed: characters always in full light, red and blue swapped in the HUD,
  cut-out leaves drawn solid, left and right hands swapped in every cut-scene.

Passing the oracle is not the whole story: a part that is never *connected* to the game does nothing, however correct
it is. Two examples: the "services" pool was only ever started by a test, and the fire lights were only ever switched
on by test programs. `tools/hook_list.py` now lists every hook that some code calls but nothing fills.

## 1.5 The shape of the code

```
src/game/        the game itself, portable C11, no operating-system calls
  bundle.c       the level bundles (.BF?)
  vm.c           "game memory": a byte array addressed with the original 32-bit addresses
  script/        the game's modified Lua 4.0 virtual machine
  world/         objects, the message queue, script objects, actors, damage, projectiles ...
  camera/ anim/ bard/ fx/ hud/ frontend/ player/ ...
src/platform/    everything that touches a machine: platform.h, pc/ (SDL2), vita/ (VitaSDK)
                 + the one OpenGL renderer shared by both (world_gl.c, chars_gl.c, ...)
src/app/         the game program: main.c (the loop, menus, levels), level_view.c (drawing a level)
tests/           headless checks, the PC viewers, the Vita test app
tests/oracle/    the oracle tests (compiled into the user's own recompiled build)
tools/           Python and Ghidra tools: extracting discs, converting formats, matching functions, packaging
```

Three decisions shaped everything:

1. **Engine objects are plain C structs**, not copies of the original memory layout. The PS2 and Xbox compilers lay out
   C++ objects differently (the vtable at +0x0c on the PS2, at +0x00 on the Xbox), so no single "original layout"
   exists. Every field comments both its PS2 and its Xbox offset.
2. **The Lua script heap stays in its original byte layout** inside "game memory", so the oracle can compare raw bytes.
   4 MB is enough (the largest level's scripts take about 1.1 MB).
3. **One renderer for both machines.** The PC build and the Vita build draw through the same OpenGL ES 2.0-style code.
   A picture bug can therefore nearly always be found and fixed on the PC first, which is much faster.

## 1.6 The working rules

- **Behaviour follows the original; code is rewritten for readability.** Every module names the original functions it
  replaces, with PS2 and Xbox addresses.
- **Quirks are kept and documented, never fixed silently.** If the original has a bug that changes how the game plays,
  the port has it too, with a comment. Exceptions are only made for safety (a write out of bounds, a read of address 0)
  or for the port's own additions.
- **Every fix is verified**, on the PC first, then on the real Vita.
- **Small commits with a full description** of what was wrong, why, and how it was checked.
- **No game data, no original code, nothing made from the game** goes into git: not textures, not sounds, not even
  the shaders translated from the game's own (they are generated at build time from the player's own disc).

## 1.7 How long things take

Rough numbers from this project, useful for planning a similar one:

- Surveying both discs, setting up Ghidra and finding the scripts: about a week.
- The script engine and all its bindings, verified: several weeks; this is the heart of the game, since nearly all
  level logic is in scripts.
- The first level drawn on screen early on kept motivation and showed format errors quickly.
- The real-Vita phase was longer than planned: films, memory, shader-compiler bugs and speed each took days of
  measuring on the console.
- After everything "worked", a long tail of small visual and gameplay faults was found by **playing**: each needed a
  screenshot, a log and often a comparison picture of the original.
