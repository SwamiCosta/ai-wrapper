---
name: 23-proportional-planning
description: Choose how much to plan from a change's uncertainty and consequence, and keep a living plan file for substantial work. Use before implementing any change, and when writing or updating a plan.
---

# Skill 23 — Proportional Planning

**Scope:** Any implementation task, in any subproject, by any agent that writes code. This skill decides how much preparation a change needs; it never replaces `CLAUDE.md`'s "Detection and resolution are separate steps" — when a task started as an investigation, the plan still waits for the user's approval at every tier.

### The problem this solves

A one-line fix and a schema change do not deserve the same preparation. Without a rule, agents either skip planning on work that needed it, so consequential decisions get made silently inside thousands of lines of code, or they write long plans for trivial changes that nobody reads.

### Rule — choose a tier from uncertainty and consequence, not size

| Tier | When | Preparation | Checkpoint |
|---|---|---|---|
| **Small and understood** | Behavior and location are clear, the change is reversible, no new surface | Two to four lines in the conversation: intent, location, how it will be checked | Inspect the actual change and its behavior |
| **Substantial** | New behavior across modules, or a new or changed interface | A plan file (contents below) | Share the plan; continue unless a blocking decision is open |
| **Uncertain or consequential** | Unknown cause, competing designs, data or security consequences, effects that are hard to reverse | The substantial plan, plus the evidence, the options and the blocking decision | Resolve the blocking decision with the user before the affected work |

Authorization, security, schema or data changes, public contracts, money, cross-repository work and new infrastructure raise the tier. They are signals for the assessment, not permission gates: running a protected action still needs the user's authorization under `CLAUDE.md`, whatever the tier. A one-line authorization change can be consequential; a large presentation-only change can be small.

### Rule — plan contents (substantial and above)

- **Problem and scope:** current behavior, desired behavior, what is out of scope, acceptance examples.
- **Ownership:** which module owns each business rule.
- **Files:** each file to create, change or delete, with its responsibility in one line.
- **Interfaces:** new or changed types and signatures, including errors and nullable values.
- **Call graph:** one representative request traced through the changed components, in the format below.
- **Failure behavior:** transactions, side effects, retries, and what happens on partial failure.
- **Slices:** thin end-to-end increments, each with what it demonstrates and how it is checked.
- **Decisions:** what is fixed, what the implementer may choose, assumptions, rejected alternatives, and open decisions marked blocking or nonblocking (Skill 13 decides which questions go to the user).

A list such as "build the API, build the UI, add tests" is not a plan for substantial work. A plan longer than the code it describes is a sign it should be cut.

### Call graph format

One line per call, indented by depth, each marked `new`, `changed` or `existing`, with its path and the rule it owns when it owns one:

```text
POST /invoices/:id/void                     (new)       api/invoices/routes.ts
  → InvoiceService.void(id, actor)          (new)       api/invoices/service.ts   owns: only unpaid invoices can be voided
    → InvoiceRepository.setStatus(id, ...)  (changed)   api/invoices/repository.ts
    → AuditLog.record(event)                (existing)  api/audit/log.ts
```

Show the boundaries where side effects happen (writes, queues, emails, payments), not every helper on the way. It is a static graph of the design, not a captured runtime stack.

### Rule — the plan file is a living record

- **Path:** `docs/plans/YYYY-MM-DD-<slug>.md` in the repository that changes, unless that subproject's `CLAUDE.md` names another path or keeps plans local.
- **Header:** `Status: draft | agreed | in progress | done | superseded`, the date, and the related task ID (Skill 14) or PR.
- **Living sections**, updated during implementation: a decisions log, a deviations log (what changed, why, consequence) and the verification evidence (Skill 20).
- When evidence contradicts the plan, update the plan and say why. Never follow a contradicted plan to appear compliant.
- When stopping mid-task, update the status, the next step and what is still unverified, so the next session can resume from the file instead of from a conversation summary.

### Rule — reassess when the ground moves

Re-tier and update the plan when a new surface appears, the touched files exceed the planned set, evidence contradicts the plan, the same approach fails twice, or the user changes the scope. Tell the user in one line.

### Rationale

A plan exists to make consequential decisions reviewable before a large implementation exists. Scaling it to the risk keeps that benefit where it matters without turning small changes into paperwork.
