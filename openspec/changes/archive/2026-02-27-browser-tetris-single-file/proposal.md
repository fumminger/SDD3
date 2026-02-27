# Proposal: Browser-based Tetris (Single-file, Vanilla Stack)

## Why
Build a fully playable, browser-based Tetris implementation that runs from a single HTML file with no external dependencies. This provides a compact reference implementation for core game architecture and mechanics while remaining easy to open, review, and distribute.

## What Changes

### Scope
Add a single-file Tetris game using:
- Vanilla JavaScript for game logic and input handling
- HTML5 Canvas for board and piece rendering
- CSS for layout and visual styling
- No package manager, no build step, no external libraries

### Functional Requirements
1. **Core game loop and state management**
   - Deterministic game state for board, current piece, next queue, hold slot, score, level, and lines.
   - Fixed-timestep update loop with render step decoupled from logic where practical.

2. **Tetromino system (all 7 pieces)**
   - Include I, O, T, S, Z, J, L tetrominoes.
   - Use standard spawn orientation and spawn location rules suitable for a 10x20 visible matrix.

3. **Standard SRS rotation**
   - Implement Super Rotation System (SRS) for all tetrominoes.
   - Apply correct wall-kick data for JLSTZ and I pieces.
   - O piece rotation behavior should match SRS expectations.

4. **Movement and drop mechanics**
   - Left/right movement, soft drop, hard drop.
   - Lock delay handling with reset behavior bounded to avoid infinite stalling.

5. **Scoring and levels**
   - Score based on line clears (single, double, triple, tetrises), with level multiplier.
   - Level progression tied to cleared lines.
   - Gravity increases with level.

6. **Ghost piece**
   - Render projected landing position of active tetromino.
   - Ghost updates every frame and never collides into occupied cells.

7. **Hold piece**
   - Support hold action with one hold-swap per spawn cycle.
   - If hold slot is empty, consume active piece and spawn next queue piece.

8. **Next queue and UI panels**
   - Render side panels for:
     - Current score (and level/lines summary)
     - Next piece preview
     - Hold piece preview

9. **Keyboard input with DAS**
   - Implement key handling for move, rotate (CW/CCW), soft drop, hard drop, hold.
   - Support Delayed Auto Shift (DAS) for sustained left/right movement and ARR-like repeated shifts after delay.
   - Input behavior must be frame-stable and not depend on browser key-repeat settings.

10. **Game lifecycle UX**
   - Start/restart flow.
   - Game-over detection when spawn fails.

### Architecture
- **Single HTML artifact** containing:
  - `<canvas>` for board rendering and optional mini-canvases/regions for hold/next previews.
  - `<style>` for panel layout and visual tokens.
  - `<script>` with modularized sections/functions.
- **Logical modules (within one script block or IIFE):**
  - `constants`: dimensions, timing constants, scoring table, SRS kick tables.
  - `rngAndBag`: 7-bag randomizer and queue refill.
  - `state`: immutable-ish top-level game state container with controlled mutation points.
  - `collisionAndBoard`: validation, merge, line-clear, spawn checks.
  - `rotationSystem`: SRS transform + kick tests.
  - `inputController`: key state tracking + DAS timing.
  - `gameLoop`: fixed update tick and render scheduling.
  - `renderer`: board, active piece, ghost, hold, next, and HUD text.
- **Data model**
  - Board matrix: 10x20 visible cells (optionally hidden spawn rows internally).
  - Active piece object: type, rotation index, x/y.
  - Next queue: array populated from 7-bag shuffles.
  - Hold slot: nullable tetromino type + lockout flag for current turn.

## Acceptance Criteria
1. The implementation is delivered as exactly one runnable `.html` file with no external dependencies.
2. All seven tetrominoes spawn and render correctly with valid colors/shapes.
3. Rotation obeys SRS kicks for JLSTZ and I pieces across walls/stack interactions.
4. Line clearing updates board state correctly for 1–4 line clears.
5. Score, level, and line counters update deterministically per defined rules.
6. Ghost piece is always visible for active piece and indicates true hard-drop landing cell.
7. Hold works with one swap maximum per active-piece lifecycle.
8. Next panel shows upcoming piece(s) from the queue and updates on each spawn.
9. Keyboard controls support DAS behavior independent from OS/browser key-repeat configuration.
10. Game-over triggers when a new piece cannot spawn; restart returns to clean initial state.
11. UI shows score/next/hold panels concurrently with playable board on desktop viewport.

## Prioritized Implementation Order

### P0 (must-have baseline)
1. Single-file scaffold (HTML/CSS/canvas setup).
2. Board model, tetromino definitions, spawn logic.
3. Core loop with gravity and lock/merge.
4. Left/right movement, soft drop, hard drop.
5. Line clear + score/level counters.
6. Basic HUD panel for score/level/lines.

### P1 (mechanics parity)
7. Full SRS rotation and kick tables.
8. 7-bag next queue + next preview panel.
9. Hold system + hold preview panel.
10. Ghost piece rendering.

### P2 (polish and robustness)
11. DAS/ARR-style sustained horizontal movement.
12. Restart UX, game-over overlay/state messaging.
13. Edge-case validation (lock delay reset bounds, spawn/rotation corner cases).
14. Cross-browser sanity checks for keyboard timing behavior.

## Impact

### Benefits
- Delivers a complete gameplay feature set in an auditable, dependency-free artifact.
- Demonstrates robust architecture patterns even under single-file constraints.
- Provides a practical foundation for future enhancements (audio, settings, touch controls).

### Risks
- SRS and DAS timing correctness are precision-sensitive and require focused validation.
- Single-file packaging increases risk of code organization drift without disciplined module boundaries.

### Mitigations
- Keep strict internal module sections and state transition boundaries.
- Add manual test checklist aligned to acceptance criteria, especially for SRS kick edge cases and DAS timing.
