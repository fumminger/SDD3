## Context

This change is verification-focused and applies to the existing single-file `tetris.html` implementation. No new gameplay feature is introduced; the goal is to validate consistency across desktop browsers and document evidence.

## Goals / Non-Goals

**Goals:**
- Provide a deterministic browser test matrix and execution checklist.
- Validate DAS/ARR, SRS, hold lockout, ghost projection, scoring/level updates, and lifecycle transitions.
- Persist verification outcomes in a durable report file.

**Non-Goals:**
- Refactoring or feature additions unrelated to failed verification checks.
- Mobile or touch-control validation.

## Decisions

### 1) Use a checklist-first verification document
Create a report template with per-browser rows and scenario-level pass/fail entries.

Why:
- Keeps verification auditable and comparable over time.
- Makes archive readiness explicit.

### 2) Separate verification from implementation changes
Only file additions/updates for test evidence and OpenSpec tasks are included unless failures are discovered.

Why:
- Minimizes scope and preserves stable baseline behavior.

### 3) Define explicit remediation path for failures
If any check fails, create follow-up issues/changes and link them from the report.

Why:
- Prevents ambiguous “known issue” states and keeps closure objective.

## Risks / Trade-offs

- [Browser unavailable in environment] → Mitigation: run checks on host system and commit results.
- [Subjective input-feel assessment] → Mitigation: use measurable expectations (repeat cadence present, no browser-repeat dependence).
- [Incomplete evidence] → Mitigation: enforce mandatory fields in checklist report.
