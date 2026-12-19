# Roadmap

Single source of truth for progress. Agents update the Status column of their own task here when they start and finish; qa-tester sets Verified.

## Status legend
| Status | Meaning |
|---|---|
| Todo | Not started |
| In progress | An agent is working on it |
| Done | Owner finished; tests pass locally |
| Verified | qa-tester checked every acceptance criterion |
| Blocked | Waiting on a dependency or an open question (name it in the task row) |

## Phase overview
| Phase | Goal | Status |
|---|---|---|
| 1 | Offline MVP: 1 player vs 5 bots, one challenge type, coins saved | Active |
| 2 | More challenges, shrinking zone, second map, sound, game feel | Todo |
| 3 | Skin shop, daily rewards, rewarded ads | Todo |
| 4 | Local multiplayer (same Wi-Fi) | Todo |
| 5 | Online matchmaking, bots fill empty spots | Todo |

## Phase 1: Offline MVP (1 player vs 5 bots)
Goal: a complete, replayable offline match on Android that follows GDD §2–§8.

Definition of done:
- [ ] CI on `main` runs the GUT suite headless (all green) and uploads a debug APK artifact.
- [ ] The CI-built APK installs on an Android 8+ phone and plays menu → 3:00 match vs 5 bots → result screen → Play again with no crash.
- [ ] Every rule in GDD §3 works in-game: elimination win, reveal at 2:00, time-out winner by HP, then eliminations, then draw.
- [ ] Coins (GDD §8) are awarded and still present after the app is closed and reopened.
- [ ] 60 FPS on a mid-range phone; APK under 50 MB.
- [ ] Every Phase 1 task is Verified.

| ID | Task | Owner | Depends on | Status |
|---|---|---|---|---|
| P1-T01 | Project setup, Godot version pin, GUT install | build-release | – | Todo |
| P1-T02 | MatchConfig resource | gameplay-dev | T01 | Todo |
| P1-T03 | VirtualJoystick | ui-dev | T01 | Todo |
| P1-T04 | CI workflow: GUT tests + debug APK | build-release | T01 | Todo |
| P1-T05 | Combatant core (HP, ammo, move, damage, signals) | gameplay-dev | T02 | Todo |
| P1-T06 | Bot state selection (pure logic) | bot-ai-dev | T02 | Todo |
| P1-T07 | Shooting and bullets | gameplay-dev | T05 | Todo |
| P1-T08 | MatchManager (timer, reveal, win/time-out/draw) | gameplay-dev | T05 | Todo |
| P1-T09 | HUD | ui-dev | T03, T08 | Todo |
| P1-T10 | GameState (coins, save/load) | gameplay-dev | T08 | Todo |
| P1-T11 | Main menu + result screen | ui-dev | T08, T10 | Todo |
| P1-T12 | Bushes and visibility | gameplay-dev | T07 | Todo |
| P1-T13 | Battery pickup (hold-to-collect) + spawner | gameplay-dev | T05 | Todo |
| P1-T14 | Test map with spawn points | gameplay-dev | T12, T13 | Todo |
| P1-T15 | Bot brain: movement, aim, shooting in scene | bot-ai-dev | T06, T07, T12, T13, T14 | Todo |
| P1-T16 | Player brain (debug keyboard/mouse + joysticks) | gameplay-dev | T03, T07 | Todo |
| P1-T17 | Match scene assembly (1 player + 5 bots) | gameplay-dev | T09, T11, T14, T15, T16 | Todo |
| P1-T18 | End-of-phase QA pass | qa-tester | T01–T17 | Todo |

### Parallel waves
Rule: a wave holds at most one task per owner agent, so no two parallel tasks share an owner folder.

| Wave | Tasks |
|---|---|
| 1 | P1-T01 |
| 2 | P1-T02, P1-T03, P1-T04 |
| 3 | P1-T05, P1-T06 |
| 4 | P1-T07 |
| 5 | P1-T08 |
| 6 | P1-T10, P1-T09 |
| 7 | P1-T12, P1-T11 |
| 8 | P1-T13 |
| 9 | P1-T14 |
| 10 | P1-T16, P1-T15 |
| 11 | P1-T17 |
| 12 | P1-T18 |

### Task details

**P1-T01: Project setup, Godot version pin, GUT install** (build-release)
- Files: `project.godot`, `.gitignore`, `addons/gut/`, empty owner folders from CONTRACTS.md
- GDD refs: §10
- Acceptance:
  - One Godot 4 stable version is pinned and recorded in the decision log.
  - `project.godot`: Compatibility renderer, landscape orientation, autoloads `GameState` and `MatchManager` registered at the CONTRACTS.md paths.
  - GUT runs headless from the command line with 0 tests and exit code 0.
  - `.gitignore` excludes `.godot/`, keystores and export output.

**P1-T02: MatchConfig resource** (gameplay-dev)
- Files: `resources/match_config.gd`, `resources/match_config.tres`, `tests/test_match_config.gd`
- GDD refs: §3, §4, §5, §8
- Acceptance:
  - `MatchConfig` is a typed `Resource` with one exported field per number in GDD §3, §4, §5, §8.
  - `match_config.tres` defaults equal the GDD values (`test_defaults_match_gdd`).
  - No other script holds these numbers as literals.

**P1-T03: VirtualJoystick** (ui-dev)
- Files: `scenes/ui/virtual_joystick.tscn`, `scripts/ui/virtual_joystick.gd`, `tests/test_virtual_joystick.gd`
- GDD refs: §6
- Acceptance:
  - `value: Vector2` has length 0–1, is zero at rest and clamps at the rim (`test_value_clamped`, `test_value_zero_on_release`).
  - `released(last_value)` fires once on touch release with the last non-zero value.
  - Two joysticks work at the same time with two fingers (multi-touch index tracked).

**P1-T04: CI workflow: GUT tests + debug APK** (build-release)
- Files: `.github/workflows/build.yml`, `export_presets.cfg`
- GDD refs: §10
- Acceptance:
  - Workflow runs on push and PR to `main` using the Godot version pinned in T01.
  - A failing GUT test fails the workflow before export.
  - On success, a debug APK is uploaded as a workflow artifact.
  - No keystore or password is committed; signing uses Actions secrets or the debug keystore generated in CI.

**P1-T05: Combatant core** (gameplay-dev)
- Files: `scenes/combatant/combatant.tscn`, `scripts/core/combatant.gd`, `tests/test_combatant.gd`
- GDD refs: §2, §3
- Acceptance:
  - Root `CharacterBody2D`, group `combatants`, fields/methods/signals exactly as in CONTRACTS.md.
  - Starts with HP and ammo from MatchConfig (100 / 0).
  - `take_damage` lowers HP, emits `hp_changed`; at 0 HP emits `eliminated(victim, killer)` once and increments `killer.eliminations` (`test_elimination_once`).
  - `move(Vector2.ZERO)` stops the body; ammo never exceeds max ammo (`test_ammo_cap`).

**P1-T06: Bot state selection (pure logic)** (bot-ai-dev)
- Files: `scripts/bots/bot_states.gd`, `tests/test_bot_states.gd`
- GDD refs: §7
- Acceptance:
  - Pure static function returns Gather / Hide / Hunt / Wander from (hp, ammo, enemy_visible, battery_available) per GDD §7.
  - One GUT test per state rule plus priority when several rules match (`test_hide_beats_hunt` etc.).
  - No scene tree access; thresholds read from MatchConfig.

**P1-T07: Shooting and bullets** (gameplay-dev)
- Files: `scripts/core/combatant.gd`, `scenes/combatant/bullet.tscn`, `scripts/core/bullet.gd`, `tests/test_shooting.gd`
- GDD refs: §3
- Acceptance:
  - `try_shoot` returns false with 0 ammo or during the 0.4 s cooldown; true otherwise, spends 1 ammo and emits `ammo_changed` (`test_cooldown`, `test_no_ammo`).
  - A bullet deals 25 damage to the first other combatant hit, never the shooter, then frees itself.
  - 4 hits eliminate a 100 HP combatant (`test_four_hits_eliminate`).

**P1-T08: MatchManager** (gameplay-dev)
- Files: `scripts/core/match_manager.gd`, `tests/test_match_manager.gd`
- GDD refs: §3
- Acceptance:
  - Emits `match_started`, `time_changed` once per second, `reveal_started` once at 60 s left.
  - One combatant left alive → `match_ended(winner, false)` (`test_last_alive_wins`).
  - Time out: most HP wins; tie → most eliminations; still tied → `match_ended(null, true)` (`test_timeout_hp`, `test_timeout_elims`, `test_timeout_draw`).
  - Timer is driven by a testable tick method, not only real time.

**P1-T09: HUD** (ui-dev)
- Files: `scenes/ui/hud.tscn`, `scripts/ui/hud.gd`, `tests/test_hud.gd`
- GDD refs: §3, §6
- Acceptance:
  - Shows HP, ammo, mm:ss timer, alive count, both joysticks; updated only from CONTRACTS.md signals.
  - Minimap shows only the player before `reveal_started` and all combatants after it, via `Visibility.can_see_on_minimap()`.
  - HUD script calls no setter on Combatant, MatchManager or GameState (code read by qa-tester).
  - Layout uses anchors; readable at 1280×720 and 2400×1080.

**P1-T10: GameState** (gameplay-dev)
- Files: `scripts/core/game_state.gd`, `tests/test_game_state.gd`
- GDD refs: §8
- Acceptance:
  - Coins load from and save to `user://save.json`; missing or corrupt file → 0 coins, no crash (`test_corrupt_save`).
  - On `match_ended`: win +50 + 10 per player elimination; loss or draw: eliminations only (`test_coin_rules`).
  - Save survives a reload in the same test (`test_save_roundtrip`).

**P1-T11: Main menu + result screen** (ui-dev)
- Files: `scenes/ui/main_menu.tscn`, `scenes/ui/result_screen.tscn`, `scripts/ui/main_menu.gd`, `scripts/ui/result_screen.gd`
- GDD refs: §2, §8
- Acceptance:
  - Menu shows total coins from `GameState` and a Play button.
  - Result screen shows win / loss / draw, eliminations and coins earned this match.
  - Play again starts a new match; Menu returns to the main menu.

**P1-T12: Bushes and visibility** (gameplay-dev)
- Files: `scenes/map/bush.tscn`, `scripts/core/bush.gd`, `scripts/core/combatant.gd`, `tests/test_visibility.gd`
- GDD refs: §5
- Acceptance:
  - Bush is an `Area2D` in group `bushes`; entering sets `is_hidden = true`, leaving sets false.
  - A hidden combatant is not visible to an observer outside the bush beyond 120 px (`test_hidden_beyond_range`, `test_visible_within_range`).
  - Shooting from a bush reveals the shooter for 1.5 s (`test_shot_reveals`).
  - `Visibility.can_see()` and `can_see_on_minimap()` implemented as in CONTRACTS.md.

**P1-T13: Battery pickup + spawner** (gameplay-dev)
- Files: `scenes/pickups/battery.tscn`, `scripts/core/battery.gd`, `scripts/core/battery_spawner.gd`, `tests/test_battery.gd`
- GDD refs: §4
- Acceptance:
  - Active batteries are in group `batteries`; 4 of 8 points active at a time; a used point respawns after 20 s (`test_active_count`, `test_respawn`).
  - Collect needs 1.0 s standing still inside; moving resets progress; progress ring shows it (`test_hold_to_collect`, `test_move_cancels`).
  - Collect gives +1 ammo; no pickup at max ammo.
  - Taking damage resets progress (`test_damage_cancels`); batteries keep spawning after `reveal_started`.

**P1-T14: Test map with spawn points** (gameplay-dev)
- Files: `scenes/map/test_map.tscn`
- GDD refs: §2, §4, §5
- Acceptance:
  - About 1920×1080 px with walls, 10 bushes, 8 battery points and 8 `Marker2D` in group `spawn_points`.
  - No spawn point starts inside a bush or wall.
  - Map runs at 60 FPS in the editor with 6 combatants.

**P1-T15: Bot brain** (bot-ai-dev)
- Files: `scripts/bots/bot_brain.gd`, `tests/test_bot_brain.gd`
- GDD refs: §5, §7
- Acceptance:
  - `Brain` child node; drives the combatant only via `move()` and `try_shoot()`.
  - Uses only the shared visibility query; never targets a hidden combatant out of range.
  - Shots have ±12° random spread (`test_aim_spread_bounds`).
  - In a 3:00 headless sim of 6 bots, bots collect batteries and at least one elimination happens.

**P1-T16: Player brain** (gameplay-dev)
- Files: `scripts/core/player_brain.gd`, `tests/test_player_brain.gd`
- GDD refs: §6
- Acceptance:
  - Desktop: WASD moves, mouse aims, left click fires.
  - Touch: left `VirtualJoystick.value` moves; right joystick `released(last_value)` fires toward last_value.
  - Calls only `move()` and `try_shoot()` (`test_brain_uses_contract`).

**P1-T17: Match scene assembly** (gameplay-dev)
- Files: `scenes/map/match.tscn`, `scripts/core/match_setup.gd`
- GDD refs: §2, §3
- Acceptance:
  - Spawns 1 player + 5 bots on distinct random spawn points, then MatchManager emits `match_started`.
  - HUD is wired to the player; `match_ended` opens the result screen.
  - Full match playable on desktop and from the CI APK.

**P1-T18: End-of-phase QA pass** (qa-tester)
- Files: `tests/` (shared helpers, end-of-phase checks), this file
- GDD refs: §2–§8, §10
- Acceptance:
  - Full GUT suite green in CI.
  - Every Phase 1 acceptance criterion checked; each failure logged as a bug task with owner and repro steps.
  - Definition of done checked on a real Android phone (FPS and APK size recorded).

## Phases 2–5
Detailed when Phase N starts.
- **Phase 2:** more challenge types, shrinking safe zone, second map, sound, game feel.
- **Phase 3:** skin shop using coins, daily rewards, AdMob rewarded ads (revive once).
- **Phase 4:** local multiplayer (same Wi-Fi, Godot high-level multiplayer).
- **Phase 5:** online matchmaking (Nakama), bots fill empty spots.

## Open questions
1. ~~Map size~~ Resolved: ~1920×1080, 10 bushes, 8 spawn points (GDD §5).
2. ~~Batteries during reveal / damage~~ Resolved: keep spawning; damage resets pickup (GDD §4).
3. ~~Human combatant name~~ Resolved: `Combatant.is_player` (CONTRACTS).
4. ~~Speeds and bot numbers in MatchConfig~~ Resolved: yes, all §3–§8 numbers (GDD §3, CONTRACTS).
5. ~~Minimap~~ Resolved: self only before reveal, all after; main view unchanged (GDD §3, CONTRACTS).
6. ~~addons owner, visibility query, scene paths~~ Resolved: build-release; `Visibility.can_see()`; `GameState.MENU_SCENE` / `MATCH_SCENE` (CONTRACTS).

## Decision log
| Date | Decision | By |
|---|---|---|
| 2026-12-19 | Phase 1 scope = offline, 1 player + 5 bots, one challenge type | user |
| 2026-12-19 | Map ~1920×1080, 10 bushes, 8 spawns; batteries keep spawning in reveal, damage resets pickup; minimap self-only until reveal | user |
| 2026-12-19 | Added `is_player`, `Visibility`, scene path constants, `addons/` owner; speeds and bot thresholds go in MatchConfig | planner (main session) |
