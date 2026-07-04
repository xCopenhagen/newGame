# CLAUDE.md — Branch Workflow Rules

## Branching Policy

1. **ASK before working on big features.** Whenever the user describes a big feature or significant task, ask: *"Should I branch off of main for this?"* Do not start building on main without confirming.

2. **Create a feature branch.** When the user says yes, create a new branch named after the feature (e.g., `feature/inventory-system`, `feat/pvp-matchmaking`), switch to it, and work there.

3. **Auto-commit as you go.** After each significant logical step (new file, working function, completed mechanic, fixed bug, etc.), commit with a clear descriptive message. Keep commits focused — one logical change per commit. Push the branch regularly.

4. **Merge only when told.** When the user says they've reviewed the work and want it merged, merge the feature branch back into main (prefer a merge commit, not squash). Then delete the remote and local feature branch.

## Reminders

- The CLAUDE.md file itself, config changes, and small fixes can go directly on main — only ask about branching for substantial feature work.
- For multi-session features, push the branch so it's available next time.
- Always pull the latest main before creating a new feature branch.