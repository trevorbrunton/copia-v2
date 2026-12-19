# Agent instructions

<!-- task-handoff:begin v1 -->
## Persistent task handoff (Codex, Claude Code and other agents)

For every substantial development task (feature, multi-step fix, refactor, migration, architectural change or work likely to span sessions), maintain a version-controlled handoff in `docs/tasks/<task-id>/`. Small, self-contained edits do not require one.

- Before implementation: locate an existing task by issue, branch or objective; resume it instead of creating a duplicate. Otherwise allocate a unique ID (prefer `TASK-<issue-number>`; without an issue use `TASK-YYYYMMDD-<short-slug>`, adding a suffix if needed). Copy the templates in `docs/tasks/_template/`.
- Keep `plan.md` (objective, scope, acceptance criteria, steps and verification), `progress.md` (current state, completed/outstanding work, exact test results, defects/blockers, next action and branch/commit) and `decisions.md` (dated decisions, alternatives, rationale and consequences) current.
- Checkpoint after each meaningful implementation milestone, after significant decisions or verification, before switching models/agents, before a context reset, at any planned pause, and before marking work complete. Update the handoff in the same task branch/worktree as the work; include it in the next authorised commit/PR. If interrupted unexpectedly, the last checkpoint must still be useful.
- On resumption: read all three documents, inspect `git status`, branch, latest commits and actual code/diff, reconcile discrepancies, then continue from the next action. Verify recorded claims; never assume another agent's tests passed or overwrite unrelated changes.
- Do not store credentials, tokens, personal data or confidential logs. Record redacted evidence, actual commands/results and unrun tests explicitly. Do not push, commit, merge or deploy without the repository's normal authorisation and review rules.
- Completion requires updating the final status and acceptance criteria, recording remaining risks/unrun checks and linking the relevant issue/PR. Keep completed handoffs for history.

See [the task handoff workflow](docs/tasks/README.md). Follow existing repository-specific conventions and higher-priority instructions; use an equivalent existing task record rather than duplicating it if the repository already has one.
<!-- task-handoff:end -->
