---
name: 04-architect-review
description: Architect review checklist for a pull request opened by a Level 1 or Level 2 agent. Use when an architect agent is asked to review a PR; open together with 06-documentation-sync.
---

# Skill 04 — Architect Review

**Scope:** Any pull request opened by a Level 1 or Level 2 agent, in any subproject with a resident Level 3 architect.

### The rule

A PR from a developer or scribe agent is reviewed by that subproject's Level 3 architect (or Overseer, for root-level PRs) before it is presented to the user as ready. The architect may approve it for user review, request changes, or reject it — but never merge it; that authority stays with the user regardless of level.

This review step exists specifically to keep authorship and review separate — the same reason Skill 03 separates feature authorship from test authorship. An agent reviewing its own PR under a different persona in the same session collapses that separation; if you're ever tempted to do that, stop and flag it to the user rather than treat it as routine (see Skill 11's note on this).

### Review from a fresh session

The review runs in a session that did not write the change. The reviewer works from the PR itself — its description (the review brief, Skill 21), the diff and the project's documents — never from the authoring conversation. When the work was done in the current session, stop and hand the review off (Skill 11) instead of reviewing it here.

### What the architect checks

Three independent axes, each answered on its own:

- **Spec:** does the change match what the task actually asked for, with nothing missing and nothing extra (Skill 16 — scope discipline)?
- **Standards and architecture:** does it follow this project's documented rules and architecture, with any deviation explained? Does the code match the design the PR description claims? Does any hand-maintained reference or mirror document need a matching update in the same PR (Skill 06 — opened together with this skill)?
- **Correctness and risk:** concrete bugs, security issues, failure behavior, and whether the test coverage meets Skill 03's baseline. Are the description's `ran` claims real (Skill 20)? Does the change touch a protected action without the authorization to match?

### Reporting the review

- Verdict first: ready for the user, changes requested, or rejected.
- Verify each finding against the code before reporting it; drop what does not hold up.
- Tie a standards finding to the documented rule it breaks. A structural concern with no written rule behind it is labeled as a judgment call, not a violation.
- Missing documentation is reported as a limitation of the review, not replaced by an invented standard.

### Rationale

A second set of eyes catches what the author's own context made invisible to them — not because the author was careless, but because anyone deep in the implementation of a change loses some ability to see it the way a fresh reader will. Keeping that second look structurally separate, rather than optional or self-administered, is what makes it reliable.
