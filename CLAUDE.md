# Hide & Shoot (working title)

Godot 4 (GDScript) Android game: top-down 2D battle royale. Players start with no ammo, finish challenges to earn bullets, last one alive wins coins.

## Read order (load only what the task needs)
1. `docs/ROADMAP.md`: current phase, task status, who owns what. Single source of truth for progress.
2. `docs/GDD.md`: design rules. Read only the sections your task names.
3. `docs/CONTRACTS.md`: node names, groups, signals, autoloads. Read it before writing code that another agent's code touches.

## Rules
- Build one phase at a time. Do not build features from a later phase.
- One task = one owner agent (see `.claude/agents/`). Stay inside the folders your agent owns.
- Changing a contract: update `docs/CONTRACTS.md` first, then the code, then add a line to the ROADMAP decision log.
- Every gameplay script gets a GUT test in `tests/`. Run tests before marking a task done.
- When a task is done: set its status in ROADMAP.md and add one line to the decision log if you decided something. Keep notes in the files, not in chat.
- In-game coins only. No real-money rewards, ever.
- No company code, data or secrets in this repo.
