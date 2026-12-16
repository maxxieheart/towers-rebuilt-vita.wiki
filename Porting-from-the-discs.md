# 4. Porting a PS2 / Xbox game from its discs

[Home](Home) · previous: [Testing on the Vita](Testing-on-the-Vita) · next: [How The Two Towers works inside](How-The-Two-Towers-works-inside)

This chapter is about the method: how to turn two old discs into a readable, checked rewrite. Most of it applies to any
game of that era that came out on both the PS2 and the Xbox.

## 4.1 Use both versions: each gives something the other cannot

| | PS2 (`SLUS_205.78`) | Xbox (`Default.xbe`) |
|---|---|---|
| Names | **Yes**: a full symbol table, 10,909 symbols, 4,716 named functions, C++ names in the old CodeWarrior mangling (4,708 demangle), 75 static initialisers that name source files | None |
| Rendering | PS2-only (VU1 microcode, GS packets): **not ported** | Direct3D 8: **this is what was ported** to OpenGL |
| Textures | 8-bit palettised, GS-swizzled, stored upside down | **DXT1/DXT5** (7,771 + 924 of 11,679), which the Vita reads natively: used |
| Sound | mostly mono | **44.1/48 kHz stereo** streams: used (effects are equal on both) |
| Films | 3 clips only it has (NEWLINE, SFSLOGO, TITLECRD) | 35 Bink films at 640 × 480 |
| Behaviour | Same source, older | Same source, a few reworked parts (e.g. the target detector, the sword stab, damage floors): the port follows the Xbox and writes the difference down |

Before porting anything, **sort the program's functions by kind** (`tools/formats/classify_funcs.py`): engine 37.8%,
game 37.3%, Lua bindings 6.8%, Lua VM 1.4%, plus 269 PS2 render functions and 621 Sony library functions that are not
ported at all. That gave about 1.56 MB of MIPS (about 3,500 functions) to port, roughly four times the size of an
earlier port. Knowing this early made the plan realistic.

Correct early guesses quickly: the files `.BFA/.BFG/.BFI/.BFL` first looked like languages; they are one per hero
(Aragorn, Gimli, Isildur, Legolas).

## 4.2 Getting the files off the discs

- When a tool is missing, write it: `un7z.py` (LZMA/LZMA2), `iso9660.py` (853 PS2 files), `xiso.py` (189 Xbox files).
- Check both executables' SHA-256 against known values: the recompiler and every address in the notes depend on the
  exact versions (USA retail here).

## 4.3 Ghidra

- **The PS2's Emotion Engine needs an add-on**: 2,211 of the 4,716 functions use 128-bit loads/stores, VU0 or MMI
  instructions. Stock Ghidra 11.4.2 has no R5900 language; *ghidra-emotionengine-reloaded* adds it. With symbols and
  relocations applied, Ghidra decompiles all functions with 0 undecodable bytes.
- **Ghidra has no XBE loader**: import `Default.xbe` as raw x86 and lay it out with a pre-script (`XbeLayout.java`:
  40 sections, entry `0xfb71d`, game code `0x12000–0x114ac0`).
- **Seed it with the recompiler's function list** (`SeedFunctions.java`): 4,589 → about 8,500 functions found.
- **Wrongly "non-returning" functions silently cut their callers short.** 21 functions, among them the argument-count
  check `0xb4520` and the allocator `0xe6b50`, cut about 1,050 callers. `FixNoReturn.java` repaired 2,497 call sites.
- **Functions reached only through pointer tables are missed**: `DumpFuncs.java` creates a function where none exists,
  `DumpRange.java` forces a function's extent.
- **Read the assembly when floats are converted to integers.** The decompiler shows `ROUND`, but the code sets the x87
  to truncate first, so the Xbox truncates exactly like the PS2. The decompiler also mislabelled values elsewhere.
- **Debug labels lead to code.** The game registers its debug options as (label, variable) pairs, e.g.
  `GRAPHICS/NOAM/Draw Shadows`. Following a label to its variable and then to the functions that read it finds code
  Ghidra never linked (`VarLabels.java`, `xbe_labels.py`).
- **Find the renderer through calls into the D3D library** (`D3DCallers.java`: 165 game functions; about half of those
  call sites lie outside any Ghidra function). Render-state patterns name passes: stencil INCR_WRAP/DECR_WRAP means
  shadow volumes.
- **Constants find functions**: the quaternion and translation key samplers were found by their `1/32768` and `1/128`.
- Run Ghidra headless and read-only when several jobs share a project, and retry when it is locked.

## 4.4 Matching the PS2 functions to the Xbox functions

The names are on the PS2; the code to port is often clearer on the Xbox. So every Xbox function needs its PS2 twin.

- **The script binding table is a free Rosetta stone.** Both programs have the same 500-entry `{name, function}` table
  in the same order, so all 500 bindings pair up by name.
- Evidence, strongest first: shared debug or format strings → calls to already-matched functions → binding names →
  constants, switch sizes and field offsets. `match_funcs.py` paired 731 of 3,648 portable functions; the rest were
  matched class by class during porting.
- **A pair found by one clue alone is only a hint.** The first oracle test showed two VM helpers paired with the wrong
  functions. Every pair a test relies on is now checked and recorded (`tools/ghidra/verified_pairs.csv`); the matcher
  applies those first.
- Sanity check: true pairs have an x86/MIPS size ratio of 0.47–0.80 (median 0.70).

## 4.5 Object layouts differ between the two compilers

CodeWarrior (PS2) puts the C++ vtable at +0x0c; MSVC (Xbox) puts it at +0x00 with the base object at +0x10. Fields
therefore sit at different offsets (e.g. the arrow count: PS2 +0x308, Xbox +0x304), and so do virtual function slots
(`GetHealth`: +0x9c on the PS2, +0x98 on the Xbox). The port uses **its own C structs** and comments both offsets on
every field. Oracle tests build Xbox-layout copies of just the fields a function reads.

## 4.6 The scripts: a frozen Lua heap

The biggest surprise of the project:

- **There is no Lua source and no Lua compiler on either disc.** Every level bundle holds one asset (tag 400) that is a
  **serialized Lua 4.0 heap**: a complete `lua_State` with all tables, strings and function prototypes, followed by
  pointer fix-up slots. The loader patches the pointers, sets the stack size (500) and plugs in the table of C bindings.
- **The VM is modified**: 53 opcodes of 1, 2 or 4 bytes (stock Lua 4.0 has 49, all 32-bit); 3 stock opcodes removed,
  6 disabled, 7 added. `LIBCALL` calls a binding by number; `GETGLOBAL` looks up by a precomputed hash; numbers are
  32-bit floats.
- **Disabled opcodes mark tool-only code**: 29 functions use table creation or for-loops, which raise "not allowed in
  runtime scripts". All of them are constructors run by Stormfront's level builder, never by the game.
- The bytecode keeps its **source names**, e.g. `\fusion\prospero2\local assets\worlds\01weat1\01weat1.sia:<line>`,
  which helps reading.
- **Count before porting**: about 1.2 million instructions; 39 of the 53 opcodes and 383 of the 500 bindings are used
  (78,165 call sites, all with constant numbers). The 117 unused bindings were never ported.
- **VM quirks were found by the oracle and kept**: `PUSHNIL` writes only the type, so old values leak into tables
  ("dirty nils"); `NOT` always stores 1.0; `GETGLOBAL` works by hash but `SETGLOBAL` by identity; calling a non-function
  does nothing.
- A disassembly of every level's scripts (`tools/formats/luadump.py`) is the best way to read what a level does: find
  an object, its handler, and the `PUSHINT.s <n>` before each `LIBCALL` (n is the binding number).

## 4.7 File formats

- **Bundles** (`.BF?`): `u32 9`, a table offset, the assets, then `{tag, offset, name hash}` entries, read by
  `CYoGameData::parseBFFEntries` in two passes. About 30 tags, from the world (0) to decal textures (1400). Some tags
  are the same on both machines (databases, scripts' content), others are graphics data that differ.
- **Databases** ("DBDB") look fields up by a name hash `h = h + c + (h << (c & 7))`. Hashing every string in both
  programs recovered the field names.
- **The same hash names the streamed sounds**: the hash of `<name>.mih` matches 514 of 537 stream headers. Level
  music is 4-channel (stereo music + stereo effects).
- **PS2 film audio** was decoded by comparing with the Xbox audio of the same clip (correlation 0.98 for the right
  layout, at most 0.94 for wrong ones).
- **Shaders come straight from the executable**: 67 NV2A vertex programs and 28 register-combiner pixel setups were
  translated to GLSL ES 1.00, checked against an independent evaluator (134 vertex runs, 52 pixel checks), and are
  generated at build time from the player's own `Default.xbe`.
- **Run every exporter over both discs as a regression test**, aiming at 0 errors: 24,080 textures, 44,099 animations,
  372 cut-scenes with 0 unknown opcodes, 18,328 particle effects.
- **Look for what the discs hold but the game never uses**: the PS2-only level 98NLC ("New Line Zoo", a hall with every
  character; it became the port's character viewer), 323 unused PS2 recordings, debug texts, and foreign-language
  speech on the US Xbox disc (used for the port's languages).

## 4.8 Floating point: three machines, three ways of rounding

- The **PS2** FPU rounds toward zero and has no denormals or infinities; the **Xbox** x87 computes in extended precision;
  the **PC and the Vita** use IEEE single precision with round-to-nearest. The port computes in single precision, like
  the Vita.
- Verification rule: integers, flags, states, counters and control flow must match **exactly**. Float results that can
  differ only by rounding are either recomputed the Xbox's way inside the test (the original must equal that) or
  compared within a stated tolerance of a few units in the last place.
- Real effects seen: 31 branch probabilities differ by 1 ulp; about 0.6% of moves end one frame earlier on the Xbox;
  `20 × 1.3` gives 25 frame ticks on the Xbox and 26 on the PS2; some Xbox dot products are SSE while the rest is x87.
  The oracle models both instead of widening its tolerances.
- **Trigonometry**: the PS2 uses its own polynomials (`SfSinf`/`SfCosf`), the Xbox the x87's `fsin`/`fcos`. The port uses
  `sinf`/`cosf` (accurate, like the Xbox). The Xbox's approximate reciprocal (`rcpps`) is replaced by an exact `1/x`.

## 4.9 The original's bugs

The port keeps them, with a comment, unless they are unsafe:

- `AddTransition` with a target of 64 or more writes into the next table row, and the shipped scripts do it.
- `BrainsCommunicate` writes its distance tables one slot off; with three or more followers the Xbox build crashes in
  the oracle.
- `Jostle` divides by pi once too often; `GetStabPos` multiplies its sideways offset by 0.
- `self.damage = self.damage + hit` in two levels' scripts, where `damage` was never set (a harmless script error).
- Some services are never requested, some bindings do nothing, many fields are written and never read.

Guarded in the port for safety only: an out-of-bounds overlay write and a read of address 0.

## 4.10 Naming things

- Unknown fields and functions are named after their offset or address (`f304`, `rain_set_4b890`) and renamed only once
  the meaning is proven. The address stays beside the new name.
- Each rename cites its evidence: a PS2 setter's name, a constructor, or every reader and writer of the address in the
  lifted Xbox code. `docs/naming.md` maps old names to new ones over 8 rounds, so older notes still read correctly.
- Numbers become names from the game's own tables: `MSG_*` (script events), `OBJ_IS_*` (object flag bits), `INP_*`
  (from `gAnimInputNames` / `gBrainInputNames` in the PS2 program).

## 4.11 What stays out of git

No game data, no original code and nothing made from the game: not textures, sounds, films, scripts, shaders, trophy
pictures or manual pictures. `.gitignore` blocks the disc folders, the Ghidra and recompiler folders and every game file
type. Tool output goes to `out/` or `build/`. Third-party work (the extra heroes' bone tables, the translations) is
credited in `docs/third-party.md` and built from the player's own copy.

## 4.12 Tools worth reusing

- `tools/original/run.sh`, `hold.py`: pictures of the original, any level, no window.
- `tools/hook_list.py`: hooks that some code calls and nothing fills.
- `tools/recomp_patches.py`: the oracle's patches to the recompiler (safe to run twice; re-run after every re-clone).
  The oracle has its own build folder (`recomp/build-oracle`), so the normal build in `recomp/build` stays free to play.
- `tools/ghidra/`: XbeLayout, SeedFunctions, FixNoReturn, ExportGraph, D3DCallers, VarLabels, DumpFuncs, DumpRange,
  DumpCallers, DumpAsm; `ps2_xbox_map.csv`, `verified_pairs.csv`.
- `tools/formats/`: disc extractors, symbol and demangling tools, function classifier and matchers, the Lua dumper,
  every format exporter.
- `tools/xbox/`: the vertex and pixel shader translators, render-function survey, debug-label finder.
- `tools/installer/`: the Windows installer (one `.exe`, PyInstaller) that makes the Vita folder from the player's disc
  images, USA or European.
- `tools/formats/xbe_map.py`: finds where a table of one program sits in another build (by the code that uses it, then
  by its data with the addresses masked out).

## 4.13 Discs from other regions

The port was built on the USA discs. The European ones were added later, through the installer; what was learned:

**Start by comparing, file by file.** Checksums first (most files are identical), then for each differing file the
assets inside it (most are identical in place), then the program. Name hashes and padding often differ while the
content is the same: compare the data, not the bytes.

**The European Xbox disc** (`Default.xbe` `6bcf4cd9...`, 20 KB larger):
- Each level is split in two: the world in `WORLDS/<level>.XBW`, everything else per language and hero in
  `<lang>/Worlds/<level>.SF<hero>` (zlib). The installer puts them back together the USA way (the world after the
  scripts, each asset at its old alignment), so the game needs no second reader.
- 127 music and ambience tracks are **WMA** (each a whole ASF file inside the bank), which the port cannot play. The
  installer decodes them with FFmpeg and writes Xbox ADPCM again (`xadpcm.c`: about 7 hours of sound in 2 minutes).
- The stream-name files are a newer XACT version (6): the header is 4 bytes longer. Reading them as version 5 crashed
  the third level; check every sound-bank header's version.
- The program's tables moved by a constant inside three address ranges (`src/game/xbe_regions.c`); the game picks the
  build by the program's size and certificate region and moves each address it reads. A few values really differ
  (the load / save title box, one HUD record).
- Films exist once per language (`_UK`, `_DE`, ...); English is `_UK`.

**The European PS2 disc** (`SLES_512.52` `ff9bedd0...`): the same pictures and English texts, its films in `FMV/UK`.
The loading screens' table sits at the same address, but every height is **32 more** (PAL's 512 lines centre the USA's
448): the game takes 32 off when it reads this program.

**Discs hold leftovers.** The PS2 disc's NEWLINE, SFSLOGO and TITLECRD films are played by neither console (both play
`LOGOS`); the port added the last two at start-up, skipped when they are not there.
