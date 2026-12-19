# Contracts

Shared names that more than one agent depends on. Change here first, then in code, then log it in ROADMAP.md.

## Folders and owners
| Folder | Owner agent |
|---|---|
| `scripts/core/`, `scenes/combatant/`, `scenes/pickups/`, `scenes/map/`, `resources/` | gameplay-dev |
| `scripts/bots/` | bot-ai-dev |
| `scripts/ui/`, `scenes/ui/` | ui-dev |
| `tests/` | qa-tester (each dev agent adds tests for its own code) |
| `.github/`, `export_presets.cfg`, `project.godot` settings, `addons/` | build-release |
| `docs/` | planner |

## Autoloads
| Name | Script | Purpose |
|---|---|---|
| `GameState` | `scripts/core/game_state.gd` | Coins, save/load to `user://save.json`, scene paths (below) |
| `MatchManager` | `scripts/core/match_manager.gd` | Timer, alive list, win check, emits match signals |

## Scenes and switching
- `GameState.MENU_SCENE = "res://scenes/ui/main_menu.tscn"`
- `GameState.MATCH_SCENE = "res://scenes/map/match.tscn"`
- Switch with `get_tree().change_scene_to_file()` using these constants only.
- The result screen is an overlay inside the match scene, not a separate scene.

## Visibility
`scripts/core/visibility.gd`, `class_name Visibility`, static `can_see(observer: Combatant, target: Combatant) -> bool`. The only visibility check; the player view and bots use it, and it ignores the reveal. The minimap uses static `can_see_on_minimap(observer: Combatant, target: Combatant) -> bool`: true for every fighter after `reveal_started`, otherwise true only for the observer itself (enemies never show on the minimap before the reveal).

## Combatant (shared by player and bots)
Scene `scenes/combatant/combatant.tscn`, root `CharacterBody2D`, script `scripts/core/combatant.gd`, group `combatants`.

Fields: `hp: int`, `ammo: int`, `is_hidden: bool`, `eliminations: int`, `display_name: String`, `is_player: bool` (true only for the human; GameState, HUD and result screen use it).

Methods:
- `move(direction: Vector2) -> void`: direction is normalised or zero.
- `try_shoot(direction: Vector2) -> bool`: false if no ammo or on cooldown.
- `take_damage(amount: int, source: Combatant) -> void`

Signals:
- `hp_changed(new_hp: int)`
- `ammo_changed(new_ammo: int)`
- `eliminated(victim: Combatant, killer: Combatant)`

Control: a child node named `Brain` drives the combatant by calling `move()` and `try_shoot()`.
- `scripts/core/player_brain.gd`: reads input (owned by gameplay-dev; joystick values come from ui-dev's `VirtualJoystick.value`).
- `scripts/bots/bot_brain.gd`: AI (owned by bot-ai-dev).

## MatchManager signals
- `match_started()`
- `time_changed(seconds_left: int)`
- `reveal_started()` (120 s elapsed, 60 s left)
- `match_ended(winner: Combatant, is_draw: bool)`

## Groups
| Group | Members |
|---|---|
| `combatants` | every Combatant |
| `batteries` | active battery pickups |
| `bushes` | hide zones (`Area2D`) |
| `spawn_points` | `Marker2D` spawn points |

## Config
`resources/match_config.tres` (`MatchConfig` resource). Holds every number from GDD §3–§8, including bot thresholds (§7). No magic numbers in scripts.

## UI
- `VirtualJoystick` (`scenes/ui/virtual_joystick.tscn`): `value: Vector2` (length 0–1), signal `released(last_value: Vector2)`.
- HUD reads only signals above. It never changes game state.
