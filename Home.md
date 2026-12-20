# The Towers Rebuilt: what we learned

This wiki collects what was learned while porting *The Lord of the Rings: The Two Towers* (2002) to the PS Vita.
It is written for two kinds of readers:

- **people** who want to understand how a port like this is made, without having to read the code first;
- **people who want to work on the port** (or on a port like it), who need the hard-won details (the numbers, the
  traps, the commands) before they start changing things.

Each page is written to be read on its own. Plain words come first; the exact details (addresses, file names, measured
numbers) follow, so that nothing has to be rediscovered. Where a fact comes from a longer note elsewhere in the project,
the page says where ([`RECON.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/RECON.md) is the full working log, [`docs/verification.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/docs/verification.md)
the record of every check). Paths like `src/app/level.c` are files in the [repository](https://github.com/maxxieheart/towers-rebuilt-vita).

## The chapters

| # | Page | What it covers |
|---|---|---|
| 1 | [How this port was made](How-this-port-was-made) | The big picture: the plan, the two discs, the "oracle", the shape of the code, how long things took |
| 2 | [Porting to the PS Vita](Porting-to-the-PS-Vita) | The machine itself: CPU cores, the graphics chip, vitaGL and its traps, memory, shaders, speed, films, sound, input, packages, trophies |
| 3 | [Testing on the Vita and in Vita3K](Testing-on-the-Vita) | The everyday loop: building, installing, reading the log, screenshots over SSH, crash dumps, the emulator's own faults |
| 4 | [Porting a PS2 / Xbox game from its discs](Porting-from-the-discs) | The method: symbols, Ghidra, matching two versions of the same program, the Lua script heap, file formats, floating point, discs from other regions (European Xbox and PS2) |
| 5 | [How The Two Towers works inside](How-The-Two-Towers-works-inside) | The engine: bundles, objects and messages, scripts, brains and animation machines, cameras, cut-scenes, the world and its portals, effects |
| 6 | [Level by level](Level-by-level) | What each level does, its traps, and the bugs found in it with their causes |
| 7 | [What the port adds](What-the-port-adds) | Everything the original does not have: checkpoints, look-round camera, sharper textures, languages, trophies, co-op, Versus, the installer ... |
| 8 | [Tips for developers](Tips-for-developers) | Rules, commands, test switches, how to hunt a picture bug, how to measure speed, how to find what was ported but never connected, what not to try again |
| 9 | [Function index](Function-index) | Every function in the port's C code (4,264), file by file, with the original Xbox function it replaces (1,350 of them) and a line on what it does; made by `tools/function_index.py` |
| 10 | [Hidden content](Hidden-content) | What the disc holds that the game never uses: cut voice lines and cut-scene voice tracks, a Frodo map picture, foreign "Loading" banners, missing Orthanc and E3 films, unused text, script commands and developer leftovers |
| 11 | [Glossary](Glossary) | The words used everywhere in this project, explained |

## The five lessons that matter most

1. **Compare with the original, always.** A function is only "done" when it gives the same results as the original on
   thousands of real and random inputs, and a picture is only "right" when it matches a picture of the original game
   from the same place. Weeks of function checks missed faults that one hour of side-by-side pictures found. And a
   part that matches is only useful once the game calls it: look for the unconnected ones too (chapter 8.10).
2. **The real Vita is the judge, not the emulator.** Vita3K hid real graphics-chip bugs and also crashed for reasons
   of its own. Confirm on the console before changing more code.
3. **The Vita's problem is the number of things drawn, not their size.** Joining draws, one texture sheet for
   particles and one shader per case gave the big speed-ups; clever off-screen tricks that help a PC made the Vita
   slower.
4. **Keep the original's quirks and write them down.** Fix nothing silently: the port follows the original even where
   it is odd, and says so in a comment. Only the port's own additions are free to differ.
5. **The person playing sees things no test sees.** Automatic runs skip films and menus; a normal start with sound and
   a look at the screen comes before any claim that something works.

## Where the rest is

- [`README.md`](https://github.com/maxxieheart/towers-rebuilt-vita#readme): what the port is, how to install and play it.
- [`docs/how-to-play.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/docs/how-to-play.md): the controls and options for players.
- [`docs/code-tour.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/docs/code-tour.md): a walk through the source folders.
- [`docs/verification.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/docs/verification.md): every check made, with its numbers.
- [`RECON.md`](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/RECON.md): the day-by-day working log from the first survey on.
