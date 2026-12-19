# Persistent development handoffs

A task's source-controlled records are the portable context shared by all human and AI contributors. They complement the issue, code, tests, ADRs and PR; they never replace them or grant permission to publish.

## Start or resume

1. Check the issue, current branch and existing `docs/tasks/` directories. If resuming, use the existing task ID.
2. Create a uniquely named `docs/tasks/TASK-<issue-number>/` or `docs/tasks/TASK-YYYYMMDD-<short-slug>/` directory and copy the three files from [`_template/`](_template/). Add a suffix if the ID collides. One task per unit of independently reviewable work; keep related changes together.
3. Populate the plan before substantive edits. Record unknowns explicitly, and update the plan as verified facts change.
4. Keep a current snapshot in `progress.md`; replace stale summaries instead of accumulating a transcript. Append significant decisions in `decisions.md`, linking an existing ADR where applicable. No duplicate design documentation.
5. Update at meaningful milestones: a working increment, changed scope or architecture, test/CI result, before a model switch or context reset, before a planned pause, and at close. Commit handoff updates with the corresponding work when authorised; do not publish unexpectedly.
6. For a new agent: select the same task branch/worktree, read the three files, inspect actual working state and validate the next action. If using another machine, transfer committed changes through the normal approved remote workflow. Uncommitted work remains local. Never force-reset another agent's work.

## Minimum completion evidence

Acceptance criteria, exact verification command(s) and outcome(s), failed or unrun checks, residual defects/risks, issue/PR links, and either completed status or a concrete next action. Report blockers honestly. Retain completed records. Keep notes concise, factual, and redacted; don't record secrets, private user data, or raw sensitive logs.

This workflow is provider-independent and requires no API subscription, runtime dependency, or external service. It applies to substantial tasks only. Existing project-specific instructions and review requirements remain in force.
