## 1. Single-file foundation and state model

- [x] 1.1 Create single HTML scaffold with board canvas and side-panel regions for score/next/hold
- [x] 1.2 Define constants for board dimensions, timing values, scoring table, and piece metadata
- [x] 1.3 Implement canonical game state container (board, active piece, queue, hold, score, lines, level, lifecycle flags)

## 2. Core gameplay loop

- [x] 2.1 Implement fixed-timestep simulation loop with render pass separation
- [x] 2.2 Implement collision checks, piece merge, spawn failure detection, and game-over transition
- [x] 2.3 Implement line-clear resolution and deterministic score/line/level progression updates

## 3. Tetromino generation and rotation

- [x] 3.1 Implement 7-bag randomizer and queue refill/consume logic
- [x] 3.2 Implement all 7 tetromino shape states and spawn positioning rules
- [x] 3.3 Implement SRS rotation with JLSTZ and I kick tables plus O-piece behavior

## 4. Input and piece control systems

- [x] 4.1 Implement keyboard actions for left/right, rotate CW/CCW, soft drop, hard drop, and hold
- [x] 4.2 Implement DAS delay and ARR repeat cadence from internal timers (not browser key repeat)
- [x] 4.3 Implement lock-delay handling with bounded reset behavior during movement/rotation

## 5. UI rendering and previews

- [x] 5.1 Render board grid, active piece, and locked stack on canvas
- [x] 5.2 Render ghost piece projection using true hard-drop landing calculation
- [x] 5.3 Render hold and next preview panels and keep them synchronized with state
- [x] 5.4 Render score, level, and lines counters in the HUD panel

## 6. Lifecycle and verification

- [x] 6.1 Implement start/restart flow that resets all runtime state deterministically
- [x] 6.2 Validate acceptance scenarios for SRS wall-kicks, hold lockout, ghost accuracy, and DAS repeat behavior
- [ ] 6.3 Run cross-browser sanity checks for timing/input consistency on desktop browsers
