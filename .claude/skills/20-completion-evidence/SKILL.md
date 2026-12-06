---
name: 20-completion-evidence
description: Completion claims cite the command run and its actual output, or say what was not verified. Use before reporting any task, or part of a task, as done.
---

# Skill 20 — Completion Evidence

**Scope:** Any agent about to report a task, or part of a task, as done.

### The rule

A completion claim cites its evidence: the command that was run and its actual result, or the steps taken to check a UI and what was observed. A claim without cited evidence is reported as **unverified**, not as done — and anything that wasn't checked is stated as not checked, never implied.

- Bug fix: name the test that now passes and failed before the fix.
- UI change: state that the feature was exercised in a running app and what was observed — or that it wasn't, and why.
- Migration: cite the migration tool's output.

### Rationale

"Tests pass" is a claim the reader must trust or re-verify; "ran `npm test`, 42 passed" is checkable. The difference is what makes the agent's own verification worth anything to the reader.
