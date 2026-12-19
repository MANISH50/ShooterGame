# Game Design Document: Hide & Shoot

Version 0.1 · Scope: Phase 1 (MVP) is defined in detail. Later phases are listed in §9 only as headlines.

## 1. Pitch
Top-down 2D survival shooter on Android. Six fighters drop into a small arena with **zero ammo**. Finish challenges to earn bullets, hide to stay alive, and be the last one standing to win coins.

## 2. Core loop
1. Match starts: 1 player + 5 bots spawn at random spawn points, 0 ammo, 100 HP.
2. Explore → complete challenges → earn ammo.
3. Hide in bushes or hunt others.
4. Shoot to eliminate. A fighter at 0 HP is out.
5. Last fighter alive wins. Coins are awarded and saved.
6. Result screen → Play again.

The tension is the choice between **safety** (hide, wait) and **power** (move into the open to finish challenges).

## 3. Match rules (Phase 1)
| Rule | Value |
|---|---|
| Fighters | 6 (1 human + 5 bots) |
| Start HP / ammo | 100 / 0 |
| Max ammo carried | 6 |
| Bullet damage | 25 (4 hits to eliminate) |
| Fire cooldown | 0.4 s |
| Move speed | 200 px/s (starting value, tune in playtest) |
| Bullet speed / range | 600 px/s / 500 px |
| Match length | 3:00 |
| Reveal at 2:00 elapsed (1:00 left) | Before: minimap shows only you. After: all fighters shown on the minimap for the rest of the match. Bushes still hide fighters in the main view |
| Time out at 3:00 | Fighter with the most HP wins. Tie → most eliminations. Still tied → draw, no coins |

All values in §3–§8, including bot thresholds in §7, live in one config resource (`MatchConfig`) so balancing never needs a code change.

## 4. Challenges (Phase 1: one type)
**Battery collect:** batteries spawn at fixed points (8 points, 4 active at a time; a used point respawns after 20 s). Walk over a battery → +1 ammo. Pickup takes 1.0 s standing still with a progress ring, so collecting is a risk. Taking damage resets the pickup progress. Batteries keep spawning until the match ends, including during the reveal.

Later challenge types (zone hold, crate lock) are in Phase 2.

## 5. Hiding
- **Test map (Phase 1):** about 1920×1080 px (1.5 screens wide), 10 bushes, 8 battery points, 8 spawn points.
- **Bush:** a fighter inside a bush is invisible to others outside the bush beyond 120 px.
- Shooting from a bush reveals the shooter for 1.5 s.
- Bots follow the same visibility rules as the player. No cheating AI.

## 6. Controls (landscape)
- Left virtual joystick: move.
- Right virtual joystick: aim; release to fire (if ammo > 0 and cooldown is ready).
- Desktop debug: WASD + mouse.

## 7. Bots (Phase 1)
State machine with four states:
- **Gather:** go to the nearest active battery when ammo < 3.
- **Hide:** go to the nearest bush when HP < 50 or ammo = 0 and an enemy is visible.
- **Hunt:** chase the nearest visible enemy when ammo ≥ 1.
- **Wander:** otherwise, move to random points.
Aim error: ±12° random spread so bots are beatable. One difficulty level in Phase 1.

## 8. Economy and saving
- Win: +50 coins. Each elimination: +10 coins. Draw or loss: elimination coins only.
- Coins are saved locally (`user://save.json`). Nothing to spend them on in Phase 1; the shop comes in Phase 3.

## 9. Later phases (headlines only, detailed when their turn comes)
- **Phase 2:** more challenge types, shrinking safe zone, second map, sound, game feel.
- **Phase 3:** skin shop using coins, daily rewards, AdMob rewarded ads (revive once).
- **Phase 4:** local multiplayer (same Wi-Fi, Godot high-level multiplayer).
- **Phase 5:** online matchmaking (Nakama), bots fill empty spots.

## 10. Tech
- Godot 4 stable (version pinned in task P1-T01), GDScript, 2D, Compatibility renderer for low-end phones.
- Target: Android 8+, 60 FPS on a mid-range phone, APK under 50 MB.
- Tests: GUT. Builds: GitHub Actions → APK artifact (same approach as burger-zone).
- Art: simple shapes or CC0 assets in Phase 1. Credit every asset in `assets/CREDITS.md`.
