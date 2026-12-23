# 7. What the port adds

[Home](Home) · previous: [Level by level](Level-by-level) · next: [Tips and tricks](Tips-for-developers)

The port follows the original everywhere it can. These are the things it adds or changes on purpose, with the reason
and where each lives. Players' instructions are in `docs/how-to-play.md`; this page is about how and why.

## 7.1 Playing on a handheld

| Addition | How it works | Why / notes |
|---|---|---|
| **Look-round camera** | The right stick turns the view round the hero (`look_round` in `level.c`); walls pull it in (`world_gl_reach` tests the drawn geometry, not the game's collision, which has barriers only where one walks). At a wall it first rises (up to 1.2, in steps of 0.15), then comes nearer; it stays above the lake. It glides back when the hero runs on | On the Xbox the right stick attacks; `stick-attack` in game.txt restores that. The game's own camera runs untouched underneath |
| **Jump back on the d-pad** | The Xbox's Black button has no Vita twin | The rear touch pad did it first, but fingers resting there made the hero leap |
| **Frames-per-second counter** | SELECT shows or hides it; remembered | |
| **Frame-rate option** | 60, 30 or Auto. Auto drops to a steady 30 when five seconds together stay under 55, and tries 60 again after 20 s (then after 40, 80, at most 120 s) | A steady 30 feels better than a jumpy 45 |
| **Skipping** | CROSS, CIRCLE or START skips films; CIRCLE skips cut-scenes inside a level | The cut-scene still runs to its end without drawing, so everything it sets up happens |
| **Smoothed edges** | 4 samples a pixel on the Vita (58 fps against 60 plain in one level); `LOTR_MSAA=0` or `2` in game.txt | |

## 7.2 Checkpoints and the death menu

- **Checkpoints** only where the level already has a **prepared second start** that no script uses (`TrigMissionStart`
  with respawn id 1): Balin's Tomb, Rohan 2 and the road (16ROHAN3). The port chooses it when the story passes a named
  trigger (`own_checkpoints[]` in `level.c`: `delayExpander_2nd`, `delayExpander`, `delayExpanderObj3_____2`).
  Checkpoints built from scratch for other levels were turned down on request: without a prepared start, the level's
  state at that point is not known.
- **The death menu** after a checkpoint reads "Restart from checkpoint" (the port's line, in every language),
  "Replay mission" and "Exit to menu" (the game's own lines `0x9a`, `0x9b`).

## 7.3 Looks

- **Sharper textures** (Options → Textures: Regular, 2x, 4x). A GameCube HD texture pack matched to the Xbox textures by
  their look (1,040 textures), and Real-ESRGAN upscales for the rest. Packed per level (`hd/<level>.htp`), read whole on
  another core while the level loads. No measured speed cost; 4x takes 207 MB on the card and leaves at least 42.5 MB of
  graphics memory free.

  | | **2x** (`hd/2x/<level>.htp`) | **4x** (`hd/<level>.htp`, **the default**) |
  |---|---|---|
  | Small textures (up to 64 pixels across) | four times as large | four times as large |
  | The levels' 128-pixel textures (walls, floors, ground) | **twice** as large | **four times** (to 512) |
  | Characters and props (up to 256 pixels) | twice as large | twice as large |
  | All 14 levels on the card | about 105 MB | about 207 MB |
  | On the Vita | | 54-60 frames a second, loading about 2 s longer a level |

  Both sets are made from the same enlarged pictures; only the packing differs (`HD_BIG=1` for 4x in
  `tools/hd_textures.py`). *Regular* uses the disc's own textures. The setting is kept in `SETTINGS.CFG` and applies
  from the next level on; a new player starts on 4x (`fe_settings.textures = 2`). Without an `hd` folder on the card
  every setting looks like Regular. The installer can make both sets from the player's own copy of the pack (pack
  pictures only: where the pack has none, the disc's texture stays).
- **Heat haze, motion blur, lens drops** on the Vita reuse the last shown picture (chapter 2) instead of copying the
  screen.
- **Background crowds**, **weapon trails**, **stuck arrows**, **burning**, **marks on the ground** and **the floor mirror**
  were all in the original's data or code and are drawn; their ground tint follows the light map.
- **The background colour** is the level's fog colour, so switched-off sectors and gaps do not show as bright holes.
- **The wide screen.** The game's pages are made for a 4:3 TV (640 units across); the Vita's screen is 16:9. The main
  menu and the options are enlarged about their middle (`view_begin` in `fe_gl.c`); the map, the hero choice and the
  codes fill 92.5% of the screen, a little stretched (`view_page`). The shop and
  the results (on request) fill the whole width without looking stretched (`view_wide`): the hero's face at the left
  stays as it is, the picture is widened more and more after it and then evenly to the right edge
  (`hud_gl_wide_x`), and every piece over it keeps its own shape but moves to where the widened picture has its place.
  Pieces that belong together move as one: each grade column, the level number with its word, the score with its
  label, the experience meter (the tables `res_with` and `buy_with`). The four grade knots stretch with the picture,
  which has them too, in white, under them. The effects started at a piece's place and the shop's 3D hero move with
  that piece; the Help button stays in the middle of the screen. Films: chapter 2.7.

## 7.4 Languages

- The US discs' texts are English in every language slot. The port's other 38 languages (39 with English) come from the
  community: TooTawersRecomp's translations and another developer's fork, built from the player's own copy
  (`tools/lang_files.py`). They are never in git.
- Texts are looked up by the FNV-1a hash of the English text, so the game's own string tables need no changes.
- **Spoken lines**: the US Xbox disc carries German, French, Spanish and Italian speech streams (prefixed `DE_`, `FR_`,
  `ES_`, `IT_`) that the original never plays. The port plays them. Films stay in English with subtitles.
- The title screen asks for the language; CIRCLE on the main menu goes back to it.

## 7.5 Trophies

- 91 trophies (22 at first). They need the NoTrpDrm plugin. The pack is written by `tools/vita_trophies.py` and checked
  with its `--check` option.
- Names and tasks follow the achievements of TooTawersRecomp; the ids and the game's checks are in `src/app/trophies.c`
  and **must stay in their order**.
- The platinum needs the first 21 (story levels, heroes, levels); the Impossible, co-op and Versus ones are extra.
- Earned trophies are also kept in `TROPHIES.CFG` beside the saves and re-sent at every start, so none is lost if the
  system could not take one at the time.
- **Pictures**: for a personal build, film stills from the player's own disc (and the shop's hero portraits), one
  chosen to fit each trophy; for the public download, the port's own pictures (`tools/release_art.py`, `--plain`).
  Raise the pack's `trophyset-version` when the pictures change, or the Vita keeps the old ones.

## 7.6 More heroes and modes

- **Extra heroes** (from another developer's fork, after the Extra Heroes mod): Boromir, Gandalf, Frodo, Lurtz, Elrond,
  the Berserker and Sauron, unlocked with Isildur. Each plays as the fourth hero with his own model, weapons, stance and
  blows, and keeps his own experience and upgrades in `HEROES.SAV`. A saved game itself always holds Isildur's, so
  saves stay compatible.
- **Character viewer**: all 49 of the game's characters with what they hold, going through their movements. It grew out
  of the PS2-only "New Line Zoo" level.
- **Impossible difficulty**: Expert plus one rule: a blow on a hero above half health leaves him at half at most; a
  blow at half or less fells him. Kept with the options, because saved games know only three difficulties.
- **Survival**: endless waves on Orthanc's ground floor, with that level's story triggers stopped.
- **Co-op** (2–4 players, bots or controllers) and **Versus** (Deathmatch, Find the Shield, Troll Battle, Team
  Deathmatch, Free-for-all) from the fork that became version 1.5. Both are still being worked on, and extra controllers
  have not been tried with real ones.
- **Cheats page**: the game's thirteen codes as switches. Note that in `player.c` the names of two switches are the wrong
  way round: `0x43b214` (named "infinite missiles") doubles the blow and lights the blade, and `0x43b215` keeps the
  arrows. "Small enemies" was never connected before the cheats page.
- **Replay finished levels**: on the Xbox a finished level can be chosen again only once Orthanc is done; this switch
  allows it at once.

## 7.7 Choices made on request

- Oil fires do **half** damage to the heroes (13AMON1), full to the Uruks.
- No custom checkpoints in levels without a prepared start.
- The heat haze stays **on** on the Vita (`no-haze` in game.txt switches it off).
- After the opening film, the PS2 disc's **Stormfront Studios logo and title card** (which neither console ever
  showed), only when they were made from a PS2 disc.

## 7.8 Packaging

- **Version 1.0** went public as *The Towers Rebuilt*, with the port's own pictures only, never the game's.
- **Version 1.5** merged another developer's fork (co-op, Versus, extra heroes, Impossible, 39 languages, 91 trophies,
  the Vita manual).
- **Version 1.8** added the installer, the European Xbox and PS2 discs and 16 connections the port had left unwired.
- A **personal build** can use the game's own pictures, made from the player's own disc: the bubble, the LiveArea, the
  trophy pictures and the manual's stills.
- The manual (46 pages) follows the layout of the printed PS2 manual with the port's own words.
- **The installer** (`TowersRebuiltInstaller.exe`) makes the whole Vita folder from the player's disc
  images with nothing to build: it reads the images directly, checks their versions (USA or European, Xbox and PS2),
  converts the films and the European music with FFmpeg (downloaded only when needed), downloads the translations and
  the latest `LOTR.vpk`, and writes a READ ME for copying. Its window has its own look (dusk blue, Uncial Antiqua like
  the game's menus). Optional: given the player's own GameCube HD pack folder, it makes the sharper textures (both
  sets, above) with `tools/hd_pack.py` and `tools/hd_textures.py`, from the pack's pictures only (about 25 minutes,
  216 MB; its textures equal the hand-made set's, except the see-through ones' outlines, taken from the pack). It needs
  numpy and Pillow, so the program is about 31 MB.
