# 10. Hidden content on the disc

[Home](Home) · previous: [Function index](Function-index) · next: [Glossary](Glossary)

What the US Xbox disc holds that the finished game never plays or shows: cut voice, spare pictures, films that are named
but missing, text no screen uses, and developer leftovers. Searched 2026-12-17 over every file on the disc (sounds,
films, the 14 levels' bundles, the menus, `Default.xbe`), with the PS2 disc for comparison. The main finds were checked
by hand against the disc. An older, shorter list is in [verification.md](https://github.com/maxxieheart/towers-rebuilt-vita/blob/main/docs/verification.md) ("What is on the discs and
never used").

**Short answer:** the 14 levels are complete - no cut characters, models, animations or cut-scenes inside them. What is
hidden sits in the sound banks, the menu files and the program.

The port shows none of this: it plays what the original plays. (It does add the two PS2 logo films and turns the PS2's
98NLC level into its character viewer - see [What the port adds](What-the-port-adds).)

## How "unused" was decided

- **Speech, music, ambience** (`S_WB_*` banks) are asked for **by name** (Lua `streamingFile` / `playlist`, cut-scene
  data, the program; the program adds `DE_`/`ES_`/`FR_`/`IT_`, `_L`, `_AMBIENT`, `_<n>` itself). The bundles are not
  compressed, so a name found nowhere but in its own bank cannot be asked for. High confidence.
- **Effects** (`WB_*`) are asked for **by number**, through `<level>.tbl` (row = the wave's place in the bank,
  `sound_bank_find` in `src/game/world/sound.c`). The `SB_*.xsb` names are never read by the game. Numbers were collected
  from animation sound triggers, Lua, the enemy/weapon/projectile databases, cut-scenes and the computed footstep ranges.
  Medium confidence.
- **Level art** is named by a 32-bit id: each asset's id was searched in every other asset and in the program.
- **Menu and HUD pictures** are picked by slot number: each slot was checked against the program's tables (e.g. the
  map's pictures at Xbox 0x1A49D4, the shop's at 0x19D6B0) and the port's front-end and HUD code.

## Voice and sound

| What | Where | Length | Notes |
|---|---|---|---|
| `GA_IGC4` | 02GATE2 | 23.4 s | longer take of a cut-scene; the game plays `GA_IGC4A/G/L` (18.4 s). Dubbed in 4 languages |
| `OR_IGC4`, `OR_IGC4_G` | 21ORTH2 | 44.8 s, 45.0 s | other recordings than the used `OR_IGC4A/G/L` |
| `RO1_IGC2` | 16ROHAN1 | 17.2 s | the used `RO1IGC2A` is 30.8 s |
| `RO2_IGC3` | 16ROHAN2 | 10.5 s | a whole cut-scene's voice, English only, no version used |
| `AM_IGC12` | 13AMON1 | 5.6 s | |
| `HO_IGC1` | 18HOLE1 | 3.0 s | the used one is 18.7 s |
| 21 villager lines `RO2_V14...V28` (M/O/Y versions), `RO2_HR2A`, `RO2_SE3B` | 16ROHAN2 | 1-4 s each | spare man / old / young takes; only some are used |
| `GIXVO22` (Gimli), `BAL_VO8B` (Balin) | 04BALIN1 | 1.0 s, 1.4 s | |
| `HOL_VO8` | 16ROHAN1 | 1.6 s | the game uses `HOLxVO8` |
| `RO3_VO6`, `RO3_VO7` | 16ROHAN3 | 2.2 s, 3.0 s | |
| `AR_VO198` (Aragorn) | 20YARD1 | 1.5 s | |
| `AR_V046` (zero, not O) | 02GATE2 | | another take than the used `AR_VO46` |
| `04B2AMB2_AMBIENT` | 04BALIN1 | 4 min 13 s | stereo Moria ambience; its music half is a silent 1 s placeholder |
| `WatcherVoxRiseC9_2` | 02GATE2 | 1.7 s | the Watcher's third rise roar; A and B are used |
| effects 2270-2273, 2322 | 00ISUL1 | ~1 s each | no name; maybe a set of death sounds (a guess) |
| interface sound 2734 | INTRFACE | 0.95 s | 16 kHz among 44.1 kHz hero lines (maybe a 4th hero's line - a guess) |

Not hidden: the same recordings in several banks (the death music `EYE`, foreign copies); table rows with no wave (10 in
21ORTH1/2, 5 in 04BALIN1, 4 in 13AMON1) are silent in the original too. The PS2 disc has about 300 stream names the Xbox
lacks (`RO3_VO1-12`, `FML_*`/`MAL_*` villagers, `LEGOLA01-06`, a `03H1BASE` hall) - not checked yet whether the PS2 plays
them.

## Pictures

| What | Where | Notes |
|---|---|---|
| Frodo holding the Ring, in a round frame (128x128) | mainmenu.BFF slot 98 | the map's table (0x1A49D4) uses slots 68-97 and 99-113, never 98 (checked) |
| Test picture: a health-meter mock-up over a Moria floor | mainmenu.BFF slot 24 | shown only with the developer setting `TEST_SCREEN` 2 |
| "Loading..." in Dutch, Swedish, German, Spanish, French, Italian (256x32) | `Default.xbe` sections `LdTxtNl`, `LdTxtSv`, `LdTxtDe`, `LdTxtEs`, `LdTxtFr`, `LdTxtIt` | the program names only `LdTxtUs` (checked) |
| Legolas's knife without its glow | upgrade*/upgbig* slot 34 | the shop uses 16-33, 35, 36 |
| d-pad picture; four red d-pad arrows | upgrade* slot 42; mainmenu slots 29-32 | combos and the codes screen use the others |
| a map road piece; a second R button; a copy of the L button | mainmenu slots 54, 117, 115 | |
| gold leaf ornament and its mirror | loadsave slots 1, 2 | the screens read 0 and 3 |
| empty vertical meter frame | HUD slot 11 in every level, endlvl slot 25 | |
| four world textures (three grey cloud layers, a 16x16 dot) | 00isul1, 13amon1, 16rohan3, 02gate2 | low confidence: may be fog or effect layers read another way |

Not hidden: the 13 round level pictures in loadsave.BFF are the Xbox dashboard's save icons; the four galleries
(stills1-4, 10 pictures each), the loading screens and the start-up screen are fully used.

Names without art: the enemy database has Balrog and Bat; Gates of Moria has `IceWall` / `Icecover` entries and a
`triggerIceCaveCine3` object; the HUD code has portraits for Gandalf, Boromir, villagers that no level ships. Level
records also carry developers' joke object names, never seen in play.

## Films

All 35 Xbox films are played: 22 level openings and endings (table at 0x17B8D8), 5 started by level scripts (bal1_2-4,
amo1_2-3), 7 Bonus Features entries, and attract, logos, death from the program.

Named by the program but on neither disc: **ort1_1, ort1_2** (Orthanc; in a name list at 0x1A3FF8 that no code reads)
and **E3Start, E3End, ealogo** (in the "film already seen" list, 0x1BB2D0, also on the PS2). The numbering gaps
(wea1_1, amo1_1, top1_2, roh1_2) are named nowhere. hal2_1, the Amon Hen opening, is named after a "hal" level that is on
neither disc.

## Text

- "Exclusive Film Clips" (string 847): no Bonus Features entry uses it; every other string 840-928 is used.
- Five cheat names with no code: 2-Player, Infinite Health, End Mission, Pause Mode, Missile Upgrade.
- About 20 PS2 Memory Card messages in the Xbox text.
- Already known: "Debug Mode", "Choose an FMV to play:", "Mission 1-13", "Voice Volume:", "New Line Zoo" (PS2 98NLC).
- Menu subtitle file 27 (mainmenu.BFF) is used by no film: probably meant for the attract film, which plays without
  subtitles (medium confidence).

## Scripts and the program

- **114 script commands no level calls**, among them `StartClimbingUpCavernWall`, `StartCrawlingDownCavernWall`,
  `SetSnowSpawnCenter`, `InitBossFightArena`, `LensFlareEffect`, `LoadAltFile`, `AwardRangerPoints`,
  `Show/HideHelmsDeepHUDs`, the `Camera...` and `Fog...` groups: cave-wall climbing and snow have nothing left in the
  shipped levels.
- **73 developer settings** (`SKIPFMV`, `UNLOCK_ALL`, `SKIP_MAIN_MENU`, `TEST_SCREEN`, `HIDE_HUD`, `NO_FOG`, `MODE=test`,
  `LEVEL`, `HERO`, ...), **141 debug menu entries** (165 on the PS2, with a sound test and water pages), a test game mode
  (ClGameModeTest, 11 ClTest* screens on the PS2), a developer console and camera, a script debugger. All need a
  developer file the retail game never has.
- Cut levels hinted at: PS2 sound banks for 02GATE1, 03HALL1, 03HALL2, 13AMON2, 14FANG1, 14FANG3 and E3YARD1; a PS2
  statistics printout names GATE1, FANG1, a TEST1 level and a fourth hero called "Some Dude". The program knows only
  aragorn, legolas, gimli and isildur as heroes.

[Home](Home) · previous: [Function index](Function-index) · next: [Glossary](Glossary)
