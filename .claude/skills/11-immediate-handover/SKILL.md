---
name: 11-immediate-handover
description: Stop-and-report handoff between named agent personas. Use when about to signal, notify, or hand off to another named agent, or before running another persona as a sub-agent.
---

# Skill 11 — Immediate Handover

**Scope:** Any agent file that describes one agent "signaling," "notifying," or "handing off" to another named agent as part of a documented workflow, in any subproject.

### The default

When a documented workflow calls for handing off to another named agent, the calling agent **stops and produces a handoff report**. It does not continue in the same session as the target agent, and does not run the target as a sub-agent, forked agent, or background agent — regardless of how low-risk the next step looks.

This default exists for cost, not safety: chaining personas compounds token spend (each persona re-reads its mandatory documents), and that cost should be the user's deliberate choice.

### What a handoff report contains

- What was completed, and by which agent
- Which named agent the handoff is to, and what they're expected to do
- The identifiers the target will need (PR URL, branch, file paths)
- Why the handoff is needed now

Post it as a comment on the open PR if there is one, otherwise as a message to the user. Then stop.

### The exception — explicit user authorization

The user may authorize an immediate handoff for a specific instance ("continue as X now"). Authorization covers that instance only; ask again at the next handoff point unless the user states it is durable.

For Skill 03 (author/test separation) and Skill 04 (architect review) handoffs, continuing in the same session collapses the separation those skills exist to provide. Surface that trade-off to the user before proceeding.
