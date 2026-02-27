## Context

This change defines a complete browser-based Tetris implementation delivered as a single HTML file using vanilla JavaScript, HTML5 Canvas, and CSS. The current state has only a proposal artifact; no implementation artifacts exist yet.

Constraints:
- Exactly one runnable `.html` artifact for the game
- No external dependencies, no build tooling
- Feature parity for modern baseline Tetris mechanics: SRS rotation, ghost piece, hold, score/level progression, and input with DAS

Stakeholders:
- Developers implementing and reviewing game logic
- Users needing a dependency-free playable demo

## Goals / Non-Goals

**Goals:**
- Define a modular architecture inside one script context that keeps logic testable and maintainable.
- Ensure deterministic and correct game behavior for movement, rotation, line clears, scoring, levels, ghost/hold, and queue previews.
- Specify input semantics (including DAS) independently of browser auto-repeat behavior.
- Provide a clear path to incremental implementation via prioritized tasks.

**Non-Goals:**
- Multiplayer, network sync, or backend services
- Asset pipelines, package managers, frameworks, or transpilation
- Mobile/touch-specific UX optimization beyond baseline keyboard desktop play
- Nonessential polish features (audio, themes, configurable keybind UI)

## Decisions

### 1) Single-file modular architecture inside one `<script>`
Use functionally separated sections/modules (`constants`, `bag`, `state`, `board`, `rotation`, `input`, `loop`, `renderer`) within one IIFE/module scope.

Why:
- Meets single-file constraint while preserving readability and bounded responsibilities.
- Enables disciplined state transition points and lower coupling than ad-hoc globals.

Alternative considered:
- Multiple script files with manual imports. Rejected due to explicit single-file requirement.

### 2) Fixed-timestep simulation loop
Use a fixed update tick (simulation clock) and render each animation frame. Process gravity, lock delay, and DAS timing in simulation time rather than frame-count assumptions.

Why:
- Improves determinism and cross-device consistency.
- Prevents gameplay speed drift from variable render frame rates.

Alternative considered:
- Pure requestAnimationFrame delta loop only. Rejected due to timing instability for DAS/lock logic.

### 3) SRS as data-driven rotation with kick tables
Model piece rotation state as orientation index (`0..3`) and apply SRS kick tests from static tables (JLSTZ and I separate sets).

Why:
- Standardized, verifiable behavior and fewer edge-case conditionals.
- Data-driven implementation is easier to audit and test against known scenarios.

Alternative considered:
- Custom wall-kick heuristics. Rejected due to incompatibility risk with SRS.

### 4) 7-bag randomizer with explicit queue
Generate piece sequence via shuffled 7-bag replenishing a queue consumed by spawn logic.

Why:
- Fairer distribution than pure random and expected modern behavior.
- Supports stable next preview rendering.

Alternative considered:
- Uniform random each spawn. Rejected due to drought streak risk and mismatch with requirement intent.

### 5) Explicit state machine flags for hold and game lifecycle
Track `canHoldThisTurn`, `isGameOver`, and reset conditions on spawn/lock.

Why:
- Prevents hold abuse and clarifies lifecycle transitions.
- Keeps behavior deterministic and easy to validate against acceptance criteria.

Alternative considered:
- Implicit hold tracking from history. Rejected due to complexity and fragility.

### 6) Keyboard handling with internal DAS/ARR timers
Track keydown/up states and per-direction timing (initial move, DAS delay, ARR repeat cadence) in the input subsystem.

Why:
- Decouples gameplay responsiveness from browser key repeat settings.
- Makes left/right movement behavior predictable and tunable.

Alternative considered:
- Rely on repeated `keydown` events from OS/browser. Rejected due to inconsistent platform behavior.

## Risks / Trade-offs

- [SRS edge-case mismatch] → Mitigation: encode canonical kick tables and validate with scenario-driven checks near walls/stacks.
- [DAS feels inconsistent across frame rates] → Mitigation: run DAS timers in fixed simulation time and clamp update backlog.
- [Single-file maintainability drift] → Mitigation: strict section boundaries, small pure helper functions, and explicit state transition APIs.
- [Lock delay abuse/stalling] → Mitigation: bounded lock-delay reset policy and deterministic reset triggers.

## Migration Plan

1. Create specs for gameplay and UI requirements from the approved proposal.
2. Build implementation tasks in dependency order (P0 → P1 → P2).
3. Implement and verify each task group with focused manual checks tied to acceptance criteria.
4. Ship as one standalone HTML file that runs directly in browser.

Rollback strategy:
- If a new mechanic destabilizes gameplay, disable that subsystem behind local feature flags while preserving P0 core loop/playability.

## Open Questions

- Confirm initial timing constants for DAS/ARR and lock delay targets (classic feel vs modern fast play).
- Confirm whether next preview should show exactly one upcoming piece or a longer preview list.
- Confirm scoring table values (guideline-style defaults assumed) before final implementation lock.
