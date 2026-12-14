---
name: 24-systematic-diagnosis
description: Reproduce, rank falsifiable hypotheses and test them one at a time to find a bug's root cause, then report it without fixing. Use when asked to investigate, diagnose or explain a failure, and before fixing any bug.
---

# Skill 24 — Systematic Diagnosis

**Scope:** Any investigation of a bug, failure or unexpected behavior, in any subproject. This is the procedure for the **Detect** step in `CLAUDE.md`'s "Detection and resolution are separate steps"; it does not change that rule. A diagnosis ends with a report and a proposed fix, never with an applied one.

### The problem this solves

Guessing at a fix from the symptom is the most common way an agent wastes a loop: the patch lands where the wrong value surfaced instead of where it originated, the test passes for the wrong reason, and the real cause stays in place.

### Steps

1. **Load context first.** Read the subproject's `CLAUDE.md`, `ARCHITECTURE.md`'s relevant section and the code on the failing path before reproducing. A reproduction built on a wrong assumption about the system wastes the loop.
2. **State the symptom precisely:** expected versus actual, where it was observed, since when, for whom.
3. **Build a feedback loop that can go red:** a command or test that shows the failure, ideally deterministic and fast. If it cannot be reproduced, name the evidence that is missing (logs, data shape, environment) and stop there; do not guess a cause.
4. **Minimize** the reproduction until every remaining element matters.
5. **Rank three to five falsifiable hypotheses,** each with the observation that would confirm or refute it.
6. **Test one hypothesis at a time,** changing one variable. Instrument at component boundaries, not everywhere. Temporary instrumentation is tagged (for example `[DEBUG-a4f2]`) and removed before reporting; it is an investigation aid, not a fix, and never stays in the diff.
7. **Trace back to the source:** the cause is where the wrong value originates, not where it surfaces. List every caller of the code a fix would change.
8. **After three refuted attempts to explain the failure, stop** and question the diagnosis or the design, instead of trying a fourth.

For a performance problem, measure before proposing anything, and state the workload measured.

### Report

- The reproduction (command or test) and its result, labeled per Skill 20.
- The cause and the evidence that established it, or the hypotheses still open and the evidence needed to decide.
- Rejected hypotheses and why.
- A short **how it works** note for the failing path.
- The proposed fix, with a regression test at a correct seam, waiting for the user's authorization. If no correct seam for a test exists, report that as a design finding.

Redact secrets and personal data from logs and reports (Skill 07, Skill 18).

### Rationale

A diagnosis that names its evidence can be checked by someone else; one that names only a fix cannot. Keeping the procedure explicit is also what makes the separation between detecting and fixing practical instead of a formality.
