# Tetris Game Development Plan

## Overview
A browser-based Tetris implementation using HTML5 Canvas, vanilla JavaScript, and arrow keys for control. The game runs on the existing Node server (no new dependencies).

## Game Architecture

### Game Board
- **Grid dimensions**: 10 columns × 20 rows
- **Cell size**: 30px (for clear visibility and control)
- **Canvas size**: 300px × 600px (10×20 cells)
- **Rendering**: HTML5 Canvas with double-buffering to prevent flicker

### Game State
```
GameState {
  board: number[][]        // 20×10 grid; 0=empty, 1-7=piece type
  currentPiece: Tetromino  // active falling piece
  nextPiece: Tetromino     // preview of next piece
  score: number            // points earned
  level: number            // speed multiplier
  linesCleared: number     // total lines cleared
  gameOver: boolean        // game state flag
  paused: boolean          // pause flag
}
```

### Tetromino Pieces
Seven standard Tetris pieces (I, O, T, S, Z, J, L), each with:
- **Shape**: 4×4 rotation states (SRS — Super Rotation System)
- **Color**: Unique color per piece type
- **Position**: (x, y) = (column, row)

Example — I-piece (cyan):
```
Rotation 0:  . . . .    Rotation 1:  . . X .
             X X X X                 . . X .
             . . . .                 . . X .
             . . . .                 . . X .
```

### Core Game Loop
1. **Update phase** (every 50-200ms, speed ↑ with level):
   - Move piece down by 1 row (gravity)
   - Detect collision → lock piece if hits bottom/filled cell
   - Spawn new piece from `nextPiece`
   - Check for complete lines → clear + shift board down

2. **Input phase** (keyboard events):
   - Left Arrow: move piece left (if no collision)
   - Right Arrow: move piece right (if no collision)
   - Up Arrow: rotate piece 90° clockwise (with wall kicks if needed)
   - Down Arrow: soft drop (accelerate gravity)
   - Space: hard drop (instant placement)

3. **Render phase** (every frame ~60fps):
   - Clear canvas
   - Draw grid background
   - Draw locked pieces (board state)
   - Draw current piece
   - Draw next piece preview
   - Draw score, level, lines cleared

### Collision Detection
- Piece collides with board edge: `x < 0 || x + width > 10`
- Piece collides with locked cells: check all 4 cells of piece against board grid
- Piece collides with bottom: `y + height >= 20`

### Line Clearing & Scoring
- Detect full rows (all 10 cells filled)
- Clear rows, shift board down
- Award points:
  - 1 line: 40 × (level + 1)
  - 2 lines: 100 × (level + 1)
  - 3 lines: 300 × (level + 1)
  - 4 lines (Tetris): 1200 × (level + 1)
- Increase level every 10 lines cleared
- Speed increases: gravity interval = 500ms - (level × 50ms), min 50ms

## File Structure
```
hello-world/
├── index.html          (update: add canvas, game wrapper)
├── game.js             (Game class, logic, collision detection)
├── render.js           (Canvas rendering, grid, pieces, UI)
├── server.js           (unchanged)
├── package.json        (unchanged)
└── TETRIS.md           (this file)
```

## Implementation Checklist

### Phase 1: Game Logic (`game.js`)
- [ ] Define Tetromino class with shapes, rotations, and colors
- [ ] Implement Game class with board state management
- [ ] Add gravity loop (setInterval-based update)
- [ ] Add collision detection functions
- [ ] Add piece movement (left, right, down, rotate)
- [ ] Add line detection and clearing logic
- [ ] Add scoring system
- [ ] Add game over detection

### Phase 2: Rendering (`render.js`)
- [ ] Create Renderer class with canvas context
- [ ] Draw grid background
- [ ] Draw locked pieces from board state
- [ ] Draw current falling piece
- [ ] Draw next piece preview (small box)
- [ ] Draw score, level, lines cleared (text)
- [ ] Add game over overlay

### Phase 3: Integration (`index.html`)
- [ ] Add `<canvas id="tetris"></canvas>` element
- [ ] Link game.js and render.js scripts
- [ ] Initialize game on page load
- [ ] Add keyboard event listeners (keydown/keyup)
- [ ] Add buttons: Start, Pause, Reset
- [ ] Add CSS styling for layout and canvas

### Phase 4: Testing & Polish
- [ ] Test piece spawning and falling
- [ ] Test left/right movement and boundaries
- [ ] Test rotation and wall kicks
- [ ] Test line detection and clearing
- [ ] Test scoring and level progression
- [ ] Test game over and reset
- [ ] Verify arrow key responsiveness
- [ ] Test on different screen sizes

## Controls
| Key | Action |
|-----|--------|
| Left Arrow | Move piece left |
| Right Arrow | Move piece right |
| Up Arrow | Rotate piece clockwise |
| Down Arrow | Soft drop (faster fall) |
| Space | Hard drop (instant placement) |
| P | Pause/resume |
| R | Reset game |

## Stretch Goals (Optional)
- Sound effects (piece lock, line clear, game over)
- Particle effects for line clears
- Difficulty levels (starter, normal, hard)
- High score persistence (localStorage)
- Ghost piece preview (shows where piece will land)
- Hold piece functionality
- Mobile touch controls

## Performance Considerations
- **Canvas rendering**: Redraw only on change (not every frame if possible)
- **Game loop**: Use `requestAnimationFrame` for smooth 60fps rendering, separate gravity timer for logic
- **Memory**: Board is 20×10 = 200 cells — negligible
- **Event handling**: Debounce repeated key presses to prevent input buffering

## Testing Strategy
1. Manual gameplay: verify piece motion and controls feel responsive
2. Edge cases: test all piece types at all rotations, test line clears with 1-4 lines
3. Boundary conditions: test pieces at edges and corners
4. Browser compatibility: test on Chrome, Firefox, Safari (if applicable)

---
**Status**: Ready for implementation (Phase 1 starting)
