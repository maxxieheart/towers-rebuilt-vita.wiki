# 9. Glossary

[Home](Home) · previous: [Tips and tricks](Tips-for-developers) · next: [Function index](Function-index)

The words used across this project's notes, logs and code, in plain language.

| Word | Meaning |
|---|---|
| **Actor** | A character object (hero, enemy, villager) with a brain and an animation machine |
| **Animation machine** | A data-driven state machine that picks a character's animation from its inputs; defined by the level's scripts |
| **Bard** | The game's cut-scene player (`ClBard`); a "bard camera" is a cut-scene's camera |
| **Batch** | One triangle strip of the world with one texture; the smallest drawn piece of a level |
| **Binding** | One of the 500 C functions the Lua scripts can call (e.g. 250 `ShowSector`); called with `LIBCALL` and its number |
| **Brain** | A character's AI state machine, also data-driven |
| **Bubble** | The app's round icon on the Vita's home screen (`sce_sys/icon0.png`) |
| **Bundle** | A level's file (`.BFA/.BFG/.BFI/.BFL`, one per hero) or a menu's file (`.BFF`): a table of tagged assets |
| **Checkpoint** | A restart point inside a level; the port uses the levels' unused prepared second starts (respawn id 1) |
| **Clear colour** | The colour the screen is filled with before drawing; shows wherever nothing is drawn. Now the level's fog colour |
| **CodeWarrior / MSVC** | The compilers of the PS2 and Xbox versions; they lay out objects differently |
| **Cut-out** | A texture with holes (leaves, fences): drawn where alpha > 0, without blending |
| **DBDB** | The game's database format (enemies, weapons, upgrades), fields found by name hash |
| **Default sector** | Each portal level's last sector, which no portal leads to; always drawn whole |
| **Depth (portal)** | How many steps further the portal walk may go through a doorway; nearly always 1 |
| **DXT (S3TC)** | Compressed texture formats (4 or 8 bits a pixel) that the Xbox and the Vita both read natively |
| **eboot.bin** | The program file inside an installed Vita app. The game's is made from `build/vita/lotr.self` |
| **Expander / capacitor / gate** | Small script logic objects: one trigger to many, a counter, an AND/OR |
| **Fill rate / draw calls** | Pixels drawn vs separate drawing commands; the Vita is limited by draw calls first |
| **game.txt** | A text file on the Vita (`ux0:data/lotr/game.txt`) with words that change how the test build starts |
| **Game memory (vm)** | A byte array in the port that holds the scripts' Lua heap at its original addresses |
| **Ghidra** | A free reverse-engineering tool: disassembler and decompiler |
| **Haze (heat haze)** | The shimmer over fires: a wobbling grid that shows a copy of the screen |
| **HD textures (.htp)** | The port's sharper textures, packed per level, made from an HD texture pack |
| **Hook** | A function pointer the game core calls and a platform part fills in; an unfilled hook silently does nothing |
| **Leaf** | An octree box inside a sector, holding batches |
| **LiveArea** | The Vita's app page behind the bubble (`sce_sys/livearea/`) |
| **Log (game log)** | `ux0:data/lotr/game-log.txt`, written by test builds only |
| **Lua 4.0** | The script language of the game; here a modified VM running a frozen heap from each level bundle |
| **Mission file** | The number of a level (0–13) |
| **NoTrpDrm** | A Vita plugin that lets homebrew use unencrypted trophy packs |
| **Oracle** | The original game's code run on the PC (a recompiled Xbox program) to check the port's functions against; also pictures of the original |
| **Portal** | A doorway between two sectors; the original draws through them from the camera's sector |
| **Portal walk** | Going from the camera's sector through the visible portals to find what to draw |
| **Prop** | A placed object that is not a character (a cart, a door, a held weapon) |
| **psp2dmp** | A Vita crash dump (gzip'd ELF) in `ux0:data` |
| **Quirk** | Something odd the original does; the port keeps and documents it |
| **Recomp / TooTawersRecomp** | A community PC port made by static recompilation of the Xbox program; used here as the oracle and a reference |
| **Release build** | `-DLOTR_RELEASE=ON`: no log, no test words; the public download |
| **Sector** | An area of a level; has a bounding box, leaves, and either portals or a ShowSector switch |
| **Service** | A small timed job (rotate to, move to, damage box, ...) run from a pool each tick |
| **ShowSector** | A script binding that switches a whole sector's drawing off or on (levels without portals) |
| **SLOW line** | A log line for a frame over 50 ms: which part took the time and where the hero was |
| **ssh-vita** | The SSH server on the Vita used for copying, screenshots, launching and button presses |
| **Stills** | The film pictures in the game's galleries (`UI/stills*.BFF`); used for trophy and manual pictures in personal builds |
| **Swizzle** | The Xbox's (Morton order) or the PS2's way of storing texture pixels; undone at load |
| **Test app** | `LOTRTest.vpk` (`LOTR00001`): self-checks and tours, not the game |
| **TRP (TROPHY.TRP)** | The trophy pack inside the VPK |
| **trophyset-version** | The trophy pack's version; raise it so a Vita replaces an installed set's pictures |
| **ulp** | "Unit in the last place": the smallest step between two floats; used for float tolerances |
| **vitaGL** | The OpenGL layer for the Vita that the port draws through |
| **Vita3K** | A PS Vita emulator for the PC; useful, but not the judge |
| **VPK** | A Vita install package (a zip with the program and `sce_sys/`), installed with VitaShell |
| **x87** | The Xbox CPU's floating-point unit, computing in extended precision |
| **XBE / ELF** | The Xbox and PS2 program file formats |
