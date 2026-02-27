## ADDED Requirements

### Requirement: Single-file dependency-free delivery
The implementation MUST be delivered as exactly one runnable HTML file containing all JavaScript, Canvas rendering logic, and CSS styling with no external runtime dependencies.

#### Scenario: Open and run without setup
- **WHEN** a user opens the HTML file in a modern desktop browser
- **THEN** the game initializes and is playable without installing packages or running a build step

### Requirement: Complete tetromino set and spawn behavior
The game MUST implement all seven tetrominoes (I, O, T, S, Z, J, L) with valid shape definitions and deterministic spawn behavior on a standard 10x20 playfield.

#### Scenario: Full piece coverage in gameplay
- **WHEN** the piece generator is exercised across multiple bags
- **THEN** all seven tetromino types are spawned and rendered correctly

### Requirement: Standard SRS rotation
The game MUST implement standard SRS rotation semantics, including distinct wall-kick tables for JLSTZ and I pieces, and correct O-piece rotation behavior.

#### Scenario: Rotation near left wall
- **WHEN** a rotatable piece is adjacent to the left wall and a rotate input is issued
- **THEN** the system applies SRS kick tests in order and performs the first valid kicked position

#### Scenario: Rotation blocked by stack
- **WHEN** a rotation is attempted adjacent to occupied board cells
- **THEN** the system only rotates if a valid SRS kick position exists, otherwise orientation and position remain unchanged

### Requirement: Piece movement and drop controls
The game MUST support left/right movement, soft drop, and hard drop for the active piece while preserving collision correctness.

#### Scenario: Hard drop locks at landing
- **WHEN** the user triggers hard drop
- **THEN** the active piece is moved to the lowest non-colliding position and locks immediately

### Requirement: Line clear processing and progression
The game MUST clear completed lines, update score deterministically by clear type, track total lines, and increase level according to defined progression rules that increase gravity.

#### Scenario: Four-line clear updates progression
- **WHEN** a placement completes four lines simultaneously
- **THEN** the lines are removed, score increases according to four-line clear rules and level multiplier, and progression counters are updated

### Requirement: Ghost piece projection
The game MUST render a ghost piece representing the true hard-drop landing position of the active piece and update it whenever active piece state changes.

#### Scenario: Ghost tracks lateral movement
- **WHEN** the active piece moves horizontally
- **THEN** the ghost piece repositions to the corresponding projected landing cell in the same frame

### Requirement: Hold piece mechanics
The game MUST provide a hold slot allowing at most one hold action per active-piece lifecycle.

#### Scenario: Hold lockout until next spawn
- **WHEN** the user performs hold for the current active piece
- **THEN** subsequent hold input is ignored until the next piece spawn cycle begins

### Requirement: Next queue preview panel
The game MUST maintain a next-piece queue and display upcoming piece previews in the UI.

#### Scenario: Next preview updates on spawn
- **WHEN** a new active piece is spawned from the queue
- **THEN** the next preview panel reflects the updated upcoming sequence

### Requirement: Keyboard input with internal DAS
The game MUST implement keyboard input handling with Delayed Auto Shift behavior for sustained horizontal movement and internal repeat timing independent of browser key repeat configuration.

#### Scenario: Held right key triggers DAS repeat
- **WHEN** the user holds the right movement key past DAS delay
- **THEN** horizontal shifts continue at configured repeat cadence without relying on OS/browser key-repeat events

### Requirement: HUD and lifecycle states
The UI MUST display score, next, and hold panels alongside the board, and the game MUST detect game-over when spawn fails with support for restarting to a clean state.

#### Scenario: Spawn failure causes game-over
- **WHEN** a new piece cannot be placed at spawn due to occupied cells
- **THEN** the game transitions to game-over state and blocks further piece progression until restart
