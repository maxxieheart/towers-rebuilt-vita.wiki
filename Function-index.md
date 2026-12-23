# 9. Function index

[Home](Home) · previous: [Tips for developers](Tips-for-developers) · next: [Hidden content](Hidden-content)

Every function in the port's C code (`src/`), folder by folder and file by file, with the original's function it
replaces where the code's comments name it. Made by `python tools/function_index.py <file.md>` from the code itself: run it
again after changes. **4283 functions** in 183 files, **1351** with the original Xbox function's
address (the rest are the port's own: drawing, the Vita, the menus' extras, tests' helpers, or small helpers of a
ported function).

How to read it:

- **Function**: its C name; *(file)* means only that file can call it (`static`).
- **Original**: the Xbox program's address of the function it replaces (`sub_XXXXXXXX` in the recompiled original,
  TooTawersRecomp), and the original's own name where the comments give it.
- **What it does**: the first sentence of its comment, as written in the code (cut short when long).

## Folders

- [`src/app`](#srcapp) - 191 functions
- [`src/game`](#srcgame) - 100 functions
- [`src/game/anim`](#srcgameanim) - 134 functions
- [`src/game/bard`](#srcgamebard) - 186 functions
- [`src/game/camera`](#srcgamecamera) - 178 functions
- [`src/game/frontend`](#srcgamefrontend) - 191 functions
- [`src/game/fx`](#srcgamefx) - 198 functions
- [`src/game/hud`](#srcgamehud) - 100 functions
- [`src/game/player`](#srcgameplayer) - 215 functions
- [`src/game/script`](#srcgamescript) - 52 functions
- [`src/game/world`](#srcgameworld) - 1816 functions
- [`src/platform`](#srcplatform) - 797 functions
- [`src/platform/pc`](#srcplatformpc) - 57 functions
- [`src/platform/vita`](#srcplatformvita) - 68 functions

## src/app

### autoplay.c

| Function | Original | What it does |
|---|---|---|
| `map_target` *(file)* |  | the map's next place |
| `map_step` *(file)* |  | the first step on the shortest way between two map places (ls_nav) |
| `choice` *(file)* |  |  |
| `autoplay_menu` |  |  |
| `autoplay_hero` |  |  |

### hero_voice.c

| Function | Original | What it does |
|---|---|---|
| `bank_places` *(file)* |  | a sound id's place in a level's table (xbox/SOUND/<bank>.tbl |
| `swapped` *(file)* |  |  |
| `octaves` *(file)* |  |  |
| `hero_voice_bank` |  |  |
| `hero_voice_line` |  |  |

### level_view.c

| Function | Original | What it does |
|---|---|---|
| `on_bone_of` *(file)* | `0x905d0` | AddToDisplayList's first tests (0x905d0) |
| `prop_seen` *(file)* |  |  |
| `prop_whole` *(file)* |  | whole |
| `prop_light` *(file)* |  | the game's say over a placed prop (props_gl placed_hook) |
| `no_ground` *(file)* |  |  |
| `drawn_matrix` *(file)* |  | where an object is drawn |
| `prop_hook` *(file)* |  |  |
| `props_link` *(file)* |  |  |
| `rd32` *(file)* |  |  |
| `hero_n` *(file)* |  | the players' heroes |
| `hero_gi` *(file)* |  |  |
| `level_view_loaded` |  |  |
| `level_view_stats` |  |  |
| `level_view_load` |  |  |
| `level_view_free` |  |  |
| `look_get` *(file)* |  | the look of a model and animation set (the names' hashes) with the model's own texture (th 0) or the tag-300 texture th |
| `look_for` *(file)* |  |  |
| `prepare_char` *(file)* |  | every character's model made at the level's start |
| `view_planes` *(file)* |  | the view's six planes from the view-projection (column-major), inside where a.p + d >= 0 |
| `sphere_seen` *(file)* |  |  |
| `weapon_texture` *(file)* |  | a weapon's texture uploaded at the level's start (not one of the placed props') |
| `weapon_gloss` *(file)* |  | where it shines (the record's +0x2c) |
| `prop_index` *(file)* |  |  |
| `texture_index` *(file)* |  |  |
| `add_texture` *(file)* |  |  |
| `prepare_prop` *(file)* |  | what props, ladders and pickups may be drawn with later |
| `prepare_cinematic` *(file)* |  | the models and textures of whom and what a cinematic brings itself, made while the level loads |
| `draw_prop_state` *(file)* | `0x905d0` | a prop that is not whole (0x905d0) |
| `draw_ladders` *(file)* | `0x925b0` | Helm's Deep's ladders (0x925b0) |
| `draw_pickup` *(file)* | `0x8f750` | what lies about to be picked up (0x8f750) |
| `prepare_weapon` *(file)* |  |  |
| `prepare_projectiles` *(file)* |  | the projectiles' looks |
| `half_size` *(file)* | `0x2ed06` | the cheat "small enemies" (the figure's +0x53c, 0x2ed06, 0x25fe0) |
| `hero_shot` *(file)* |  |  |
| `bolt_red` *(file)* |  |  |
| `bolt_begin` *(file)* |  |  |
| `start_bolts` *(file)* |  | the bolts that have just left |
| `draw_projectiles` *(file)* |  |  |
| `draw_crowds` *(file)* |  |  |
| `is_guest` *(file)* |  | (a cinematic brings the hero as a look of its own |
| `guest_idx` *(file)* |  | which guest is drawn for this object with this look |
| `slot_gl` *(file)* |  |  |
| `float` *(file)* |  |  |
| `slot_place` *(file)* |  | its pose and the matrix it is drawn with |
| `slot_pose` *(file)* |  |  |
| `slot_shadow` *(file)* |  |  |
| `level_system` *(file)* |  |  |
| `running_systems` *(file)* |  |  |
| `pfx_job` *(file)* |  |  |
| `slot_job` *(file)* |  | (on any core) |
| `gather_char` *(file)* |  |  |
| `chars_start` *(file)* |  |  |
| `guest_hand` *(file)* |  | what the hero has in his hands is drawn in the guest's |
| `float` *(file)* |  |  |
| `guest_attachments` *(file)* |  |  |
| `guest_weapon` *(file)* |  | his own sword, shield or staff in place of the hero's sword |
| `guest_left_hand` *(file)* |  | the shield or the staff on his left arm, when nothing of the hero's is there |
| `chars_draw` *(file)* |  |  |
| `chars_shimmer` *(file)* |  | the shimmering ones (Frodo with the Ring on) |
| `draw_weapon` *(file)* |  |  |
| `draw_char_mirrored` *(file)* |  | a character in the shiny floor |
| `mirror_matrix` *(file)* |  | view-projection x (z -> 2 height - z) |
| `mirrored_characters` *(file)* |  | the characters and their weapons with a mirrored view-projection |
| `draw_mirrored` *(file)* |  | what shows in the shiny floor (SetReflectionParams |
| `in_water_view` *(file)* |  |  |
| `char_in_water` *(file)* |  |  |
| `weapon_in_water` *(file)* |  |  |
| `water_mirrored` *(file)* |  |  |
| `look_reach` *(file)* |  | the turned camera (level.c) |
| `water_droplet` *(file)* |  |  |
| `wade` *(file)* | `0x500f0` | The water under each character (0x500f0, as it is drawn) |
| `mirrored_effects` *(file)* | `0x252b0` | the trails and particles in the floor, after the level and before the characters (0x252b0, 0x3a940) |
| `cine_light_set` *(file)* |  |  |
| `cine_light_on` *(file)* |  |  |
| `cine_light_off` *(file)* |  |  |
| `cine_reset` *(file)* |  |  |
| `cine_subtitle` *(file)* |  |  |
| `vo_clear` *(file)* |  |  |
| `vo_start` *(file)* |  |  |
| `vo_hold` *(file)* |  | displayCurrentVOSubtitle |
| `vo_tick` *(file)* |  |  |
| `vo_draw` *(file)* | `0xdbc50` |  |
| `view_wind_tick` *(file)* |  |  |
| `view_wind_get` *(file)* |  |  |
| `cine_connect` *(file)* |  |  |
| `versus_sword` *(file)* |  |  |
| `hero_gauge` *(file)* |  |  |
| `hero_marks` *(file)* |  | Versus (co-op too) |
| `hud_records` *(file)* | `0xcf450` |  |
| `draw_menu` *(file)* |  | the pause and death menus |
| `death_picture` *(file)* |  | (alpha < 1 |
| `death_picture_end` *(file)* |  |  |
| `level_view_draw` |  |  |

### main.c

| Function | Original | What it does |
|---|---|---|
| `watcher` *(file)* |  |  |
| `twin_test_think` *(file)* |  |  |
| `twin_log` *(file)* |  |  |
| `second_pad_think` *(file)* |  | player 2's pad for a frame |
| `versus_test_think` *(file)* |  |  |
| `fe_versus_start` *(file)* |  | Start on the main menu's Versus set-up |
| `fe_coop_set` *(file)* |  | a game is begun or loaded |
| `versus_leave` *(file)* |  |  |
| `release_word` *(file)* |  | the release build (CMake LOTR_RELEASE) takes the players' words only |
| `option` *(file)* |  |  |
| `options_file` *(file)* |  |  |
| `load_ps2` *(file)* |  |  |
| `save_bmp` *(file)* |  | a picture of the screen (the Vita too |
| `auto_now` *(file)* |  | the automatic player has the pad |
| `pad_config` *(file)* |  |  |
| `fe_input` *(file)* |  | the front end's view of the pad (ClPad |
| `level_pad` *(file)* |  | the level's view |
| `look_shots` *(file)* |  | once a level a picture of each thing that shows only now and then, when it has been in view for some frames (counted over the level) |
| `win_line` *(file)* |  |  |
| `fps_frame` *(file)* |  |  |
| `fps_shown_load` *(file)* |  |  |
| `fps_shown_keep` *(file)* |  |  |
| `pad_of` *(file)* |  |  |
| `pad_keep` *(file)* |  | the controls' page changed a button |
| `fps_shown_button` *(file)* |  |  |
| `settings_load` *(file)* |  |  |
| `settings_save` *(file)* |  |  |
| `pace` *(file)* |  |  |
| `choose_language` *(file)* |  |  |
| `survival_line` *(file)* |  | survival (survival.h) |
| `survival_draw` *(file)* |  |  |
| `survival_file_load` *(file)* |  |  |
| `survival_file_save` *(file)* |  |  |
| `fps_counter_draw` *(file)* |  |  |
| `versus_draw` *(file)* |  | Versus on the screen |
| `fps_line` *(file)* |  |  |
| `present_black` *(file)* |  |  |
| `load_sound` *(file)* |  |  |
| `fe_sound_stop` *(file)* |  |  |
| `fe_sound` *(file)* |  |  |
| `fe_music_resume` *(file)* |  |  |
| `fe_sfx` *(file)* |  |  |
| `fe_sfx_playing` *(file)* |  | (tests without a device |
| `fe_sfx_stop` *(file)* |  |  |
| `fe_hero_line` *(file)* |  |  |
| `level_file_name` *(file)* |  | a level's file |
| `film_subtitles` *(file)* |  | a film's lines |
| `play_film` *(file)* |  |  |
| `play_mid_film` *(file)* |  | a film in the middle of a level (PlayFMV) |
| `fe_load` *(file)* |  |  |
| `fe_unload` *(file)* |  |  |
| `mem_log` *(file)* |  | the memory left, at level changes (Vita |
| `level_unload` *(file)* |  |  |
| `open_loading_screen` *(file)* |  | the loading screen of the mission (the PS2 pictures |
| `ps_round_buttons` *(file)* |  | the prologue's tutorial shows buttons |
| `ps_buttons` *(file)* |  |  |
| `level_begin_wait` *(file)* |  |  |
| `level_load` *(file)* |  |  |
| `keep_sound` *(file)* |  |  |
| `nearest` *(file)* |  |  |
| `log_weapon` *(file)* |  |  |
| `log_hero` *(file)* |  |  |
| `skip_cinematic` *(file)* |  |  |
| `save_clock` *(file)* |  | a saved game's date |
| `viewer_get` *(file)* |  |  |
| `cheat_sound` *(file)* |  |  |
| `play_screen` *(file)* |  |  |
| `dump_screen` *(file)* |  | a menu screen's state (automatic runs |
| `ring_load` *(file)* |  |  |
| `draw_waiting` *(file)* |  |  |
| `find_root` *(file)* |  |  |
| `crash_report` *(file)* |  | a crash on the PC: where (addresses within the program |
| `main` |  |  |

### pacer.c

| Function | Original | What it does |
|---|---|---|
| `pacer_level` |  |  |
| `pacer_frame` |  |  |

### trophies.c

| Function | Original | What it does |
|---|---|---|
| `load` *(file)* |  |  |
| `keep` *(file)* |  |  |
| `trophies_keep` |  | the counts that have grown |
| `earn` *(file)* |  |  |
| `count_add` *(file)* |  | a count grown by n |
| `set_add` *(file)* |  | an item put into a set |
| `follow` *(file)* |  | the ones that follow from others |
| `level` *(file)* |  |  |
| `trophies_check` |  |  |
| `trophies_level_won` |  |  |
| `trophies_figure` |  |  |
| `figure` *(file)* |  |  |
| `trophies_versus` |  |  |

## src/game

### bundle.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `bundle_file_name` |  |  |
| `bundle_open` |  |  |
| `bundle_tag` |  |  |
| `bundle_offset` |  |  |
| `bundle_name` |  |  |
| `bundle_data` |  |  |
| `bundle_asset_size` |  |  |
| `bundle_find` |  |  |

### level.c

| Function | Original | What it does |
|---|---|---|
| `load_marks_reset` |  |  |
| `load_mark` |  |  |
| `load_marks_log` |  |  |
| `clk_slow` *(file)* |  |  |
| `clk_unslow` *(file)* |  |  |
| `clk_slow_by` *(file)* |  |  |
| `clk_dev_slow` *(file)* |  |  |
| `clk_dev_unslow` *(file)* |  |  |
| `clk_dev` *(file)* |  |  |
| `clk_normal` *(file)* |  |  |
| `clk_paused` *(file)* |  |  |
| `clk_freeze` *(file)* | `0x7c5af` | (the pause menu |
| `clk_tick` *(file)* |  | the frame's time as the game sees it, ms |
| `pl_held` *(file)* |  |  |
| `pl_pressed` *(file)* |  |  |
| `pl_released` *(file)* |  |  |
| `pl_raw_pressed` *(file)* |  |  |
| `pl_raw_released` *(file)* |  |  |
| `pl_axis` *(file)* |  |  |
| `cam_sync` *(file)* | `0x410eb8` | the camera frames the encounter's engagers (Xbox 0x410eb8 / 0x411504) and the player's followers (0x4110c0 / 0x411394) |
| `state_sync` *(file)* |  | the words of the camera, ClBard and ClGameConfig that the turning / targeting code reads directly on the Xbox (service.c FaceZ, target.c) |
| `pc_initialize` *(file)* |  |  |
| `pc_update` *(file)* |  |  |
| `level_bard_tick` *(file)* |  |  |
| `pc_set_mode` *(file)* |  |  |
| `pc_requested` *(file)* |  |  |
| `pc_mode` *(file)* |  |  |
| `pc_heading` *(file)* |  |  |
| `pc_stick` *(file)* |  |  |
| `pc_flag` *(file)* |  |  |
| `pc_radius` *(file)* |  |  |
| `pc_points` *(file)* |  |  |
| `pc_set_2c` *(file)* |  |  |
| `pc_user_angle` *(file)* |  |  |
| `fig_of` *(file)* |  |  |
| `w2w_box` *(file)* |  |  |
| `box_point` *(file)* |  | the box's origin |
| `cam_box_point` *(file)* |  |  |
| `bard_left` *(file)* |  |  |
| `bard_left_sector` *(file)* |  |  |
| `cam_cut` *(file)* | `0x97e10` ClPlayer::cameraHasCut | a cut to a script camera (0x67d60 -> ClPlayer::cameraHasCut 0x97e10) |
| `cam_message` *(file)* |  | a DoubleTreadTimed path at its end (path.c) |
| `cam_bounds` *(file)* | `0x66780` | solveFrameCombatants' box of a fighter (0x66780 |
| `cam_view_position` *(file)* | `0x617f0` | the shake's distance (0x617f0) |
| `check_pickups` *(file)* | `0x8f0a0` CActor::Update | CActor::Update's 0x8f0a0(itself, its position) |
| `hold_sound` *(file)* | `0xc35b0` |  |
| `game_over` *(file)* |  |  |
| `death_view` *(file)* | `0xc38a0` |  |
| `death_amount` *(file)* | `0xe94e0` | the death cameras' fade (0x64d40 / 0x654a0 -> 0xe94e0(f), the film's alpha at 0x1cb8e8) |
| `wade` *(file)* |  |  |
| `count_command` *(file)* |  |  |
| `arg_obj` *(file)* |  |  |
| `set_machine` *(file)* | `0x1d4ae0` wBrainSetMachine | wAnimSetMachine (PS2 0x1ef8f0) / wBrainSetMachine (0x1d4ae0) |
| `b_set_anim_machine` *(file)* |  |  |
| `b_set_brain_machine` *(file)* |  |  |
| `b_set_enemy_id` *(file)* | `0x1e3e30` wSetEnemyID | wSetEnemyID (0x1e3e30) |
| `b_get_respawn_id` *(file)* | `0x1d7fe0` wGetRespawnId | wGetRespawnId (0x1d7fe0) |
| `level_connect` |  |  |
| `finish_one` *(file)* | `0xf55e0` | finishParseBFFEntries (PS2 0x10e9e0, Xbox 0xf55e0) |
| `finish_bounds` *(file)* |  |  |
| `player_restore` *(file)* |  | the checkpoint's health and arrows (ClGameModePlay::enter |
| `own_checkpoint` *(file)* |  |  |
| `level_start` |  |  |
| `mark_one` *(file)* |  |  |
| `look_place` *(file)* |  | the view turned by look.yaw and this pitch round the point c (level_shown's place and target) |
| `versus_camera` *(file)* |  |  |
| `look_round` *(file)* |  |  |
| `level_mark_on_screen` |  |  |
| `mid_game_film` *(file)* | `0x7c9f5` ClGameModePlay::tick | the end of ClGameModePlay::tick (0x7c9f5) |
| `level_frame` |  |  |
| `level_end` |  |  |

### survival.c

| Function | Original | What it does |
|---|---|---|
| `rnd` *(file)* |  |  |
| `survival_begin` |  |  |
| `keep_record` *(file)* |  |  |
| `survival_quit` |  |  |
| `survival_stops` |  |  |
| `is_kind` *(file)* |  |  |
| `free_archer` *(file)* |  | most archers have a place of their own to shoot from, on another floor (the script's firePoint) |
| `gather` *(file)* |  |  |
| `survival_level_start` |  |  |
| `compose` *(file)* |  | what a wave is made of |
| `alive` *(file)* |  | of a kind |
| `send_in` *(file)* |  | one of them comes in |
| `won_wave` *(file)* |  |  |
| `survival_tick` |  |  |

### vm.c

| Function | Original | What it does |
|---|---|---|
| `vm_init` |  |  |

### xbe_regions.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `xbe_build_detect` |  |  |
| `xbe_build` |  |  |
| `xbe_build_name` |  |  |
| `xbe_va` |  |  |

## src/game/anim

### animobj.c

| Function | Original | What it does |
|---|---|---|
| `animobj_init_fields` |  |  |
| `active` *(file)* |  |  |
| `animobj_update` |  |  |
| `animobj_init` |  |  |
| `animobj_update_bounding_info` |  |  |
| `animobj_script_ground` |  |  |
| `from_this_state` *(file)* |  | the state that plays is the one the trigger came from (or a linked / parry state for it) |
| `tell_brain` *(file)* | `0x172340` | the brain hears of it at most every 0.2 s (Xbox 0x172340, a double) |
| `is_warg` *(file)* | `0x86be0` | SfIsWarg 0x86be0 |
| `animobj_handle_message` |  |  |
| `animobj_set_position` |  |  |
| `animobj_set_model_orientation` |  |  |
| `animobj_get_model_orientation` |  |  |
| `animobj_set_shadows` |  |  |
| `animobj_set_active` | `0x869e0` CAnimObj::SetActive |  |

### animstate.c

| Function | Original | What it does |
|---|---|---|
| `randd` *(file)* |  | SfRandf kept unrounded (x87) |
| `rand_speed` *(file)* |  | the character's speed variation |
| `cut` *(file)* |  | __ftol |
| `state_of` *(file)* |  |  |
| `trans_of` *(file)* |  |  |
| `anim_machine_trans_time` |  |  |
| `anim_machine_trans_start` |  |  |
| `anim_machine_trans_sync` |  |  |
| `animobj_set_next_anim` |  |  |
| `anim_state_init` |  |  |
| `anim_state_set_lockout` |  |  |
| `anim_state_input` |  |  |
| `anim_state_clear_input` |  |  |
| `anim_state_remember_input` |  |  |
| `anim_state_test_input` |  |  |
| `anim_state_set_machine` |  |  |
| `anim_state_force` |  |  |
| `anim_state_update` |  |  |

### bones.c

| Function | Original | What it does |
|---|---|---|
| `is_one_of` *(file)* |  |  |
| `attack` *(file)* |  |  |
| `anim_figure_configure_bones` |  |  |
| `live_flags` *(file)* |  | the flags the lip / back / head wrappers pass |
| `anim_figure_bone_rotation` |  |  |
| `anim_figure_bone_translation` |  |  |

### boxes.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `anim_set_boxes` |  |  |
| `rigid_inverse` *(file)* | `0x27a30` |  |
| `anim_figure_pose_boxes` |  |  |
| `anim_figure_box_to_world` |  |  |
| `anim_figure_world_to_box` |  |  |

### controller.c

| Function | Original | What it does |
|---|---|---|
| `rotate_euler` *(file)* | `0x25800` | m = m R(x, y, z) (Xbox 0x25800 |
| `translate` *(file)* | `0x1ff40` | m = m T(x, y, z) (Xbox 0x1ff40) |
| `anim_ctl_get_position` |  |  |
| `anim_ctl_draw_matrix` |  |  |
| `anim_ctl_whole_ms` |  |  |
| `anim_ctl_update` |  |  |
| `anim_ctl_attach` |  |  |
| `anim_ctl_attach_to_point` |  |  |
| `anim_ctl_handle_attachment` |  |  |
| `anim_ctl_detach` |  |  |
| `anim_ctl_clear_bard` |  |  |
| `anim_ctl_set_next_anim` |  |  |
| `anim_ctl_set_position` |  |  |
| `anim_ctl_set_facing` |  |  |
| `anim_ctl_handle_trigger` |  |  |
| `figure_trigger` *(file)* |  |  |
| `anim_ctl_attach_figure` |  |  |
| `anim_ctl_construct` |  |  |
| `anim_ctl_init` |  |  |
| `anim_ctl_free` |  |  |
| `anim_ctl_get_bbox` |  |  |

### figure.c

| Function | Original | What it does |
|---|---|---|
| `cut_to_int` *(file)* | `0xff7bc` | The Xbox's float -> int cut (MSVC __ftol, 0xff7bc) |
| `rd32` *(file)* |  |  |
| `anim_set_bone_count` |  |  |
| `anim_of` *(file)* |  |  |
| `anim_set_recoil` |  |  |
| `anim_set_loops` |  |  |
| `anim_set_end_time` |  |  |
| `anim_set_bone_header` |  |  |
| `anim_set_bone_index` |  |  |
| `set_of` *(file)* |  | bit 15 of a slot number picks the figure's second animation set |
| `figure_end_time` *(file)* |  |  |
| `root_translation_at` *(file)* | `0x27f50` | Root bone (bone 0) translation at a tick (Xbox 0x27f50), moving the given key cursor |
| `root_translation` *(file)* |  | ... with a fresh cursor |
| `fill_streams` *(file)* |  | Point a state's stream table at an animation's bone headers |
| `changed` *(file)* |  |  |
| `anim_figure_start` |  |  |
| `promote` *(file)* |  | State 1 becomes state 0 |
| `anim_figure_blend` |  |  |
| `reset_cursors` *(file)* |  |  |
| `anim_figure_update_time` |  |  |
| `anim_figure_update_blending` |  |  |
| `root_delta` *(file)* | `0x286b0` | How far the root bone moved in one state this frame (the first half of Xbox 0x286b0) |
| `anim_figure_root_motion` |  |  |
| `anim_figure_construct` |  |  |

### head.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `anim_set_head_info` |  |  |
| `anim_figure_can_head_track` |  |  |
| `cross` *(file)* | `0x1d840` | a x b (Xbox 0x1d840), w = 0 |
| `normalize3` *(file)* | `0xff0c2` | 3-component normalise (Xbox 0xff0c2) |
| `rigid_inverse` *(file)* | `0x27a30` | rigid inverse (Xbox 0x27a30) |
| `anim_head_aim` |  |  |
| `anim_head_limit` |  |  |
| `anim_head_rotation` |  |  |
| `anim_back_recoil` |  |  |

### keys.c

| Function | Original | What it does |
|---|---|---|
| `decode_quat` *(file)* |  | Rotation key -> quaternion |
| `clamp01` *(file)* |  |  |
| `anim_sample_quat` |  |  |
| `anim_sample_trans` |  |  |

### lip.c

| Function | Original | What it does |
|---|---|---|
| `anim_quat_slerp` |  |  |
| `anim_figure_blend_lip` |  |  |
| `jaw_of` *(file)* |  | Which of the two lip streams drives this bone (-1 |
| `fade_weight` *(file)* |  | blend / length, both unsigned, divided in double and rounded once (x87) |
| `anim_lip_rotation` |  |  |
| `anim_lip_translation` |  |  |

### pose.c

| Function | Original | What it does |
|---|---|---|
| `anim_quat_nlerp` |  |  |
| `sample_rotation` *(file)* |  |  |
| `sample_translation` *(file)* |  | 0 when the bone has no keys at all (the original tests rot_keys + rot_count * 8) |
| `twist` *(file)* |  | The attack twist |
| `anim_bone_rotation` |  |  |
| `anim_bone_translation` |  |  |
| `mul4` *(file)* |  | r = a * b, 4x4 row-major |
| `anim_bone_matrix` |  |  |
| `anim_pose_skeleton` |  |  |
| `anim_mat_mul` |  |  |
| `anim_quat_from_matrix` | `0xf8200` | rotation part of a row-major matrix -> quaternion (Xbox 0xf8200) |
| `anim_quat_normalize` | `0xf83b0` | normalise a quaternion (Xbox 0xf83b0) |
| `anim_quat_to_matrix` | `0xf8080` |  |
| `anim_quat_mul` | `0xf8420` |  |

### triggers.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `randd` *(file)* | `0xf8980` | SfRandf (Xbox 0xf8980), its result kept unrounded as the callers here use it |
| `fire` *(file)* |  |  |
| `anim_header` *(file)* |  |  |
| `collect` *(file)* | `0x27e50` |  |
| `anim_figure_update_triggers` |  |  |
| `in_window` *(file)* |  | inside the window |
| `anim_figure_sound_triggers` |  |  |
| `anim_figure_update` |  |  |

## src/game/bard

### bard.c

| Function | Original | What it does |
|---|---|---|
| `ru` *(file)* |  |  |
| `ru16` *(file)* |  |  |
| `brx_code` *(file)* |  | the instruction stream (ClBrx +0x0c |
| `sync_states` *(file)* |  | sound.c's copy of the slots' states (ClBard::isPlaying for the damage code) |
| `bard_initialize` |  |  |
| `bard_tick` |  |  |
| `brx_info` *(file)* | `0x1c430` ClBrx::getBrxInfo |  |
| `bard_start` | `0x1b740` ClBard::start *(PS2 symbol)* | start (0x1b740) |
| `bard_stop_specific` |  |  |
| `bard_stop_character` |  | stopCharacterCinematics (PS2 0x238280) |
| `bard_preload` | `0x176d0` preloadCinematic | preloadCinematic (0x176d0) finds the voice stream and does nothing with it (on the Xbox) |
| `bard_playing` |  |  |
| `bard_exclusive_mode` |  |  |
| `bard_player_can_trigger` |  |  |
| `bard_draw_player_hud` |  |  |
| `camera_slot` *(file)* |  | the slot whose camera the game camera shows |
| `bard_camera_sector` |  |  |
| `bard_camera_fov` |  |  |
| `bard_camera_position` |  |  |
| `bard_camera_direction` |  |  |
| `bard_set_view_hero` | `0x188c0` setBardViewHero | setBardViewHero (0x188c0) |
| `bard_draw_ui` | `0x18b70` drawUI | drawUI (0x18b70) |
| `bard_draw_subtitles` | `0x177c0` drawSubtitles | drawSubtitles (0x177c0) |
| `bard_mark_dev_slow` |  |  |
| `bard_clear_dev_slow` |  |  |
| `bard_dev_slow_pending` |  |  |
| `hook_sector` *(file)* |  |  |
| `hook_view` *(file)* |  | BardCamera's view |
| `hook_ended` *(file)* |  |  |
| `bard_connect_hooks` |  | also ClCinematicObj::cinematicEnded for the slots' cinematic objects (BardCine) |

### bard_game.c

| Function | Original | What it does |
|---|---|---|
| `is_warg` *(file)* | `0x86be0` |  |
| `bard_actor_hold` | `0x813f0` |  |
| `bard_actor_release` | `0x81440` |  |
| `pause_one` *(file)* |  |  |
| `unpause_one` *(file)* |  |  |
| `bard_pause_everyone` | `0xc6b90` |  |
| `bard_unpause_everyone` | `0xc6c50` |  |
| `off_one` *(file)* |  |  |
| `on_one` *(file)* |  |  |
| `h_pause_others` *(file)* |  |  |
| `show_one` *(file)* |  |  |
| `h_hide_kind` *(file)* |  |  |
| `h_hold_player` *(file)* |  |  |
| `h_player` *(file)* |  |  |
| `h_hero` *(file)* |  |  |
| `h_player_alive` *(file)* |  |  |
| `h_find_actor` *(file)* | `0x1a120` |  |
| `h_find_prop` *(file)* | `0x1a1e0` | 0x1a1e0 (propCreate's) |
| `h_camera_on` *(file)* |  |  |
| `h_camera_off` *(file)* |  |  |
| `h_letterbox` *(file)* |  |  |
| `h_actor_take` *(file)* |  | the end of actorCreate / actorHeroCreate for a character of the level |
| `h_actor_place` *(file)* |  |  |
| `h_actor_heading` *(file)* | `0x86af0` |  |
| `h_actor_anim` *(file)* | `0x2b3c0` |  |
| `h_actor_effect` *(file)* | `0x17bc0` CActor::electrify | actorOnFire 0x17bc0 (flames until it is put out), actorElectrify 0x17c20 (CActor::electrify 0x825c0), actorShimmer 0x192b0 |
| `h_actor_trail` *(file)* | `0x18f5f` |  |
| `h_actor_mouth` *(file)* | `0x25a50` |  |
| `h_actor_anim_set` *(file)* | `0x263e0` |  |
| `h_actor_collide` *(file)* | `0x18d80` ClActorData::tick | an actor placed by its track (ClActorData::tick 0x18d80) |
| `h_actor_release` *(file)* |  |  |
| `make_record` *(file)* | `0x1a2a0` | what a cinematic makes itself The Xbox builds the object by hand from the cinematic's assets (0x1a2a0, 0x1ae00, 0x1b2b0) in a piece of memory of its ... |
| `put` *(file)* |  |  |
| `putf` *(file)* |  |  |
| `h_create_actor` *(file)* |  |  |
| `hold` *(file)* |  |  |
| `h_create_prop` *(file)* |  |  |
| `h_prop_place` *(file)* |  |  |
| `h_prop_gravity` *(file)* | `0x8ffa0` |  |
| `h_prop_release` *(file)* |  |  |
| `h_particle_hold` *(file)* |  |  |
| `euler_of` *(file)* |  |  |
| `h_particle_start` *(file)* |  |  |
| `h_particle_move` *(file)* |  |  |
| `h_particle_stop` *(file)* |  |  |
| `h_sfx_at` *(file)* |  |  |
| `bard_game_connect` |  |  |

### data.c

| Function | Original | What it does |
|---|---|---|
| `ru` *(file)* |  |  |
| `rf` *(file)* |  |  |
| `ru16` *(file)* |  |  |
| `bard_ctl_set_actor` |  |  |
| `ctl_heading` *(file)* |  |  |
| `bard_ctl_set_rotation` |  |  |
| `bard_ctl_set_target_rotation` | `0x1c600` setTargetRotation | setTargetRotation (0x1c600) |
| `bard_ctl_set_target_position` | `0x1c5a0` setTargetPosition | setTargetPosition (0x1c5a0) |
| `ctl_do_animation` *(file)* | `0x1c7e0` doAnimation | doAnimation (0x1c7e0) |
| `bard_ctl_tick` | `0x1c840` | tick (0x1c840) |
| `bard_ctl_turn` | `0x1c770` |  |
| `bard_slot_init` |  |  |
| `bard_asset` | `0x17800` retrieveAsset | retrieveAsset (0x17800) |
| `find_actor` *(file)* |  |  |
| `find_particle` *(file)* |  |  |
| `find_prop` *(file)* |  |  |
| `find_light` *(file)* |  |  |
| `camera_follows` *(file)* |  |  |
| `op_camera_translate` *(file)* | `0x18f80` cameraTranslate | cameraTranslate 0x18f80 |
| `op_camera_rotate` *(file)* |  |  |
| `op_camera_fov` *(file)* |  |  |
| `op_actor_create` *(file)* | `0x1a2a0` actorCreate | actorCreate 0x1a2a0 |
| `op_actor_hero_create` *(file)* | `0x1a7b0` actorHeroCreate | actorHeroCreate 0x1a7b0 |
| `op_actor_register_animation` *(file)* |  |  |
| `op_actor_translate` *(file)* |  |  |
| `op_actor_rotate` *(file)* |  |  |
| `op_actor_target_position` *(file)* |  |  |
| `op_actor_target_rotation` *(file)* |  |  |
| `op_actor_do_animation` *(file)* |  |  |
| `op_actor_mouth` *(file)* |  |  |
| `op_nothing` *(file)* | `0x9d3b0` |  |
| `op_actor_hold_prop` *(file)* | `0x1ae00` actorHoldProp | actorHoldProp 0x1ae00 / actorHoldParticle 0x190e0 |
| `op_actor_hold_particle` *(file)* |  |  |
| `op_actor_sound` *(file)* |  |  |
| `op_actor_insta_death` *(file)* |  |  |
| `actor_fx` *(file)* |  |  |
| `op_actor_shimmer` *(file)* |  |  |
| `op_actor_on_fire` *(file)* |  |  |
| `op_actor_electrify` *(file)* |  |  |
| `op_actor_weapon_trail` *(file)* | `0x19380` actorWeaponTrail | actorWeaponTrail 0x19380 |
| `op_particle_create` *(file)* | `0x19440` particleCreate | particleCreate 0x19440 |
| `op_particle_on_off` *(file)* |  |  |
| `op_particle_translate` *(file)* |  |  |
| `op_particle_rotate` *(file)* |  |  |
| `op_prop_create` *(file)* | `0x1b2b0` propCreate | propCreate 0x1b2b0 |
| `op_prop_translate` *(file)* |  |  |
| `op_prop_rotate` *(file)* |  |  |
| `op_prop_gravity` *(file)* |  |  |
| `op_light_create` *(file)* | `0x17e00` lightCreate | lightCreate 0x17e00 |
| `op_light_on_off` *(file)* |  |  |
| `op_light_translate` *(file)* |  |  |
| `op_light_color` *(file)* |  |  |
| `op_light_range` *(file)* |  |  |
| `op_screen_fade` *(file)* |  |  |
| `op_screen_blur` *(file)* |  |  |
| `op_screen_slomo` *(file)* |  |  |
| `op_screen_letterbox` *(file)* |  |  |
| `op_rumble` *(file)* |  |  |
| `bard_dispatch` |  |  |
| `quat_yaw` *(file)* | `0xf8850` | the Z Euler angle of a rotation (0xf8850 |
| `bard_actor_tick` | `0x18d80` ClActorData::tick |  |
| `bard_screen_tick` | `0x17830` ClScreenData::tick |  |
| `bard_tick_objects` | `0x19ff0` tickObjects | tickObjects (0x19ff0) |
| `bard_interpret` | `0x1b580` | interpret (0x1b580) |
| `bard_stop_slot` | `0x199c0` stopCinematic | stopCinematic (0x199c0) |

### film.c

| Function | Original | What it does |
|---|---|---|
| `bard_film_cues_between` |  |  |
| `bard_film_path` |  |  |
| `bard_film_open` |  |  |
| `bard_film_close` |  |  |
| `bard_film_frame` |  |  |
| `bard_film_request` |  |  |
| `bard_film_mid_game_start` |  |  |
| `bard_film_mid_game_end` |  |  |
| `blend_kind` *(file)* |  |  |
| `bard_cine_play` | `0x241f00` cinematicPlay | cinematicPlay (0x241f00) |
| `bard_cine_stop` |  |  |
| `bard_cine_preload` |  |  |
| `bard_cine_ended` |  |  |
| `arg_str` *(file)* |  |  |
| `current` *(file)* |  |  |
| `b_cinematic_play` *(file)* | `0x242430` | CinematicPlay (0x242430) |
| `b_cinematic_stop` *(file)* |  |  |
| `b_cinematic_preload` *(file)* |  |  |
| `b_play_fmv` *(file)* | `0xac900` wPlayFMV *(PS2 symbol)* | PlayFMV (0xac900) |
| `bard_bindings_install` |  |  |

### interp.c

| Function | Original | What it does |
|---|---|---|
| `kf` *(file)* |  |  |
| `ki` *(file)* |  |  |
| `bard_smoothstep` | `0xf8930` | SfSmoothStep (0xf8930) |
| `bard_spline_init` |  |  |
| `bard_spline_set` | `0x1bd00` setSpline | setSpline (0x1bd00) |
| `sp_out` *(file)* |  | the point at w0 k0 + ... (as the x87 adds them, in the order given |
| `bard_spline_pos` | `0x1be30` getSplinePos | getSplinePos (0x1be30) |
| `bard_spline_point` | `0x1c330` getPointAlongPath | getPointAlongPath (0x1c330) |
| `bard_interp_init` |  |  |
| `bard_interp_init_quat` |  |  |
| `bard_interp_set1d` |  |  |
| `bard_interp_set4d` |  |  |
| `bard_interp_set3d` |  | set3d |
| `bard_interp_key1d` |  | the value of the key just passed (or of the last key once the track ended), once |
| `bard_interp_key3d` |  |  |
| `bard_interp_key4d` |  |  |
| `advance` *(file)* |  | the common step |
| `bard_interp_tick1d` |  |  |
| `hermite` *(file)* |  | the Hermite weights of tick3d / tickQuaternion |
| `step_t` *(file)* |  |  |
| `tick3d_bspline` *(file)* | `0x1ce60` | tick3dBSpline (0x1ce60) |
| `bard_interp_tick3d` |  |  |
| `quat_lerp` *(file)* | `0xf84b0` |  |
| `bard_interp_tick_quat` |  |  |

## src/game/camera

### cameraobj.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `deg_to_rad` *(file)* | `0x8d2500` |  |
| `camera_init` *(file)* |  |  |
| `camera_of` |  |  |
| `camera_setup_module` *(file)* | `0x60e90` setupCameraModule | setupCameraModule (0x60e90) |
| `add_point` *(file)* |  |  |
| `camera_object_create` |  |  |
| `camera_trigger_level_start` | `0xf2670` triggerLevelStartCamera | triggerLevelStartCamera (0xf2670) |
| `arg_str` *(file)* |  |  |
| `transition_of` *(file)* |  |  |
| `b_camera_activate` *(file)* |  | CameraActivate(camera, transition, duration, sector) |
| `set_param` *(file)* |  | Set*(camera, value) |
| `set_flag` *(file)* |  | the flag setters (camera, value) |
| `b_use_fov` *(file)* |  |  |
| `b_use_enemy_view` *(file)* |  |  |
| `b_clamp_to_path` *(file)* |  |  |
| `b_ignore_shakes` *(file)* |  |  |
| `b_trigger_shake` *(file)* |  |  |
| `b_save_camera` *(file)* |  |  |
| `b_restore_camera` *(file)* |  | RestoreSavedCurrentCamera(transition, duration, sector) |
| `b_will_activate` *(file)* |  | CameraWillActivate(camera) |
| `allow` *(file)* |  | AllowHeroCam / AllowDeathCam / AllowArrowCam(on) |
| `b_allow_hero` *(file)* |  |  |
| `b_allow_death` *(file)* |  |  |
| `b_allow_arrow` *(file)* |  |  |
| `b_force_shake` *(file)* |  | ForceCameraShake([4 numbers]) |
| `b_shake_params_real` *(file)* |  | SetCameraShakeParamsReal(master, x, y, z, frames, max frames, frequency, point x y z, cut-off) |
| `camera_bindings_install` |  |  |

### follow.c

| Function | Original | What it does |
|---|---|---|
| `v4cpy` *(file)* |  |  |
| `player_pos` *(file)* |  | the player's position as a vector (its w is 1) |
| `cam_dist` *(file)* | `0x61fb0` |  |
| `cam_normalize3` *(file)* | `0xff0c2` | D3DXVec3Normalize (Xbox 0xff0c2) |
| `cam_turn_toward` *(file)* | `0x63120` |  |
| `cam_solve_view_target` | `0x63230` solveViewTarget | solveViewTarget (0x63230) |
| `stay_at` *(file)* | `0x661f0` solveStayBack | solveStayBack (0x661f0) / solveStayClose (0x662b0) |
| `cam_solve_stay_back` |  |  |
| `cam_solve_stay_close` |  |  |
| `cam_solve_cam_height` | `0x63770` solveCamHeight | solveCamHeight (0x63770) |
| `cam_solve_get_behind` | `0x660f0` solveGetBehind | solveGetBehind (0x660f0) |
| `cam_solve_user_camera` | `0x635d0` solveUserCamera | solveUserCamera (0x635d0) |
| `cam_sweep` *(file)* | `0x69a30` ClCollision::isSphereCollisionAll | the sphere of the camera's radius swept along start..end (ClCollision::isSphereCollisionAll 0x69a30) |
| `cam_solve_world_collide` | `0x63360` solveWorldCollide | solveWorldCollide (0x63360) |
| `cam_solve_unobstructed` | `0x63860` solveUnobstructed | solveUnobstructed (0x63860) |
| `frame_bounds` *(file)* |  |  |
| `cam_solve_frame_combatants` |  | With the module's flag +4 set (ViewTarget's opposite) |

### gamecamera.c

| Function | Original | What it does |
|---|---|---|
| `v4cpy` *(file)* |  |  |
| `cam_queue_initialize` *(file)* | `0x67d20` |  |
| `cam_queue_pop` *(file)* | `0x68cd0` |  |
| `game_camera_construct` | `0x68700` |  |
| `camera_floor_sector_at` |  |  |
| `game_camera_find_floor_sector` | `0x68410` |  |
| `game_camera_initialize` | `0x68750` |  |
| `game_camera_trigger_shake` | `0x685e0` |  |
| `game_camera_shaken_target` | `0x68660` |  |
| `game_camera_module_type` | `0x67cf0` |  |
| `cam_heading_x87` | `0x189f0` | the Xbox's heading helper (0x189f0) on the x87 |
| `game_camera_save_current` | `0x683a0` |  |
| `game_camera_restore_saved` | `0x68d30` |  |
| `walk_sector_to_camera` *(file)* | `0x67e50` | 0x67e50's end |
| `game_camera_finish_transition` | `0x67e50` |  |
| `game_camera_start_transition` *(file)* | `0x67d60` |  |
| `game_camera_activate` | `0x68a60` |  |
| `game_camera_check_sector_change` | `0x684c0` |  |
| `game_camera_update` | `0x68dc0` |  |
| `game_camera_activate_bard` | `0x69760` | the player module, set up as the cinematics' (type 0x10), from where the camera is |
| `game_camera_deactivate_bard` | `0x68d90` |  |
| `game_camera_switch` *(file)* |  | the switch to one of the camera's own modules, `m` (set up by the caller) |
| `game_camera_activate_player_death` | `0x69130` | 0x69130 (PS2 activatePlayerDeathCamera) |
| `game_camera_activate_fellowship_death` | `0x695f0` | 0x695f0 (PS2 activateFellowshipDeathCamera) |
| `camera_player_hurt_shake` |  | actor_hooks.player_hurt_shake (CActor::applyDamage on the player |
| `camera_death_view` |  | actor_hooks.death_camera (applyDamage, a type-2 character's death |
| `camera_player_death_view` |  | the camera half of actor_hooks.player_death (CActor::Die on the player |
| `game_camera_current_obj` | `0x67d00` | the camera object now in charge (0x67d00) |
| `game_camera_initialize_from` | `0x69070` initializeFrom | initializeFrom (0x69070) |

### locks.c

| Function | Original | What it does |
|---|---|---|
| `v4cpy` *(file)* |  |  |
| `mat_identity` *(file)* |  |  |
| `mat_mul` *(file)* | `0xff246` | D3DXMatrixMultiply (0xff246) |
| `mat_transform` *(file)* | `0xff200` ClMatrix::transformCoord | D3DXVec4Transform (0xff200) of (x, y, z, 1) (ClMatrix::transformCoord 0x2f710) |
| `mat_rotate_euler` *(file)* | `0x25800` ClMatrix::rotate |  |
| `mat_rotate_axis` *(file)* | `0x4e250` | the rotation by a round the unit axis v (0x4e250) |
| `normalize3` *(file)* | `0xff0c2` | D3DXVec3Normalize (0xff0c2 |
| `dot3` *(file)* |  | the SSE dot product of x, y, z |
| `acos_x87` *(file)* | `0xff834` | acos as the C library computes it on the x87 (0xff834) |
| `turn_target` *(file)* |  | the look-at point turned (about look-dir x ref) by `turn`, at its distance from the camera |
| `cam_solve_prevent_gimbal_lock` | `0x648b0` | PreventGimbalLock (0x648b0) |
| `cam_solve_prison_limits` | `0x641a0` | PrisonCamLimits (0x641a0) |
| `cam_solve_view_direction_hard_lock` | `0x64610` | ViewDirectionHardLock (0x64610) |
| `cam_rand` *(file)* | `0x10011d` | rand 0x10011d |
| `sf_randf_x87` *(file)* |  | SfRandf as the x87 returns it (see shake.c) |
| `cam_solve_first_person_enemy` | `0x670e0` | FirstPersonEnemy (0x670e0 |

### module.c

| Function | Original | What it does |
|---|---|---|
| `cam_len3` |  |  |
| `cam_lerp` | `0x62be0` |  |
| `cam_cosine_interpolate` | `0x62c00` |  |
| `cam_vector_lerp` | `0x62c30` |  |
| `cam_vector_cosine_interpolate` | `0x62cb0` |  |
| `cam_unblocked_both_ways` | `0x62d30` |  |
| `cam_normalize3_d3dx` | `0xff0c2` |  |
| `cam_module_set_current_pos` | `0x60750` |  |
| `cam_module_set_current_target` | `0x67cc0` |  |
| `cam_constraint_initialize` *(file)* | `0x60060` |  |
| `cam_module_initialize` | `0x60a00` |  |
| `cam_module_setup` | `0x60e40` |  |
| `cam_module_setup_params` | `0x600a0` |  |
| `cam_add` *(file)* | `0x60780` |  |
| `cam_module_setup_constraints` | `0x60ad0` |  |
| `cam_module_force_terminate_if_dynamic` | `0x60710` |  |
| `cam_orbit` *(file)* | `0xb6090` | the point at `heading` on the circle of radius r round c (Xbox 0xb6090 |
| `cam_orbit_point` |  |  |
| `cam_track_sector` *(file)* |  | the camera's sector after moving from p to q (ClWorld::isPortalCollision from `sector`) |
| `cam_run` *(file)* |  |  |
| `cam_module_cut_to` | `0x60190` |  |
| `cam_module_solve` | `0x607c0` |  |
| `cam_transition_initialize` | `0x61a40` |  |
| `cam_transition_setup` |  |  |
| `cam_transition_activate` | `0x61f90` |  |
| `cam_transition_solve` *(file)* | `0x61c40` |  |
| `cam_transition_update` | `0x61ef0` |  |

### path.c

| Function | Original | What it does |
|---|---|---|
| `v4cpy` *(file)* |  |  |
| `dist2` *(file)* |  | the SSE squared length of a - b (x, y, z |
| `spline_clear` *(file)* | `0x5ffa0` |  |
| `spline_setup` *(file)* | `0x5f4a0` |  |
| `cam_spline_eval` | `0x5f5a0` |  |
| `cam_spline_nearest` | `0x5fac0` |  |
| `cam_path_initialize` | `0x61280` |  |
| `cam_path_add_point` | `0x61360` |  |
| `cam_plane_initialize` | `0x61460` |  |
| `cam_solve_constrained_to_bspline` | `0x63bc0` | ConstrainedToBSpline (0x63bc0) |
| `cam_solve_clamped_to_bspline` | `0x657e0` | ClampedToBSpline (0x657e0) |
| `sub4` *(file)* |  |  |
| `sdot` *(file)* |  | the SSE dot of x, y, z |
| `quad_edge` *(file)* |  | one edge's case |
| `cam_constrain_to_quad` | `0x62030` constrainPointToQuad | constrainPointToQuad (0x62030) |
| `cam_plane_ratio` | `0x614d0` planeTraversalRatio | planeTraversalRatio (0x614d0) |
| `cam_spline_at` |  | the spline's point at t (0..1 of its length |
| `cam_solve_constrained_to_quad` | `0x63ae0` | ConstrainedToQuad (0x63ae0) |
| `tread_ratio` *(file)* |  |  |
| `cam_solve_tread` | `0x63cf0` | Tread (0x63cf0) |
| `cam_solve_double_tread` | `0x63db0` | DoubleTread (0x63db0) |
| `len3sse` *(file)* |  |  |
| `path_last` *(file)* | `0x612c0` | getPathPoint(count - 1), 0x612c0 |
| `cam_solve_double_tread_timed` | `0x63e90` | DoubleTreadTimed (0x63e90) |

### player.c

| Function | Original | What it does |
|---|---|---|
| `player_cliffed_enemy` *(file)* |  |  |
| `camera_connect_hooks` |  | Connects the camera to the character code's hooks |

### shake.c

| Function | Original | What it does |
|---|---|---|
| `sf_randf_x87` *(file)* | `0xf8980` | SfRandf (Xbox 0xf8980) as the x87 returns it |
| `cam_shake_initialize` | `0x61750` |  |
| `cam_shake_force_trigger` | `0x61980` |  |
| `cam_shake_trigger` | `0x61a30` |  |
| `cam_shake_update` | `0x617f0` |  |

### solvers.c

| Function | Original | What it does |
|---|---|---|
| `death_begin` *(file)* |  | the death views' start |
| `death_end` *(file)* |  | the view's end |
| `solve_player_death` *(file)* | `0x64d40` solvePlayerDeathCam | solvePlayerDeathCam (Xbox 0x64d40, PS2 0x18cf10) |
| `solve_fellowship_death` *(file)* | `0x654a0` solveFellowshipDeath | solveFellowshipDeath (Xbox 0x654a0, PS2 0x18bc30) |

### special.c

| Function | Original | What it does |
|---|---|---|
| `v4cpy` *(file)* |  |  |
| `obj_pos4` *(file)* |  |  |
| `cam_module_enemy` | `0x609c0` | ClCameraModule's enemy (0x609c0) |
| `view_point` *(file)* | `0x19d1f4` | the player's view point (its position + 0x19d1f4 |
| `enemy_boss` *(file)* | `0x66370` | EnemyCam (0x66370) / BossCam (0x66580) |
| `cam_solve_enemy_cam` |  |  |
| `cam_solve_boss_cam` |  |  |
| `cam_solve_arrow_cam` | `0x655f0` | ArrowCam (0x655f0) |
| `mat_transform` *(file)* | `0xff200` ClMatrix::transformCoord | D3DXVec4Transform (0xff200) of (x, y, z, 1) (ClMatrix::transformCoord 0x2f710 |
| `cam_quat_matrix` | `0xf8080` | ClMatrix from a quaternion (0xf8080) |
| `cam_solve_bard_camera` | `0x640d0` | BardCamera (0x640d0) |
| `dist4` *(file)* | `0x61fb0` |  |
| `troll_corner` *(file)* | `0x62ec0` |  |
| `quad_tail` *(file)* |  | the tail TrollCam and SharkuCam share |
| `cam_solve_troll_cam` | `0x65920` | TrollCam (0x65920 |
| `two_pi_f` *(file)* | `0x4206e0` |  |
| `cam_solve_sharku_cam` | `0x67340` | SharkuCam (0x67340 |

### views.c

| Function | Original | What it does |
|---|---|---|
| `v4cpy` *(file)* |  |  |
| `cam_solve_anchor_position` |  | the module's own camera position (+0xa00) / look-at point (+0xa10), as set |
| `cam_solve_anchor_look_at` |  |  |
| `cam_solve_target_frame_height` |  | TargetFrameHeight (the "use the field of view" flag set, a frame height > 0) |
| `cam_solve_target_frame_height_no_fov` |  | TargetFrameHeightNoFOV (the flag clear) |
| `cam_solve_circle_target` | `0x64c10` | CircleTarget (0x64c10 |
| `cam_solve_hero_cam` | `0x65270` | HeroCam (0x65270 |
| `cam_solve_battle_cam` | `0x65170` | BattleCam (0x65170, the battle camera type 0xb) |

## src/game/frontend

### cheats.c

| Function | Original | What it does |
|---|---|---|
| `xbe_offset` *(file)* |  | a virtual address of the .xbe to its file offset (section headers |
| `known_effect` *(file)* |  |  |
| `cheats_load_xbe` |  |  |
| `cheats_load` |  |  |
| `cheats_pad_frame` |  | the pad |
| `pad_held` *(file)* | `0xe88b0` ClPad::get |  |
| `pad_pressed` *(file)* | `0xe8960` getAndDebounce | getAndDebounce 0xe8960 |
| `abilities` *(file)* | `0x98ed0` | the effects |
| `stats` *(file)* | `0x98ee0` |  |
| `give` *(file)* |  |  |
| `first_skills` *(file)* | `0xc5700` |  |
| `level2_skills` *(file)* | `0xc5760` |  |
| `level3_skills` *(file)* | `0xc5840` |  |
| `level4_skills` *(file)* | `0xc5920` |  |
| `level5_skills` *(file)* | `0xc59f0` |  |
| `mini_enemies` *(file)* | `0xf5750` | 0xc5ab0 -> CYoGameData 0xf5750 |
| `restore_health` *(file)* | `0xc5d30` |  |
| `slow_motion` *(file)* | `0xc5de0` |  |
| `cheats_activate` |  |  |
| `cheats_initialize` | `0xc5b30` | ClCheatCodes |
| `cheats_tick` | `0xc5b50` |  |
| `cheats_row_name` |  |  |
| `now_on` *(file)* |  |  |
| `cheats_row_on` |  |  |
| `cheats_row_use` |  |  |
| `cheats_level_start` |  |  |

### fe_buy.c

| Function | Original | What it does |
|---|---|---|
| `sfx` *(file)* |  |  |
| `particle` *(file)* |  |  |
| `particle_on` *(file)* |  |  |
| `music_pause` *(file)* |  |  |
| `shop_hero_index` |  |  |
| `entry_of` *(file)* |  |  |
| `shop_entry` |  |  |
| `shop_affordable` | `0x6e2d0` |  |
| `shop_requirements_met` | `0x6e350` |  |
| `shop_owned` | `0x6e410` |  |
| `shop_buy` |  |  |
| `shop_build_list` | `0x6ef90` |  |
| `tab_marker` *(file)* | `0x6e490` | the tab's marker when the shop is opened from a level (0x6e490 |
| `shop_starting_tab` | `0x6f240` |  |
| `shop_level_up_step` | `0x6f440` |  |
| `open_tab` *(file)* | `0x6f5d0` |  |
| `fe_buy_enter` | `0x6f670` |  |
| `keep_row` *(file)* |  |  |
| `confirm` *(file)* |  |  |
| `dialog_input` *(file)* |  |  |
| `tabs_input` *(file)* |  |  |
| `fe_buy_tick` | `0x6fca0` |  |

### fe_common.c

| Function | Original | What it does |
|---|---|---|
| `fe_fader_tick` | `0x3ec40` | ClFader |
| `fe_fader_in` |  |  |
| `fe_fader_out` |  |  |
| `menu_reset_entries` *(file)* |  | ClTempMenu |
| `fe_menu_init` | `0xd0450` |  |
| `fe_menu_clear` | `0xd04b0` |  |
| `fe_menu_add` | `0xd0510` |  |
| `fe_menu_set` | `0xd0570` |  |
| `fe_menu_set_color` | `0xd05d0` |  |
| `menu_enabled_at` *(file)* |  | The Xbox reads enabled[current] with the index as it is (up to 47 + 1 past the end is still inside the 0xf0-byte block |
| `fe_menu_next` | `0xd05f0` |  |
| `fe_menu_prev` | `0xd0660` |  |
| `fe_dialog_yes_no` | `0xc9200` |  |
| `screen_enter` *(file)* |  | ClGame |
| `fe_start` |  |  |
| `fe_tick` |  |  |

### fe_extras.c

| Function | Original | What it does |
|---|---|---|
| `sfx` *(file)* |  |  |
| `fe_credits_enter` | `0x71010` ClGameModeCredits::enter *(PS2 symbol)* |  |
| `credits_leave` *(file)* | `0x70fe0` |  |
| `fe_credits_tick` | `0x71080` ClGameModeCredits::tick *(PS2 symbol)* |  |
| `fe_stills_enter` | `0x7f450` ClGameModeStills::enter *(PS2 symbol)* |  |
| `fe_stills_tick` | `0x7f5a0` ClGameModeStills::tick *(PS2 symbol)* |  |

### fe_level.c

| Function | Original | What it does |
|---|---|---|
| `fe_level_intro_film` |  |  |
| `fe_level_outro_film` |  |  |
| `fe_level_bundle` | `0xd1a70` |  |
| `fe_level_begin` |  |  |
| `fe_level_restore` |  |  |
| `fe_level_end` |  |  |

### fe_levelselect.c

| Function | Original | What it does |
|---|---|---|
| `fe_film_subtitles` |  |  |
| `sfx` *(file)* |  |  |
| `particle_on` *(file)* |  |  |
| `music_pause` *(file)* |  |  |
| `help` *(file)* |  |  |
| `anim` *(file)* |  |  |
| `sfx_stop` *(file)* |  |  |
| `sfx_playing` *(file)* |  |  |
| `done_by_any` *(file)* |  | by Aragorn, Legolas or Gimli |
| `ls_orthanc_done` | `0x73960` |  |
| `ls_replay` |  |  |
| `ls_item_unlocked` | `0x739a0` |  |
| `ls_highest_unlocked` | `0x73be0` |  |
| `ls_character_count` | `0x74f20` |  |
| `hero_item` *(file)* |  |  |
| `ls_set_mission_file` | `0x73930` |  |
| `start_level` *(file)* |  |  |
| `ls_navigate` | `0x74f70` |  |
| `ls_update_mission` | `0x76440` |  |
| `ls_char_right` | `0x76740` |  |
| `ls_char_left` | `0x76800` |  |
| `ls_greet` | `0x73830` |  |
| `fe_levelselect_enter` | `0x768c0` |  |
| `map_moved` *(file)* |  |  |
| `menu_moves` *(file)* |  |  |
| `block` *(file)* |  |  |
| `input` *(file)* |  |  |
| `fe_levelselect_tick` | `0x77040` |  |

### fe_mainmenu.c

| Function | Original | What it does |
|---|---|---|
| `arena_has` *(file)* |  | Weathertop's files hold Aragorn and Isildur only (01weat1.bfl and .bfg have no hero |
| `sfx` *(file)* |  |  |
| `particle` *(file)* |  |  |
| `particle_on` *(file)* |  |  |
| `music_pause` *(file)* |  |  |
| `music_resume` *(file)* |  |  |
| `help` *(file)* |  |  |
| `swoosh` *(file)* |  |  |
| `move_sound` *(file)* |  |  |
| `fe_mainmenu_up` | `0x790f0` |  |
| `fe_mainmenu_down` | `0x79180` |  |
| `fe_mainmenu_enter` | `0x79260` |  |
| `attract` *(file)* |  |  |
| `idle_count` *(file)* |  |  |
| `menu_input` *(file)* |  |  |
| `language_input` *(file)* |  | the title's languages |
| `difficulty_input` *(file)* |  |  |
| `versus_input` *(file)* |  | the port's Versus set-up |
| `coop_input` *(file)* |  | the port's Co-op screen |
| `fe_mainmenu_tick` | `0x799a0` | 1 = leave for m->next |

### fe_options.c

| Function | Original | What it does |
|---|---|---|
| `fe_options_extras` |  |  |
| `sfx` *(file)* |  |  |
| `fe_options_enter` | `0x7aaf0` ClGameModeOptions::enter *(PS2 symbol)* |  |
| `change` *(file)* |  | left (-1) / right (+1) on a row |
| `cheats_input` *(file)* |  | the cheats' list |
| `controls_input` *(file)* |  | the controls' page |
| `films_input` *(file)* |  | the films' list |
| `row_input` *(file)* |  |  |
| `fe_options_tick` | `0x7ad00` ClGameModeOptions::tick *(PS2 symbol)* |  |

### fe_pause.c

| Function | Original | What it does |
|---|---|---|
| `sfx` *(file)* |  |  |
| `freeze` *(file)* |  |  |
| `sound_hold` *(file)* |  |  |
| `fe_quit_to` |  |  |
| `play_pause_menu` | `0x7b880` |  |
| `play_death_menu` | `0x7b8f0` |  |
| `play_pause_close` | `0x7b850` |  |
| `play_pause_open` |  |  |
| `moves` *(file)* |  |  |
| `fade_out` *(file)* |  |  |
| `play_pause_input` | `0x7b950` |  |
| `play_death_input` | `0x7bfc0` |  |
| `play_level_over` |  |  |
| `fe_play_enter` |  |  |
| `fe_play_frame` | `0x7c340` ClGameModePlay::tick *(PS2 symbol)* | from 0x7c340 |

### fe_results.c

| Function | Original | What it does |
|---|---|---|
| `x87_ftol` *(file)* | `0xff7bc` | __ftol (0xff7bc), as in progression.c |
| `sfx` *(file)* |  |  |
| `sfx_stop` *(file)* |  |  |
| `particle` *(file)* |  |  |
| `particle_on` *(file)* |  |  |
| `results_data` | `0x71970` |  |
| `bar_values` *(file)* | `0x71780` | the hero's place in the level (0x71780 / the first half of 0x71e70) |
| `results_bar` | `0x71780` |  |
| `results_exp` *(file)* | `0x71e70` |  |
| `results_step_timer` | `0x71430` |  |
| `results_skip` | `0x71250` |  |
| `count_grade` *(file)* |  | one frame of counting grade g (0 A ... 3 D) |
| `start_grade` *(file)* |  |  |
| `results_update` | `0x72320` |  |
| `fe_results_enter` | `0x71f60` |  |
| `ask` *(file)* |  |  |
| `go_on` *(file)* |  | Continue (from the list or from "replay?" No... the Xbox's shared path) |
| `input` *(file)* |  |  |
| `fe_results_tick` | `0x72ed0` |  |

### fe_saveload.c

| Function | Original | What it does |
|---|---|---|
| `sfx` *(file)* |  |  |
| `music_pause` *(file)* |  |  |
| `swoosh` *(file)* |  |  |
| `slot_used` *(file)* |  |  |
| `weathertop_next` *(file)* |  |  |
| `fe_after_load` |  |  |
| `fe_after_save` |  |  |
| `list_moves` *(file)* |  |  |
| `leave` *(file)* |  |  |
| `load_list` *(file)* | `0x78370` | Load |
| `fe_load_enter` | `0x78510` |  |
| `fe_load_tick` | `0x78760` |  |
| `save_list` *(file)* | `0x7d7c0` | Save |
| `fe_save_enter` | `0x7d460` |  |
| `write_slot` *(file)* |  |  |
| `fe_save_tick` | `0x7d8d0` |  |

### fe_startup.c

| Function | Original | What it does |
|---|---|---|
| `fe_startup_enter` | `0x7ebe0` ClGameModeStartup::enter *(PS2 symbol)* |  |
| `language_input` *(file)* | `0x7ea50` |  |
| `fe_startup_tick` | `0x7f000` ClGameModeStartup::tick *(PS2 symbol)* |  |

### fe_viewer.c

| Function | Original | What it does |
|---|---|---|
| `sfx` *(file)* |  |  |
| `start` *(file)* |  |  |
| `choose` *(file)* |  |  |
| `fe_viewer_enter` |  |  |
| `fe_viewer_tick` |  |  |

## src/game/fx

### pfx_draw.c

| Function | Original | What it does |
|---|---|---|
| `sin_cos` *(file)* |  | both at once, for angles of some turns, right to 1e-6 or so |
| `sin_cos` *(file)* |  |  |
| `ftol` *(file)* | `0xff7bc` |  |
| `vec3_normalize` *(file)* | `0xff0c2` | D3DXVec3Normalize (0xff0c2) |
| `transform` *(file)* | `0x2f710` |  |
| `local_matrix` *(file)* |  |  |
| `frame_word` *(file)* |  | the frame word a trail head took from its settings (+0x48) |
| `side` *(file)* |  | the strip's half width |
| `pair` *(file)* |  |  |
| `strip_blend` *(file)* |  | the blend of the trail and lightning passes (settings +0x1c bits 4..7 |
| `lerp_a` *(file)* |  | one de Casteljau step b += (n - b) t, as the Xbox's two code shapes round it |
| `lerp_d` *(file)* |  |  |
| `curve_point` *(file)* |  | the curve through the n control points at t (de Casteljau, in place on a copy) |
| `pfx_draw_lightning` | `0x38d00` |  |
| `pfx_draw_trails` | `0x38590` |  |
| `transform_coord` *(file)* | `0xff13d` | D3DXVec3TransformCoord (0xff13d) |
| `bb_pos` *(file)* |  | a particle's position for the billboard passes |
| `pfx_draw_collect` |  |  |
| `pfx_draw_sort` |  | two stable counting passes on the key's low and high bytes (through a second buffer) |
| `bb_emit` *(file)* |  |  |
| `pfx_draw_sorted` |  | back to front (the last record first) |
| `pfx_draw_additive` |  |  |
| `pfx_draw_quads` | `0x37860` |  |
| `pfx_draw_begin` |  |  |
| `m_mul_into` *(file)* | `0x2b770` | M x S / M x R (0x2b770, 0x24030, 0x2b590, 0x2b680 |
| `m_scale` *(file)* |  |  |
| `m_rot` *(file)* |  |  |
| `pfx_draw_mesh_matrix` |  |  |
| `pfx_draw_pattern` | `0x36e00` drawPattern | drawPattern (0x36e00) |
| `pfx_draw_system` |  |  |
| `rs` *(file)* |  |  |
| `pfx_draw_end` |  |  |

### pfx_funcs.c

| Function | Original | What it does |
|---|---|---|
| `pfx_rand` |  |  |
| `pfx_rand_single` |  |  |
| `bp` *(file)* |  | a block parameter |
| `mat_point` *(file)* | `0xff200` | vector x matrix with w = 1 (0x2f710 -> 0xff200 |
| `emit_begin` *(file)* |  | the common head |
| `place` *(file)* |  | pos = cur + M x pos |
| `emit_fountain` *(file)* |  | 1000 |
| `emit_fountain_noposvel` *(file)* |  | 1008 |
| `emit_fountain_nopos` *(file)* |  | 1009 |
| `euler_matrix` *(file)* | `0x30540` | Euler angles (radians) -> rotation matrix (0x30540 |
| `mat_mul` *(file)* | `0xff246` | a x b (0xff246, SSE: each row ((a0 b0 + a1 b1) + a2 b2) + a3 b3) |
| `octant` *(file)* | `0x189f0` | the game's cheap "atan2" (0x189f0 |
| `crt_asin` *(file)* | `0xff698` | the CRT's asin (0xff698) |
| `matrix_euler` *(file)* | `0x34ce0` | rotation matrix -> Euler angles (0x34ce0) |
| `quad_angles` *(file)* |  | the quad's starting angles |
| `emit_fountain_quad` *(file)* |  | 1007 |
| `emit_circle_quad` *(file)* |  | 1010 |
| `ramp` *(file)* |  | fade / grow in until `in_end`, out after `out_start` (fractions of the life) |
| `tick_scale` *(file)* |  | 2001 |
| `tick_alpha` *(file)* |  | 2002 |
| `ramps_load` *(file)* |  |  |
| `ramps_apply` *(file)* |  |  |
| `tick_general` *(file)* |  | 2003 |
| `local_matrix` *(file)* |  | "emitter space" particles |
| `tick_general_gravity` *(file)* |  | 2010 |
| `grow_bounds` *(file)* |  | the bounds update of tickGeneralGravityNoChange / ZGrav (straight into the pattern) |
| `tick_general_gravity_nochange` *(file)* |  | 2011 |
| `tick_general_gravity_zgrav` *(file)* |  | 2012 |
| `grow_particle` *(file)* |  | the bounds grow by each particle's (local -> world) centre +- its size |
| `tick_gravity` *(file)* |  | 2000 |
| `tick_gravity_nochange` *(file)* |  | 2008 |
| `tick_gravity_zgrav` *(file)* |  | 2009 |
| `tick_gravity_quad` *(file)* |  | 2007 |
| `emit_fountain_trail` *(file)* |  | 1003 |
| `grow_point` *(file)* |  | bounds of a trail / mesh |
| `tick_gravity_trail` *(file)* |  | 2004 |
| `emit_fountain_geometry` *(file)* |  | 1004 |
| `tick_gravity_geometry` *(file)* |  | 2005 |
| `emit_ellipsoid` *(file)* |  | 1002 |
| `emit_lightning` *(file)* |  | 1005 |
| `bolt_bounds` *(file)* |  | tickLightning's bounds |
| `bolt_point_bounds` *(file)* |  |  |
| `tick_lightning` *(file)* |  | 2006 |
| `circle_turn` *(file)* |  | the circle's angle advances by speed x dt over the frame, kept in 0..360 |
| `emit_circle` *(file)* |  | 1001 |
| `emit_line_sequence` *(file)* |  | 1006 |
| `pfx_euler_matrix` |  |  |
| `pfx_mat_mul` |  |  |
| `pfx_matrix_euler` |  |  |
| `pfx_func_ported` |  |  |
| `pfx_func_emit` |  |  |
| `pfx_func_tick` |  |  |
| `pfx_func_kill` |  |  |

### pfx_level.c

| Function | Original | What it does |
|---|---|---|
| `reg` *(file)* |  |  |
| `unreg` *(file)* |  |  |
| `tick` *(file)* |  |  |
| `pfx_level_reset` |  |  |
| `pfx_level_asset` |  |  |
| `pfx_level_world` |  |  |

### pfx_machine.c

| Function | Original | What it does |
|---|---|---|
| `no_light_get` *(file)* |  | default hooks |
| `no_light_free` *(file)* |  |  |
| `no_light_pos` *(file)* |  |  |
| `no_light_radius` *(file)* |  |  |
| `no_light_colour` *(file)* |  |  |
| `no_wind` *(file)* |  |  |
| `no_func` *(file)* |  |  |
| `put_w32` *(file)* |  |  |
| `copy4` *(file)* |  |  |
| `known_func` *(file)* | `0x36130` ClPfxMachineFuncs::getFunction | ClPfxMachineFuncs::getFunction (0x36130) != 0 |
| `pfx_machine_init` |  |  |
| `pfx_machine_put_by` |  |  |
| `pfx_machine_take_back` |  |  |
| `pfx_machine_drop` |  |  |
| `pfx_machine_valid` |  |  |
| `pfx_effect_count` |  |  |
| `pfx_effect_id` |  |  |
| `pfx_texture_count` |  |  |
| `pfx_texture_frame` |  |  |
| `pfx_emit_element` |  |  |
| `pfx_kill_element` |  |  |
| `pfx_init_system` |  |  |
| `identity` *(file)* |  |  |
| `bbox_to_pos` *(file)* |  |  |
| `pfx_system_construct` |  |  |
| `pfx_system_initialize` |  |  |
| `pattern_live` *(file)* |  |  |
| `pfx_system_start` |  |  |
| `pfx_system_start_at` |  |  |
| `pfx_system_set_position` |  |  |
| `pfx_system_set_rotation` |  |  |
| `pfx_system_is_dead` |  |  |
| `free_light` *(file)* |  |  |
| `pfx_system_release` |  |  |
| `pfx_system_hard_kill` |  |  |
| `pfx_system_soft_kill` |  |  |
| `rule_pattern` *(file)* |  | pattern [index - 1] of the system (start / stop rules 4-6) |
| `rule_fires` *(file)* |  | does start / stop rule `rule` (with its parameter) fire? Rule 3 compares the time |
| `light_update` *(file)* |  |  |
| `pfx_system_tick` |  |  |
| `pattern_bbox_reset` *(file)* |  |  |
| `pfx_pattern_construct` | `0x3aa20` | ClPfxPattern's constructor (0x3aa20) |
| `pfx_pattern_initialize` |  |  |
| `pfx_pattern_set` |  |  |
| `pfx_pattern_set_position` |  |  |
| `pfx_pattern_start` |  |  |
| `pfx_pattern_soft_kill` |  |  |
| `free_all` *(file)* |  |  |
| `pfx_pattern_hard_kill` |  |  |
| `pfx_pattern_release` |  |  |
| `pfx_pattern_tick` |  |  |
| `pfx_pattern_new_particle` |  |  |
| `pfx_pattern_new_billboard` |  |  |
| `pfx_pattern_new_trail_head` |  |  |

### pfx_manager.c

| Function | Original | What it does |
|---|---|---|
| `no_obj` *(file)* |  |  |
| `all_sectors_active` *(file)* |  |  |
| `no_sector` *(file)* |  |  |
| `pfx_obj_flags` |  | the Xbox's +0x110 flags word (PS2 bytes +0x100..0x102) |
| `set_flags` *(file)* |  |  |
| `list_add_tail` *(file)* |  | ClLinkedList |
| `list_remove_first` *(file)* |  |  |
| `list_remove` *(file)* |  |  |
| `list_find` *(file)* |  |  |
| `obj_class_update` *(file)* |  | ClParticleObj |
| `obj_class_message` *(file)* | `0x8eaa0` |  |
| `identity` *(file)* |  |  |
| `construct_base` *(file)* |  |  |
| `construct` *(file)* |  |  |
| `pfx_obj_update_bounds` |  | UpdateBoundingInfo |
| `detach` *(file)* | `0x97950` CEngineObj::DetachFromEngineObj |  |
| `pfx_obj_create_system` |  |  |
| `pfx_obj_destroy_system` |  |  |
| `pfx_obj_hard_kill` |  |  |
| `pfx_obj_soft_kill` |  |  |
| `pfx_obj_dead` |  |  |
| `pfx_obj_set_sector_active` |  |  |
| `pfx_obj_set_active` |  |  |
| `pfx_obj_update` |  |  |
| `pfx_obj_set_matrix` | `0x97980` CEngineObj::SetMatrix |  |
| `pfx_obj_follow` |  | message 0x2e |
| `level_obj_init` *(file)* | `0xf1880` CYoGameData::createParticle | the level's own particle objects (record type 9) CYoGameData::createParticle (Xbox 0xf1880) |
| `level_obj_set_active` *(file)* |  |  |
| `level_obj_message` *(file)* |  |  |
| `pfx_level_of` |  |  |
| `pfx_level_create` |  |  |
| `pfx_manager_init` |  |  |
| `pfx_get_element` |  |  |
| `give_back` *(file)* | `0x8e150` |  |
| `end_now` *(file)* |  | the hard path of destroyParticle / update |
| `destroy_elem` *(file)* |  |  |
| `pfx_destroy` |  |  |
| `pfx_destroy_obj` |  |  |
| `pfx_generate` |  |  |
| `pfx_manager_update` |  |  |

### trails.c

| Function | Original | What it does |
|---|---|---|
| `weapon_trails_reset` |  |  |
| `weapon_trail_get` |  |  |
| `weapon_trail_add` |  |  |
| `along_y` *(file)* | `0xff200` | D3DXVec4Transform (0xff200) of (0, y, 0, 1) |
| `hero_holds` *(file)* |  |  |
| `one_colour` *(file)* |  |  |
| `weapon_trail_update` |  |  |
| `weapon_trail_shot` |  |  |
| `weapon_trails_tick` |  |  |
| `weights` *(file)* |  | the weights of the n samples back from the newest one at u (Lagrange) |
| `weapon_trail_curve` |  |  |
| `point` *(file)* |  |  |
| `weapon_trails_build` |  |  |

## src/game/hud

### hud.c

| Function | Original | What it does |
|---|---|---|
| `xbe_offset` *(file)* |  | a virtual address of the .xbe to its file offset (section headers |
| `hud_load_layout_xbe` |  |  |
| `hud_load_layout` |  |  |
| `R` |  |  |
| `hud_element` |  |  |
| `hud_enabled` |  |  |
| `hud_ftol` |  | __ftol |
| `sfx` *(file)* |  |  |
| `hud_update_meter` | `0xcba90` updateMeter | updateMeter 0xCBA90 |
| `hud_update_reverse_meter` | `0xcbcd0` updateReverseMeter | updateReverseMeter 0xCBCD0 |
| `xp_gain` *(file)* | `0xcbd60` |  |
| `hud_textures_from` |  |  |
| `hud_num_hp_upgrades` | `0xcca50` getNumHPUpgrades | getNumHPUpgrades 0xCCA50 |
| `hud_init_textures` | `0xccc10` initTextures | initTextures 0xCCC10 (without the loading |
| `hud_initialize` | `0xcf4b0` | initialize 0xCF4B0 |
| `health_bar` *(file)* |  | a pair of records crossfading with a timer |
| `update_player_element` *(file)* |  |  |
| `hud_itoa` |  |  |
| `grade_popup` *(file)* | `0xcd2a0` |  |
| `hud_kill_grade` | `0xcb9d0` | the kill grade pop-up (0xCB9D0) |
| `meter_marker` *(file)* | `0xce250` |  |
| `kill_meter` *(file)* | `0xcf910` |  |
| `combo_popup` *(file)* | `0xcd570` |  |
| `update_experience_element` *(file)* |  |  |
| `hud_used_ability` | `0xccb30` usedAbility | usedAbility 0xCCB30 |
| `hud_disable_element` |  |  |
| `hud_toggle_element` |  |  |
| `hud_player_death` |  |  |
| `hud_tick` | `0xcfc50` | tick 0xCFC50 |
| `hud_letterbox_tick` | `0xcfc50` | the end of tick 0xCFC50 |
| `hud_fader_tick` | `0x3ec40` ClFader::tick | ClFader::tick 0x3ec40 on the in-game fader (x87 |
| `player_death` *(file)* | `0x838e0` CActor::Die | CActor::Die on the player (0x838e0) |
| `kill_grade` *(file)* |  |  |
| `hud_connect_hooks` |  |  |

### hud_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `arg_obj` *(file)* |  |  |
| `arg_int` *(file)* |  |  |
| `args` *(file)* |  | the argument count, then each argument's type ('s' string, 'n' number) |
| `hud_set_in_game_fader` | `0xcf3b0` setInGameFader | setInGameFader 0xcf3b0 |
| `b_set_aux_hud` *(file)* |  | SetAuxHUD(type, obj1, obj2, obj3, on) |
| `b_init_helms_deep_huds` *(file)* |  | InitHelmsDeepHUDs(master, -, meter max, damage fraction, number, full-meter object, its target, delay, flash time, high-meter object) |
| `b_show_helms_deep_huds` *(file)* |  |  |
| `b_hide_helms_deep_huds` *(file)* |  |  |
| `b_inc_helms_deep_hud` *(file)* |  | Inc / DecHelmsDeepHUD(name) |
| `b_dec_helms_deep_hud` *(file)* |  |  |
| `b_show_villager_rescue` *(file)* |  |  |
| `b_inc_villager_rescue` *(file)* |  |  |
| `b_dec_orc_health` *(file)* |  |  |
| `b_init_orc_health` *(file)* |  | InitOrcHealth(count, kill time) |
| `b_toggle_ladder_indicator` *(file)* |  | ToggleLadderIndicator(indicator, on) |
| `b_set_hud_meter_flash_rate` *(file)* |  |  |
| `b_set_orthanc_floor` *(file)* |  |  |
| `b_toggle_controller_button_flash` *(file)* |  |  |
| `b_letter_box` *(file)* |  | LetterBox("slide on" / "slide off" / "pop on" / "pop off") |
| `b_set_in_game_fader` *(file)* |  | SetInGameFader(seconds, "fade in" / "no black" / "fade out" / "all black") |
| `hud_bindings_install` |  |  |

### hud_elements.c

| Function | Original | What it does |
|---|---|---|
| `hud_bard_draws_player_hud` |  |  |
| `hud_ability_string` | `0x1babe0` saAbilityStringMap | saAbilityStringMap (0x1babe0, 0x10 bytes an ability) |
| `hud_enable_element` | `0xcc450` enableElement | enableElement 0xCC450 |
| `ci_eq` *(file)* |  |  |
| `aux_portrait` *(file)* | `0xcbde0` ClHud::updateAuxHUDTexture *(PS2 symbol)* |  |
| `hud_update_aux` |  |  |
| `hud_set_17top_max` |  |  |
| `hud_set_17top_curr` | `0xcc890` | set17TopMeterCurr 0xCC890 |
| `hud_set_17top_max_flash_time` |  |  |
| `hud_17top_max` |  |  |
| `hud_17top_curr` |  |  |
| `hud_toggle_ladder_indicator` |  |  |
| `hud_update_17top` |  |  |
| `hud_inc_villager_rescue` |  |  |
| `hud_update_villagers` |  |  |
| `hud_toggle_controller_flash` |  |  |
| `ctrl_show` *(file)* |  | one picture (record 0, 1 or 2) and its two lines of text (records 3 and 4) |
| `hud_update_controller` |  |  |
| `hud_set_orc_health_max` |  |  |
| `hud_set_orc_health_curr` |  |  |
| `hud_set_orc_flash_rate` |  |  |
| `hud_dec_orc_health` |  |  |
| `hud_set_orc_kill_timer_max` |  |  |
| `hud_set_orc_kill_timer_curr` |  |  |
| `hud_set_meter_flash_rate` | `0xcc950` setHudMeterFlashRate | setHudMeterFlashRate 0xCC950 |
| `hud_update_orc_health` |  |  |
| `hud_update_boss` |  |  |
| `hud_set_orthanc_floor` |  |  |
| `wcat` *(file)* |  |  |
| `hud_update_orthanc` |  |  |
| `hud_letterbox_on` |  |  |
| `hud_letterbox_off` |  |  |
| `hud_data_initialize` | `0xd2d60` |  |
| `hud_data_aux_on` |  |  |
| `hud_data_aux_hp` |  |  |
| `hud_data_aux_max` |  |  |
| `hud_data_aux_name` |  |  |
| `hud_data_take_shifted` |  |  |
| `hud_data_set_aux_obj` | `0xd2e80` setAuxObj | setAuxObj 0xD2E80 |
| `hud_data_set_is_aux_on` | `0xd30f0` setIsAuxOn | setIsAuxOn 0xD30F0 |
| `hud_data_reset_aux` |  |  |
| `health_of` *(file)* |  | the health getters |
| `max_health_of` *(file)* |  |  |
| `hud_data_update` |  |  |

## src/game/player

### combat.c

| Function | Original | What it does |
|---|---|---|
| `anim` *(file)* |  |  |
| `hud_used` *(file)* |  |  |
| `player_have_ability` | `0x99a90` |  |
| `player_is_in_kd_attack` | `0x98970` |  |
| `player_on_enter_dev_attack` | `0x98980` |  |
| `player_easy_shift` | `0x98990` |  |
| `easy_clear` *(file)* |  |  |
| `hits_clear` *(file)* |  |  |
| `combos_break` *(file)* |  |  |
| `combo_reset` *(file)* | `0x98b70` |  |
| `player_used_ability` | `0x99ab0` usedAbility | usedAbility (0x99ab0) |
| `player_used_ability_on_hits` | `0x99c60` |  |
| `player_enemy_hit` | `0x99e00` | EnemyHit (0x99e00) |
| `player_kill_experience` | `0x99ca0` | the experience for killing `e` (0x99ca0) |
| `player_killed_by_player` | `0x99d40` |  |
| `player_on_enter_frc_attack` | `0x989c0` |  |
| `player_on_enter_spd_attack` | `0x9a140` |  |
| `player_on_enter_kd_attack` | `0x9c2f0` |  |
| `player_on_exit_kb_attack` | `0x98a20` |  |
| `player_on_exit_kd_attack` | `0x98a90` |  |
| `player_on_combo_break` | `0x98af0` |  |
| `player_on_exit_bow_attack` | `0x9a130` |  |
| `player_on_exit_dev_attack` | `0x9a120` |  |
| `player_on_exit_speed_attack` | `0x99ef0` |  |
| `player_on_exit_fierce_attack` | `0x99fe0` |  |
| `player_on_landed_kill_attack` | `0x9a5a0` |  |
| `player_on_exit_kill_attack` | `0x9a5f0` |  |
| `player_send_combo_inputs` | `0x9a1f0` |  |
| `player_update_easy_combo_inputs` | `0x98be0` |  |

### coop.c

| Function | Original | What it does |
|---|---|---|
| `coop_reset_for_level` |  |  |
| `coop_down_of` |  |  |
| `coop_down` |  |  |
| `nearer` *(file)* |  |  |
| `coop_bot` |  | the bot of the hero whose pad is asked (second_asking) |
| `coop_frame` |  |  |

### input.c

| Function | Original | What it does |
|---|---|---|
| `anim` *(file)* |  |  |
| `cam_mode` *(file)* |  |  |
| `cam_2c` *(file)* |  |  |
| `cam_flag` *(file)* |  |  |
| `held` *(file)* |  |  |
| `pressed` *(file)* |  |  |
| `released` *(file)* |  |  |
| `raw_pressed` *(file)* |  |  |
| `raw_released` *(file)* |  |  |
| `attack` *(file)* |  |  |
| `absf` *(file)* |  |  |
| `player_update_do_nothing` | `0x98460` |  |
| `player_start_link_combo_countdown` | `0x98670` |  |
| `player_facing_within` | `0x98f70` | does the player at `heading` face the closest attacker to within `tol` (0x98f70) |
| `player_update_left_stick` | `0x9a850` |  |
| `run_or_walk` *(file)* |  |  |
| `player_update_left_stick_no_radial_lock` | `0x99140` |  |
| `player_update_left_stick_debug_cam` | `0x98130` | the debug camera (ClGameCameraObj +0x8e) |
| `normalize3_d3dx` *(file)* | `0xff0c2` | D3DX 0xff0c2 |
| `player_update_right_stick` | `0x997e0` |  |
| `player_update_block` | `0x9a8e0` |  |
| `player_update_radial_lock` | `0x9a890` |  |
| `player_update_speed_attack` | `0x9aa90` |  |
| `player_update_knockback` | `0x9ac80` |  |
| `player_update_damage_attack` | `0x9ad50` |  |
| `player_update_killing_move` | `0x9af00` |  |

### player.c

| Function | Original | What it does |
|---|---|---|
| `player_reset_statics` |  |  |
| `player_set_paused` |  |  |
| `player_heading_x87` | `0x189f0` |  |
| `player_orbit` | `0xb6090` |  |
| `player_steer_ahead` |  | the brain's goto point on the camera module's circle at the player's own heading |
| `player_anim_test` | `0x53130` CAnimStateController::testInput |  |
| `player_brain_target_both` | `0x53ae0` |  |
| `player_anim` *(file)* |  |  |
| `cam_mode` *(file)* |  |  |
| `player_initialize` | `0x97b10` ClPlayer::initialize *(PS2 symbol)* |  |
| `player_init_after_load` | `0x99000` |  |
| `player_camera_has_cut` | `0x97e10` |  |
| `player_on_deactivate_bard_camera` | `0x98470` |  |
| `player_set_perfect` | `0x982e0` |  |
| `player_toggle_infinite_missiles` |  |  |
| `player_toggle_always_devastating` |  |  |
| `player_damage_kill_meter` | `0x98ef0` |  |
| `dist2` *(file)* | `0x1bc50` |  |
| `player_impending_attack_notify` | `0x986b0` |  |
| `player_clear_attack_notify` | `0x98710` |  |
| `player_hero_cam_heading` | `0x98780` |  |
| `player_hero_cam_height` | `0x987c0` |  |
| `player_curr_enemy_db_id` | `0x98860` |  |
| `player_curr_enemy_anim_id` | `0x98890` |  |
| `player_head_target_pos` | `0x9b170` | where the hero's head looks (0x9b170) |
| `player_start_special_rumble` | `0x98480` |  |
| `player_stop_special_rumble` | `0x98490` |  |
| `player_update_special_rumble` | `0x984a0` |  |
| `player_start_delayed_pfx` | `0x98d10` |  |
| `player_update_delayed_pfx` | `0x98d50` |  |
| `start_target_pfx` *(file)* |  |  |
| `player_draw_target_symbol` | `0x97e60` |  |
| `player_display_inputs` | `0x9a640` |  |
| `player_update` | `0x9c380` |  |
| `player_leveled_up_hook` *(file)* |  |  |
| `player_connect_hooks` |  |  |

### player_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `player_stats` *(file)* | `0x98ee0` |  |
| `b_report_current_stance` *(file)* |  |  |
| `b_set_stance_damage_multipliers` *(file)* |  |  |
| `b_get_cur_stance_damage_multiplier` *(file)* |  |  |
| `player_save_checkpoint` |  |  |
| `b_set_respawn_id` *(file)* |  |  |
| `b_hero_specific_trigger` *(file)* |  |  |
| `b_end_mission` *(file)* |  |  |
| `player_bindings_install` |  |  |

### second.c

| Function | Original | What it does |
|---|---|---|
| `s_held` *(file)* |  |  |
| `s_pressed` *(file)* |  |  |
| `s_released` *(file)* |  |  |
| `s_raw` *(file)* |  |  |
| `s_cam_set_mode` *(file)* |  |  |
| `s_cam_mode` *(file)* |  |  |
| `s_axis` *(file)* |  |  |
| `second_slot` |  |  |
| `turn_to` *(file)* |  | the player's statics, the world's player and the pad become hero k's (0 |
| `second_enter_as` |  |  |
| `second_enter` |  |  |
| `second_enter_for` |  |  |
| `second_leave` |  |  |
| `second_inside` |  |  |
| `second_first` |  |  |
| `second_level_reset` |  |  |
| `second_build` |  |  |
| `second_after_init` |  |  |
| `second_update_player` |  |  |
| `second_repeat` |  | script/ldo.c, after a library call that asked for the first hero |
| `copy_of` *(file)* |  |  |
| `second_lookup` |  |  |
| `second_script_begin` |  | a script handler is about to run for object o (sent by `sender`) |
| `second_script_end` |  |  |
| `second_debug` |  | (tests) the second hero's side of the player's statics |

### versus.c

| Function | Original | What it does |
|---|---|---|
| `versus_foes_on` |  |  |
| `foe_kept` *(file)* |  |  |
| `versus_arena_leaves_out` |  | The arena |
| `bot` *(file)* |  |  |
| `versus_health_most` |  |  |
| `hero` *(file)* |  |  |
| `versus_players` |  |  |
| `versus_team` |  | players 1 and 3 against 2 and 4, or each for himself |
| `versus_teams` |  |  |
| `index_of` *(file)* |  |  |
| `foe_of` *(file)* |  | the nearest foe of player i who stands (-1 |
| `versus_mates` |  | a blow sent by `from` (a hero, or something of his) at hero `to`: 1 = they are on one team, it does not land |
| `versus_bot` |  |  |
| `p1_bow` *(file)* |  |  |
| `p1_waits` *(file)* |  |  |
| `tell` *(file)* |  |  |
| `versus_pad_rules` |  |  |
| `f_held` *(file)* |  |  |
| `f_pressed` *(file)* |  |  |
| `f_released` *(file)* |  |  |
| `f_axis` *(file)* |  |  |
| `versus_level_reset` |  |  |
| `versus_hero` |  |  |
| `versus_spared` |  |  |
| `versus_wins` |  |  |
| `versus_health` |  |  |
| `versus_results` |  |  |
| `versus_results_done` |  |  |
| `versus_side_name` |  | a winner's name |
| `versus_won_line` |  | who won the match, as a pack's line |
| `versus_banner` |  | the banner |
| `put` *(file)* |  |  |
| `stand` *(file)* |  | a fallen hero is on his feet again (asked again through the countdown's first second |
| `vs_sfx` *(file)* |  |  |
| `vs_sfx_run` *(file)* |  | each frame |
| `pk_clear` *(file)* |  |  |
| `pk_out` *(file)* |  |  |
| `pk_round` *(file)* |  |  |
| `pk_touch` *(file)* |  |  |
| `say` *(file)* |  | a line under the banner |
| `rnd` *(file)* |  |  |
| `spot` *(file)* |  |  |
| `heroes_from` *(file)* |  | how far a place is from the nearest hero who stands (level) |
| `foe_note` *(file)* |  |  |
| `foes_spread` *(file)* |  |  |
| `foes_frame` *(file)* |  |  |
| `shield_place` *(file)* |  |  |
| `shield_frame` *(file)* |  |  |
| `shield_goal` *(file)* |  |  |
| `versus_shield_lies` |  |  |
| `versus_carrier` |  |  |
| `versus_note` |  |  |
| `versus_shield_gone` |  |  |
| `versus_blow` |  |  |
| `round_begin` *(file)* |  | a round begins |
| `versus_shot_landed` |  | After the game's targeting pass (encounter.c), which gives the first hero a target among the enemies and the props and no hero another hero |
| `versus_targets` |  |  |
| `keep_in` *(file)* |  | a hero who left the level's ground (its edges are open where the story never comes) is put back where he stood a while ago |
| `versus_frame` |  |  |

### weapon.c

| Function | Original | What it does |
|---|---|---|
| `has` *(file)* |  |  |
| `player_enemy_class` | `0x985c0` |  |
| `perfect_and_cheat` *(file)* |  | while perfect (and not aiming the bow) the multiplier is scaled by the player's own enemy record (+0x140) |
| `player_attack_damage_mult_x87` |  |  |
| `player_dev_damage_mult` | `0x9b790` |  |
| `player_speed_damage_mult` | `0x9b830` |  |
| `player_fierce_damage_mult` | `0x9b8c0` |  |
| `player_dev_damage_type` | `0x9ba50` |  |
| `player_kd_translation_mult` | `0x9ba80` |  |
| `player_arrow_damage_type` | `0x9bad0` |  |
| `player_dev_particle_type` | `0x9b950` |  |
| `player_dev_particle_trail_type` | `0x9bb30` |  |
| `player_arrow_particle_type` | `0x9bc30` |  |
| `player_projectile_type` | `0x9bd60` |  |
| `rgb` *(file)* |  |  |
| `player_dev_trail_color` | `0x9b4d0` |  |
| `player_spd_trail_color` | `0x9b6a0` |  |
| `player_frc_trail_color` | `0x9b720` |  |
| `player_stop_weapon_pfx` | `0x987f0` |  |
| `player_weapon_pfx` | `0x98840` |  |
| `player_start_weapon_pfx` | `0x9bea0` | -1 / -2 / -3 = the hero's devastating particle / its trail / the arrows' |
| `player_update_perfect_pfx` | `0x9bfd0` | the glow while perfect (or with the infinite-missiles cheat), on the weapon (Legolas |
| `player_on_leveled_up` | `0x988d0` |  |
| `player_update_shoot` | `0x982f0` |  |

## src/game/script

### lapi.c

| Function | Original | What it does |
|---|---|---|
| `index2adr` *(file)* |  | index -> TObject address |
| `push` *(file)* |  | push helper |
| `lua_gettop` |  |  |
| `lua_settop` |  |  |
| `lua_type` |  |  |
| `lua_tonumber` |  |  |
| `lua_v_tostring` |  | luaV_tostring |
| `lua_tostring` |  |  |
| `lua_pushnil` |  |  |
| `lua_pushnumber` |  |  |
| `lua_pushstring` |  |  |
| `lua_pushobject` |  |  |
| `lua_getglobal` |  |  |
| `lua_getglobalfast` |  |  |
| `lua_gettable` |  |  |
| `lua_next` |  |  |
| `lua_call` |  |  |

### ldo.c

| Function | Original | What it does |
|---|---|---|
| `lua_error` |  |  |
| `stack_slots` *(file)* |  |  |
| `lua_checkstack` |  |  |
| `lua_adjusttop` |  |  |
| `move_results` *(file)* |  | Move the results (from `res` to L->top) down to `func` and fix their count |
| `lua_call_func` |  |  |
| `libcall_default` *(file)* |  |  |
| `lua_libcall` |  |  |

### lobject.c

| Function | Original | What it does |
|---|---|---|
| `as_float` *(file)* |  |  |
| `lua_obj_equal` |  |  |
| `lua_str2d` |  |  |
| `lua_strcomp` |  |  |
| `lua_hash_string` |  |  |
| `lua_string_find` |  |  |
| `lua_v_tonumber` |  |  |

### ltable.c

| Function | Original | What it does |
|---|---|---|
| `node_num` *(file)* |  |  |
| `lua_f2i` |  | float -> int as the x86 original does (cvttss2si) |
| `mainposition` *(file)* |  | luaH_mainposition |
| `find` *(file)* |  | Walk the chain of the main position of hash `h`; `match` decides on each string key |
| `lua_hash_getstrfast` |  |  |
| `lua_hash_getstr` |  |  |
| `lua_hash_get` |  |  |
| `copy_words` *(file)* |  |  |
| `lua_hash_set` |  |  |
| `lua_hash_setint` |  |  |
| `lua_get_global` |  |  |
| `lua_hash_next` |  |  |

### lvm.c

| Function | Original | What it does |
|---|---|---|
| `fbits` *(file)* |  |  |
| `set_obj` *(file)* |  |  |
| `set_num` *(file)* |  |  |
| `set_str` *(file)* |  |  |
| `get_table` *(file)* |  | `t[key]` where t is the TObject at `tobj` (luaV_gettable's check |
| `need_number` *(file)* |  | operand must be a number (strings are converted in place, like luaV_tonumber) |
| `less_than` *(file)* |  | a < b for the comparison jumps |
| `lua_execute` |  |  |

## src/game/world

### actor.c

| Function | Original | What it does |
|---|---|---|
| `bones_of` *(file)* | `0x86bc0` CAnimObj::getBoneIndices | the character's bones of a kind (CAnimObj::getBoneIndices 0x86bc0) |
| `actor_end_flames` |  |  |
| `actor_burst_into_flames` |  |  |
| `actor_apply_damage` |  |  |
| `actor_ressurect` | `0x80e50` | Ressurect (Xbox 0x80e50, PS2 0x120640) |
| `actor_end_shield_flame` |  |  |
| `actor_die` | `0x838e0` |  |
| `rd32u` *(file)* |  |  |
| `recoil_axes` *(file)* | `0x256b0` | the animation set's recoil axes (0x256b0) |
| `quat_axis_angle` *(file)* | `0xf8340` |  |
| `quat_product` *(file)* | `0xf87b0` |  |
| `quat_slerp` *(file)* | `0xf8680` |  |
| `heading_x87` *(file)* | `0x189f0` | 0x189f0 (its arguments as it takes them) |
| `actor_struck_back_update` |  |  |
| `track_room` *(file)* |  |  |
| `actor_update` |  |  |
| `combo_one` *(file)* |  |  |
| `actor_combo_end_damage` |  |  |
| `bump_dir` *(file)* |  | the push away from `from` (or the brain's goto point) |
| `bump` *(file)* |  |  |
| `bump_back` *(file)* |  |  |
| `footstep` *(file)* |  |  |
| `data_trigger` *(file)* |  |  |
| `actor_handle_message` |  |  |
| `facing_within` *(file)* | `0x82700` | is `to` within `half` of `heading` as seen from `from` (0x82700 |
| `is_warg` *(file)* | `0x86be0` |  |
| `warg_stunned` *(file)* | `0x86ca0` |  |
| `anim_recoils` *(file)* | `0x29b80` | may the animation recoil its back (0x29b80) |
| `figure_recoils` *(file)* | `0x29be0` |  |
| `fp_transform_coord` *(file)* | `0xff13d` | D3DXVec3TransformCoord (0x257b0 -> 0xff13d) |
| `point_facing_within` *(file)* | `0x82700` | is `to` within `half` of `heading` as seen from the point `from` (0x82700, as facing_within) |
| `actor_fire_projectile` |  |  |
| `actor_set_struck_back_rot` | `0x809f0` | SetStruckBackBoneRot (0x809f0) |
| `struck_rumble` *(file)* |  |  |
| `from_projectile` *(file)* |  |  |
| `actor_struck` |  |  |
| `actor_struck_by_explosion` | `0x832f0` | StruckByExplosion, the plain one (Xbox 0x832f0) |
| `sf_randf_x87` *(file)* | `0xf8980` | SfRandf (0xf8980) as the x87 returns it, unrounded |
| `dist2_xy` *(file)* | `0x7f9e0` |  |
| `launch_velocity` *(file)* | `0x808d0` | 0x808d0 (registers |
| `actor_struck_by_explosion_launch` | `0x834b0` | StruckByExplosion toward the camera (Xbox 0x834b0 |
| `actor_init` | `0x82d70` | Init (Xbox 0x82d70, PS2 0x126370) |
| `actor_set_active` | `0x815f0` | SetActive (CActor 0x815f0, the warg's 0x87700) and the warg's Update (0x87760) |
| `warg_sync_attached` *(file)* |  |  |
| `warg_set_active` |  |  |
| `warg_update` |  |  |
| `actor_water_check` | `0x81b60` | the water under a character (Xbox 0x81b60), from its foot triggers |
| `dist2` *(file)* | `0x80690` | Sparks (Xbox 0x80690) |
| `actor_sparks` |  |  |
| `actor_footstep_particles` | `0x81120` | the footstep's dust / splash (Xbox 0x81120) |

### actor_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` |  |  |
| `named` |  | the named object |
| `brain_of` |  |  |
| `args_sn` |  | (name, number) |
| `args_s` |  | (name) |
| `push_bool` |  |  |
| `b_is_player` *(file)* | `0xa6850` wIsPlayer *(PS2 symbol)* |  |
| `b_is_enemy` *(file)* | `0xabc90` wIsEnemy *(PS2 symbol)* |  |
| `b_is_enemy_weapon` *(file)* | `0xabd80` wIsEnemyWeapon *(PS2 symbol)* |  |
| `b_get_player` *(file)* | `0xaf610` wGetPlayer *(PS2 symbol)* |  |
| `trigger_on` *(file)* |  |  |
| `b_trig_player` *(file)* | `0xabf30` wSetToTriggerOnPlayer *(PS2 symbol)* |  |
| `b_trig_enemy` *(file)* | `0xabfd0` wSetToTriggerOnEnemy *(PS2 symbol)* |  |
| `b_trig_npc` *(file)* | `0xac020` wSetToTriggerOnNPC *(PS2 symbol)* |  |
| `b_trig_weapon` *(file)* | `0xabf80` wSetToTriggerOnNPCWeapon *(PS2 symbol)* |  |
| `b_trig_fellowship` *(file)* | `0xae1e0` wSetToTriggerOnFellowship *(PS2 symbol)* |  |
| `b_allow_triggers_inactive` *(file)* | `0xaecf0` wSetAllowTriggersWhileInactive *(PS2 symbol)* |  |
| `b_set_prop_targettable` *(file)* | `0xac320` wSetPropIsTargettable *(PS2 symbol)* |  |
| `set_targetable_mask` | `0x8c7d0` ClGameObj::setTargetableMask |  |
| `b_set_targetable_mask` *(file)* | `0xa7050` wEventSetTargetableMask *(PS2 symbol)* |  |
| `brain_flag` |  |  |
| `b_object_ignore` *(file)* | `0xaa360` wEventObjectIgnore *(PS2 symbol)* |  |
| `b_ignore_enemies` *(file)* | `0xaa480` wEventIgnoreEnemies *(PS2 symbol)* |  |
| `b_jump_cliff` *(file)* | `0xa71d0` wSetJumpCliffFlag *(PS2 symbol)* |  |
| `b_use_gravity` *(file)* | `0xa98c0` wUseGravity *(PS2 symbol)* |  |
| `max_health_of` | `0x82670` CActor::GetMaxHealth |  |
| `actor_get_max_health` |  | (Versus |
| `b_get_water_height` *(file)* | `0xaff10` wGetWaterHeight *(PS2 symbol)* |  |
| `b_distance_between` *(file)* | `0xb0560` wDistanceBetween *(PS2 symbol)* |  |
| `b_player_large_mass` *(file)* | `0xa7760` wPlayerLargeMass *(PS2 symbol)* |  |
| `b_set_player_control` *(file)* | `0xa6b50` wSetPlayerControl *(PS2 symbol)* |  |
| `coll_flag` |  |  |
| `coll_switch` *(file)* | `0xdd520` CCollObj::SetWeaponCollidable | CCollObj::SetWeaponCollidable 0xdd520 (bit 6, mask 1), SetArrowCollidable 0xdd570 (bit 7, mask 4), SetMovementCollidable 0xdd5c0 (bit 8, mask 2), ... |
| `b_weapon_coll_on` *(file)* | `0xa5d80` wEventObjectWeaponCollisionOn *(PS2 symbol)* |  |
| `b_weapon_coll_off` *(file)* | `0xa5e20` wEventObjectWeaponCollisionOff *(PS2 symbol)* |  |
| `b_arrow_coll_on` *(file)* | `0xa6050` wEventObjectArrowCollisionOn *(PS2 symbol)* |  |
| `b_arrow_coll_off` *(file)* | `0xa60a0` wEventObjectArrowCollisionOff *(PS2 symbol)* |  |
| `b_move_coll_on` *(file)* | `0xa5dd0` wEventObjectMovementCollisionOn *(PS2 symbol)* |  |
| `b_move_coll_off` *(file)* | `0xa5e70` wEventObjectMovementCollisionOff *(PS2 symbol)* |  |
| `b_world_coll_on` *(file)* | `0xa5f10` wObjectWorldCollisionOn *(PS2 symbol)* |  |
| `b_world_coll_off` *(file)* | `0xa5f60` wObjectWorldCollisionOff *(PS2 symbol)* |  |
| `b_pathroom_coll_on` *(file)* | `0xa5fb0` wObjectPathroomCollisionOn *(PS2 symbol)* |  |
| `b_pathroom_coll_off` *(file)* | `0xa6000` wObjectPathroomCollisionOff *(PS2 symbol)* |  |
| `obj_coll` *(file)* | `0xc67a0` EventManager::EventObjectCollisionOn |  |
| `b_obj_coll_on` *(file)* | `0xa5ce0` wEventObjectCollisionOn *(PS2 symbol)* |  |
| `b_obj_coll_off` *(file)* | `0xa5d30` wEventObjectCollisionOff *(PS2 symbol)* |  |
| `args_snum_checked` |  | (name, number) with both types checked |
| `input_ok` |  | the Xbox builds the input's bit with _allshl |
| `b_remember_input` *(file)* | `0xa9e10` wRememberInput *(PS2 symbol)* |  |
| `set_machine` | `0xc71f0` MessageManager::SetAnimMachine | MessageManager::SetAnimMachine / SetBrainMachine 0xc71f0 / 0xc7220 |
| `b_camera_shake_params` *(file)* | `0xa6bb0` ClProjectileManager::setShakeParams | ClProjectileManager::setShakeParams 0xd3fa0 (on = 1) |
| `b_get_facing_vector` *(file)* | `0xac9b0` wGetFacingVector *(PS2 symbol)* | (cos, sin, 0) of the heading + pi x 0.5 (x87 |
| `b_obj_get_facing` *(file)* | `0xab010` wGetFacing *(PS2 symbol)* | the heading (+0xe8) in degrees |
| `b_print` *(file)* | `0xab490` wCPrintf *(PS2 symbol)* |  |
| `lock_to_target` | `0xc2910` | MotionManager 0xc2910 (the player's heading locked to a target) |
| `brain_face_plus` | `0x548d0` CBrain::FaceObjPlusOffset |  |
| `args_ss` |  |  |
| `anim_input_of` |  | CAnimStateController::Input on +0x3d8 |
| `b_pause_timer_trigger` *(file)* | `0xa78b0` wPauseTimerTrigger *(PS2 symbol)* |  |
| `b_get_dist` *(file)* | `0xb0010` wGetDist *(PS2 symbol)* |  |
| `b_unpause_timer_trigger` *(file)* | `0xa7900` wUnpauseTimerTrigger *(PS2 symbol)* |  |
| `args_nnn` |  |  |
| `rp_randf` *(file)* | `0xf8980` | RandomPositionFromBox (command 248, 0xaa8f0) |
| `b_random_position_from_box` *(file)* | `0xaa8f0` wRandomPositionFromBox *(PS2 symbol)* |  |
| `b_normalize` *(file)* | `0xaf500` wNormalize *(PS2 symbol)* | Normalize (command 439, 0xaf500) |
| `b_get_num_spawned_alive` *(file)* | `0xa65b0` wGetNumSpawnedAlive *(PS2 symbol)* | the number of its spawned characters with health above 0 (0 when the arguments are wrong) |
| `b_get_num_spawned_dead` *(file)* | `0xa6620` wGetNumSpawnedDead *(PS2 symbol)* | the spawner's waiting pool's count (+0x3d0 |
| `args_types` |  | 's' string, 'n' number |
| `b_object_wait` *(file)* | `0xa60f0` wObjectWait *(PS2 symbol)* | (name, seconds, number) |
| `b_get_owner` *(file)* | `0xaeb60` wGetOwner *(PS2 symbol)* | the name of what the object rides on / hangs on (+0x11c) |
| `actor_move_to_point` | `0xc2b10` MotionManager::MoveTo |  |
| `b_area_activate` *(file)* | `0xb0410` wAreaActivate *(PS2 symbol)* | (box, on) |
| `b_is_player_weapon` *(file)* | `0xabd00` wIsPlayerWeapon *(PS2 symbol)* | a weapon (types 0x16, 0x11) the player carries |
| `b_spawned_all_dead` *(file)* | `0xab630` wSpawnedAllDead *(PS2 symbol)* |  |
| `b_get_atlas_type` *(file)* | `0xaae40` wGetAtlasType *(PS2 symbol)* |  |
| `b_get_projection` *(file)* | `0xae280` wGetProjection *(PS2 symbol)* | three points |
| `b_set_mass` *(file)* | `0xafc00` wSetMass *(PS2 symbol)* |  |
| `actor_bindings_install` |  |  |

### actor_bindings_anim.c

| Function | Original | What it does |
|---|---|---|
| `b_torso_track_off` *(file)* | `0xb0500` wSetTorsoTrackOff *(PS2 symbol)* |  |
| `b_set_object_alpha` *(file)* | `0xb1e40` wSetObjectAlpha *(PS2 symbol)* |  |
| `b_breath` *(file)* | `0xb2b80` wBreath *(PS2 symbol)* |  |
| `anim_in` *(file)* |  |  |
| `b_set_motion_state` *(file)* | `0xa5080` wEventSetMotionState *(PS2 symbol)* |  |
| `b_clear_anim` *(file)* | `0xa5160` wEventClearInputToAnim *(PS2 symbol)* |  |
| `b_display_list` *(file)* | `0xa1240` wSetAnimStateDisplayList *(PS2 symbol)* | Set(Anim/Brain)StateDisplayList 0xa1240 / 0xa1cf0 |
| `b_set_anim_machine` *(file)* | `0xa0f30` wAnimSetMachine *(PS2 symbol)* |  |
| `b_detach_from_bone` *(file)* | `0xa0e50` wAnimDetachFromBone *(PS2 symbol)* |  |
| `is_cactor` *(file)* | `0xa0db0` wAnimAttachToBone *(PS2 symbol)* | AttachToBone (command 96, 0xa0db0) |
| `attach_to_bone` *(file)* |  |  |
| `b_attach_to_bone` *(file)* | `0xa0db0` wAnimAttachToBone *(PS2 symbol)* |  |
| `b_toggle_shadow` *(file)* | `0xb2290` wToggleShadow *(PS2 symbol)* |  |
| `b_toggle_shimmer` *(file)* |  |  |
| `b_torso_track_on` *(file)* | `0xb04a0` wSetTorsoTrackOn *(PS2 symbol)* |  |
| `b_water_droplet` *(file)* | `0xb1cd0` ClWorldWater::addDroplet | ClWorldWater::addDroplet 0x4a470 (x, y, size) |
| `b_anim_get_velocity` *(file)* | `0xab070` wGetVelocity *(PS2 symbol)* | AnimGetVelocity (command 134, 0xab070) |
| `b_set_instanced_characters_enabled` *(file)* | `0xa8650` wSetInstancedCharactersEnabled *(PS2 symbol)* |  |
| `b_set_anim_translation_multiplier` *(file)* | `0xa1050` wSetAnimTranslationMultiplier *(PS2 symbol)* | the root movement's scale +0x444 (the Xbox writes through NULL for an unknown name) |
| `b_play_pfx` *(file)* | `0xb2be0` wPlayPFX *(PS2 symbol)* | (effect, x, y, z, rx, ry, rz) |
| `b_kill_pfx` *(file)* | `0xb28b0` wKillPFX *(PS2 symbol)* | (element, how) |
| `b_get_ladder_end_point` *(file)* | `0xac670` wGetLadderEndPoint *(PS2 symbol)* |  |
| `ladder_collisions` *(file)* |  | (climber, lean x, lean y, heading - all in degrees -, x, y, z, seconds) |
| `ladder_leave` *(file)* |  | off the ladder |
| `b_climb_ladder` *(file)* | `0xadc30` wClimbLadder *(PS2 symbol)* |  |
| `b_play_animation` *(file)* | `0xa10c0` wPlayAnimation *(PS2 symbol)* | (name, animation, part, length, sync, speed, loop) |
| `b_play_linked_animation` *(file)* | `0xa1290` wPlayLinkedAnimation *(PS2 symbol)* | (attacker, victim, -, -) |
| `b_dismount_ladder` *(file)* | `0xadfc0` wDismountLadder *(PS2 symbol)* |  |
| `b_fall_off_ladder` *(file)* | `0xade70` wFallOffLadder *(PS2 symbol)* | (climber, ladder) |
| `b_set_anim_orientation` *(file)* | `0xa9350` wSetAnimOrientation *(PS2 symbol)* |  |
| `actor_bindings_install_anim` |  |  |

### actor_bindings_bosses.c

| Function | Original | What it does |
|---|---|---|
| `b_lurtz_targets_statue` *(file)* | `0xa29f0` wLurtzTargetsStatue *(PS2 symbol)* |  |
| `b_prop_obb` *(file)* | `0xa5ec0` wUseOBBCollision *(PS2 symbol)* |  |
| `is_warg_actor` *(file)* | `0x86be0` | SfIsWarg 0x86be0 |
| `b_set_num_warg_cylinders` *(file)* | `0xaff90` wSetNumWargCylinders *(PS2 symbol)* |  |
| `b_get_warg_retreat_point` *(file)* | `0xaf6c0` wGetWargRetreatPoint *(PS2 symbol)* | (warg, four names) |
| `broken_stage` *(file)* |  | the damaged model / texture a prop shows (-1 |
| `b_get_broken_mesh` *(file)* | `0xaee00` wGetCurrentBrokenMesh *(PS2 symbol)* |  |
| `b_get_broken_texture` *(file)* | `0xaee60` wGetCurrentBrokenTexture *(PS2 symbol)* |  |
| `heading_from` *(file)* | `0x826d0` | 0x826d0 (x87, unrounded) |
| `b_set_troll_chain_targets_columns` *(file)* | `0xa2b90` wTrollChainTargetsColumns *(PS2 symbol)* | (troll, column, on) |
| `b_is_statue_going_to_be_hit` *(file)* | `0xb0cf0` wIsStatueGoingToBeHit *(PS2 symbol)* | (Lurtz, statue, -, -, distance, -) -> 0xc when he faces it within 60 degrees (and it is the one LurtzFaceStatue / LurtzDestroyStatue mean), else 4 (0 |
| `b_lurtz_face_statue` *(file)* | `0xa87d0` wLurtzFaceStatue *(PS2 symbol)* |  |
| `b_lurtz_destroy_statue` *(file)* | `0xa87a0` wLurtzDestroyStatue *(PS2 symbol)* |  |
| `b_init_boss_fight_arena` *(file)* | `0xae830` wInitBossFightArena *(PS2 symbol)* | (-, four corner objects) |
| `plain_angle` *(file)* | `0x826d0` | 0x826d0's heading turned into a plain angle |
| `b_get_next_boss_position` *(file)* | `0xb08a0` wGetNextBossPosition *(PS2 symbol)* | (boss, his place, the player's place, at him) |
| `gibs_reset` | `0x8d5d0` |  |
| `gibs_update` *(file)* | `0x8d6c0` |  |
| `b_add_to_gibs_pool` *(file)* | `0xa8820` wAddToGibsPool *(PS2 symbol)* |  |
| `b_generate_gibs` *(file)* | `0xafc80` wGenerateGibs *(PS2 symbol)* |  |
| `actor_bindings_install_bosses` |  |  |

### actor_bindings_brain.c

| Function | Original | What it does |
|---|---|---|
| `push_name_or_nil` *(file)* |  |  |
| `b_actor_get_target` *(file)* | `0xaaf20` wGetTarget *(PS2 symbol)* |  |
| `b_actor_get_leader` *(file)* | `0xaaea0` wGetLeader *(PS2 symbol)* |  |
| `b_set_target_value` *(file)* | `0xad8f0` wEventSetTargetValue *(PS2 symbol)* |  |
| `b_set_use_los` *(file)* | `0xa8710` wSetUseLOS *(PS2 symbol)* |  |
| `b_untether` *(file)* | `0xa8360` wUntetherOnArrival *(PS2 symbol)* |  |
| `b_nothing` *(file)* | `0xd3ba0` wClearIsuldur *(PS2 symbol)* |  |
| `brain_alert` *(file)* | `0x54c50` | Alarm (command 201, 0xa18e0) |
| `b_alarm` *(file)* | `0xa18e0` wAlarm *(PS2 symbol)* |  |
| `b_get_turn_speed` *(file)* | `0xb02a0` wGetTurnSpeed *(PS2 symbol)* |  |
| `b_get_dist2target` *(file)* | `0xa1c40` wGetDist2Target *(PS2 symbol)* |  |
| `b_num_player_engagers` *(file)* | `0xad4f0` wSetNumPlayerEngagers *(PS2 symbol)* |  |
| `b_enforce_bubble` *(file)* | `0xadac0` wEncounterSetEnforcePlayerBubble *(PS2 symbol)* |  |
| `b_always_find_target` *(file)* | `0xada60` wEncounterSetAlwaysFindTarget *(PS2 symbol)* |  |
| `b_target_mode` *(file)* | `0xa21e0` wBrainSetTargetMode *(PS2 symbol)* |  |
| `b_flip_target_info` *(file)* | `0xa2520` wBrainPushTargetInfo *(PS2 symbol)* |  |
| `brain_in` *(file)* |  |  |
| `b_pass_brain` *(file)* | `0xa50f0` wEventPassInputToBrain *(PS2 symbol)* |  |
| `b_clear_brain` *(file)* | `0xa51d0` wEventClearInputToBrain *(PS2 symbol)* |  |
| `b_set_brain_machine` *(file)* | `0xa1840` wBrainSetMachine *(PS2 symbol)* |  |
| `b_stop_actor` *(file)* | `0xa4910` wEventStopActor *(PS2 symbol)* |  |
| `brain_face_last_detected` *(file)* | `0x53e60` CBrain::FaceLastDetected |  |
| `b_face_last_detected` *(file)* | `0xa4f30` wEventFaceLastDetected *(PS2 symbol)* |  |
| `brain_request_cmd` *(file)* | `0x81100` CActor::DetectTargetDeath | CActor::DetectTargetDeath / TrackTargetDir 0x81100 / 0x810e0 |
| `b_detect_target_death` *(file)* | `0xa2b20` wDetectTargetDeath *(PS2 symbol)* |  |
| `b_track_target_dir` *(file)* | `0xa2ab0` wBrainTrackTargetDir *(PS2 symbol)* |  |
| `facing_within` *(file)* | `0xc6900` |  |
| `heading_to` *(file)* | `0x189f0` | 0x189f0 (a.x - t.x, t.y - a.y) |
| `lock_heading_to_target` *(file)* | `0xc6990` |  |
| `b_lock_heading_to_target` *(file)* |  |  |
| `b_make_actor_face_something` *(file)* | `0xc6ae0` | EventLockHeadingToObject 0xc6ae0 |
| `brain_face_common` *(file)* |  |  |
| `b_brain_face_target` *(file)* |  |  |
| `b_brain_walk_in` *(file)* |  |  |
| `b_brain_walk_out` *(file)* |  |  |
| `weighting_set` *(file)* |  |  |
| `weighting_reset` *(file)* | `0x560b0` |  |
| `b_add_target_weighting_actor` *(file)* | `0x538b0` |  |
| `b_clear_target_weighting_actor` *(file)* | `0x54290` |  |
| `b_reset_arbit_target_list` *(file)* | `0x53930` |  |
| `b_dir_service_off` *(file)* |  |  |
| `b_follow_leader` *(file)* |  |  |
| `b_set_target` *(file)* | `0xa4960` wEventSetTarget *(PS2 symbol)* |  |
| `b_face_obj_plus_offset` *(file)* | `0xa55b0` wFaceObj *(PS2 symbol)* |  |
| `probe` *(file)* | `0xbacc0` EventManager::EventProbe | EventManager::EventProbe 0xc6620 -> CBrain 0x54110 -> Brain2World's CreateRequest 0xbacc0 |
| `b_probe` *(file)* | `0xaa1b0` wProbe *(PS2 symbol)* |  |
| `brain_probe` *(file)* | `0xa2590` wBrainProbeForward *(PS2 symbol)* |  |
| `b_brain_probe_forward` *(file)* |  |  |
| `b_brain_probe_back` *(file)* |  |  |
| `b_brain_probe_left` *(file)* |  |  |
| `b_brain_probe_right` *(file)* |  |  |
| `b_brain_probe_all` *(file)* |  |  |
| `b_dir_service_on` *(file)* | `0xa0fd0` wDirServiceOn *(PS2 symbol)* |  |
| `brain_chase` *(file)* | `0x53d50` CBrain::Chase |  |
| `actor_chase` *(file)* | `0xc63c0` EventManager::EventActorChase | EventManager::EventActorChase 0xc63c0 (leader NULL: the brain's target) |
| `chase_common` *(file)* |  |  |
| `b_chase` *(file)* | `0xa49e0` wEventActorChase *(PS2 symbol)* |  |
| `b_stalk` *(file)* | `0xa4a30` wEventActorStalk *(PS2 symbol)* |  |
| `b_chase_leader` *(file)* | `0xa4a80` wEventActorChaseLeader *(PS2 symbol)* |  |
| `quarter_snap` *(file)* | `0x7fa90` |  |
| `actor_run_in_heading` *(file)* | `0x802c0` CActor::RunInHeading |  |
| `b_run_in_heading` *(file)* | `0xa53b0` wActorRunHeading *(PS2 symbol)* |  |
| `strafe` *(file)* | `0xa1a80` wBrainStrafeLeft *(PS2 symbol)* |  |
| `b_strafe_left` *(file)* |  |  |
| `b_strafe_right` *(file)* |  |  |
| `b_los` *(file)* | `0xa82e0` wObj2ObjLOS *(PS2 symbol)* | 0xa82e0 (Obj2ObjLOS) |
| `b_face_same_as_leader` *(file)* | `0xaa150` wFaceSameAsLeader *(PS2 symbol)* | the brain (+0x494) turned to its leader's (+0xb4) heading +0xe8 |
| `b_avoid_leader` *(file)* | `0xa5540` wEventAvoidLeader *(PS2 symbol)* | AvoidLeader (command 125, 0xa5540) |
| `b_face_step` *(file)* | `0xa94d0` wEventFaceStep *(PS2 symbol)* | FaceStep (command 229, 0xa94d0) |
| `b_teleport_player_to` *(file)* | `0xaf840` wTeleportPlayerTo *(PS2 symbol)* | the player to the object's place |
| `b_goto_point2` *(file)* | `0xae660` wEventGotoPoint2 *(PS2 symbol)* | (name, x, y, z, walk, trigger, stop distance, strafe, snap) |
| `b_set_turn_speed` *(file)* | `0xb0310` wSetTurnSpeed *(PS2 symbol)* | (name, speed, acceleration) of a character's turning (its heading request) |
| `b_stop_following_leader` *(file)* | `0xa54f0` wEventStopFollowingLeader *(PS2 symbol)* | CBrain 0x53de0 |
| `b_pause_everyone` *(file)* | `0xa6990` wPauseEveryone *(PS2 symbol)* |  |
| `b_unpause_everyone` *(file)* | `0xa69b0` wUnpauseEveryone *(PS2 symbol)* |  |
| `b_set_target_lock` *(file)* | `0xb0670` wSetTargetLock *(PS2 symbol)* |  |
| `b_add_target_weighting_mask` *(file)* | `0xa1f10` wBrainAddArbitMask *(PS2 symbol)* | (character, object type, weight when it matches, weight otherwise) |
| `b_add_target_weighting_set` *(file)* | `0xa1e40` wBrainAddArbitSet *(PS2 symbol)* | the same with a set (a number, read as a string) |
| `b_get_attacker_pos` *(file)* | `0xae4f0` wGetAttackerPos *(PS2 symbol)* | where those attacking the character stand (its brain's centroid) |
| `b_move_to_point` *(file)* | `0xa4540` wEventMoveToPoint *(PS2 symbol)* | (object, x, y, z, seconds, easing, trigger) |
| `b_move_to` *(file)* | `0xa4440` wEventMoveTo *(PS2 symbol)* | (object, target object, seconds, easing, trigger) |
| `b_brain_unpause_object` *(file)* | `0xa57a0` wEventBrainUnpauseObject *(PS2 symbol)* |  |
| `actor_bindings_install_brain` |  |  |

### actor_bindings_combat.c

| Function | Original | What it does |
|---|---|---|
| `ci_cmp` *(file)* |  | _stricmp |
| `b_no_die` *(file)* | `0xae5d0` wNoDie *(PS2 symbol)* |  |
| `b_unflag_attacking` *(file)* | `0xa9b50` wUnFlagAttacking *(PS2 symbol)* |  |
| `b_close_to_death` *(file)* | `0xaec80` wSetCloseToDeathTrigger *(PS2 symbol)* |  |
| `b_damage_proxy` *(file)* | `0xaebc0` wSetDamageProxy *(PS2 symbol)* |  |
| `b_recover` *(file)* | `0xad400` wRecover *(PS2 symbol)* |  |
| `b_kb_flag` *(file)* | `0xad950` wSetKBFlag *(PS2 symbol)* |  |
| `b_set_invincible` *(file)* | `0xab110` wSetInvincible *(PS2 symbol)* |  |
| `b_get_invincible` *(file)* | `0xab190` wGetInvincible *(PS2 symbol)* |  |
| `b_im_a_damage_box` *(file)* | `0xaa510` wFlipDamBoxBit *(PS2 symbol)* |  |
| `b_get_health` *(file)* | `0xaabf0` wGetHealth *(PS2 symbol)* |  |
| `b_get_max_health` *(file)* | `0xaadc0` wGetMaxHealth *(PS2 symbol)* |  |
| `ftol_d` *(file)* |  | the x87 product of an int and a float, truncated like _ftol (0x80000000 when out of range) |
| `b_set_health` *(file)* | `0xaac70` wSetHealth *(PS2 symbol)* |  |
| `b_object_die` *(file)* | `0xab200` wEventObjectDie *(PS2 symbol)* | ObjectDie (command 60, 0xab200) |
| `b_make_ready_for_respawn` *(file)* | `0xab5b0` wMakeReadyForRespawn *(PS2 symbol)* | MakeReadyForRespawn (command 158, 0xab5b0) |
| `b_override_char_stats` *(file)* | `0xa9e80` wOverrideCharStats *(PS2 symbol)* | OverrideCharStats (command 234, 0xa9e80) |
| `b_set_projectiles` *(file)* | `0xaeec0` wSetProjectiles *(PS2 symbol)* |  |
| `set_weapon_stats` *(file)* | `0x8ca60` ClGameObj::setWeaponStatsFromID |  |
| `b_set_weapon_id` *(file)* | `0xa67c0` wSetWeaponID *(PS2 symbol)* |  |
| `b_weapon_collision_off` *(file)* | `0xa5c90` EventManager::EventWeaponCollisionOff |  |
| `b_set_recover_time` *(file)* | `0xa5010` wEventSetRecoverTime *(PS2 symbol)* |  |
| `b_stand_up` *(file)* | `0xa4be0` wEventActorStandUp *(PS2 symbol)* |  |
| `block_common` *(file)* |  |  |
| `b_block` *(file)* | `0xa9ba0` wEventActorBlock *(PS2 symbol)* |  |
| `b_unblock` *(file)* | `0xa9c00` wEventActorUnblock *(PS2 symbol)* |  |
| `b_end_damaging` *(file)* | `0xa4d70` wEndDamaging *(PS2 symbol)* |  |
| `b_on_shield_broken` *(file)* | `0xaeff0` wOnShieldBroken *(PS2 symbol)* |  |
| `b_set_aragorn_arrow` *(file)* | `0xa6730` wSetAragornArrow *(PS2 symbol)* |  |
| `b_begin_damaging` *(file)* |  | BeginDamaging(from, to, a, b, c) |
| `b_bleed` *(file)* |  |  |
| `stop_damage_box` *(file)* |  |  |
| `b_stop_all_damage_boxes` *(file)* |  |  |
| `actor_attack` | `0x80410` CActor::Attack |  |
| `b_attack` *(file)* | `0xa4ae0` wEventActorAttack *(PS2 symbol)* |  |
| `b_def_attack_on` *(file)* | `0xa5be0` wDefAttackOn *(PS2 symbol)* |  |
| `b_set_player_on_attack_trigger` *(file)* | `0xa82a0` wSetOnPlayerAttackTrigger *(PS2 symbol)* |  |
| `b_flag_attacking` *(file)* | `0xa9a90` wFlagAttacking *(PS2 symbol)* |  |
| `b_on_combo_break` *(file)* | `0xa7580` wOnComboBreak *(PS2 symbol)* |  |
| `b_kill_projectiles` *(file)* | `0xa8470` wKillProjectiles *(PS2 symbol)* |  |
| `b_fire_projectile` *(file)* | `0xab6b0` wFireProjectile *(PS2 symbol)* | FireProjectile (command 168, 0xab6b0) |
| `b_set_projectile_velocity` *(file)* | `0xabbc0` wSetProjectileVelocity *(PS2 symbol)* | SetProjectileVelocity (command 169, 0xabbc0) |
| `b_player_bow_charged` *(file)* | `0xa7300` wPlayerBowCharged *(PS2 symbol)* | PlayerBowCharged (command 323, 0xa7300) |
| `b_fire_projectile_from_object` *(file)* | `0xab7c0` wFireProjectileFromObject *(PS2 symbol)* | FireProjectileFromObject (command 255, 0xab7c0) |
| `b_frc_attack_on` *(file)* | `0xa5b80` wFrcAttackOn *(PS2 symbol)* |  |
| `b_spd_attack_on` *(file)* | `0xa5b20` wSpdAttackOn *(PS2 symbol)* |  |
| `b_on_exit_fierce_attack` *(file)* | `0xa75d0` wOnExitFierceAttack *(PS2 symbol)* |  |
| `b_on_exit_speed_attack` *(file)* | `0xa74e0` wOnExitSpeedAttack *(PS2 symbol)* |  |
| `b_on_exit_block` *(file)* | `0xa48c0` wOnExitBlock *(PS2 symbol)* | the player's |
| `b_kill_this_obj` *(file)* | `0xaed80` wKillThisObj *(PS2 symbol)* | a character (+0x124 bit 4) |
| `b_fall` *(file)* | `0xa4b50` wEventActorFall *(PS2 symbol)* | (name [, time]) |
| `b_knock_back` *(file)* | `0xa4e60` wObjKnockedBackByObj *(PS2 symbol)* | (name, name) |
| `b_cause_damage` *(file)* | `0xa9c70` wCauseDamage *(PS2 symbol)* | (name, amount) |
| `b_sparks` *(file)* | `0xac410` wSparks *(PS2 symbol)* | (name, other [, particle, sound 1, sound 2, sound 3 [, third]]) |
| `b_kill_all_enemies` *(file)* | `0xb1490` wKillAllEnemies *(PS2 symbol)* | every enemy that is on and alive |
| `b_deactivate_all_enemies` *(file)* | `0xb1560` wDeactivateAllEnemies *(PS2 symbol)* |  |
| `b_burst_into_flames` *(file)* | `0xa6dd0` wBurstIntoFlames *(PS2 symbol)* |  |
| `player_state_call` *(file)* |  | the player's attack states (by name, and only the player) |
| `stab_now` *(file)* | `0xc28e0` |  |
| `dev_attack_on` *(file)* |  |  |
| `kd_attack_on` *(file)* |  |  |
| `b_player_stab` *(file)* | `0xa5910` wPlayerStab *(PS2 symbol)* |  |
| `b_dev_attack_on` *(file)* | `0xa5ac0` wDevAttackOn *(PS2 symbol)* |  |
| `b_kd_attack_on` *(file)* | `0xa5c30` wKDAttackOn *(PS2 symbol)* |  |
| `b_on_enter_block_react` *(file)* | `0xa4870` wOnEnterBlockReact *(PS2 symbol)* |  |
| `b_on_exit_ranged_attack` *(file)* | `0xa7530` wOnExitBowAttack *(PS2 symbol)* |  |
| `b_on_exit_kb_attack` *(file)* | `0xa7620` wOnExitKBAttack *(PS2 symbol)* |  |
| `b_on_exit_kd_attack` *(file)* | `0xa7670` wOnExitKDAttack *(PS2 symbol)* |  |
| `b_on_exit_dev_attack` *(file)* | `0xa76c0` wOnExitDevAttack *(PS2 symbol)* |  |
| `b_on_exit_kill_attack` *(file)* | `0xa7710` wOnExitKillAttack *(PS2 symbol)* |  |
| `b_used_ability` *(file)* | `0xae0b0` wUsedAbility *(PS2 symbol)* | (character, ability 0..39) |
| `b_killed_by_player` *(file)* | `0xb0610` wKilledByPlayer *(PS2 symbol)* |  |
| `force_obb` *(file)* |  | five enemies at most whose hit boxes the hero's blade is tested against however far they are (Weapon2World reads the list) |
| `b_force_obb_on` *(file)* | `0xafe10` wForcePlayerWeaponObbTestOn *(PS2 symbol)* |  |
| `b_force_obb_off` *(file)* | `0xafea0` wForcePlayerWeaponObbTestOff *(PS2 symbol)* |  |
| `b_fire_projectile_with_actor` *(file)* | `0xaba90` wFireProjectileWithActor *(PS2 symbol)* | (from, character, x, y, z) |
| `b_ressurect` *(file)* | `0xafd20` wResurrect *(PS2 symbol)* |  |
| `actor_bindings_install_combat` |  |  |

### actor_create.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `find_asset` *(file)* | `0x2784` | CYoGameData's asset lists (+0x2784 on the Xbox) are filled newest first |
| `actor_construct` *(file)* |  | the constructors' defaults (CEngineObj, ClScriptObj, CCollObj, ClGameObj, CAnimObj, CActor) |
| `brain_set_body` *(file)* | `0x53960` CBrain::SetBody |  |
| `give_brain` *(file)* |  |  |
| `actor_create` |  |  |
| `actor_set_enemy_db_id` | `0x8c850` ClGameObj::setEnemyDBID | ClGameObj::setEnemyDBID (Xbox 0x8c850, PS2 vtable +0xb0 / Xbox +0xac) and CActor's (0x86b30) |

### ai_services.c

| Function | Original | What it does |
|---|---|---|
| `is_actor` *(file)* |  |  |
| `wrap_pi` *(file)* |  |  |
| `mark_dead` *(file)* |  |  |
| `ai_head` *(file)* |  |  |
| `ai_brain_request` |  |  |
| `death_handle` | `0x12f0c0` |  |
| `dir_handle` | `0x12f2c0` |  |
| `range_handle` | `0x12f830` |  |
| `maintain_anim_handle` | `0x130530` |  |
| `brain_anim_handle` | `0x1305e0` |  |
| `face_last_detected_handle` | `0x130700` |  |
| `brain_face` *(file)* | `0x12ce60` CBrain::Face |  |
| `face_last_detected_create` |  |  |
| `pathfind_fill` *(file)* |  |  |
| `goto_new` *(file)* |  |  |
| `brain_goto_point_create` |  |  |
| `brain_goto_obj_create` |  |  |
| `faces` *(file)* | `0xb7120` | the body faces `dest` within 30 degrees of heading h (Xbox 0xb7120) |
| `goto_set` *(file)* |  |  |
| `goto_finish` *(file)* |  |  |
| `brain_goto_handle` | `0x131a30` |  |
| `nearest_route_door` *(file)* |  |  |
| `lines_cross` *(file)* | `0xb61b0` | do the lines a -> b and the door p0 -> p1 cross (x / y, both boxes inclusive)? The crossing point gets b's height (Xbox 0xb61b0) |
| `door_middle` *(file)* |  | the door's middle at the room floor + 3 |
| `pathfind_handle` | `0x130b80` |  |
| `ai_nothing` *(file)* |  |  |
| `ai_services_register` |  |  |

### blast.c

| Function | Original | What it does |
|---|---|---|
| `record` *(file)* |  |  |
| `blast_init` | `0x877f0` |  |
| `blast_update` | `0x87820` |  |
| `sse_len` *(file)* |  | the SSE length |
| `blast_apply` |  |  |
| `blast_manager_init` | `0x87d80` |  |
| `blast_create` | `0x87ca0` |  |
| `blast_apply_to_pos` |  |  |
| `blast_manager_update` | `0x87e00` |  |

### bodies.c

| Function | Original | What it does |
|---|---|---|
| `sse_len` *(file)* |  |  |
| `sse_dot` *(file)* |  |  |
| `tetra_init` | `0xdbc80` |  |
| `tetra_setup` | `0xdbe40` |  |
| `tetra_centroid` | `0xdce40` |  |
| `tetra_springs` | `0xdc390` |  |
| `tetra_collide` | `0xdc570` |  |
| `tetra_bounce` | `0xdcb90` |  |
| `update_prop` *(file)* | `0xdc010` |  |
| `tetra_update` | `0xdd1c0` |  |
| `body_manager_init` | `0x88290` |  |
| `body_remove` | `0x88110` |  |
| `body_request` | `0x88150` |  |
| `body_generate` | `0x88250` |  |
| `body_manager_collide` | `0x87e80` |  |
| `body_manager_update` | `0x881c0` |  |

### boulders.c

| Function | Original | What it does |
|---|---|---|
| `v_scale` *(file)* | `0x1d770` |  |
| `v_add` *(file)* | `0x1d710` |  |
| `v_div` *(file)* | `0x1d7b0` |  |
| `v_sub` *(file)* | `0x1bc10` |  |
| `sse_dot` *(file)* |  |  |
| `m_identity` *(file)* |  |  |
| `m_mul_r` *(file)* |  |  |
| `m_rot` *(file)* | `0x24030` |  |
| `m_rot_axis` *(file)* | `0x88330` |  |
| `m_transform` *(file)* | `0x2f710` | (x, y, z, 1) x m (0x2f710 |
| `boulder_construct` | `0x88480` |  |
| `boulder_reset` | `0x88590` |  |
| `boulder_setup` | `0x88650` |  |
| `boulder_activate` | `0x88710` |  |
| `boulder_resolve` | `0x88870` |  |
| `boulder_update` | `0x88dd0` |  |
| `boulder_manager_init` | `0x89210` |  |
| `boulder_register` | `0x88c70` ClBoulderManager::registerBoulderProp *(PS2 symbol)* |  |
| `boulder_start` | `0x88c20` |  |
| `boulder_manager_update` | `0x89220` |  |

### brain.c

| Function | Original | What it does |
|---|---|---|
| `actor_ctrl_paused` |  |  |
| `actor_onscreen` |  |  |
| `dist3` *(file)* |  |  |
| `anim_input` |  |  |
| `weighting_clear` |  |  |
| `weighting_for` |  |  |
| `brain_init` |  |  |
| `brain_add_target` |  |  |
| `brain_set_target_possible` |  |  |
| `brain_finalize_target` |  |  |
| `brain_set_target` |  |  |
| `brain_force_target` |  |  |
| `brain_force_new_target` |  |  |
| `brain_removed_from_active_area` |  |  |
| `brain_wanted_target` |  |  |
| `brain_max_attackers` |  |  |
| `brain_unpause` |  |  |
| `brain_pause` |  |  |
| `brain_stop` |  |  |
| `brain_update` |  |  |
| `wrap_pi` *(file)* |  |  |
| `leader_side` *(file)* |  | the brain's body relative to its moving leader |
| `side_input` *(file)* |  |  |
| `delay_input` *(file)* |  | schedule `input` after the body's reaction delay - unless `keep` is already pending (0x1d does not replace a pending 10 from SwungAt, 0x1b does not ... |
| `brain_count_following` |  |  |
| `brain_swung_at` |  |  |
| `brain_handle_message` |  |  |
| `brains_communicate` |  |  |

### coll_services.c

| Function | Original | What it does |
|---|---|---|
| `len3` *(file)* |  | the Xbox's inlined vector length / dot product |
| `dot3` *(file)* |  |  |
| `coll_head` *(file)* |  |  |
| `obj2world_create` | `0x13f020` |  |
| `los_create` | `0x13a0d0` |  |
| `arg_init` *(file)* |  |  |
| `obj2world_handle` | `0xb9530` |  |
| `los_handle` | `0xbc340` |  |
| `brain2world_create` | `0x13bbd0` |  |
| `b2w_len` *(file)* | `0x1cc10` |  |
| `b2w_room_step` *(file)* |  | a step to `e` in a good room |
| `b2w_ray_step` *(file)* |  | a step to `e` outside a good room |
| `b2w_heading` *(file)* | `0x189f0` | the Xbox's octant heading (0x189f0) as it runs |
| `b2w_orbit` *(file)* | `0xb6090` | the point at `heading` on the circle of radius `r` round `centre` (Xbox 0xb6090) |
| `brain2world_handle` | `0xbad10` |  |
| `obj2pathroom_create` |  |  |
| `sf_is_warg` *(file)* | `0x86be0` |  |
| `coll_mass` *(file)* | `0xdd500` CCollObj::GetMass |  |
| `len2d` *(file)* |  | the Xbox's flat squared length (SSE single precision) |
| `vec2_normalize` *(file)* | `0xff043` | D3DXVec2Normalize (0xff043) |
| `service_requeue` *(file)* | `0xc77e0` | the request of `o` before the cursor goes to the end of the list, to be handled again this frame (Service, Xbox 0xc77e0) |
| `obj_pos4` *(file)* |  |  |
| `obj_vs_obj` *(file)* | `0xb9140` | ObjectVObjectCollision (Xbox 0xb9140, inlined on the PS2) |
| `warg_body_point` *(file)* | `0x25800` | the warg's body point `k` units ahead along its body (rotation `rot`) from `t`: the rotation matrix's second row (0x25800, x87, rounded to floats), ... |
| `line_cross` *(file)* | `0xb8f90` | where the line a -> b crosses the edge e1 -> e2 within both (0xb8f90) |
| `room_box_cross` *(file)* |  | the move p -> c cut where it leaves room r's box |
| `cliff_ahead` *(file)* | `0xbc540` | DetectCliffingOnCurrentMotion (Xbox 0xbc540) |
| `actor_cliffed` *(file)* | `0x81bf0` CActor::Cliffed |  |
| `pathroom_push` *(file)* |  | the push out of a wall |
| `pathroom_out` *(file)* |  |  |
| `obj2pathroom_handle` | `0xbc750` |  |
| `coll_nothing` *(file)* |  |  |
| `coll_services_register` |  |  |

### collision.c

| Function | Original | What it does |
|---|---|---|
| `colltri_init` | `0x410d0` ClCollisionTriangle::initialize |  |
| `colltri_interp` | `0x40cf0` ClCollisionTriangle::getInterpolationFactors |  |
| `sse_dot` *(file)* | `0x3fd30` ClCollisionTriangle::isPointCollision |  |
| `colltri_hit` |  |  |
| `wc_u32` *(file)* |  |  |
| `world_coll_open` |  |  |
| `NAME` *(file)* |  |  |
| `coll_segment_box` |  |  |
| `world_coll_begin` *(file)* | `0x46010` beginCollision | beginCollision (Xbox 0x46010) |
| `world_coll_collect` *(file)* | `0x46120` isCollisionRecursive | isCollisionRecursive (Xbox 0x46120) |
| `world_coll_tris` *(file)* | `0x46040` | the triangle lists of every visited node through `test` (Xbox 0x46040 / 0x460b0 / ...) |
| `point_bounds` *(file)* |  |  |
| `tri_thin` *(file)* |  | a corner's sine = the two edges' 1 / length (the corners' w) multiplied, / (1 / the cross product's length) (n.w) |
| `tri_beside` *(file)* |  |  |
| `point_tri` *(file)* | `0x458d0` | ClWorldCollisionData's point test (Xbox 0x458d0) |
| `world_point_collision_all` | `0x699c0` ClCollision::isPointCollisionAll |  |
| `world_point_collision` | `0x44760` ClWorld::isPointCollision |  |
| `NAME` *(file)* |  |  |
| `colltri_closest` |  |  |
| `colltri_penetrates` | `0x41bd0` isSpherePenetrating | the sphere test of isSpherePenetrating (Xbox 0x41bd0) |
| `world_sphere_penetrating_all` | `0x69aa0` ClCollision::isSpherePenetratingAll | ClCollision::isSpherePenetratingAll (PS2 0x204870, Xbox 0x69aa0), the triangle part of endSpherePenetratingAll (0x25d150 / 0x46d90, list test 0x45a80) |
| `EDGE` *(file)* |  |  |
| `NAME` *(file)* |  |  |
| `colltri_sphere` |  |  |
| `sphere_tri` *(file)* | `0x459a0` | ClWorldCollisionData's sphere test (Xbox 0x459a0) |
| `world_sphere_collision_all` | `0x69a30` ClCollision::isSphereCollisionAll |  |

### collobj.c

| Function | Original | What it does |
|---|---|---|
| `coll_normalize` | `0xff0c2` | the Xbox's vector normalise (0xff0c2) |
| `coll_normalize_xbox` | `0xff0c2` | the same bit-exact as the Xbox (D3DXVec3Normalize 0xff0c2) |
| `dot3` *(file)* |  |  |
| `sf_sphere` |  |  |
| `sf_cylinder` |  | SfIsCylinderCollision |
| `sf_obb` |  | SfIsOBBCollision |
| `take_hit` *(file)* |  | the nearest-hit bookkeeping of the object tests |
| `record` *(file)* |  |  |
| `centre_normal` *(file)* |  | the sphere-hit normal |
| `ccollobj_point` *(file)* | `0xde710` CCollObj::isPointCollision |  |
| `collobj_sphere` | `0xde900` CCollObj::isSphereCollision |  |
| `record_touch` *(file)* |  |  |
| `ccollobj_penetrating` *(file)* | `0xdef00` CCollObj::isSpherePenetrating |  |
| `world_node_rt` |  |  |
| `world_coll_clear_objects` |  |  |
| `node_register` | `0x462e0` ClWorldCollisionNode::registerObject |  |
| `node_unregister` | `0x46320` ClWorldCollisionNode::unregisterObject |  |
| `world_coll_add_object` |  |  |
| `object_wanted` *(file)* |  | the filter of the node walks |
| `world_coll_objects` |  | The penetration walk stops at the first hit - also one the triangles made before |
| `sf_sphere_intersection` *(file)* | `0xdda80` | SfIsSphereIntersection (PS2 0x134d50, Xbox 0xdda80) |
| `sf_circle_intersection` *(file)* | `0xddc50` | SfIsCircleIntersection (Xbox 0xddc50) |
| `sf_clip_line` *(file)* | `0xde150` | SfClipLine (Xbox 0xde150) |
| `sf_cylinder_intersection` *(file)* | `0xdf430` | SfIsCylinderIntersection (PS2 0x134350, Xbox 0xdf430) |
| `add_overlap` *(file)* |  |  |
| `ccollobj_intersection` *(file)* | `0xdf6d0` CCollObj::isSphereIntersection | CCollObj::isSphereIntersection (PS2 0x135070, Xbox 0xdf6d0, vtable +0x80) |
| `warg_matrix` *(file)* |  | The warg (character kinds 0x0b and 0x5e) is several bodies in a row along its own y axis |
| `vec_mul_matrix` *(file)* | `0xff200` | the vector times the matrix (Xbox 0xff200, SSE: ((x r0 + y r1) + z r2) + w r3) |
| `warg_point` *(file)* | `0x87440` isPointCollision | the warg's isPointCollision (Xbox 0x87440) |
| `warg_parts` *(file)* | `0x86cc0` isSpherePenetrating | the warg's isSpherePenetrating (0x86cc0) and isSphereIntersection (0x87080) |
| `collobj_point` |  | the tests by the object's class (its vtable +0x78 / +0x7c / +0x80) |
| `collobj_penetrating` |  |  |
| `collobj_intersection` |  |  |
| `dot3_sse` *(file)* |  | the SSE three-term dot product the Xbox inlines (lanes x, 0, y, z) |
| `collobj_set_object_aligned` | `0x6b020` BoundingInfo::setObjectAligned | BoundingInfo::setObjectAligned (Xbox 0x6b020, then the box and radii 0x6a9d0) |
| `collobj_set_axis_aligned` | `0x6a1f0` BoundingInfo::setAxisAligned |  |

### controller.c

| Function | Original | What it does |
|---|---|---|
| `state_limit` *(file)* |  |  |
| `brain_ctrl_init` |  |  |
| `brain_ctrl_set_machine` |  |  |
| `brain_ctrl_update` |  |  |
| `brain_ctrl_input` |  |  |
| `brain_ctrl_clear_input` |  |  |
| `brain_ctrl_test_input` |  |  |

### crowds.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `mat_identity` *(file)* |  |  |
| `mat_translate` *(file)* | `0x1ff40` | m = m T(x, y, z) (0x1ff40 / 0x2b840 |
| `mat_rotate` *(file)* | `0x25800` ClMatrix::rotate | m = m R(x, y, z) (ClMatrix::rotate 0x25800 |
| `bound_construct` *(file)* |  |  |
| `bound_axis_aligned` *(file)* |  |  |
| `instance_box` *(file)* |  | the box round a position |
| `instance_move` *(file)* |  | the instance moved by the figure's root movement |
| `take_root_motion` *(file)* |  | the figure's root movement since the last call, cleared (+0x540 .. +0x54c) |
| `crowd_manager_init` | `0x8d800` |  |
| `add_instance` *(file)* | `0x8db80` ClAnimation::addInstance |  |
| `crowd_add` |  |  |
| `find_asset` *(file)* |  | the last asset of the tag with that name (CYoGameData's lists are filled newest first) |
| `crowd_record_matrix` |  |  |
| `crowd_create` | `0xf4fa0` |  |
| `crowd_manager_tick` | `0x8d860` |  |

### damage_services.c

| Function | Original | What it does |
|---|---|---|
| `dmg_head` *(file)* |  |  |
| `mark_dead` *(file)* |  |  |
| `take_damage` *(file)* |  |  |
| `end_pair` *(file)* |  | the live requests of `s` for this master / other pair are ended (die condition 1 spared) |
| `damage_create` | `0x252a20` |  |
| `damage_handle` | `0xb8a10` |  |
| `radius_damage_create` |  |  |
| `radius_damage_end` | `0x2526e0` |  |
| `radius_damage_handle` | `0xb8ae0` |  |
| `helms_deep_damage_create` |  |  |
| `helms_deep_damage_detection` |  | enable / disableDamageDetection |
| `helms_deep_damage_handle` | `0xb8c50` |  |
| `gradual_burn_create` | `0x2520a0` |  |
| `gradual_burn_handle` | `0xb89a0` |  |
| `damage_services_register` |  |  |

### decals.c

| Function | Original | What it does |
|---|---|---|
| `decals_reset` |  |  |
| `decal_add` |  |  |
| `decals_tick` |  |  |

### encounter.c

| Function | Original | What it does |
|---|---|---|
| `input` *(file)* |  |  |
| `encounter_init` | `0x278780` |  |
| `encounter_is_player_attacker` | `0x57680` |  |
| `encounter_is_engager` | `0x576a0` |  |
| `gather_actor` *(file)* |  |  |
| `near_player` *(file)* |  | closer to the player than the player body's range_far |
| `gather_prop` *(file)* |  |  |
| `encounter_gather_actors` | `0x5a450` |  |
| `append` *(file)* |  |  |
| `encounter_pick_targets` | `0x5a920` |  |
| `heading_x87` *(file)* | `0x189f0` | Xbox 0x189f0 (b = -dx, a = dy) |
| `remove_attacker` *(file)* |  |  |
| `encounter_player_engage` | `0x59140` |  |
| `camera_touch` *(file)* |  |  |
| `encounter_build_camera_engagers` | `0x576d0` |  |
| `encounter_update` | `0x5aac0` |  |

### events.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `b_trigger` *(file)* |  |  |
| `b_get_position` *(file)* |  |  |
| `set_active_all` *(file)* |  |  |
| `b_activate` *(file)* |  |  |
| `b_deactivate` *(file)* |  |  |
| `wait_common` *(file)* |  |  |
| `b_wait` *(file)* |  |  |
| `b_mission_time_wait` *(file)* |  |  |
| `b_get_global` *(file)* |  |  |
| `b_bump` *(file)* |  |  |
| `heading_common` *(file)* |  |  |
| `b_lock_heading` *(file)* |  |  |
| `b_unlock_heading` *(file)* |  |  |
| `b_nothing` *(file)* |  |  |
| `named` *(file)* |  |  |
| `b_get_rotation` *(file)* |  |  |
| `b_get_heading_obj2obj` *(file)* |  |  |
| `b_random` *(file)* |  |  |
| `b_set_render_offset` *(file)* |  |  |
| `b_set_alpha` *(file)* |  |  |
| `b_set_renderable` *(file)* |  |  |
| `b_set_invisible` *(file)* |  |  |
| `b_alpha_fade` *(file)* | `0x1ed660` wAlphaFade | wAlphaFade 0x1ed660 |
| `event_bindings_install` |  |  |

### flocks.c

| Function | Original | What it does |
|---|---|---|
| `rnd` *(file)* | `0xf8980` | SfRandf (Xbox 0xf8980) |
| `ftol16` *(file)* |  |  |
| `sse_len` *(file)* |  |  |
| `cap` *(file)* | `0x89e00` |  |
| `scale_to` *(file)* |  |  |
| `wall` *(file)* |  | one axis of the wall push |
| `flocker_set_state` | `0x89ad0` |  |
| `flocker_tick` |  |  |
| `flocker_init` | `0x899b0` |  |
| `flocker_place` | `0x89b60` |  |
| `flock_manager_init` | `0x89bf0` |  |
| `flock_manager_reset` | `0x89c60` |  |
| `flock_request` | `0x89cb0` |  |
| `flock_add_actor` | `0x89d50` |  |
| `flock_manager_update` | `0x8c340` |  |

### fx_services.c

| Function | Original | What it does |
|---|---|---|
| `head` *(file)* |  |  |
| `heat_haze_create` | `0xbf000` |  |
| `sparks_create` |  |  |
| `light_glow_create` | `0xbf650` |  |
| `heat_haze_handle` | `0xbf160` |  |
| `light_glow_handle` | `0xbf6a0` |  |
| `transform_coord` *(file)* | `0xff13d` | D3DXVec3TransformCoord (0x257b0 -> 0xff13d) |
| `dot3` *(file)* | `0x1d800` |  |
| `sparks_handle` | `0xbf260` |  |
| `fx_services_register` |  |  |

### game_links.c

| Function | Original | What it does |
|---|---|---|
| `pfx_of` *(file)* |  |  |
| `put_on_bone` *(file)* | `0x86030` | 0x86030 on a particle object |
| `effect_on_bone` *(file)* |  |  |
| `off_bone` *(file)* | `0x860c0` |  |
| `parent_sector` *(file)* |  |  |
| `in_linked` *(file)* |  |  |
| `shot_landed` *(file)* | `0xc7160` MessageManager::ProjectileLanded |  |
| `hit_spark` *(file)* |  |  |
| `hit_blood` *(file)* |  |  |
| `hero_is` *(file)* |  |  |
| `brain_busy` *(file)* |  |  |
| `stuck_on` *(file)* |  |  |
| `pin` *(file)* |  |  |
| `knockback` *(file)* |  |  |
| `shield_alight` *(file)* | `0x83ff0` | a burning (or other) shot in the shield |
| `carried` *(file)* |  | a character shot in by a spawner |
| `carry_start` *(file)* |  |  |
| `carry_end` *(file)* |  |  |
| `shot_in_body` *(file)* |  | what it hits with |
| `shot_off` *(file)* |  |  |
| `shot_trail` *(file)* | `0xdb48f` | the hero's shots draw a line behind them (0xdb48f) |
| `swing_trail` *(file)* |  |  |
| `faced` *(file)* |  | whom the player faces (its brain's target, an actor), for the tutorial |
| `faced_kind` *(file)* |  |  |
| `faced_state` *(file)* |  |  |
| `shot_particle` *(file)* |  |  |
| `shot_particle_gen` *(file)* |  |  |
| `shot_particle_follow` *(file)* |  |  |
| `shot_particle_stop` *(file)* |  |  |
| `sound_pitch` *(file)* |  |  |
| `shake_now` *(file)* |  |  |
| `anim_shake` *(file)* | `0x85340` | an animation's shake (CActor's HandleMessage 0x85340, data 3) |
| `shot_shake` *(file)* | `0xd6260` | a shot's own (0xd6260 |
| `boulder_crush` *(file)* |  | a rolling boulder |
| `boulder_break` *(file)* |  |  |
| `warn_warg` *(file)* | `0xdb150` | a shot about to reach the warg it was aimed at, while it blocks or is stunned (0xdb150) |
| `trigger_occupy` *(file)* | `0x93870` ClTriggerManager::update |  |
| `occupant_shape` *(file)* | `0x5c280` | CreateOccupiedOverlay's look at an occupant (0x5c280) |
| `flock_anim` *(file)* | `0x86580` |  |
| `hero_hp` *(file)* |  |  |
| `hero_max_hp` *(file)* |  |  |
| `hero_set_hp` *(file)* |  |  |
| `hero_add_hp` *(file)* |  |  |
| `hero_arrows` *(file)* |  |  |
| `take_damage` *(file)* |  |  |
| `sfx_at` *(file)* |  |  |
| `flame_start` *(file)* |  |  |
| `flame_stop` *(file)* |  |  |
| `breath` *(file)* |  |  |
| `bone_particle` *(file)* |  |  |
| `at_particle` *(file)* |  |  |
| `attachment_ressurect` *(file)* |  | what hangs on it comes back with it |
| `particle_kill` *(file)* |  |  |
| `get_orientation` *(file)* |  | CAnimObj |
| `set_orientation` *(file)* |  |  |
| `set_ctl_facing` *(file)* |  |  |
| `newest` *(file)* |  |  |
| `total_time` *(file)* |  |  |
| `time_left` *(file)* |  |  |
| `current_motion` *(file)* |  | CActor's movement request (+0x160) |
| `sparks_sfx` *(file)* |  |  |
| `pickup_particle` *(file)* |  |  |
| `pickup_particle_end` *(file)* |  |  |
| `sfx_flat` *(file)* |  |  |
| `sfx_forced` *(file)* |  |  |
| `trigger_move` *(file)* | `0xb1236` | SetBlast's trigger (0xb1236 / 0xb123c) |
| `hero_pfx` *(file)* |  |  |
| `hero_pfx_attach` *(file)* |  |  |
| `hero_bone` *(file)* | `0x26290` |  |
| `hero_pfx_alive` *(file)* |  |  |
| `head_bounds_point` *(file)* |  | an object's bounding centre (its BoundingInfo, vtable +0x84, +0xe0) |
| `head_target` *(file)* | `0x81cc0` CActor::getHeadTargetPos |  |
| `other_trigger_check` *(file)* |  | the trigger walk's other types (CActor's is objects.c's), vtable +0x50 |
| `proj_slot_init` *(file)* | `0xd4d40` | a projectile's pool slot taken again (Init 0xd4d40) |
| `burst_one` *(file)* |  |  |
| `burst_ignite` *(file)* |  |  |
| `hero_pfx_shift` *(file)* | `0x9bfd0` | UpdatePerfectPfx's last step (0x9bfd0, loc_9c0f1 / loc_9c1f1) for each perfect-weapon glow |
| `hero_pfx_place` *(file)* | `0x97e60` | drawTargetSymbol's light bulb put on its target (0x97e60) |
| `arg_obj` *(file)* |  |  |
| `b_attach_pfx_to_bone` *(file)* | `0xb2e70` wAttachPFXToBone *(PS2 symbol)* |  |
| `b_detach_pfx_from_bone` *(file)* | `0xb30f0` wDetachPFXFromBone *(PS2 symbol)* |  |
| `b_start_player_weapon_pfx` *(file)* | `0xb2930` wStartPlayerWeaponPfx *(PS2 symbol)* |  |
| `b_stop_player_weapon_pfx` *(file)* | `0xb29f0` wStopPlayerWeaponPfx *(PS2 symbol)* |  |
| `game_links_install` |  | (effect (+0x304) is what DetachPFXFromBone looks for |

### gamedata.c

| Function | Original | What it does |
|---|---|---|
| `cg` *(file)* |  | the bytes at Xbox address `va` .. va + n inside sCurrentGameData, or NULL |
| `cg_rd32` *(file)* |  |  |
| `cg_wr32` *(file)* |  |  |
| `cg_rd8` *(file)* |  |  |
| `cg_wr8` *(file)* |  |  |
| `ftol` *(file)* | `0xff7bc` | x87 fistp after a chop (the CRT's _ftol 0xff7bc) |
| `sg` *(file)* |  |  |
| `sg_rd32` *(file)* |  |  |
| `sg_wr32` *(file)* |  |  |
| `sg_rd8` *(file)* |  |  |
| `sg_wr8` *(file)* |  |  |
| `savegame_slot` | `0xd1010` |  |
| `savegame_set_valid` | `0xd0cd0` |  |
| `fnv1a` *(file)* |  |  |
| `put32` *(file)* |  |  |
| `get32` *(file)* |  |  |
| `save_name` *(file)* |  |  |
| `savegame_write` |  |  |
| `savegame_read` |  |  |
| `savegame_read_all` |  |  |
| `savegame_delete` |  |  |
| `sg_complete` *(file)* | `0xd0cf0` |  |
| `sg_score` *(file)* | `0xd0da0` |  |
| `sg_ability` *(file)* | `0xd0e40` |  |
| `gcfg_set_mission_file` | `0xd1c00` |  |
| `gcfg_construct` | `0xd29d0` | ClGameConfig's constructor |
| `gcfg_init_curr_game_data` | `0xd1c10` ClGameConfig::initCurrGameData *(PS2 symbol)* |  |
| `gcfg_keep` |  |  |
| `gcfg_put_back` |  |  |
| `gcfg_max_curr_game_data` | `0xd1f30` |  |
| `gcfg_load_slot` | `0xd2000` |  |
| `gcfg_save_slot` | `0xd2130` |  |
| `gcfg_set_save_game_time` | `0xd2250` |  |
| `gcfg_controller_config` | `0xd2350` |  |
| `gcfg_set_controller_config` | `0xd2360` |  |
| `gcfg_difficulty` | `0xd2390` |  |
| `gcfg_set_difficulty` | `0xd2380` |  |
| `gcfg_impossible` |  |  |
| `gcfg_impossible_kept` |  |  |
| `gcfg_set_impossible` |  |  |
| `gcfg_difficulty_choice` |  |  |
| `gcfg_set_difficulty_choice` |  |  |
| `gcfg_impossible_blow` |  | a blow of dmg on a hero with health h of most |
| `gcfg_good_guy_mult` | `0xd23a0` |  |
| `gcfg_bad_guy_mult` | `0xd23b0` |  |
| `complete_va` *(file)* |  |  |
| `grade_va` *(file)* |  |  |
| `gcfg_set_max_unlocked_mission` | `0xd23c0` |  |
| `gcfg_mission_complete` | `0xd2420` |  |
| `gcfg_mission_grade` | `0xd2440` |  |
| `gcfg_set_mission_complete` | `0xd2a30` |  |
| `gcfg_calculate_grade` | `0xd2920` |  |
| `gcfg_commit` | `0xd2b90` |  |
| `gcfg_clear_respawn` | `0xd2490` |  |
| `gcfg_set_respawn` | `0xd24f0` |  |
| `gcfg_clip_planes` | `0xd2520` |  |
| `fmv_index` *(file)* |  |  |
| `gcfg_fmv_played_state` | `0xd2820` |  |
| `gcfg_set_fmv_played` | `0xd2840` |  |
| `gcfg_fmv_played` | `0xd28a0` |  |
| `gcfg_stills_index` | `0xd2900` |  |
| `gcfg_set_stills_index` | `0xd2910` |  |

### gamedb.c

| Function | Original | What it does |
|---|---|---|
| `w32` *(file)* |  |  |
| `wf` *(file)* |  |  |
| `enemy_init` *(file)* | `0x6cb00` |  |
| `weapon_init` *(file)* | `0x6ddc0` |  |
| `blast_init` *(file)* | `0x6c1c0` |  |
| `linked_init` *(file)* | `0x6d1c0` |  |
| `projectile_init` *(file)* | `0x6d6d0` |  |
| `pickup_init` *(file)* | `0x6d460` |  |
| `upgrade_init` *(file)* | `0x6d950` |  |
| `gamedb_tag` |  |  |
| `gamedb_record_size` |  |  |
| `gamedb_hash` |  |  |
| `rd32` *(file)* |  |  |
| `find` *(file)* |  | the field's value in a record of n {hash, value} pairs |
| `atoi_game` *(file)* | `0x100231` |  |
| `parse_anims` *(file)* |  | FROM_ANIM_ID: the numbers go to +0x38, +0x3c, ... with no limit - past 8 they run over the record's later fields and on into the next record (cut ... |
| `gamedb_load` |  |  |
| `gamedb_initialize` |  |  |
| `gamedb_free` |  |  |
| `find_record` *(file)* |  |  |
| `enemy_db_record` | `0x22c3d0` |  |
| `weapon_db_record` | `0x242880` |  |
| `upgrade_db_record` | `0x6d910` ClUpgradeDB::getUpgradeRecord *(PS2 symbol)* |  |
| `pickup_db_record` | `0x6d420` |  |
| `blast_db_record` | `0x6c180` |  |
| `projectile_db_record` | `0x6d690` |  |
| `enemy_db_bytes` |  |  |
| `gamedb_load_bundle` |  |  |

### gameobj.c

| Function | Original | What it does |
|---|---|---|
| `gameobj_init_fields` |  |  |
| `gameobj_init` |  |  |
| `gameobj_apply_damage` |  |  |
| `obj_apply_damage` |  |  |
| `gameobj_die` |  |  |
| `obj_die` |  |  |
| `gameobj_ressurect` |  |  |
| `gameobj_set_active` |  |  |
| `remove_reqs_with_master` *(file)* | `0xc7970` Service::RemoveReqsWithMaster |  |
| `gameobj_handle_message` |  |  |

### gradual_burn.c

| Function | Original | What it does |
|---|---|---|
| `actor_begin_gradual_burn` |  |  |
| `flame` *(file)* |  |  |
| `light` *(file)* |  | flames on bones burn_lit .. burn_lit + n - 1 |
| `actor_update_gradual_burn` |  |  |
| `actor_end_gradual_burn` |  |  |
| `actor_electrify` | `0x825c0` |  |

### heroes.c

| Function | Original | What it does |
|---|---|---|
| `heroes_title` |  |  |
| `heroes_cast` |  |  |
| `heroes_shot` |  | (as the mod |
| `heroes_extra` |  |  |
| `heroes_playing` |  | (Versus |
| `heroes_variant` |  | (as the mod |
| `heroes_open` |  |  |
| `take` *(file)* |  |  |
| `give` *(file)* |  |  |
| `fresh` *(file)* |  | a new hero |
| `load` *(file)* |  | HEROES.SAV: "LHR1", the size of a record, then for each extra hero his name (16 bytes), whether he has records, and them |
| `heroes_keep` |  |  |
| `slot` *(file)* |  |  |
| `heroes_switch` |  |  |
| `heroes_forget` |  | tests |
| `heroes_save_begin` |  | a saved game holds Isildur's |
| `heroes_save_end` |  |  |
| `heroes_reset` |  | a game is loaded or begun |

### item_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `resolve_type` *(file)* |  | a pickup class (10-13) resolved for the player now |
| `gameobj_drop_pickup` | `0x8cad0` |  |
| `b_spawn_pickup` *(file)* | `0xac830` wSpawnPickup *(PS2 symbol)* |  |
| `b_drop_pickup` *(file)* | `0xac2c0` wDropPickup *(PS2 symbol)* |  |
| `b_hand_placed_pickup` *(file)* | `0xafd80` wHandPlacePickup *(PS2 symbol)* |  |
| `b_player_needs_pickup` *(file)* | `0xa8870` wPlayerNeedsPickup *(PS2 symbol)* |  |
| `blast_particle` *(file)* |  |  |
| `b_set_blast` *(file)* | `0xb10d0` wSetBlast *(PS2 symbol)* |  |
| `b_set_blast_throw_params` *(file)* | `0xad590` wSetBlastThrowParams *(PS2 symbol)* |  |
| `item_bindings_install` |  |  |

### level_heap.c

| Function | Original | What it does |
|---|---|---|
| `level_alloc` |  |  |
| `level_heap_free` |  |  |
| `level_heap_reset` |  |  |
| `level_heap_stats` |  |  |

### levelobjs.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `rec_data` *(file)* |  |  |
| `find_asset` *(file)* | `0x2784` | CYoGameData's asset lists (+0x2784) |
| `script_kind_alloc` *(file)* | `0x97620` | CEngineObj's and ClScriptObj's constructors (0x97620 / 0xbf8e0), then the kind's bits |
| `lookat_update` *(file)* | `0x8e0c0` | Update (0x8e0c0) |
| `lookat_of` |  |  |
| `lookat_create` | `0xf1f40` |  |
| `lookat_setup` | `0x8e0a0` | wSetupLookAt's work (0x8e0a0 + the two fields) |
| `lookat_radius` *(file)* |  |  |
| `cine_obj_of` |  |  |
| `cine_of` *(file)* |  |  |
| `cinematic_create` | `0xf5810` |  |
| `level_preload_start_cinematic` | `0xf2630` |  |
| `level_play_start_cinematic` | `0xf2640` |  |
| `len3` *(file)* | `0xc5570` | ClSoundPathObj's Update (0xc5570) and its path helper (the {points, count} view at 0xc44c0 |
| `dot3s` *(file)* |  |  |
| `fsub` *(file)* |  |  |
| `acos_x87` *(file)* | `0xff834` | the C library's acos (0xff834), x87 form |
| `path_pt` *(file)* |  |  |
| `line_dist` *(file)* | `0xc4990` |  |
| `path_project` *(file)* | `0xc4aa0` |  |
| `path_bend` *(file)* | `0xc44d0` |  |
| `path_nearest` *(file)* | `0xc50f0` |  |
| `sound_path_update` *(file)* | `0xc5570` | Update (0xc5570) |
| `sound_path_nearest` |  | for the tests |
| `patrol_path_of` |  |  |
| `sound_path_of` |  |  |
| `path_alloc` *(file)* |  | the patrol path's constructor sets every point to (0, 0, 0, 1) |
| `path_add` *(file)* | `0x8ed10` |  |
| `patrol_path_create` | `0xf1ce0` |  |
| `sound_path_create` | `0xf1d80` |  |
| `sound_path_toggle` | `0xc54a0` |  |
| `music_change_create` | `0xf1e90` |  |
| `effect_of` |  |  |
| `effect_create` | `0xf4dd0` |  |
| `sector_on` *(file)* |  |  |
| `coll_plane_init` *(file)* | `0x895e0` | Init (0x895e0) |
| `coll_plane_update` *(file)* | `0x89930` | Update (0x89930) |
| `coll_plane_of` |  |  |
| `coll_plane_create` | `0xf1ff0` |  |
| `light_create` | `0xf2810` |  |
| `level_objects_reset` |  |  |
| `arg_str` *(file)* |  |  |
| `b_setup_lookat` *(file)* | `0xad450` wSetupLookAt *(PS2 symbol)* | SetupLookAt (276, 0xad450) |
| `b_toggle_sound_path` *(file)* | `0xb3d30` wSndToggleSoundPath *(PS2 symbol)* | ToggleSoundPath (108, 0xb3d30) |
| `brain_goto` *(file)* | `0x53c50` CBrain::Goto | CBrain::Goto (0x53c50, through EventManager::EventGoto 0xc61d0) |
| `motion_follow` *(file)* | `0xc2940` MotionManager::Follow |  |
| `b_object_goto` *(file)* | `0xa5240` wEventObjectGoto *(PS2 symbol)* | ObjectGoto (18, 0xa5240) |
| `b_patrol_to_next_point` *(file)* | `0xac150` wPatrolToNextPoint *(PS2 symbol)* | PatrolToNextPoint (186, 0xac150) |
| `level_objects_bindings_install` |  |  |

### linked.c

| Function | Original | What it does |
|---|---|---|
| `linked_record` | `0x6d150` |  |
| `state_in_window` *(file)* |  |  |
| `in_window` *(file)* | `0x28d50` |  |
| `time_in` *(file)* | `0x28f60` |  |
| `faces` *(file)* |  | is the way `h` between the two limits (angles |
| `ground` *(file)* |  | the ground within 6 above or below |
| `way_free` *(file)* | `0x266a0` | half of 0x266a0 |
| `place` *(file)* |  | the place `by` from p along the way from q to p |
| `linked_can_start` | `0x26d20` |  |
| `linked_play` | `0x27600` |  |
| `linked_start` | `0x81330` |  |

### look_bindings.c

| Function | Original | What it does |
|---|---|---|
| `look_frame_start` |  |  |
| `look_add_haze` |  |  |
| `look_add_glow` |  |  |
| `one_number` *(file)* |  |  |
| `object` *(file)* |  |  |
| `b_rain_radius` *(file)* |  |  |
| `b_rain_rate` *(file)* |  |  |
| `b_rain_speed` *(file)* |  |  |
| `b_rain_alpha` *(file)* |  |  |
| `b_trail_enable` *(file)* |  |  |
| `b_enable_burn` *(file)* |  | EnableGradualBurn(any object, the one that burns) |
| `b_end_burn` *(file)* |  |  |
| `b_shimmer` *(file)* |  | ToggleShimmer(object, on) |
| `b_reflection` *(file)* |  | SetReflectionParams(the floor's height, on) |
| `b_light_glow` *(file)* |  | LightGlowEffect(object, x, y, z, size, perspective, which of its pictures) |
| `b_set_decal` *(file)* |  | SetDecal(object, picture, size, seconds as it is, seconds of fading) |
| `look_level_start` |  |  |
| `look_bindings_install` |  |  |

### machine.c

| Function | Original | What it does |
|---|---|---|
| `rule_emit` *(file)* |  |  |
| `parse_input` *(file)* |  |  |
| `rule_parse` *(file)* |  |  |
| `branch_new` *(file)* |  |  |
| `branch_add` *(file)* |  |  |
| `rule_new` *(file)* |  |  |
| `anim_add_conditional` *(file)* |  |  |
| `anim_add_general_rule` *(file)* |  |  |
| `anim_set_transition` *(file)* |  |  |
| `anim_add_transition` *(file)* |  |  |
| `anim_add_state` *(file)* |  |  |
| `anim_add_mask` *(file)* |  |  |
| `brain_add_conditional` *(file)* |  |  |
| `brain_add_state` *(file)* |  |  |
| `brain_add_mask` *(file)* |  |  |
| `anim_init` *(file)* |  |  |
| `brain_init` *(file)* |  |  |
| `anim_machine_create` |  |  |
| `brain_machine_create` |  |  |
| `machine_managers_reset` |  |  |
| `machine_init_all` |  |  |
| `script_verify_num_args` |  |  |
| `script_verify_arg_type` |  |  |
| `f2u` *(file)* |  | the bindings' float -> unsigned conversion |
| `b_anim_add_rule` *(file)* |  |  |
| `b_brain_add_rule` *(file)* |  |  |
| `b_anim_add_state` *(file)* |  |  |
| `b_brain_add_state` *(file)* |  |  |
| `b_anim_add_transition` *(file)* |  |  |
| `create_mask` *(file)* |  |  |
| `b_anim_mask` *(file)* |  |  |
| `b_brain_mask` *(file)* |  |  |
| `b_anim_create_mask` *(file)* |  |  |
| `b_anim_create_excl` *(file)* |  |  |
| `b_brain_create_mask` *(file)* |  |  |
| `b_brain_create_excl` *(file)* |  |  |
| `b_brain_add_branch` *(file)* |  |  |
| `b_anim_add_branch` *(file)* |  |  |
| `b_anim_add_general_rule` *(file)* |  |  |
| `b_anim_add_default_transition` *(file)* |  |  |
| `machine_bindings_install` |  |  |

### machine_eval.c

| Function | Original | What it does |
|---|---|---|
| `sf_randf` |  |  |
| `rule_byte` *(file)* |  |  |
| `input_bit` *(file)* |  |  |
| `eval_and_like` *(file)* |  | AND groups '[' ... ']' and NOT groups '<' ... '>' run the same loop |
| `eval_and` *(file)* |  |  |
| `eval_not` *(file)* |  |  |
| `eval_or` *(file)* |  |  |
| `branch_pick` *(file)* |  |  |
| `rule_evaluate` |  |  |
| `rule_applies` *(file)* |  |  |
| `anim_change_state_callbacks` |  |  |
| `anim_evaluate_state_rules` |  |  |
| `anim_evaluate_general_rules` |  |  |
| `brain_evaluate` |  |  |

### message.c

| Function | Original | What it does |
|---|---|---|
| `msg_reset` |  |  |
| `msg_alloc` |  |  |
| `msg_defer` |  |  |
| `msg_defer_simple` |  |  |
| `msg_defer_frame` |  |  |
| `msg_sort_next_frame` |  |  |
| `msg_trigger` |  |  |
| `deliver` *(file)* |  |  |
| `msg_handle_deferred` |  |  |
| `msg_handle_now` |  |  |
| `msg_attachment_update` |  |  |
| `msg_collided` |  |  |
| `msg_collided_occupant` |  |  |
| `msg_collided_pathroom` |  |  |
| `msg_anim_state_callback` |  |  |

### music.c

| Function | Original | What it does |
|---|---|---|
| `same` *(file)* |  |  |
| `copy_name` *(file)* |  | (names are cut at 63) |
| `name_part` *(file)* |  | "<name>_<part>" |
| `upper` *(file)* | `0x107e70` | _strupr 0x107e70 |
| `xbe_off` *(file)* |  |  |
| `xbe_u32` *(file)* |  |  |
| `music_load_timing_xbe` |  |  |
| `find_timing` *(file)* | `0xe9f60` |  |
| `stop_handle` *(file)* | `0xebc60` |  |
| `stream_name` *(file)* |  |  |
| `start_side` *(file)* | `0xebf10` |  |
| `clear_timing` *(file)* |  |  |
| `start` *(file)* | `0xedaa0` |  |
| `set_cur` *(file)* | `0xebb30` |  |
| `reset_next` *(file)* |  |  |
| `promote` *(file)* | `0xeb8b0` |  |
| `strip_part` *(file)* |  |  |
| `play` *(file)* | `0xee310` |  |
| `play_at_cue` *(file)* | `0xee8b0` |  |
| `stop_deck` *(file)* | `0xebde0` |  |
| `fade` *(file)* |  |  |
| `mb` *(file)* |  |  |
| `stream_level` *(file)* | `0xeb280` |  |
| `set_level1` *(file)* |  |  |
| `set_source_levels` *(file)* | `0xea250` |  |
| `side_levels` *(file)* |  |  |
| `vo_cut` *(file)* |  | the voice-over cut |
| `levels` *(file)* | `0xecb90` | 0xecb90 (and the end of 0xed960) |
| `cue_timer` *(file)* | `0xeeac0` |  |
| `track_fade` *(file)* | `0xea0a0` | the track volumes' fades (0xea0a0) |
| `music_tick` |  |  |
| `music_check_ended` |  | XACT's "cue stopped" notifications (in ClSound::tick) |
| `strip_spaces` *(file)* |  |  |
| `tracks_to_full` *(file)* | `0xea210` | 0xea210 / 0xea230 (0.75, 1) |
| `music_play` | `0xc31c0` ClGameSound::playStream *(PS2 symbol)* |  |
| `music_play_death` | `0xc38a0` |  |
| `music_end` | `0xc3030` |  |
| `music_oneshot` | `0xc3ac0` playStreamingOneshot | playStreamingOneshot 0xc3ac0 |
| `music_stop_speech` |  |  |
| `music_oneshot_playing` | `0xc3b50` |  |
| `music_bard_load` | `0xc3b60` loadBardStream | loadBardStream 0xc3b60 / playBardStream 0xc3560 |
| `music_bard_play` |  |  |
| `track_volume` *(file)* | `0xea3d0` |  |
| `music_set_track_volume` | `0xc3930` |  |
| `music_bank_ready` | `0xec940` |  |
| `music_init` |  |  |
| `sound_load_echoes_xbe` |  |  |

### objects.c

| Function | Original | What it does |
|---|---|---|
| `world_reset` |  |  |
| `world_register` |  |  |
| `world_unregister` | `0x198d0` | CYoGameData's removal (Xbox 0x198d0, with the table's 0x197b0) |
| `world_get_obj` |  |  |
| `get_obj` |  |  |
| `world_row` |  |  |
| `world_foreach` |  | A level has about a thousand objects, most of them doing nothing, and each lies somewhere else in the memory |
| `rd32` *(file)* |  |  |
| `flock_create` *(file)* | `0xf5a70` createFlockerObj | createFlockerObj (0xf5a70) |
| `world_clone_object` |  | (the second hero's weapons) a copy of a level object |
| `world_load_object` |  |  |
| `init_one` *(file)* |  | the init walk at the end of parseBFFEntries (PS2 0x10eff0) |
| `world_unload_level` |  |  |
| `world_load_level` |  |  |
| `update_one` *(file)* |  |  |
| `check_triggers` *(file)* | `0x801a0` | CActor's vtable +0x50 (Xbox 0x801a0 |
| `world_update` |  |  |

### pathmap.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `pathmap_reset` |  |  |
| `pathmap_free` |  |  |
| `door_init_triangles` *(file)* |  | CPathDoor's 4 triangles |
| `pathmap_build` | `0x5dc10` | BuildPathRooms (PS2 0x14ac40, Xbox 0x5dc10) |
| `pathmap_get_room` |  |  |
| `pathmap_which_room` |  |  |
| `pathmap_clear_occupants` |  | the original walks rooms + 1 slots |
| `room_good` |  |  |
| `room_point_in` |  |  |
| `room_occupied_by` |  |  |
| `room_unoccupy` |  |  |
| `room_occupy` |  | OccupyTile |
| `weight_of` *(file)* |  |  |
| `cell_byte` *(file)* |  | a cell byte |
| `room_weight` |  |  |
| `room_move` |  |  |
| `NAME` *(file)* |  |  |
| `room_tiles_between` |  |  |
| `step_dir` *(file)* |  | the direction of the step from one tile of a list to the next |
| `first_wall` *(file)* |  | walk a tile list until a wall |
| `tile_centre` *(file)* |  | the centre of a tile, room-local |
| `room_clear_to_tile` |  |  |
| `room_clear_path` | `0x5d240` | ClearPath (PS2 0x14f6c0, Xbox 0x5d240) |
| `room_collide_line_x` |  |  |
| `room_collide_line` |  |  |
| `sse_dot3` *(file)* |  | the Xbox's single-precision SSE dot product ((x + y) + z) |
| `segment_overlap` *(file)* |  | how far a circle at (x, y) with radius rad overlaps the segment (ax, ay, az) - (bx, by, bz), clamped at 0 |
| `tile_collision_x` *(file)* |  | (the corner's overlap unrounded, as the Xbox returns it) |
| `room_tile_collision` |  |  |
| `side_overlap` *(file)* |  | the overlap with the wall on side `dir` of a tile, the circle (x, y, rad) local to the tile |
| `room_overlap` |  |  |
| `try_overlap` *(file)* |  | one overlap test of Collide |
| `room_collide_circle_x` |  |  |
| `room_collide_circle` |  |  |
| `door_collide` |  |  |
| `room_collide_doors` |  |  |
| `tile_alloc` *(file)* |  | gTilePool |
| `branch_alloc` *(file)* |  | gBranchPool (256 nodes) |
| `tile_distance` *(file)* |  | the walking cost between two tiles |
| `branch_has_tile` | `0x5c0f0` BranchNode::WeAlreadyHaveTile |  |
| `add_to_node_list` *(file)* | `0x5bc80` | AddToNodeList (PS2 0x14d940, Xbox 0x5bc80) |
| `open_step` *(file)* | `0xffff` | the step in `dir` when the tile's side is open, else 0 (0xffff at the grid's edge) |
| `knock_on_wall` *(file)* | `0x5bd70` | KnockOnWall (PS2 0x14d650, Xbox 0x5bd70) |
| `knock_and_step_back` *(file)* | `0x5bec0` | KnockOnWall from `tile`, then one step back (the Xbox helper 0x5bec0) |
| `find_a_tile` *(file)* | `0x5bf30` | FindATile (PS2 0x14d2e0, Xbox 0x5bf30) |
| `line_clear` *(file)* |  | is the line between the two points free of walls (overlay included)? |
| `relax` *(file)* | `0x5e7a0` | Relax (PS2 0x14c170, Xbox 0x5e7a0) |
| `find_path` *(file)* | `0x5e930` | FindPath (PS2 0x14c840, Xbox 0x5e930) |
| `path_reset_pools` *(file)* |  |  |
| `room_find_path` |  |  |
| `overlay_or` *(file)* |  | an overlay write |
| `overlay_mark_tiles` *(file)* |  | wall in every tile of a list on all four sides from its neighbours' view |
| `overlay_outline` *(file)* |  |  |
| `room_create_overlay` | `0x5c280` | CreateOccupiedOverlay (PS2 0x14b580, Xbox 0x5c280) |
| `pathmap_route` |  |  |

### pickup.c

| Function | Original | What it does |
|---|---|---|
| `class_update` *(file)* |  |  |
| `ftol` *(file)* | `0xff7bc` | the CRT's _ftol (0xff7bc) |
| `player_hp` *(file)* |  |  |
| `player_max_hp` *(file)* |  |  |
| `player_stats` *(file)* |  |  |
| `pickup_construct` | `0x8f3a0` |  |
| `pickup_setup` | `0x8f410` |  |
| `asset` *(file)* |  |  |
| `rd` *(file)* |  |  |
| `pickup_create` | `0xf4380` createPickup | createPickup (0xf4380) |
| `pickup_spawn` | `0x8f640` |  |
| `pickup_despawn` | `0x8f700` |  |
| `pickup_update` | `0x8f820` |  |
| `pickup_is_useful` | `0x8fb60` |  |
| `pickup_handle` | `0x8f960` |  |
| `pickup_check` | `0x8fce0` |  |
| `pickup_handle_message` | `0x8fc60` |  |
| `pickup_manager_init` | `0x8edd0` |  |
| `pickup_duration` | `0x8ee60` |  |
| `pickup_set_static_mesh` |  |  |
| `pickup_set_mesh` |  |  |
| `pickup_set_anim` |  |  |
| `pickup_set_diffuse` |  |  |
| `pickup_set_particle` |  |  |
| `pickup_add_to_free_pool` | `0x8f060` |  |
| `release` *(file)* | `0x8eeb0` | element k of the active list back to the pool (0x8eeb0) |
| `retire` *(file)* |  | despawned, out of the object lists and the scene |
| `pickup_request` | `0x8f180` |  |
| `pickup_generate` | `0x8f2e0` |  |
| `pickup_check_all` | `0x8f0a0` |  |
| `pickup_manager_update` | `0x8f230` |  |

### progression.c

| Function | Original | What it does |
|---|---|---|
| `prog_reset_tables` |  |  |
| `x87_ftol` *(file)* | `0xff7bc` | __ftol (0xff7bc) |
| `named_upgrade` *(file)* | `0x6d910` ClUpgradeDB::getUpgradeRecord | ClUpgradeDB::getUpgradeRecord (0x6d910) whose name is `name` (compared with its NUL) |
| `rd_float` *(file)* |  |  |
| `kmeter_init` | `0x9d850` ClKillMeter::init *(PS2 symbol)* |  |
| `kmeter_load_db` | `0x9d8e0` ClKillMeter::loadDB *(PS2 symbol)* |  |
| `kmeter_add` | `0x9d9d0` ClKillMeter::add *(PS2 symbol)* |  |
| `kmeter_grade_level` | `0x9da00` ClKillMeter::getKillGradeLevel *(PS2 symbol)* |  |
| `kmeter_grade` | `0x9de10` ClKillMeter::getGrade *(PS2 symbol)* |  |
| `ensure_loaded` *(file)* |  |  |
| `kmeter_decay_rate` | `0x9de60` |  |
| `kmeter_gethit_rate` | `0x9de90` |  |
| `kmeter_damage` | `0x9dec0` ClKillMeter::damage *(PS2 symbol)* |  |
| `kmeter_update` | `0x9df70` ClKillMeter::update *(PS2 symbol)* |  |
| `stats_load_db` | `0x9da50` ClPlayerStats::loadDB *(PS2 symbol)* |  |
| `dev_config` *(file)* |  |  |
| `stats_initialize` | `0x9dc30` ClPlayerStats::initialize *(PS2 symbol)* |  |
| `stats_setup` | `0x9d3d0` ClPlayerStats::setup *(PS2 symbol)* |  |
| `stats_mission_init` | `0x9d7d0` ClPlayerStats::missionInit *(PS2 symbol)* |  |
| `stats_mission_init_end` | `0x9d810` ClPlayerStats::missionInitForEndMission *(PS2 symbol)* |  |
| `stats_commit` | `0x9d6e0` ClPlayerStats::Commit *(PS2 symbol)* |  |
| `stats_level_for_experience` | `0x9d650` |  |
| `stats_experience_this_level` | `0x9d6d0` ClPlayerStats::getExperienceForThisLevel *(PS2 symbol)* |  |
| `stats_experience_next_level` | `0x9d6a0` ClPlayerStats::getExperienceForNextLevel *(PS2 symbol)* |  |
| `stats_level_experience_mult` | `0x9d830` ClPlayerStats::getLevelExperienceMultipler *(PS2 symbol)* |  |
| `stats_damage_mult` | `0x9d490` ClPlayerStats::getDamageMultiplier *(PS2 symbol)* |  |
| `player_hp` *(file)* |  |  |
| `player_max_hp` *(file)* |  |  |
| `sf_randf_x87` *(file)* | `0xf8980` | SfRandf (0xf8980) as the x87 keeps it |
| `stats_pickup_from_class` | `0x9d4c0` ClPlayerStats::getPickupFromPickupClass *(PS2 symbol)* |  |
| `stats_give_arrows` | `0x9d460` ClPlayerStats::giveArrows *(PS2 symbol)* |  |
| `stats_heal` | `0x9d400` ClPlayerStats::healDamage *(PS2 symbol)* |  |
| `stats_increment_experience` | `0x9dd90` ClPlayerStats::incrementExperience *(PS2 symbol)* |  |
| `stats_award_experience` | `0x9dde0` ClPlayerStats::awardExperience *(PS2 symbol)* |  |
| `stats_increment_max_experience` | `0x9d3e0` ClPlayerStats::incrementMaxExperience *(PS2 symbol)* |  |
| `stats_update` | `0x9e080` ClPlayerStats::update *(PS2 symbol)* |  |
| `abil_initialize` | `0x9cb90` ClPlayerAbilities::initialize *(PS2 symbol)* |  |
| `abil_mission_init` | `0x9cb70` ClPlayerAbilities::missionInit *(PS2 symbol)* |  |
| `abil_commit` | `0x9cb50` ClPlayerAbilities::Commit *(PS2 symbol)* |  |
| `abil_give` | `0x9cad0` ClPlayerAbilities::giveAbility *(PS2 symbol)* |  |
| `abil_remove` | `0x9caf0` ClPlayerAbilities::removeAbility *(PS2 symbol)* |  |
| `abil_has` | `0x9cab0` ClPlayerAbilities::hasAbility *(PS2 symbol)* |  |
| `abil_give_cheat` | `0x9cb10` ClPlayerAbilities::giveAbilityCheat *(PS2 symbol)* |  |
| `abil_remove_cheat` | `0x9cb30` ClPlayerAbilities::removeAbilityCheat *(PS2 symbol)* |  |
| `abil_kill_meter_value` | `0x9ca90` ClPlayerAbilities::getKillMeterValue *(PS2 symbol)* |  |
| `abil_update` | `0x9d3b0` |  |
| `abil_setup` | `0xe47d0` ClGameModeTest::exit *(PS2 symbol)* |  |
| `gcfg_hero` |  |  |
| `gcfg_set_hero` |  |  |
| `gcfg_in_front_end` |  |  |
| `gcfg_set_in_front_end` |  |  |
| `gcfg_set_first_time_unlocked` |  | (the Xbox writes any index |
| `gcfg_first_time_unlocked` |  |  |
| `gcfg_stats` |  | heroes are 1-4 |
| `gcfg_abilities` |  |  |
| `gcfg_set_has_ability` |  |  |
| `gcfg_has_ability` |  |  |
| `gcfg_inc_experience` |  |  |
| `gcfg_curr_level` |  |  |
| `gcfg_pre_mission_level` |  |  |
| `gcfg_begin_buying` |  |  |
| `gcfg_spendable` |  |  |
| `gcfg_spend` |  |  |
| `gcfg_return_spent` |  |  |
| `gcfg_grade_count` |  |  |
| `gcfg_mission_experience` |  |  |
| `gcfg_mission_max_experience` |  |  |
| `gcfg_mission_enemies_killed` |  |  |
| `gcfg_mission_init` |  |  |
| `gcfg_mission_init_end` |  |  |
| `gcfg_save_aragorn` |  |  |
| `gcfg_restore_aragorn` |  |  |

### proj_stick.c

| Function | Original | What it does |
|---|---|---|
| `rnd` *(file)* |  |  |
| `identity` *(file)* |  |  |
| `mul` *(file)* |  |  |
| `turn` *(file)* | `0x24030` | m x a turn about x (0x24030), y (0x2b590), z (0x2b680) |
| `move` *(file)* |  |  |
| `thrown_axe` *(file)* |  |  |
| `shot_basis` *(file)* |  | the shot's axes in the world |
| `lie` *(file)* |  | where the middle of the shot lies from the point it went in (m turned a little, off) |
| `hang` *(file)* | `0x86030` CAnimObj::attachToBone | CAnimObj::attachToBone (0x86030) for a projectile |
| `proj_body_hit` | `0xd7790` |  |
| `proj_forced_hits` | `0xdafa0` | the hero's shot against the characters ClPlayer forces the blades' box test on (0xdafa0) |
| `proj_handle_message` | `0xd4f50` |  |

### projectile.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `m_identity` *(file)* | `0x1fed0` |  |
| `m_mul_r` *(file)* | `0xff246` | m = m x r (0xff246) |
| `m_translate` *(file)* | `0x1ff40` |  |
| `m_rot_y` *(file)* | `0x2b590` |  |
| `m_rot_z` *(file)* | `0x2b680` |  |
| `transform_coord` *(file)* | `0xff13d` | D3DXVec3TransformCoord (0x257b0 -> 0xff13d) |
| `sse_len` *(file)* | `0x1cc10` | the SSE length (0x1cc10) |
| `heading_x87` *(file)* | `0x189f0` |  |
| `v4` *(file)* |  |  |
| `proj_construct` | `0xd6380` |  |
| `proj_set_alpha` | `0xd6500` |  |
| `proj_is_permanent` | `0xd5030` |  |
| `proj_reports_landing` *(file)* | `0xd5050` |  |
| `proj_setup` |  |  |
| `proj_update_launched` | `0xd6530` |  |
| `sse_dot3` *(file)* |  | the SSE dot (MOVSS / MOVHPS lanes |
| `proj_set_position` *(file)* | `0xde630` | SetPosition (vtable +0x28 = 0xde630) |
| `proj_mirror` *(file)* |  | reflect = in_dir mirrored about the normal |
| `proj_release` | `0xd5960` |  |
| `proj_unstick` | `0xd59e0` |  |
| `proj_end_flight` | `0xd5820` | the end of the flight (0xd5820) |
| `m_rot_axis_pre` *(file)* | `0x4e250` |  |
| `proj_update_deflected` | `0xd50d0` |  |
| `proj_query` *(file)* |  | a world query along a segment (ClCollision::isPointCollisionAll) |
| `proj_end_hit` *(file)* | `0xd6b40` | one end of a falling projectile against the world (0xd6b40's two halves) |
| `proj_check_deflected` | `0xd6b40` |  |
| `proj_deflect` | `0xd5a40` | off a surface (0xd5a40) |
| `proj_impact_effects` *(file)* |  | the record's impact effects at the position |
| `proj_explode` *(file)* | `0xda110` | the explosive types' impact (0xda110) |
| `proj_crt_rand` | `0x10011d` | _rand 0x10011d (also the explosions' and the sparks' sound picks |
| `is_actor` *(file)* |  |  |
| `is_warg` *(file)* | `0x86be0` | SfIsWarg 0x86be0 |
| `is_side` *(file)* |  |  |
| `is_hard` *(file)* | `0xd4ff0` |  |
| `facing` *(file)* | `0xd62f0` |  |
| `m_rot_euler` *(file)* | `0x25800` |  |
| `m_transform_sse` *(file)* | `0x2f710` | (x, y, z, 1) x m (0x2f710 |
| `proj_glance` *(file)* | `0xd5d90` |  |
| `bone_hit` *(file)* | `0xd9d80` |  |
| `proj_hit_object` *(file)* | `0xda180` | the object part of 0xda180 |
| `proj_hit` | `0xda180` |  |
| `proj_check_launched` | `0xdad20` |  |
| `proj_update` | `0xdb150` |  |
| `proj_manager_init` | `0xd4100` |  |
| `proj_create_from_record` | `0xf4800` | CreateProjectile (Xbox 0xf4800) |
| `proj_add_to_free_pool` | `0xd4140` |  |
| `elem_index` *(file)* |  |  |
| `proj_remove` | `0xd4260` |  |
| `proj_request` | `0xd4330` |  |
| `proj_kill_all` | `0xd43b0` |  |
| `proj_manager_update` | `0xd43e0` |  |
| `proj_class_update` *(file)* |  |  |
| `proj_configure` | `0xd4180` |  |
| `proj_take` *(file)* |  | the steps every fire function shares |
| `proj_place` *(file)* |  |  |
| `proj_fire` | `0xd4460` |  |
| `proj_fire_from_actor` |  |  |
| `proj_fire_with_actor` |  |  |
| `timed_velocity` *(file)* | `0xd6130` |  |
| `proj_setup_timed` |  |  |
| `proj_fire_with_blast` |  |  |
| `sf_randf_unrounded` *(file)* | `0xf8980` | SfRandf (0xf8980) as the x87 returns it |
| `ftol_trunc` *(file)* | `0xff7bc` | __ftol (0xff7bc) |
| `proj_fire_volley` |  |  |

### prop.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `is_prop` |  |  |
| `pf` *(file)* |  | the flags word |
| `pf_set` *(file)* |  |  |
| `prop_state` *(file)* |  |  |
| `static_prop_parts` |  |  |
| `static_prop_part_matrix` | `0x3d9c0` getSubObjectMatrix | getSubObjectMatrix (0x3d9c0) |
| `static_prop_bbox` | `0x3da30` getBBox | getBBox (0x3da30) |
| `static_prop_scale` |  |  |
| `vec4_transform` *(file)* | `0xff200` | D3DXVec4Transform (0xff200) |
| `prop_rebuild_matrix` *(file)* | `0x977a0` CEngineObj::SetPosition | CEngineObj::SetPosition / SetRotation as the Xbox works them (0x977a0 / 0x97860) |
| `prop_engine_set_position` *(file)* |  |  |
| `prop_engine_set_rotation` *(file)* |  |  |
| `bound_construct` *(file)* | `0x6aee0` | the constructor (0x6aee0) |
| `bound_box_from_corners` *(file)* | `0x6a9d0` | the corners' box and the two radii (0x6a9d0, the end of setObjectAligned) |
| `bound_set_object_aligned` | `0x6b020` setObjectAligned | setObjectAligned (0x6b020) |
| `bound_set_axis_aligned` | `0x6a3f0` | setAxisAligned(ClVector *) (0x6a3f0) |
| `bound_set_box` *(file)* | `0x6a1f0` | setAxisAligned(6 floats) (0x6a1f0) on a bounding info that is not the collision part's |
| `find_asset` *(file)* |  |  |
| `prop_construct` |  |  |
| `prop_create` |  |  |
| `prop_init` |  |  |
| `prop_set_position` |  |  |
| `prop_set_rotation` |  |  |
| `prop_set_active` |  |  |
| `prop_handle_message` |  |  |
| `prop_die` |  |  |
| `prop_ressurect` |  |  |
| `prop_apply_damage` |  |  |
| `prop_struck` | `0x91920` | Struck (0x91920) |
| `prop_check_breakage` | `0x91dc0` checkForBreakage | checkForBreakage (0x91dc0) |
| `prop_set_damage_state` | `0x91d40` | SetDamageState (0x91d40) |
| `prop_damage_state` |  |  |
| `prop_setup_destroyed` | `0x91bf0` setupDestroyedStaticProp | setupDestroyedStaticProp (0x91bf0) |
| `prop_update_bounding_info` | `0x91200` | UpdateBoundingInfo (0x91200) |
| `prop_end_movement_checks` | `0x90eb0` | EndMovementChecks (0x90eb0) |
| `prop_update` |  |  |
| `prop_get_sub_matrix` |  |  |
| `prop_set_sub_matrix` |  |  |
| `tetra_associate_prop` | `0xdcf10` ClTetraBody::associateProp |  |
| `tetra_update_prop` | `0xdc010` ClTetraBody::updateProp |  |
| `prop_set_enemy_db_id` |  |  |
| `prop_set_who_can_hit` |  |  |
| `prop_set_devastating_breaks` |  |  |
| `prop_set_local_damage` |  |  |

### prop_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `named_prop` *(file)* |  | the named object if it is a prop (the ClGameObj +0x124 bit 5 check the commands make) |
| `set_state` *(file)* |  |  |
| `b_set_damage_state` *(file)* | `0xab290` wSetDamageState *(PS2 symbol)* |  |
| `b_set_prop_uses_local_damage` *(file)* | `0xafae0` wSetPropUsesLocalDamage *(PS2 symbol)* |  |
| `b_get_prop_broken_state` *(file)* | `0xaf650` wGetPropBrokenState *(PS2 symbol)* |  |
| `b_set_prop_breaks_on_devastating` *(file)* | `0xa8180` wSetPropBreaksOnDevastating *(PS2 symbol)* |  |
| `b_set_who_can_hit_prop` *(file)* | `0xa8020` wSetWhoCanHitProp *(PS2 symbol)* |  |
| `turn_xyz` *(file)* | `0x24030` | the identity turned by (x, y, z) in that order (ClMatrix 0x24030 / 0x2b590 / 0x2b680 |
| `b_falling_tree_hit` *(file)* | `0xacdd0` wFallingTreeHit *(PS2 symbol)* |  |
| `prop_bindings_install` |  |  |

### scene.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `scene_init` | `0x42900` | ClData's constructor (Xbox 0x42900) |
| `scene_default_sector` |  |  |
| `force_update_sector` *(file)* |  |  |
| `fully_contained` *(file)* |  | CCollObj::fullyContained(min, max) (vtable +0x70) |
| `counts_as_actor` *(file)* |  |  |
| `find_containing` *(file)* |  | findContainingNodeRecursive |
| `refile` *(file)* | `0x42d80` | the re-filing step (Xbox 0x42d80, inlined in tick) |
| `entry_index` *(file)* |  |  |
| `store_box` *(file)* |  |  |
| `add_object` *(file)* |  |  |
| `scene_register` |  |  |
| `scene_unregister` |  |  |
| `scene_tick` |  | tick |
| `wanted_object` *(file)* |  |  |
| `penetrating_rec` *(file)* |  |  |
| `world_sphere_penetrating_object` |  |  |
| `intersection_rec` *(file)* |  |  |
| `world_sphere_intersection_object` |  |  |

### scriptobj.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `script_set_data` |  |  |
| `script_register_handlers` |  |  |
| `push_name` *(file)* |  |  |
| `script_call_event` |  |  |
| `call_event` *(file)* |  |  |
| `script_object_init` |  |  |
| `script_handle_message` *(file)* |  |  |
| `script_object_handle_message` |  |  |
| `rdf` *(file)* |  |  |
| `script_object_init_fields` |  |  |
| `script_object_create` |  |  |

### sectors.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `world_sectors_reset` |  |  |
| `portals_load` *(file)* |  |  |
| `world_sectors_load` |  |  |
| `world_show_sector` | `0x43f70` |  |
| `world_sector_visibility` |  |  |
| `world_portal_count` |  |  |
| `crosses` *(file)* |  | the line start .. start + dir through a triangle (either side), 0 <= t <= 1 (kept in world_portal_hit_t) |
| `world_portal_sector` | `0x43b00` |  |
| `project` *(file)* | `0x44ac0` | the walk of ClWorld's draw (0x44ac0) from the camera's sector |
| `world_screen_rect` |  |  |
| `portal_rect` *(file)* |  | the opening's rectangle on screen |
| `portal_planes` *(file)* |  | the opening's edge planes from the eye, the inside positive |
| `walk` *(file)* |  |  |
| `world_portal_view` |  |  |
| `world_portal_view_off` |  |  |
| `world_portal_box_seen` |  |  |
| `b_show_sector` *(file)* | `0xb4220` wSetSectorVisible *(PS2 symbol)* |  |
| `world_bindings_install` |  |  |

### service.c

| Function | Original | What it does |
|---|---|---|
| `master_active` *(file)* |  |  |
| `clear_head` *(file)* |  |  |
| `get_free_request` *(file)* |  |  |
| `service_new_request` |  |  |
| `request_is_dead` |  |  |
| `handle_one` *(file)* |  | (the port's second hero, player/second.h |
| `handle_requests` *(file)* |  |  |
| `services_handle` |  |  |
| `services_reset` |  |  |
| `services_kill_owned_by` |  |  |
| `timer_handle` *(file)* |  |  |
| `timer_create` |  |  |
| `countdown_handle` *(file)* |  |  |
| `countdown_create` |  |  |
| `countdown_pause` |  |  |
| `move_to_new` *(file)* |  |  |
| `move_to_point_create` |  |  |
| `move_to_obj_create` |  |  |
| `move_to_handle` |  |  |
| `rotate_to_create` |  |  |
| `rotate_to_handle` |  |  |
| `follow_create` |  |  |
| `follow_handle` |  |  |
| `comp_motion_handle` |  |  |
| `comp_motion_new` *(file)* |  |  |
| `motion_move` |  |  |
| `motion_bump` |  |  |
| `stop_request` *(file)* |  |  |
| `motion_stop_movement` |  |  |
| `motion_stop_all` |  |  |
| `forget_foreign` *(file)* |  |  |
| `motion_update` |  |  |
| `facez_heading` *(file)* | `0x1428c0` MotionManager::LockHeading | MotionManager::LockHeading / UnlockHeading (PS2 0x142750-0x1428c0, also EventManager::EventLockHeading / EventUnlockHeading 0x140bc0 / 0x140bd0 ... |
| `lock_fields` *(file)* |  |  |
| `motion_lock_heading` |  |  |
| `motion_lock_heading_to` |  |  |
| `motion_unlock_heading` |  |  |
| `motion_set_master` |  |  |
| `comp_rotation_handle` |  |  |
| `comp_rotation_create` |  |  |
| `translation` *(file)* |  |  |
| `shake_create` |  |  |
| `shake_handle` |  |  |
| `motion_shake` |  |  |
| `mat_mul` *(file)* |  |  |
| `axis_turn` *(file)* |  | turn by `ang` about the unit axis (x, y, z), in the original's term order |
| `rotation_and_inverse` *(file)* |  | the master's rotation (its matrix without the position) and its transpose |
| `wobble_handle` |  |  |
| `motion_wobble` |  |  |
| `translate_by` *(file)* |  |  |
| `jostle_handle` |  |  |
| `motion_jostle` |  |  |
| `alpha_fade_create` |  |  |
| `alpha_fade_handle` |  |  |
| `anim_set_facing` |  |  |
| `msg_struck_by_weapon` |  |  |
| `model_orientation_set` *(file)* |  |  |
| `throw_handle` |  |  |
| `throw_create` |  |  |
| `motion_throw` |  |  |
| `heading_to` *(file)* |  |  |
| `wrap_once` *(file)* |  |  |
| `stab_end` *(file)* |  |  |
| `get_stab_pos` |  |  |
| `player_can_steer` *(file)* |  |  |
| `camera_heading` *(file)* |  |  |
| `brain_target_of` *(file)* |  |  |
| `stab_step` *(file)* |  | the player's wanted heading during a sword stab |
| `facez_turn` *(file)* |  | turn towards the wanted heading with the speed limit `lim` |
| `facez_handle` |  |  |
| `facez_create` |  |  |
| `motion_facez` |  |  |
| `facez_stab` |  |  |
| `facez_lock_to_target` |  |  |
| `motion_stab` |  |  |
| `brain_follow_handle` |  |  |
| `brain_follow_create` |  |  |
| `services_allocate` | `0xc7b20` ServiceManager::allocateServices | ServiceManager::allocateServices (Xbox 0xc7b20), called by initAndLoad (0xf2c50) at every level start, before ResetAll |
| `services_init` |  |  |

### siege_ladder.c

| Function | Original | What it does |
|---|---|---|
| `vec_mul_matrix` *(file)* | `0xff200` | D3DXVec4Transform (0xff200 |
| `siege_ladder_init` | `0x92d20` |  |
| `siege_ladder_update_bounding_info` | `0x92df0` | UpdateBoundingInfo (0x92df0) |
| `siege_ladder_set_position` |  |  |
| `siege_ladder_update` | `0x92390` |  |
| `siege_ladder_set_active` | `0x92a60` |  |
| `siege_ladder_spawn` | `0x92a40` |  |
| `siege_ladder_status` | `0x92ce0` |  |
| `siege_ladder_view` |  |  |
| `siege_ladder_views` |  |  |

### sound.c

| Function | Original | What it does |
|---|---|---|
| `sse_dot3` *(file)* |  |  |
| `dist3` *(file)* | `0x61fb0` |  |
| `ear_dist` *(file)* |  |  |
| `normalize3` *(file)* | `0xff0c2` ClVector::normalize |  |
| `level_of` *(file)* |  | the level of a gain |
| `sound_calc3d` |  |  |
| `speaker_gains` *(file)* | `0xe95c0` |  |
| `sound_levels` | `0xe9870` |  |
| `sound_set_dfx` | `0xeafe0` |  |
| `sound_echo_send` |  | the fifth speaker level (DirectSound's mix bin 10, the I3DL2 effect) |
| `pool_release` *(file)* | `0xeb630` |  |
| `hw_of` *(file)* |  |  |
| `list_remove` *(file)* | `0xd0ab0` ClLinkedList::removeElement |  |
| `list_push_back` *(file)* | `0xd09d0` |  |
| `list_push_front` *(file)* | `0xd0a10` |  |
| `list_insert_before` *(file)* | `0xd0a50` |  |
| `log_stop` *(file)* |  |  |
| `hw_stop` *(file)* |  |  |
| `hw_status` *(file)* |  |  |
| `hw_sounding` *(file)* | `0xec520` |  |
| `sound_free_voice` | `0xecae0` |  |
| `new_uid` *(file)* | `0xe9ae0` |  |
| `sound_bank_find` | `0xeaa30` |  |
| `sound_bank_set` |  |  |
| `hw_start` *(file)* |  |  |
| `hw_release` *(file)* | `0xec590` |  |
| `play3d` *(file)* | `0xed2f0` playSfx | playSfx 0xed2f0 |
| `sound_play_3d` |  |  |
| `sound_play_sfx` |  |  |
| `sound_play_sfx_loop` |  |  |
| `play2d` *(file)* |  | the 2D sounds |
| `sound_play_2d` |  |  |
| `sound_force_2d` |  |  |
| `sound_force_2d_loop` |  |  |
| `sound_stop` | `0xed6a0` |  |
| `sound_is_playing` | `0xea390` |  |
| `sound_set_listener` | `0xea620` |  |
| `update3d` *(file)* | `0xed800` |  |
| `sound_set_ingame_volume` | `0xea550` |  |
| `sound_set_default_dropoff` | `0xea5c0` |  |
| `ingame_fade` *(file)* |  | the in-game volume's fade (in ClSound::tick) |
| `sound_tick` | `0xeec60` |  |
| `sound_init` |  |  |
| `sound_charge_start` | `0xc3f20` |  |
| `sound_charge_stop` | `0xc3700` |  |
| `sound_wade_start` | `0xc3fa0` |  |
| `sound_wade_stop` | `0xc3720` |  |
| `sound_emitter_add` | `0xc3970` ClGameSound::registerEmitter *(PS2 symbol)* |  |
| `sound_emitter_on` |  |  |
| `sound_emitter_is_on` |  |  |
| `sound_emitter_move` |  |  |
| `sound_emitters_clear` | `0xc3a10` |  |
| `sound_reset` | `0xc4010` |  |
| `sound_emitters_hold` | `0xc3520` |  |
| `sound_pause` | `0xc35b0` |  |
| `sound_resume` | `0xc35c0` |  |
| `sound_fade_to_pause` | `0xc35e0` |  |
| `sound_fade_to_resume` | `0xc3610` |  |
| `sound_pause_sfx` | `0xed720` |  |
| `sound_resume_sfx` | `0xed790` |  |
| `emitter_tick` *(file)* | `0xc37a0` |  |
| `fade_loop` *(file)* |  | a loop's fade in / out |
| `sound_game_tick` | `0xc4090` |  |
| `uid_valid` *(file)* |  |  |
| `sound_set_volume` | `0xea6a0` |  |
| `sound_set_position` | `0xea740` |  |
| `foot_kind` *(file)* | `0xc2ed0` |  |
| `material` *(file)* | `0xc2fa0` getMaterialId | getMaterialId 0xc2fa0 |
| `randd` *(file)* | `0xf8980` | SfRandf 0xf8980, unrounded |
| `pitch_between` *(file)* |  |  |
| `sound_footstep` | `0xc3c40` |  |
| `sound_shuffle` | `0xc3d80` |  |
| `sound_bodyfall` | `0xc3e50` |  |
| `sound_play_at` |  |  |
| `sound_anim_trigger` | `0x85b3e` |  |
| `bard_is_playing` | `0x239370` |  |
| `ground_material` *(file)* |  | the ground triangle's material |
| `actor_pos` *(file)* |  |  |
| `actor_trigger_sound` *(file)* |  | kind 6 |
| `sound_actor_footstep` |  |  |
| `actor_footstep` *(file)* |  | kinds 4 / 5 |
| `actor_kind7_bodyfall` *(file)* | `0xc3e50` CActor::HandleMessage | kind 7 is playBodyfall (Xbox 0xc3e50, PS2 0x1f0810), kind 8 playShuffle (0xc3d80, PS2 0x1f0af0) - the PS2's CActor::HandleMessage names them |
| `actor_kind8_shuffle` *(file)* |  |  |
| `sound_connect_hooks` |  |  |

### sound_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `bits_of` *(file)* |  |  |
| `float_of` *(file)* |  |  |
| `emitter_of` *(file)* |  |  |
| `handle_of` *(file)* |  |  |
| `nums` *(file)* |  |  |
| `b_play_sound` *(file)* | `0xb3760` wSndPlaySound *(PS2 symbol)* | PlaySound 0xb3760 |
| `b_stop_sound` *(file)* | `0xb3200` wSndStopSound *(PS2 symbol)* |  |
| `b_is_sound_playing` *(file)* | `0xb3250` wSndIsSoundPlaying *(PS2 symbol)* |  |
| `b_register_emitter` *(file)* | `0xb3ba0` wSndRegisterEmitter *(PS2 symbol)* | RegisterEmitter 0xb3ba0 |
| `b_start_emitter` *(file)* | `0xb32c0` wSndStartEmitter *(PS2 symbol)* |  |
| `b_stop_emitter` *(file)* | `0xb3310` wSndStopEmitter *(PS2 symbol)* |  |
| `b_is_emitter_playing` *(file)* | `0xb3360` wSndIsEmitterPlaying *(PS2 symbol)* |  |
| `b_set_emitter_pos` *(file)* | `0xb3e60` wSndSetEmitterPos *(PS2 symbol)* |  |
| `b_set_sfx_volume` *(file)* | `0xb3450` wSndSetSfxVolume *(PS2 symbol)* |  |
| `b_set_dfx` *(file)* | `0xb33d0` wSndSetDfx *(PS2 symbol)* |  |
| `b_set_sfx_dropoff` *(file)* | `0xb34c0` wSndSetSfxDropoff *(PS2 symbol)* |  |
| `b_play_stream` *(file)* | `0xb3510` wSndPlayStream *(PS2 symbol)* | PlayStream 0xb3510 |
| `b_set_track_volume` *(file)* | `0xb3660` wSndSetTrackVolume *(PS2 symbol)* | SetTrackVolume 0xb3660 |
| `b_play_streaming_oneshot` *(file)* | `0xb3f30` wSndPlayStreamingOneshot *(PS2 symbol)* | PlayStreamingOneshot 0xb3f30 |
| `b_release_all_music_spawners` *(file)* | `0xc3480` |  |
| `b_register_music_spawner` *(file)* | `0xb3d80` wSndRegisterMusicSpawner *(PS2 symbol)* | RegisterMusicSpawner 0xb3d80 |
| `b_play_bodyfall` *(file)* | `0xb4150` wSndPlayBodyfall *(PS2 symbol)* | PlayBodyfallSound 0xb4150 |
| `b_sword_powerup` *(file)* | `0xa7260` wStartSwordPowerupSound *(PS2 symbol)* | Start / StopSwordPowerupSound 0xa7260 / 0xa72b0 |
| `b_start_sword_powerup` *(file)* |  |  |
| `b_stop_sword_powerup` *(file)* |  |  |
| `sound_bindings_install` |  |  |

### spawner.c

| Function | Original | What it does |
|---|---|---|
| `list_remove_first` *(file)* | `0xd0990` | ClLinkedList (Xbox 0xd0990 / 0xd09d0 / 0xd0ab0) |
| `list_add_tail` *(file)* | `0xd09d0` |  |
| `list_remove` *(file)* | `0xd0ab0` |  |
| `list_clear` *(file)* |  |  |
| `rd32` *(file)* |  | the objects |
| `rdf` *(file)* |  |  |
| `spawner_construct` *(file)* |  | the constructors' defaults |
| `motion_record` *(file)* | `0x92330` | vtable +0x64 / +0x68 (0x92330 / 0x92360) |
| `motion_record_pos` *(file)* |  |  |
| `spawner_create` |  |  |
| `find_asset` *(file)* |  | the asset of `tag` named `name` (CYoGameData's lists are newest first |
| `siege_ladder_construct` *(file)* | `0x92ee0` | ClSiegeLadder's constructor (0x92ee0) on top of the spawner's |
| `siege_ladder_create` |  |  |
| `sector_on` *(file)* |  | ClSpawner |
| `spawner_scene_tick` | `0x42f40` ClSceneRegistration::tick | ClSceneRegistration::tick (0x42f40), then +0x110 bit 13 = its new sector is active |
| `spawner_init` | `0x934a0` |  |
| `spawner_update` | `0x92fe0` |  |
| `brain_set_heading` | `0x53e00` CBrain::SetHeading |  |
| `spawner_spawn` | `0x930f0` |  |
| `spawner_add_to_pool` | `0x93250` |  |
| `spawner_remove_from_pool` | `0x93320` |  |
| `spawner_obj_is_alive` | `0x93460` |  |
| `spawner_num_alive` |  |  |
| `spawner_all_dead` |  |  |
| `obj_spawn` |  |  |

### spawner_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `arg_obj` *(file)* |  |  |
| `arg_spawner` *(file)* |  |  |
| `two_names` *(file)* |  |  |
| `b_spawn_an_object` *(file)* |  |  |
| `b_add_to_spawn_pool` *(file)* |  |  |
| `b_is_spawned_guy_alive` *(file)* |  |  |
| `b_remove_from_spawn_pool` *(file)* |  |  |
| `spawner_bindings_install` |  |  |

### svc_bindings.c

| Function | Original | What it does |
|---|---|---|
| `arg_str` *(file)* |  |  |
| `euler_matrix` *(file)* | `0x25800` | 0x25800 for (0, 0, az) |
| `heading_dir` *(file)* |  | the direction (0, 1, 0) turned by `heading`: T(0, 1, 0) x R(0, 0, heading), its translation row by D3DXMatrixMultiply's SSE lanes ((a.x B0 + a.y B1) ... |
| `heading_of` *(file)* |  |  |
| `b_jostle` *(file)* | `0xa95a0` wEventJostle *(PS2 symbol)* |  |
| `b_wobble` *(file)* | `0xa9700` wEventWobble *(PS2 symbol)* |  |
| `b_heat_haze` *(file)* | `0xb1f70` wHeatHaze *(PS2 symbol)* |  |
| `b_create_timer_trigger` *(file)* | `0xa77d0` wCreateTimerTrigger *(PS2 symbol)* |  |
| `motion_rotate_to` *(file)* | `0xc2b60` MotionManager::RotateTo |  |
| `b_rot_to` *(file)* | `0xa8fc0` wEventRotTo *(PS2 symbol)* |  |
| `b_give_experience` *(file)* | `0xa88e0` wGiveExperience *(PS2 symbol)* |  |
| `b_add_to_max_experience` *(file)* | `0xa8930` wAddToMaxExperience *(PS2 symbol)* |  |
| `svc_bindings_install` |  |  |

### target.c

| Function | Original | What it does |
|---|---|---|
| `is_actor` *(file)* |  |  |
| `attack_value` *(file)* |  |  |
| `lost` *(file)* |  |  |
| `locked` *(file)* |  |  |
| `set_of` *(file)* |  |  |
| `enemy_f` *(file)* |  |  |
| `normalize_n` *(file)* | `0xff043` | the Xbox's vector normalize (D3DX style, 0xff043 2D / 0xff0c2 3D) |
| `check_matches` *(file)* |  |  |
| `weight_for` *(file)* |  |  |
| `actor_is_ally` |  |  |
| `actor_traversal_distance` |  |  |
| `td_valid_target` *(file)* | `0x56210` ClTargetDetector::ValidTarget |  |
| `brain_arbitrary_weighting` | `0x54270` CBrainTargetingInfo::GetArbitraryWeighting |  |
| `priority_target` *(file)* | `0x57820` CBrainTargetingInfo::InPriorityList | CBrainTargetingInfo::InPriorityList and the "wanted anyway" test (Xbox 0x57820) |
| `weighting_matches` *(file)* |  |  |
| `in_front_of` *(file)* | `0x57880` | is `a` within `limit` of straight ahead of `t` (heading h)? (Xbox 0x57880) |
| `is_last_player_attacker` *(file)* |  |  |
| `is_engager` *(file)* |  |  |
| `base_fitness` *(file)* | `0x57e90` |  |
| `distance_fitness` *(file)* |  |  |
| `leader_range` *(file)* | `0x56470` |  |
| `area_penalty` *(file)* | `0x56260` |  |
| `tactics_weighting` *(file)* | `0x562e0` | BasicTacticsWeighting (Xbox 0x562e0) |
| `position_weighting` *(file)* | `0x57c90` | BasicPositionWeighting (Xbox 0x57c90) |
| `apply_arbitrary` *(file)* |  | the common tail of the weightings |
| `default_char_fitness` *(file)* | `0x57f00` |  |
| `berserker_fitness` *(file)* | `0x58100` |  |
| `target_list_fitness` *(file)* | `0x58350` |  |
| `archer_fitness` *(file)* | `0x58520` |  |
| `one_v_one` *(file)* | `0x58a30` |  |
| `encounter_fitness` *(file)* | `0x58af0` |  |
| `player_fitness` *(file)* | `0x566c0` |  |
| `player_bow_fitness` *(file)* |  |  |
| `keeps_target` *(file)* | `0x56140` | the attacker keeps its present target whatever happens (Xbox 0x56140) |
| `target_kind` *(file)* | `0x58dd0` |  |
| `find_target_fitness` *(file)* |  |  |
| `list_init` *(file)* | `0x579a0` |  |
| `list_insert` *(file)* | `0x59910` |  |
| `td_init_for_pass` | `0x57a70` |  |
| `heading_dir` *(file)* |  |  |
| `stick_dir` *(file)* |  |  |
| `attacker_setup` *(file)* |  |  |
| `td_create_target_list` | `0x59ee0` |  |
| `bump_attacker` *(file)* | `0x56c10` |  |
| `add_target` *(file)* |  |  |
| `grab_target` *(file)* | `0x58e70` |  |
| `nearest_on_line` *(file)* | `0x56ef0` | nearest point to p on the line a -> b (x / y), as a fraction (Xbox 0x56ef0) |
| `td_negotiate_attack_pos` | `0x57050` |  |
| `assign_targets` *(file)* | `0x57350` |  |
| `save_top_target` *(file)* | `0x58f80` |  |
| `check_annoying_allies` *(file)* | `0x5a150` |  |
| `top_target` *(file)* | `0x56e40` |  |
| `td_pick_targets` | `0x5a330` |  |

### transform.c

| Function | Original | What it does |
|---|---|---|
| `obj_rebuild_matrix` |  |  |
| `engine_set_position` |  |  |
| `engine_set_rotation` |  |  |
| `heading_x87` *(file)* | `0x189f0` | the cheap heading (octant_heading) as the Xbox's 0x189f0 works it out when called on its own |
| `matrix_euler` *(file)* | `0x34ce0` | ClMatrix's Euler angles (Xbox 0x34ce0) |
| `engine_set_matrix` |  |  |
| `obj_set_rotation` |  |  |
| `obj_set_active` |  |  |
| `obj_set_renderable` |  |  |
| `obj_set_alpha` |  |  |
| `obj_set_position` |  |  |
| `octant_heading` | `0x189f0` CBrain::HandleMessage | the game's cheap heading (CBrain::HandleMessage and wGetHeadingObj2Obj inline it, the Xbox calls 0x189f0) |

### triggerobj.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `trig_words` *(file)* |  | the object's words from +0x2c0 on as the Xbox reads them (corners, then the shape and the mask |
| `xdiff` *(file)* |  |  |
| `trigger_box_planes` | `0x968e0` buildPlaneNormalsForBox | buildPlaneNormalsForBox (0x968e0) |
| `trigger_box_holds` | `0x970d0` |  |
| `contained_check` *(file)* |  | activatedCheck / deactivatedCheck |
| `trigger_obj_set_active` *(file)* | `0x975e0` | SetActive (0x975e0) |
| `trigger_obj_init` *(file)* | `0xdd650` CCollObj::Init |  |
| `trigger_obj_update` *(file)* | `0x61220` | Update (0x61220) |
| `trigger_object_create` |  |  |
| `obj_set_sector_active` |  | SetSectorActive (vtable +0x38) |

### triggers.c

| Function | Original | What it does |
|---|---|---|
| `corner4` *(file)* |  |  |
| `cross3` *(file)* | `0x3fca0` | (b - a) x (c - a) as Xbox 0x3fca0 works it out |
| `inv_sse_len` *(file)* |  |  |
| `tri_init_x87` *(file)* | `0x410d0` ClCollisionTriangle::initialize | ClCollisionTriangle::initialize (Xbox 0x410d0) bit for bit |
| `tri` *(file)* |  |  |
| `plane` *(file)* | `0x3fca0` | 0x3fca0 (out = (b - a) x (c - a)), then x the triangle's 1 / /normal/ |
| `sphere` *(file)* |  | the centre of the first n corners and the radius of the box round them |
| `trigger_set_object` | `0x94070` |  |
| `trigger_manager_init` | `0x961d0` |  |
| `trigger_create` | `0x96100` |  |
| `trigger_move_to` | `0x96530` | ClTriggerObj's move (0x96530) |
| `trigger_reset` | `0x96180` |  |
| `trigger_manager_update` | `0x93870` |  |
| `crosses` *(file)* |  | the move (start, dir) through triangle k from the front (1) / from behind (2) / not (0) |
| `crosses_back` *(file)* |  |  |
| `trigger_check` | `0x93b10` |  |

### weapon_services.c

| Function | Original | What it does |
|---|---|---|
| `head` *(file)* |  |  |
| `pos_w` *(file)* |  |  |
| `obj_pos4` *(file)* |  |  |
| `transform_coord` *(file)* | `0xff13d` | D3DXVec3TransformCoord through ClMatrix (0x257b0 -> 0xff13d) |
| `w2w_vec4_transform` | `0xff200` | D3DXVec4Transform (0xff200) |
| `w2w_transform_normal` | `0xff1bb` | D3DXVec3TransformNormal (0xff1bb) |
| `sse_length` *(file)* |  | the SSE length (lanes x, 0, y, z) |
| `obj_live` *(file)* | `0x45b20` | +0x110 bit 6, +0x111 bits 4 and 6 (0x45b20) |
| `is_warg` *(file)* | `0x86be0` |  |
| `warg_stunned` *(file)* | `0x86ca0` |  |
| `faces_attacker` *(file)* | `0xbe040` |  |
| `weapon2world_create` |  |  |
| `obb_array` *(file)* | `0x25540` ClAnimBin::getOrientedBBoxArray | the animation set's oriented boxes (ClAnimBin::getOrientedBBoxArray 0x25540) |
| `w2w_bound_from_box` | `0x6ba00` BoundingInfo::setObjectAligned | BoundingInfo::setObjectAligned(ClVector3d *corners, ClVector3d *normals) (0x6ba00) |
| `handle_obb` *(file)* | `0xba110` | HandleOBBCollision (0xba110) |
| `ai_blow` *(file)* |  | the AI attacker's blow at its brain's target (the attacker off screen) |
| `hit_character` *(file)* |  | a character struck |
| `weapon2world_handle` | `0xbe0d0` |  |
| `w2w_matrix_inverse` | `0xb8370` | the 4 x 4 inverse 0xb8370 (Numerical Recipes' gaussj without a right-hand side) |
| `tint_from` *(file)* |  |  |
| `container_create` | `0xb8670` |  |
| `container_handle` | `0xb87a0` |  |
| `b_register_container` *(file)* | `0xac5b0` wRegisterContainerService *(PS2 symbol)* | RegisterContainerService(owner, prop, ... up to 8) (0xac5b0, command 210) |
| `pack_colour` *(file)* |  | the trail colour from four floats in [0, 1]: each x 255 (x87) cut toward zero, packed r / g << 8 / b << 16 / a << 24 (the shifts and ORs in the ... |
| `b_weapon_collision_on` *(file)* | `0xaa540` wEventWeaponCollisionOn *(PS2 symbol)* | WeaponCollisionOn(attacker, weapon, damage, kind, test, radius [, r, g, b, a, length]) (0xaa540, command 49) |
| `weapon_services_bindings_install` |  |  |
| `weapon_services_register` |  |  |

### weather.c

| Function | Original | What it does |
|---|---|---|
| `clamp01` *(file)* |  |  |
| `rain_set_drop_alpha_range` | `0x4b890` |  |
| `rain_set_splash_alpha_range` | `0x4b910` |  |
| `rain_set_color` | `0x4b9b0` |  |
| `rain_scale_radius` | `0x4b810` |  |
| `rain_set_rate` | `0x4b840` |  |
| `rain_scale_speed` |  |  |
| `rain_scale_alpha` |  |  |
| `buffer` *(file)* | `0xe6b50` ClMemory::allocate |  |
| `v4` *(file)* |  |  |
| `rain_initialize` | `0x4c260` |  |
| `wind_initialize` | `0x4d940` |  |
| `rd32` *(file)* |  |  |
| `world_rain_record` |  |  |
| `weather_level_start` |  |  |

## src/platform

### blur_gl.c

| Function | Original | What it does |
|---|---|---|
| `blur_gl_set` |  |  |
| `blur_gl_amount` |  |  |
| `blur_gl_shown` |  |  |
| `blur_gl_apply` |  |  |
| `blur_gl_apply` |  |  |
| `blur_gl_free` |  |  |

### cast_gl.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `wr32` *(file)* |  |  |
| `cast_count` |  |  |
| `cast_name` |  |  |
| `cast_find` |  |  |
| `level_open` *(file)* |  |  |
| `level_close` *(file)* |  |  |
| `level_asset` *(file)* |  |  |
| `pack_add` *(file)* |  |  |
| `pack_end` *(file)* |  |  |
| `table_asset` *(file)* |  | (a cinematic's record |
| `from_cinematic` *(file)* |  |  |
| `find_him` *(file)* |  |  |
| `cast_point_bone` | `0x282e0` | the first bone of an attachment point (0x282e0), from the animation set's own data |
| `cast_free` |  |  |
| `measure` *(file)* |  |  |
| `cast_load` |  |  |

### char_follow.c

| Function | Original | What it does |
|---|---|---|
| `char_follow_reset` |  |  |
| `bard_set_of` *(file)* |  |  |
| `anim_of` *(file)* |  |  |
| `char_pose_now` |  |  |
| `mat4_mul_rows` *(file)* |  |  |
| `affine_inverse_rows` *(file)* |  | the inverse of an affine 4x4 (row vectors |
| `char_attachments_follow` |  | what the scripts hung on its bones (AttachToBone |

### chars_gl.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `bundle_texture` *(file)* |  |  |
| `char_gl_texture` |  |  |
| `fill_from_sun` *(file)* |  | the fill light |
| `rdf` *(file)* |  |  |
| `spec_from_sun` *(file)* |  | the shine light (c18) |
| `vertex_slot` *(file)* |  |  |
| `split_part` *(file)* |  |  |
| `find_uniforms` *(file)* |  |  |
| `char_gl_init` |  |  |
| `char_gl_sun` |  |  |
| `char_gl_view` |  |  |
| `char_gl_level_light` |  |  |
| `mul` *(file)* |  |  |
| `chars_gl_skin_mode_name` |  |  |
| `chars_gl_skin_decide` |  | the mode |
| `skin_range` *(file)* |  | vertices v0..v1 of a part |
| `skin_worker_main` *(file)* |  |  |
| `skin_workers_start` *(file)* |  | one helper on each of the user cores 1 and 2, and on core 3 when the system lets an application use it (a plugin) |
| `skin_parallel` *(file)* |  | a part's vertices |
| `skin_part_cpu` *(file)* |  |  |
| `char_gl_draw` |  |  |
| `char_gl_draw_blend` |  |  |
| `char_gl_draw_many` |  |  |
| `char_gl_draw_skin` |  |  |
| `turn_uniform` *(file)* |  | a direction of the world in the character's own space, where the shaders' normals are (the Xbox's bones turn them into the world |
| `instance_uniforms` *(file)* |  |  |
| `draw_posed` *(file)* |  |  |
| `char_gl_shimmer` |  |  |
| `char_gl_draw_shimmer` |  |  |
| `char_gl_free` |  |  |

### fe3d_gl.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `nth_asset` *(file)* |  | the k-th asset of a tag (its start and size |
| `attach_bone` *(file)* | `0x25450` |  |
| `nth_texture` *(file)* |  | the k-th asset of a tag in the bundle's table, uploaded as a texture |
| `fe3d_load` |  |  |
| `fe3d_free` |  |  |
| `fe3d_count` |  |  |
| `fe3d_anim` |  |  |
| `fe3d_place` |  |  |
| `fe3d_alpha` |  |  |
| `fe3d_project` | `0x75430` | 0x75430's projection |
| `fe3d_where` |  |  |
| `fe3d_anim_done` |  |  |
| `fe3d_screen_point` | `0xcaef0` |  |
| `fe3d_show` |  |  |
| `mul` *(file)* |  | column-major 4 x 4 |
| `fe3d_view_proj` |  |  |
| `fe3d_draw` |  |  |

### fe_gl.c

| Function | Original | What it does |
|---|---|---|
| `figures_from` *(file)* |  | the 3D figures of a bundle file, if not those already loaded |
| `carousel` *(file)* |  |  |
| `hero_labels` *(file)* |  |  |
| `page_shift` *(file)* |  |  |
| `wide` *(file)* |  |  |
| `view_2d` *(file)* |  | (back to the records after something in 3D) |
| `view_begin` *(file)* |  | lines in view of the page's 480, the first of them, how dark the sides' outer edge is (0 not, 1 black) |
| `view_page` *(file)* |  | a page with a burning edge (the map, Load, Save) |
| `view_wide` *(file)* |  | (on request) a page across the whole screen, its lines as view_begin's |
| `wide_draw` *(file)* |  | a screen's records, on view_wide's page as hud_gl_draw_wide has them (with = the page's x each goes with) or else as they are |
| `wide_k` *(file)* |  | view_wide(448, ...)'s k (its 2D layer's width / 640) for this screen, also before it is drawn (the effects) |
| `figure_x` *(file)* |  | a figure's x (of the 4:3 middle they are drawn in, 640 across) on the page |
| `view_end` *(file)* |  |  |
| `figures_draw` *(file)* | `0xca930` | the figures between the screen's records and what comes over them (0xCA930's place) |
| `fe_gl_load` |  |  |
| `fe_gl_free` |  |  |
| `fe_gl_language` |  |  |
| `fe_gl_anim` |  |  |
| `fe_gl_hook` |  |  |
| `rec` *(file)* |  | a record as the templates hold it (the fields the menus use) |
| `mm_setup` *(file)* | `0x78dd0` |  |
| `mm_update` *(file)* | `0x79870` updateScreen | updateScreen 0x79870 |
| `wide16` *(file)* |  |  |
| `names_load` *(file)* |  |  |
| `names_free` *(file)* |  |  |
| `row_name` *(file)* |  |  |
| `mm_languages` *(file)* |  |  |
| `arrows_draw` *(file)* |  | a row's choice between its arrows |
| `mm_versus` *(file)* |  | the port's Versus set-up, laid out as TooTawersRecomp's |
| `mm_coop` *(file)* |  | the port's Co-op screen, laid out as TooTawersRecomp's |
| `mm_draw` *(file)* | `0x78f50` drawScreen | drawScreen 0x78F50 |
| `piece` *(file)* |  | one piece of the frame |
| `dialog_box` *(file)* | `0xc9370` |  |
| `menu_list` *(file)* | `0xd0700` |  |
| `dialog_draw` *(file)* | `0x76ef0` | the dialog over a screen (as 0x76EF0's end) |
| `fe_gl_dialog` |  | the level's pause and death menus |
| `fe_gl_help` |  |  |
| `fe_gl_help_held` |  |  |
| `help_draw` *(file)* |  |  |
| `tpl_copy` *(file)* |  |  |
| `done_any` *(file)* |  |  |
| `ls_setup` *(file)* | `0x737c2` |  |
| `ls_roads` *(file)* | `0x74750` | the roads shown by what has been done (0x74750's middle part) |
| `ls_hero_lines` *(file)* | `0x75250` |  |
| `ls_orthanc_line` *(file)* | `0x745a0` |  |
| `ls_place` *(file)* | `0x76440` |  |
| `unlock_fx` *(file)* | `0xcb720` | an unlock effect at a place's marker (0xCB720 with the place's marker entry 39 + item) |
| `ls_unlock_effects` *(file)* | `0x73c60` |  |
| `ls_effects_off` *(file)* | `0x744b0` |  |
| `ls_effects` *(file)* |  |  |
| `ls_hero` *(file)* | `0x763c7` |  |
| `extra_drop` *(file)* |  |  |
| `extra_stand` *(file)* |  | extra hero k (-1 |
| `extra_figure` *(file)* |  |  |
| `ls_draw` *(file)* | `0x76ef0` |  |
| `buy_load` *(file)* |  |  |
| `buy_setup` *(file)* | `0x6df60` |  |
| `buy_update` *(file)* | `0x6e86e` | 0x6E86E (+ 0x6E9EE / 0x6EBC6 ...) |
| `buy_draw` *(file)* | `0x6e1e0` |  |
| `tpl_into` *(file)* |  |  |
| `table_load` *(file)* |  |  |
| `opt_setup` *(file)* | `0x7aaf0` ClGameModeOptions::enter *(PS2 symbol)* | 0x7AAF0 (textures) + 0x7A320 |
| `opt_choice` *(file)* |  | a row of choices |
| `ascii16` *(file)* |  | one of the port's own words in the language chosen |
| `cheat_text` *(file)* |  | the cheats' list over the options |
| `cheat_state` *(file)* |  | on, off or done, at the right |
| `cheats_draw` *(file)* |  |  |
| `film_name` *(file)* |  |  |
| `films_draw` *(file)* |  |  |
| `pad_name` *(file)* |  | the controls' page (the port's) |
| `controls_draw` *(file)* |  |  |
| `opt_update` *(file)* | `0x7a9c0` |  |
| `opt_glow` *(file)* | `0x7a540` | the glow by the current row's setting (0x7A540, the end of 0x7A9C0) |
| `viewer_text` *(file)* |  | the character viewer (the port's own page) |
| `viewer_buttons` *(file)* |  | what the buttons do, in a row over the page's width |
| `viewer_draw` *(file)* |  |  |
| `opt_draw` *(file)* | `0x7a4d0` |  |
| `slot_byte` *(file)* |  |  |
| `slot_done` *(file)* | `0xd0cf0` |  |
| `slot_level` *(file)* | `0xd0f30` |  |
| `slot_place` *(file)* | `0x7d330` |  |
| `slot_text` *(file)* | `0x7d6b0` |  |
| `sl_setup` *(file)* | `0x78510` |  |
| `sl_draw` *(file)* | `0x78100` |  |
| `res_level_up` *(file)* |  |  |
| `res_meter_cycle` *(file)* | `0x713c0` |  |
| `res_meter_fade` *(file)* | `0x71480` | 0x71480 (each frame, from the tick 0x72ED0) |
| `res_rune_spark` *(file)* | `0x721c0` | the rune's spark (0x721C0's end + 0x71280) |
| `num_text` *(file)* |  |  |
| `res_setup` *(file)* | `0x71232` |  |
| `res_update` *(file)* | `0x72320` | 0x72320 (the pictures' part) |
| `res_draw` *(file)* | `0x71350` |  |
| `stl_draw` *(file)* | `0x7f450` ClGameModeStills::enter *(PS2 symbol)* | 0x7F450 (enter) + 0x7F3C0 |
| `su_draw` *(file)* |  |  |
| `cr_height` *(file)* |  | a line's height |
| `cr_build` *(file)* | `0x71010` ClGameModeCredits::enter *(PS2 symbol)* |  |
| `fe_gl_credits_scroll` |  | fe_hooks.credits_scroll |
| `cr_draw` *(file)* |  |  |
| `pfx_stop` *(file)* |  |  |
| `pfx_y` *(file)* |  | The places are for a page of 448 lines |
| `wide_effect_x` *(file)* |  | (view_wide's screens) an effect where the stretched page has the piece it lies on, moved as that piece's records (buy_with, res_with) - they are ... |
| `pfx_start` *(file)* |  |  |
| `fe_gl_particle` |  | fe_hooks.particle |
| `fe_gl_particle_at_entry` | `0xcb720` | an entry started at another entry's place (0xCB720 with the place table's x, y) |
| `fe_gl_particle_on` | `0xcb130` | fe_hooks.particle_on (0xCB130) |
| `pfx_from` *(file)* |  | the effects of a bundle file (the screen's) |
| `pfx_unload` *(file)* |  | the effects gone |
| `pfx_draw` *(file)* | `0xcb490` | run and draw the effects that are on (0xCB490 |
| `draw_fade` *(file)* | `0x3ecd0` | the screen's fade (ClFader 0x3ECD0) |
| `fe_gl_render` |  |  |

### game_tables.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `at` *(file)* |  | the bytes at a virtual address (need of them inside the file), or NULL |
| `read32s` *(file)* |  |  |
| `pfx_build` *(file)* | `0x111eb0` | The start-up code (0x111EB0 - 0x1121B3, 0x1121C0 - 0x1122FC) is straight-line |
| `load_read` *(file)* |  |  |
| `read_xbox` *(file)* |  |  |
| `gt_load` |  |  |
| `gt_load_ps2` |  |  |
| `gt_template` |  |  |
| `gt_template_count` |  |  |
| `gt_help_page` |  |  |
| `gt_help_line` |  |  |
| `gt_ls_strings` |  |  |
| `gt_ls_pictures` |  |  |
| `gt_buy_picture` |  |  |
| `gt_buy_combo` |  |  |
| `gt_buy_demo` |  |  |
| `gt_pfx` |  |  |
| `gt_load_screen` |  |  |
| `gt_load_screen_for_mission` |  |  |
| `gt_pad_button` |  |  |

### gfx_gl.c

| Function | Original | What it does |
|---|---|---|
| `gfx_gl_begin_frame` |  |  |
| `gfx_gl_set_2d` |  |  |
| `gfx_gl_texture_rgba` |  |  |
| `gfx_gl_texture_free` |  |  |
| `gfx_gl_draw_quad` |  |  |
| `gfx_gl_read_pixel` |  |  |
| `gfx_gl_has_s3tc` |  |  |
| `gfx_gl_has_s3tc` |  |  |
| `gfx_gl_texture_filter` |  |  |
| `gfx_gl_texture_times` |  |  |
| `gfx_gl_texture_xbox` |  |  |
| `upload_xbox` *(file)* |  |  |
| `gfx_gl_describe` |  |  |

### gl_api.c

| Function | Original | What it does |
|---|---|---|
| `gl_api_load` |  |  |
| `compile` *(file)* |  |  |
| `gl_api_program` |  |  |
| `gl_api_program_shared` |  |  |
| `gl_api_free_shared` |  |  |

### glow_gl.c

| Function | Original | What it does |
|---|---|---|
| `glow_gl_add` |  |  |
| `glow_gl_coverage` |  |  |
| `coverage` *(file)* | `0x23890` |  |
| `glow_gl_ready` |  |  |
| `glow_gl_draw` |  |  |
| `glow_gl_free` |  |  |

### ground_light.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `texel` *(file)* | `0xe25b0` | ClTexture's texel at (u, v) (0xe25b0) |
| `shade` *(file)* |  | the swaying shade at a place |
| `ground_light_at` |  |  |
| `follow` *(file)* | `0x28e20` |  |
| `ground_tint` *(file)* |  |  |
| `initial_tint` *(file)* | `0x819d0` setInitialModulationColor | setInitialModulationColor 0x819d0 |
| `crowd_color` *(file)* |  |  |
| `ground_below` *(file)* |  | determineModulationColor |
| `prop_tint` *(file)* |  |  |
| `ladder_tint` *(file)* |  |  |
| `first_prop_tint` *(file)* |  |  |
| `first_ladder_tint` *(file)* |  |  |
| `first_tint` *(file)* |  |  |
| `ground_light_level` |  |  |

### guest_gl.c

| Function | Original | What it does |
|---|---|---|
| `find` *(file)* |  |  |
| `guest_can` |  |  |
| `guest_is_hero` |  |  |
| `guest_count` |  |  |
| `guest_name` |  |  |
| `guest_shot` |  |  |
| `guest_chosen` |  |  |
| `mul3` *(file)* |  | 3 x 3, row vectors |
| `turn3` *(file)* |  |  |
| `onto` *(file)* |  | the shortest turn from direction a to direction b |
| `upright` *(file)* |  | a mixed turn made a turn again |
| `under` *(file)* |  | is b below `above` in the skeleton? |
| `guest_free` |  |  |
| `guest_load` |  |  |
| `guest_load_as` |  |  |
| `as_hero` *(file)* |  | each of his bones turns as the hero's does (after his limb was laid along the hero's) about where it hangs on the one before |
| `guest_step` |  |  |
| `mix` *(file)* |  | pose b mixed into a, both as skinning matrices |
| `guest_pose` |  |  |
| `shop_text` *(file)* |  | is it one of hero 4's shop texts (a move's name or its description)? |
| `guest_rename` |  |  |

### guest_moves.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `clampf` *(file)* |  |  |
| `anim` *(file)* |  |  |
| `blow` *(file)* |  | the n-th blow in an animation |
| `travel` *(file)* |  | how far the root goes along the ground |
| `height` *(file)* |  | how high the body is (its joints, on the whole) at a tick, of how high it was built |
| `once` *(file)* |  |  |
| `guest_move_tick` |  |  |
| `list` *(file)* |  |  |
| `guest_moves_plan` |  |  |

### guest_shop.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `c565` *(file)* |  | DXT1 <-> 0xRRGGBB |
| `to565` *(file)* |  |  |
| `dxt1_decode` *(file)* |  |  |
| `dxt1_encode` *(file)* |  | (a block's lightest and darkest points as its two colours |
| `bilerp` *(file)* |  |  |
| `find_in` *(file)* |  | where a bundle's asset is (tag, name) in its bytes |
| `piece` *(file)* |  | `bytes` of a file's asset from 0x80 on (a texture's points), read alone |
| `picture` *(file)* |  | extra hero k's picture, PIC_W x 256 |
| `guest_shop_picture` |  |  |

### haze_gl.c

| Function | Original | What it does |
|---|---|---|
| `project` *(file)* |  |  |
| `grid_point` *(file)* |  | the grid point of row r, column c (row 0 = the top), moved sideways by dx |
| `haze_gl_tick` |  |  |
| `haze_gl_add` |  |  |
| `haze_gl_draw` |  |  |
| `haze_gl_seen` |  |  |
| `haze_gl_free` |  |  |

### hd_textures.c

| Function | Original | What it does |
|---|---|---|
| `by_key` *(file)* |  |  |
| `open_level` *(file)* |  |  |
| `load_lists` *(file)* |  |  |
| `pre_read` *(file)* |  |  |
| `nap` *(file)* |  |  |
| `pre_main` *(file)* |  |  |
| `nap` *(file)* |  | (the PC reads it at once |
| `hd_textures_prefetch` |  |  |
| `hd_textures_prefetch_free` |  |  |
| `piece` *(file)* |  | a piece of a level's file |
| `hd_textures_choose` |  |  |
| `whole` *(file)* |  | a texture stored with all its sizes |
| `hd_texture` |  |  |
| `hd_textures_stats` |  |  |

### hud_gl.c

| Function | Original | What it does |
|---|---|---|
| `shown_colour` *(file)* |  | The records' and texts' colours have red in the lowest byte (the health bar 0xff00c747 |
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `upload` *(file)* |  |  |
| `marked_letter` *(file)* |  | one of the font's letters with its marks, into cell (CELL_W x CELL_H, emptied) |
| `font_language_free` *(file)* |  |  |
| `font_names_free` *(file)* |  |  |
| `font_glyphs` *(file)* |  | the font's part of a file of glyphs |
| `font_language` *(file)* |  |  |
| `hud_gl_names` |  | The languages' names as pictures (lang/names.glyphs, tools/lang_names.py) for one font, made now |
| `hud_gl_name` |  |  |
| `hud_gl_language` |  |  |
| `load_font` *(file)* | `0x1b5a20` ClFontType::initialize | "XF" v1 (ClFontType::initialize 0x1B5A20) |
| `hud_gl_load` |  |  |
| `bundle_read` *(file)* |  | an asset of a bundle by its tag and name, read on its own (the bundles are big) |
| `ps2_picture` *(file)* |  | a texture (tag 350) of a PS2 bundle by its name |
| `hud_gl_load_ps2_buttons` |  |  |
| `hud_gl_ps2_round_buttons` |  |  |
| `put_round_buttons` *(file)* |  | where the tables have the Xbox's A, B, X, Y (-1 nowhere) |
| `hud_gl_free` |  |  |
| `hud_gl_free_textures` |  |  |
| `hud_gl_put_by` |  |  |
| `hud_gl_take_back` |  |  |
| `hud_gl_drop_kept` |  |  |
| `hud_gl_load_table` |  |  |
| `hud_gl_free_table` |  |  |
| `hud_gl_table_texture` |  |  |
| `hud_gl_load_fe` |  |  |
| `hud_gl_free_fe` |  | (the dialog's frame stays |
| `hud_gl_load_ui` |  |  |
| `hud_gl_load_shop` |  |  |
| `hud_gl_free_shop` |  |  |
| `hud_gl_ui_texture` |  |  |
| `hud_gl_has_font` |  |  |
| `hud_gl_texture_size` |  |  |
| `glyph_mark` *(file)* |  | The titles' font (2) has no small letters of its own and, of those with a mark, only some |
| `glyph` *(file)* |  |  |
| `advance` *(file)* |  |  |
| `thin_space` *(file)* |  | The space in Japanese, Korean, Chinese and Thai has no width (a place where a line may break |
| `space_width` *(file)* |  |  |
| `split_lines` *(file)* |  |  |
| `as_seen` *(file)* |  |  |
| `hud_gl_font_height` |  |  |
| `hud_gl_text_lines` |  |  |
| `hud_gl_text_box` |  |  |
| `to_u16` *(file)* |  |  |
| `hud_gl_text_width_w` |  |  |
| `hud_gl_text_width` |  |  |
| `hud_gl_text` |  |  |
| `hud_gl_text_port` |  | One of the port's own lines in the language chosen |
| `arc` *(file)* |  |  |
| `hud_gl_centre_all` |  |  |
| `hud_gl_shift_all` |  |  |
| `hud_gl_fill_sides` |  |  |
| `side_strip` *(file)* |  | one side of a wide screen |
| `hud_gl_draw` |  |  |
| `hud_gl_wide_x` |  | the page's x on a page k times as wide (640 k across) |
| `hud_gl_draw_wide` |  | records over a screen k times as wide as their page |
| `hud_player_init` |  |  |
| `hud_player_health` |  |  |
| `sub_rd32` *(file)* |  |  |
| `hud_subs_open` |  |  |
| `hud_subs_find` |  |  |
| `hud_subs_read` |  |  |
| `sub_f` *(file)* |  |  |
| `hud_subs_line` |  |  |
| `hud_subs_key` |  |  |
| `hud_subs_tick` |  | displaySubtitles (PS2 0x29CD40) |
| `hud_subs_draw` | `0xdb830` | a subtitle line across the whole screen, as hud_subs_draw_in draws it (drawSubtitleText, Xbox 0xDB830) |
| `hud_subs_draw_in` |  | the same in the part of the screen from x left, width across |
| `strings_find` *(file)* |  |  |
| `string_text` *(file)* |  |  |
| `string_in` *(file)* |  |  |
| `hud_strings_find` |  |  |
| `hud_string` |  | (without the PS2 disc's UI/STARTUP.BFF: the Xbox's, the same numbers - its words name the Xbox pad's buttons) |
| `hud_strings_find_xbox` |  |  |
| `hud_strings_find_credits` |  |  |
| `hud_string_credits` |  |  |
| `hud_string_xbox` |  | (the Xbox's own words name its A button |
| `load_screen_for_mission` |  |  |
| `load_screen_file` |  |  |
| `layout` *(file)* |  |  |
| `load_screen_open` |  |  |
| `load_screen_draw` |  |  |
| `load_screen_free` |  |  |

### jobs.c

| Function | Original | What it does |
|---|---|---|
| `work_one` *(file)* |  |  |
| `helper_main` *(file)* |  |  |
| `helpers_start` *(file)* |  |  |
| `helpers_wake` *(file)* |  |  |
| `breathe` *(file)* |  | Waiting for a helper's piece |
| `helpers_wake` *(file)* |  |  |
| `breathe` *(file)* |  |  |
| `jobs_start` |  |  |
| `jobs_wait` |  |  |
| `jobs_finish` |  |  |

### label_gl.c

| Function | Original | What it does |
|---|---|---|
| `glyph` *(file)* |  |  |
| `add_box` *(file)* |  |  |
| `label_gl_draw` |  |  |
| `label_gl_free` |  |  |

### lang.c

| Function | Original | What it does |
|---|---|---|
| `lang_word` |  |  |
| `field` *(file)* |  | a field of an index line into o |
| `lang_find` |  |  |
| `lang_name` |  | in its own letters when they can be drawn |
| `lang_code` |  |  |
| `lang_chosen` |  |  |
| `load` *(file)* |  | "<hash>\t<text>\n", in the hash's order |
| `lang_choose` |  |  |
| `lang_text` |  |  |

### level_state_gl.c

| Function | Original | What it does |
|---|---|---|
| `level_state_start` |  |  |
| `level_state_weather_init` |  |  |
| `level_state_weather_follow` |  |  |
| `level_state_decals` |  |  |
| `level_state_sectors` |  |  |

### pfx.c

| Function | Original | What it does |
|---|---|---|
| `rnd01` *(file)* |  |  |
| `rnd` *(file)* |  |  |
| `rvec` *(file)* |  |  |
| `pfx_emitter_supported` |  |  |
| `pfx_start` |  |  |
| `pfx_stop` |  |  |
| `pfx_count` |  |  |
| `spawn` *(file)* |  |  |
| `has_ramps` *(file)* |  |  |
| `tick` *(file)* |  |  |
| `pfx_tick` |  |  |

### pfx_gl.c

| Function | Original | What it does |
|---|---|---|
| `pfx_gl_init` |  |  |
| `frame_tex` *(file)* |  |  |
| `pfx_gl_draw` |  |  |
| `pfx_gl_free` |  |  |

### pfxdraw_gl.c

| Function | Original | What it does |
|---|---|---|
| `cmd_open` *(file)* |  |  |
| `colour8` *(file)* |  |  |
| `room` *(file)* |  | room for n vertices and ni indices (16 bits |
| `tri` *(file)* |  |  |
| `planes` *(file)* |  | the picture's sides and the eye's plane, from the view-projection (column-major) |
| `out_of_sight` *(file)* |  |  |
| `square_cut` *(file)* |  | a square on the sheet |
| `cell_now` *(file)* |  |  |
| `square` *(file)* |  | a square of four corners in the list |
| `sk_blend` *(file)* |  |  |
| `sk_texture` *(file)* |  |  |
| `sk_render_state` *(file)* |  |  |
| `sk_pass` *(file)* |  |  |
| `sk_prims` *(file)* |  |  |
| `sk_billboard` *(file)* |  |  |
| `sk_quad_space` *(file)* |  |  |
| `dph` *(file)* |  |  |
| `sk_quad` *(file)* |  |  |
| `sk_mesh` *(file)* |  |  |
| `outline` *(file)* |  | the square cut by the eight sides that hold every texel that shows (each reaches one texel round itself) |
| `sheet_make` *(file)* |  |  |
| `pfxdraw_gl_init` |  |  |
| `pfxdraw_gl_frame` |  |  |
| `pfxdraw_gl_collect` |  |  |
| `pfxdraw_gl_draw` |  |  |
| `pfxdraw_gl_mirrored` |  |  |
| `pfxdraw_gl_free` |  |  |
| `fx_light` *(file)* |  |  |
| `fx_get` *(file)* |  |  |
| `fx_free` *(file)* |  |  |
| `fx_pos` *(file)* |  |  |
| `fx_radius` *(file)* |  |  |
| `fx_colour` *(file)* |  |  |
| `fx_random` *(file)* |  | (its own |
| `pfxdraw_gl_lights_step` |  |  |
| `pfxdraw_gl_hook_lights` |  |  |
| `pfxdraw_effect_start` |  |  |
| `pfxdraw_effect_start_rot` |  |  |
| `pfxdraw_effects_tick` |  |  |
| `pfxdraw_effects_draw` |  |  |
| `pfxdraw_effects_alive` |  |  |
| `pfxdraw_effect_dead` |  |  |
| `pfxdraw_effect_stop` |  |  |
| `pfxdraw_effects_lights` |  |  |
| `pfxdraw_effects_stop` |  |  |

### pfxdraw_load.c

| Function | Original | What it does |
|---|---|---|
| `mesh_draw` *(file)* |  |  |
| `mesh_free` *(file)* |  |  |
| `load` *(file)* |  |  |
| `pfxdraw_gl_load` |  |  |
| `pfxdraw_gl_load_level` |  |  |

### play2d_gl.c

| Function | Original | What it does |
|---|---|---|
| `play2d_camera_fader` |  |  |
| `bard_fader` *(file)* |  | ClBard::drawUI's fade |
| `play2d_letterbox` |  |  |
| `play2d_hud_fader` |  |  |
| `play2d_draw` |  |  |

### props_gl.c

| Function | Original | What it does |
|---|---|---|
| `rdf` *(file)* |  |  |
| `props_gl_add_texture` |  |  |
| `places` *(file)* |  |  |
| `props_gl_gloss_ready` |  |  |
| `ground` *(file)* | `0x3da80` | the sun and the ambient light x the ground's colour under the prop (0x3DA80 |
| `props_gl_init` |  |  |
| `mul` *(file)* |  |  |
| `light_gl_pick` |  |  |
| `out_of_view` *(file)* |  | is the prop (its sphere) outside one of the view's planes? The matrix may stretch it |
| `props_gl_draw` |  |  |
| `props_gl_draw_tex` |  |  |
| `props_gl_draw_one` |  |  |
| `props_gl_draw_part` |  |  |
| `props_gl_free` |  |  |

### ps2_texture.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `ps2_alpha` *(file)* |  |  |
| `ps2tex_parse` |  |  |
| `addr32` *(file)* |  |  |
| `addr8` *(file)* |  |  |
| `ps2tex_decode_rgba` |  |  |

### screen2d_gl.c

| Function | Original | What it does |
|---|---|---|
| `put` *(file)* |  |  |
| `argb_rgba` *(file)* |  |  |
| `submit` *(file)* |  | send what was collected |
| `reserve` *(file)* |  | room for n more vertices of texture tex |
| `screen2d_begin` |  |  |
| `screen2d_rect` |  |  |
| `quad_at` *(file)* |  |  |
| `screen2d_quad` |  |  |
| `screen2d_quads` |  |  |
| `screen2d_fan` |  |  |
| `screen2d_width` |  |  |
| `screen2d_shift` |  |  |
| `screen2d_shift_now` |  |  |
| `screen2d_end` |  |  |
| `screen2d_free` |  |  |
| `fader_fade_in` |  |  |
| `fader_fade_out` |  |  |
| `fader_tick` |  |  |
| `fader_draw_state` |  |  |
| `fader_draw` |  |  |
| `letterbox_on` |  |  |
| `letterbox_off` |  |  |
| `letterbox_tick` |  |  |
| `letterbox_draw` |  |  |

### shadow_gl.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `shadow_gl_init` |  |  |
| `grow` *(file)* |  |  |
| `room` *(file)* |  | room for need elements, growing in larger steps (the buffers hold a whole frame's volumes) |
| `move` *(file)* |  | out = p (x, y, z) x M: a row vector by a row-major matrix = a column-major matrix by a point |
| `away` *(file)* | `0x2fac0` |  |
| `points4` *(file)* |  | four points (x, y, z, 1 each) as x, y, z vectors |
| `volumes_draw` *(file)* | `0x30360` | the volumes collected so far into the stencil buffer (0x30360) |
| `shadow_gl_reserve` |  |  |
| `shadow_gl_volume` |  |  |
| `shadow_gl_build` |  |  |
| `shadow_gl_spare` |  |  |
| `shadow_gl_begin` |  |  |
| `shadow_gl_darken` |  |  |
| `shadow_gl_wipe_above` |  |  |
| `shadow_gl_ground` |  |  |
| `shadow_gl_free` |  |  |

### sound_mix.c

| Function | Original | What it does |
|---|---|---|
| `adpcm_block` *(file)* |  | one block (36 x ch bytes) -> 65 x ch interleaved samples |
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `lock` *(file)* |  |  |
| `unlock` *(file)* |  |  |
| `files_lock` *(file)* |  |  |
| `files_unlock` *(file)* |  |  |
| `lock` *(file)* |  |  |
| `unlock` *(file)* |  |  |
| `files_lock` *(file)* |  |  |
| `files_unlock` *(file)* |  |  |
| `fixed` *(file)* |  |  |
| `gain` *(file)* |  |  |
| `free_banks` *(file)* |  |  |
| `bank_file` *(file)* |  | an effects bank's file, checked |
| `bank_wave` *(file)* |  | wave i of a bank's file, decoded |
| `load_effects` *(file)* |  |  |
| `plat_sfx_borrow` |  | Waves of another level's bank, added after the loaded bank's own (the extra heroes' voices) |
| `load_streams` *(file)* |  |  |
| `audio_main` *(file)* |  |  |
| `audio_start` *(file)* |  |  |
| `plat_sound_level` |  |  |
| `snd_output_start` |  |  |
| `snd_feed_room` |  |  |
| `snd_feed_push` |  |  |
| `snd_feed_reset` |  |  |
| `snd_feed_level` |  |  |
| `plat_sound_mute` |  |  |
| `snd_bank_info` |  |  |
| `snd_stats` |  |  |
| `snd_peak` |  |  |
| `snd_wave_pcm` |  |  |
| `plat_sfx_play` |  |  |
| `plat_sfx_set_level` |  |  |
| `plat_sfx_stop` |  |  |
| `plat_sfx_status` |  |  |
| `plat_sfx_pause` |  |  |
| `plat_stream_language` |  |  |
| `plat_stream_play` |  |  |
| `plat_stream_stop` |  |  |
| `plat_stream_set_level` |  |  |
| `plat_sound_echo` |  |  |
| `plat_stream_playing` |  |  |
| `stream_fill` *(file)* |  | One read of a stream's file (64 ADPCM blocks, 4160 frames) decoded and put at the end of its buffer, if there is room for it |
| `streams_fill` *(file)* |  | every stream that has room for a read (a full buffer lasts 0.18 s) |
| `files_main` *(file)* |  |  |
| `mix_voice` *(file)* |  |  |
| `mix_stream` *(file)* |  |  |
| `limit_out` *(file)* |  |  |
| `mix_block` *(file)* |  | one block |
| `snd_record` |  |  |
| `snd_record_save` |  |  |
| `snd_mix` |  |  |
| `mix` *(file)* |  |  |

### trail_gl.c

| Function | Original | What it does |
|---|---|---|
| `trail_gl_ready` |  |  |
| `trail_gl_draw` |  |  |
| `trail_gl_free` |  |  |

### viewer_gl.c

| Function | Original | What it does |
|---|---|---|
| `viewer_gl_count` |  |  |
| `viewer_gl_name` |  |  |
| `viewer_gl_free` |  |  |
| `viewer_gl_load` |  |  |
| `anim_at` *(file)* |  |  |
| `viewer_gl_length` |  |  |
| `mul` *(file)* |  | column-major 4 x 4 |
| `viewer_gl_port` |  |  |
| `viewer_gl_draw` |  |  |

### weather.c

| Function | Original | What it does |
|---|---|---|
| `hgt` *(file)* |  |  |
| `randf` *(file)* |  | SfRandf |
| `weather_impact` |  |  |
| `weather_impact_along` | `0x205500` ClWorld::getRainImpactHeightFromOriginDirectionVU |  |
| `weather_init` |  |  |
| `weather_tick_splashes` | `0x281a70` ClRain::tick | ClRain::tick 0x281a70 / spawnSplash 0x282b00 |
| `spawn_drop` *(file)* | `0x282e60` spawnRainParticle | spawnRainParticle 0x282e60 (createSpawnLocation 0x280760) |
| `weather_tick_drops` |  |  |
| `weather_tick` |  |  |
| `weather_drop_pos` |  |  |
| `f2bits` *(file)* |  | VU random |
| `vu_next` *(file)* |  |  |
| `weather_droplets` |  |  |
| `wind_init` |  |  |
| `wind_tick` |  |  |
| `lens_init` |  |  |
| `lens_next` *(file)* |  |  |
| `lens_tick` |  |  |
| `lens_quads` |  |  |

### weather_gl.c

| Function | Original | What it does |
|---|---|---|
| `weather_gl_init` |  |  |
| `weather_gl_update` |  |  |
| `lens_quad` *(file)* |  |  |
| `lens_target` *(file)* |  |  |
| `weather_gl_begin` |  |  |
| `lens_pass` *(file)* |  |  |
| `weather_gl_draw_lens` |  |  |
| `quad` *(file)* |  |  |
| `add_droplet` *(file)* |  |  |
| `streak_alpha` *(file)* |  |  |
| `weather_gl_draw` |  |  |
| `weather_gl_build` |  |  |
| `weather_gl_submit` |  |  |
| `weather_gl_free` |  |  |
| `weather_gl_free_shared` |  |  |

### world_gl.c

| Function | Original | What it does |
|---|---|---|
| `world_prog` *(file)* |  |  |
| `fog_case` *(file)* |  | the fog this frame, as prog's first index |
| `world_prog_use` *(file)* |  |  |
| `to_byte` *(file)* |  |  |
| `xv` *(file)* |  |  |
| `sin_deg` *(file)* |  | the game's sine of degrees, exact at 0 / 90 / 180 / 270 (formats session) |
| `sky_face` *(file)* | `0x245720` | Sky box (PS2 ClSkyDome 0x245720, tables 0x35e160 / 0x35e1b0 / 0x35e110, as world.py sky_faces) |
| `rdf_le` *(file)* |  |  |
| `refl_target` *(file)* |  |  |
| `world_gl_water_ripple` | `0x4a470` | a drop at a world position (0x4a470 |
| `water_sim_step` *(file)* |  |  |
| `water_sim_normals` *(file)* |  |  |
| `water_init` *(file)* |  |  |
| `water_update` *(file)* |  | advance to game time t |
| `water_update_texture` *(file)* |  |  |
| `water_colour` *(file)* | `0x49810` | a water patch's colour as 0x49810 sets it (c100) |
| `sky_texture` *(file)* |  | a face of the sky box |
| `build_extras` *(file)* |  |  |
| `bind_vbo` *(file)* |  |  |
| `bind_extra` *(file)* |  | plants, sky, clouds |
| `bind_water` *(file)* |  | the water |
| `frac` *(file)* |  |  |
| `waves_update` *(file)* | `0x4b2c0` | the wobble table at game time t (0x4b2c0 start, 0x495a0 each frame with dt <= 0.1 s) |
| `water_wobble` *(file)* |  | the water's positions with this frame's wobble, then uploaded anew (vitaGL frees the old copy once the GPU is done with it, as for the rain and the ... |
| `water_upload` *(file)* |  |  |
| `draw_sky` *(file)* |  | sky box and cloud layers around the camera (program, attributes and extra buffers set) |
| `reflection_picture` *(file)* |  | step 2 of the reflections |
| `water_boxes` *(file)* |  |  |
| `world_gl_water_over` |  |  |
| `world_gl_water_near` |  |  |
| `world_gl_reflections` |  |  |
| `water_second` *(file)* | `0x49d60` | the second textures (0x49d60, vertex shader 52 / pixel shader 1) |
| `water_env` *(file)* | `0x49fd0` | step 3 (0x49fd0), after the other water |
| `fog_gl_uniforms` |  |  |
| `world_gl_water_work` |  |  |
| `plants_water` *(file)* |  | pass 0 |
| `world_gl_water` |  |  |
| `world_gl_render` |  |  |
| `world_gl_reach` |  |  |
| `world_gl_mission_far` |  |  |
| `batch_cut` *(file)* |  | alpha test |
| `state_cmp` *(file)* |  | the same state |
| `key_cmp` *(file)* |  |  |
| `build_states` *(file)* |  | The index buffers anew, each texture's batches in state order |
| `world_gl_init` |  |  |
| `decal_rd32` *(file)* |  |  |
| `world_gl_decal_textures` |  |  |
| `world_gl_decal_add` |  |  |
| `world_gl_decals_tick` |  |  |
| `leaf_hidden` *(file)* |  | a leaf of a sector the game switched off (ShowSector |
| `lights_ready` *(file)* |  |  |
| `world_gl_ready` |  |  |
| `lights_draw` *(file)* |  |  |
| `blended_draw` *(file)* | `0x47e10` | the see-through level batches (0x47E10, decoded 2026-11-26) A batch whose texture word has bit 31 set is not drawn with the solid ones |
| `decals_draw` *(file)* |  |  |
| `box_outside` *(file)* |  |  |
| `leaves_in_view` *(file)* |  | which leaves are in view |
| `world_gl_draw` |  |  |
| `world_gl_free` |  |  |
| `world_gl_camera_basis` |  |  |
| `world_gl_camera` |  |  |
| `world_gl_free_shared` |  |  |

### xbox_chars.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `rds16` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `xbmodel_load` |  |  |
| `anim_load` *(file)* |  |  |
| `xbanimset_load` |  |  |
| `xbanimset_load_anims` |  |  |
| `xbanimset_free` |  |  |
| `rot_key` *(file)* |  | key i of a stream |
| `trans_key` *(file)* |  |  |
| `key_after` *(file)* |  | the first key from 1 on whose time (its low bits |
| `xbanim_sample` |  |  |
| `mat_mul` *(file)* |  | row-major a * b |
| `xbanim_skin` |  |  |
| `quat_nlerp` *(file)* |  | ClQuaternion::fastSlerp (the game's anim_quat_nlerp) |
| `xbanim_skin_blend` |  |  |
| `xbchars_load_bundle` |  |  |
| `xbchars_free` |  |  |

### xbox_pfx.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `xbpfx_func_name` |  |  |
| `xbpfx_param` |  |  |
| `func` *(file)* |  |  |
| `xbpfx_load` |  |  |
| `xbpfx_load_bundle` |  |  |
| `xbpfx_free` |  |  |
| `xbpfx_find` |  |  |
| `xbpfx_frame` |  |  |

### xbox_props.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `is_prop_tag` *(file)* |  |  |
| `read_prop_in` *(file)* |  | org / org_size |
| `read_prop` *(file)* |  |  |
| `xbprops_find` |  |  |
| `xbprops_load_bundle` |  |  |
| `xbprops_load_pfx` |  |  |
| `xbprops_free` |  |  |
| `xbprops_model_matrix` |  |  |

### xbox_texture.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `bpp_of` *(file)* |  | bytes per pixel of the uncompressed formats (0 = unknown / compressed) |
| `xbtex_is_dxt` |  |  |
| `xbtex_holes` |  |  |
| `xbtex_has_holes` |  |  |
| `is_linear` *(file)* |  |  |
| `xbtex_format_name` |  |  |
| `xbtex_parse` |  |  |
| `xbtex_mip_size` |  |  |
| `xbtex_mip_bytes` |  |  |
| `xbtex_mip_data` |  |  |
| `c565` *(file)* |  |  |
| `dxt_decode` *(file)* |  |  |
| `spread` *(file)* |  | NV2A swizzle |
| `swizzle_masks` *(file)* |  |  |
| `xbtex_texel_at` |  |  |
| `texel` *(file)* |  |  |
| `xbtex_decode_rgba` |  |  |
| `is_texture_tag` *(file)* |  |  |
| `xbtex_list_bundle` |  |  |

### xbox_world.c

| Function | Original | What it does |
|---|---|---|
| `rd32` *(file)* |  |  |
| `rd16` *(file)* |  |  |
| `rdf` *(file)* |  |  |
| `rt_word` *(file)* |  |  |
| `buffer` *(file)* |  |  |
| `xbworld_vertices` |  |  |
| `xbworld_indices` |  |  |
| `xbworld_shade_matrix` |  |  |
| `xbworld_texture` |  |  |
| `xbworld_texture_at` |  |  |
| `add_leaf_lists` *(file)* |  | water patches and plants of a leaf (formats session |
| `add_leaf` *(file)* |  |  |
| `xbworld_load` |  |  |
| `xbworld_load_bundle` |  |  |
| `xbworld_free` |  |  |

## src/platform/pc

### movie_pc.c

| Function | Original | What it does |
|---|---|---|
| `plat_movie_open` |  |  |
| `plat_movie_update` |  |  |
| `plat_movie_texture` |  |  |
| `plat_movie_loop` |  |  |
| `plat_movie_time_ms` |  |  |
| `plat_movie_close` |  |  |

### plat_pc.c

| Function | Original | What it does |
|---|---|---|
| `plat_set_data_root` |  |  |
| `plat_data_root` |  |  |
| `plat_log` |  |  |
| `plat_alloc` |  |  |
| `plat_free` |  |  |
| `ieq` *(file)* |  |  |
| `resolve_path` *(file)* |  | Resolve rel_path below the data root one component at a time, matching each component case-insensitively |
| `plat_file_open` |  |  |
| `plat_file_size` |  |  |
| `plat_file_read` |  |  |
| `plat_file_seek` |  |  |
| `plat_file_close` |  |  |
| `plat_file_load` |  |  |
| `plat_set_save_root` |  |  |
| `plat_save_root` |  |  |
| `save_path` *(file)* |  |  |
| `plat_save_write_later` |  | a small settings file, written at once (on the Vita by a thread of its own, in plat_vita.c) |
| `plat_save_write` |  |  |
| `plat_trophy_unlock` |  |  |
| `plat_save_read` |  |  |
| `plat_save_delete` |  |  |
| `plat_ticks_us` |  |  |
| `plat_sfx_play` |  |  |
| `plat_sfx_set_level` |  |  |
| `plat_sfx_borrow` |  |  |
| `plat_sfx_stop` |  |  |
| `plat_sfx_status` |  |  |
| `plat_sfx_pause` |  |  |
| `plat_stream_play` |  |  |
| `plat_stream_language` |  |  |
| `plat_stream_stop` |  |  |
| `plat_stream_set_level` |  |  |
| `plat_stream_playing` |  |  |
| `plat_sound_echo` |  |  |
| `plat_crumb` |  |  |
| `plat_watch_me` |  |  |
| `plat_crumb_of` |  |  |

### plat_sdl.c

| Function | Original | What it does |
|---|---|---|
| `audio_cb` *(file)* |  | the sound mixer (sound_mix.c) fills SDL's buffer from SDL's audio thread |
| `audio_open` *(file)* |  | The sound output |
| `plat_video_init` |  |  |
| `plat_video_shutdown` |  |  |
| `plat_video_drawable_size` |  |  |
| `plat_poll_input` |  |  |
| `plat_video_interval` |  |  |
| `plat_video_present` |  |  |
| `plat_video_memory_line` |  |  |
| `pad_axis` *(file)* |  |  |
| `dead_zone` *(file)* |  | a radial dead zone (XInput's suggested 7849 / 32767 for the left stick, about 0.24), the rest scaled back to 0 .. 1 |
| `plat_poll_pad` |  |  |
| `plat_poll_pad2` |  |  |
| `plat_poll_pad_nth` |  |  |

## src/platform/vita

### movie_vita.c

| Function | Original | What it does |
|---|---|---|
| `arena_init` *(file)* |  |  |
| `arena_end` *(file)* |  | given back when the player has returned all of it (also after a film that did not open |
| `mem_alloc` *(file)* |  |  |
| `mem_free` *(file)* |  |  |
| `on_event` *(file)* |  |  |
| `pool_alloc` *(file)* |  |  |
| `gpu_alloc` *(file)* |  |  |
| `gpu_free_now` *(file)* |  |  |
| `gpu_free` *(file)* |  |  |
| `make_textures` *(file)* |  |  |
| `plat_movie_open` |  |  |
| `plat_movie_update` |  |  |
| `plat_movie_texture` |  |  |
| `plat_movie_loop` |  |  |
| `plat_movie_time_ms` |  |  |
| `plat_movie_close` |  |  |

### plat_vita.c

| Function | Original | What it does |
|---|---|---|
| `plat_set_data_root` |  |  |
| `plat_data_root` |  |  |
| `plat_vita_log_open` |  |  |
| `plat_vita_log_open_as` |  |  |
| `plat_vita_log_close` |  |  |
| `plat_vita_set_log_hook` |  |  |
| `fix_format` *(file)* |  | newlib on the Vita prints %zu / %zd / %td literally and then misreads the following arguments (found in earlier ports) |
| `plat_vita_write_line` |  |  |
| `plat_log` |  |  |
| `plat_crumb` |  | (the main thread's only, and no system call in it |
| `plat_watch_me` |  |  |
| `plat_crumb_of` |  |  |
| `watch_threads` *(file)* |  |  |
| `watch_main` *(file)* |  |  |
| `plat_vita_watch` |  |  |
| `plat_vita_events` |  | each frame (plat_video_present) |
| `plat_alloc` |  |  |
| `plat_free` |  |  |
| `ieq` *(file)* |  |  |
| `resolve_path` *(file)* |  | Resolve rel_path below the data root one component at a time, matching each component case-insensitively (as plat_pc.c) |
| `plat_file_open` |  |  |
| `plat_file_size` |  |  |
| `plat_file_read` |  |  |
| `plat_file_seek` |  |  |
| `plat_file_close` |  |  |
| `plat_file_load` |  |  |
| `plat_set_save_root` |  |  |
| `plat_save_root` |  |  |
| `save_path` *(file)* |  |  |
| `plat_save_write` |  |  |
| `later_main` *(file)* |  | the thread that writes the small settings files |
| `plat_save_write_later` |  | a small settings file written by that thread, the game not waiting (written at once if there is no thread or no room) |
| `read_whole` *(file)* |  |  |
| `plat_save_read` |  |  |
| `plat_save_delete` |  |  |
| `plat_ticks_us` |  |  |

### plat_vita_gl.c

| Function | Original | What it does |
|---|---|---|
| `__wrap_shark_compile_shader_extended` |  |  |
| `plat_video_init` |  |  |
| `plat_video_shutdown` |  | vitaGL has no shut-down call |
| `plat_video_drawable_size` |  |  |
| `plat_poll_input` |  |  |
| `plat_video_interval` |  |  |
| `plat_video_present` |  |  |
| `plat_video_memory_line` |  |  |
| `stick` *(file)* |  | a stick byte (0..255, 128 = centre) to -1 .. 1 |
| `dead_zone` *(file)* |  | a radial dead zone (about XInput's 0.24), the rest scaled back to 0 .. 1 |
| `plat_poll_pad` |  |  |
| `plat_poll_pad2` |  |  |
| `plat_poll_pad_nth` |  |  |

### trophy_vita.c

| Function | Original | What it does |
|---|---|---|
| `setup_dialog` *(file)* |  |  |
| `trophy_main` *(file)* |  |  |
| `plat_trophy_unlock` |  |  |

[Home](Home) · previous: [Tips for developers](Tips-for-developers) · next: [Hidden content](Hidden-content)
