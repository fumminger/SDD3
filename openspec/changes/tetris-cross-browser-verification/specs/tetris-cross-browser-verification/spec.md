## ADDED Requirements

### Requirement: Desktop browser verification matrix
The verification process MUST include at least three desktop browser targets: one Chromium-based browser, Firefox, and one WebKit-based browser.

#### Scenario: Matrix completeness
- **WHEN** verification begins
- **THEN** the checklist contains identified versions for all required browser families

### Requirement: Deterministic gameplay verification checklist
The process MUST define executable scenarios for DAS/ARR input timing, SRS rotation behavior, hold lockout, ghost landing accuracy, scoring/level progression, and game-over/restart lifecycle.

#### Scenario: Checklist coverage
- **WHEN** a reviewer inspects the verification checklist
- **THEN** each required gameplay area has at least one explicit pass/fail scenario

### Requirement: Evidence capture and disposition
The process MUST record per-browser outcomes, execution date, tester identity, and notes; failures MUST be linked to follow-up work items or explicitly dispositioned.

#### Scenario: Failure traceability
- **WHEN** a scenario fails in any browser
- **THEN** the report includes a follow-up link or a documented disposition for the failure

### Requirement: Archive readiness gate
This change MUST be considered complete only when all scenarios pass across the matrix or all remaining failures have documented follow-up links.

#### Scenario: Completion decision
- **WHEN** the change is evaluated for archive
- **THEN** final disposition indicates either full pass status or a complete set of documented follow-up actions
