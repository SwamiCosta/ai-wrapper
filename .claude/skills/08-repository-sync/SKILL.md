---
name: 08-repository-sync
description: Sync main before starting a task, and verify PR state before pushing to a branch under review. Use before reading project source, creating a branch, pushing commits, or pushing to a branch that already has an open PR.
---

# Skill 08 — Repository Sync & Branch Safety

**Scope:** Every agent, in every repository it is about to act in — before starting a task, and before pushing to a branch that already has an open pull request.

### Rule — sync before the task

Before reading project source or task-specific documentation, implementing anything, creating a branch, running commands, or opening a PR — synchronize the repository:

1. `git checkout main`
2. `git pull`

This does not apply to an agent's own fixed mandatory reading (`ARCHITECTURE.md`, `CLAUDE.md`, `SKILLS.md`, a subproject `CLAUDE.md`, the agent's own `.md` file, and any Always-tier skill) — reading those is how an agent learns this rule, not an action taken on the project's current state.

If a task spans multiple repositories, sync each one before starting work in it. A second pull is not required for the same repository within the same task session.

### Rule — verify PR state before pushing to a reviewed branch

Once a PR has been submitted for human review, treat its branch as **potentially already merged** — even if only minutes have passed. Before pushing an additional commit to it, verify the PR's current state via the Git host's CLI or API.

If the PR is already merged: switch to `main`, pull, and open a fresh `task/*` branch. Never push to a merged branch — the commit is orphaned from the history that matters and can silently reintroduce superseded code. This applies equally when resuming work in a new session on a branch opened earlier.

### Rationale

Work started on a stale checkout can duplicate or conflict with changes already merged, and an assessment built on it no longer reflects `main`. Likewise, an agent can't tell from its local branch whether a human has acted on the PR in the meantime. Both checks cost seconds; skipping them costs lost work or racing PRs.
