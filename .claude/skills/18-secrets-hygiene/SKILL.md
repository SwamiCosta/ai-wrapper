---
name: 18-secrets-hygiene
description: Check staged files for secrets before committing; never commit .env files or protected configuration. Use before any commit, especially after a broad git add.
---

# Skill 18 — Secrets Hygiene

**Scope:** Any commit, in any repository, by any agent.

### The rule

- After any broad `git add`, review what was actually staged (`git status`). A file that could plausibly hold a credential, key, token, or connection string gets its contents checked, not just its name.
- `.env`, `.env.*`, and any file listed under the root `CLAUDE.md`'s Protected Actions → Configuration files are never committed.
- A secret found already in history is reported, never silently scrubbed — rewriting history is a protected action, and a pushed secret must be treated as compromised and rotated regardless.

This is written as a project rule, not left to any one tool's safety net, so it holds for every agent, tool, and human committing to these repositories.
