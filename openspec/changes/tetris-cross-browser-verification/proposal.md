# Proposal: Tetris Cross-Browser Verification Follow-up

## Why
The archived Tetris change left cross-browser sanity validation pending. A focused follow-up ensures input timing and gameplay behavior are consistent across desktop browsers before final sign-off.

## What Changes

### Scope
- Add a verification-only change for the existing single-file Tetris implementation.
- Define repeatable manual test scenarios for keyboard timing and core gameplay mechanics.
- Capture browser-by-browser pass/fail outcomes and remediation actions if gaps are found.

### Functional Requirements
1. Define a desktop browser matrix for verification.
2. Define an executable checklist for DAS/ARR timing behavior.
3. Define executable checks for SRS, hold lockout, ghost accuracy, scoring/level progression, and restart/game-over lifecycle.
4. Require test evidence capture in a durable document.
5. Define pass/fail exit criteria for completion.

## Acceptance Criteria
1. Browser matrix includes at least Chromium, Firefox, and one WebKit-based desktop browser.
2. A single checklist document exists with deterministic test steps and expected outcomes.
3. Verification outcomes are recorded per browser with date and tester identity.
4. Any failing behavior is linked to follow-up issues or explicit deferral notes.
5. Change can be archived once all checklist items are passed or dispositioned.

## Prioritized Implementation Order

### P0
1. Create browser matrix and test checklist.
2. Execute checks in all target browsers.
3. Record evidence and summarize outcomes.

### P1
4. Create follow-up fixes/tasks for failed checks.
5. Re-run targeted checks and close gaps.

## Impact

### Benefits
- Closes the only remaining validation gap from the Tetris delivery.
- Reduces risk of browser-specific regressions in keyboard-heavy gameplay.

### Risks
- Limited local browser availability in containerized/dev environments.

### Mitigations
- Allow evidence collection by human execution on host machine and store results in repo docs.
