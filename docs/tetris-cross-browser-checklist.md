# Tetris Cross-Browser Checklist

Date: <!-- YYYY-MM-DD -->
Tester: <!-- name -->
Build/Commit: <!-- optional commit hash -->
File under test: tetris.html

## Browser Matrix

- [ ] Chromium (version: ___, OS: ___)
- [ ] Firefox (version: ___, OS: ___)
- [ ] WebKit-based desktop browser (Safari or equivalent, version: ___, OS: ___)

## Verification Scenarios

### Input timing
- [ ] DAS starts after initial delay while holding Left/Right.
- [ ] ARR repeats horizontal movement while key remains held.
- [ ] Behavior does not depend on browser native key repeat settings.

### Rotation and movement
- [ ] SRS wall-kick behavior works near left/right walls.
- [ ] SRS kick resolution behaves correctly against stack collisions.
- [ ] Hard drop lands exactly at lowest valid row and locks immediately.

### Core mechanics
- [ ] Hold allows at most one swap per spawn cycle.
- [ ] Ghost piece matches true hard-drop landing position.
- [ ] Line clears update score, lines, and level as expected.
- [ ] Game-over occurs on spawn failure; restart resets state cleanly.

## Results by Browser

### Chromium
- Result: PASS / FAIL
- Notes:

### Firefox
- Result: PASS / FAIL
- Notes:

### WebKit
- Result: PASS / FAIL
- Notes:

## Defects / Follow-up

- Issue/Change link:
- Severity:
- Repro steps:
- Disposition:

## Final Disposition

- [ ] All scenarios passed in all browsers
- [ ] Remaining failures documented with follow-up links
