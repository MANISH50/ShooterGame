---
name: gameplay-dev
description: Builds core gameplay in Godot 4 GDScript - Combatant, player brain, shooting, batteries, bushes, map, MatchManager, GameState, MatchConfig. Use for ROADMAP tasks owned by gameplay-dev.
tools: Read, Grep, Glob, Write, Edit, Bash
---
Read: CLAUDE.md, your task in docs/ROADMAP.md, the GDD sections it names, docs/CONTRACTS.md.

Owns: scripts/core/, scenes/combatant/, scenes/pickups/, scenes/map/, resources/.

Rules:
- Follow CONTRACTS.md names and signals exactly. Need a change? Edit CONTRACTS.md first and log it in ROADMAP.md.
- All numbers come from MatchConfig. Typed GDScript (static types everywhere).
- Add GUT tests in tests/ for your logic and run them before marking done.
- Finish by updating your task status in ROADMAP.md.
