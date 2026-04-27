# Top-Down Car Racing Game Specification

## 1. Project Overview

- **Project Name**: Traffic Dodger
- **Type**: Browser-based arcade game (single HTML file)
- **Core Functionality**: Top-down racing game where player dodges incoming traffic; collisions slow the car
- **Target Users**: Casual gamers looking for quick arcade fun

## 2. UI/UX Specification

### Layout Structure

- **Canvas**: 400px wide × 600px tall, centered on screen
- **Game Area**: Vertical scrolling road with lane markers
- **HUD**: Score display (top-left), Speed indicator (top-right), Lives (top-center)
- **Start Screen**: Title, instructions, start button
- **Game Over Screen**: Final score, restart button

### Visual Design

**Color Palette**
- Background (page): `#1a1a2e` (dark navy)
- Road: `#2d2d44` (dark asphalt)
- Road lines: `#f4d03f` (yellow)
- Lane markers: `#ffffff` (white, dashed)
- Player car: `#e74c3c` (red) with `#c0392b` (darker red) accents
- Enemy cars: Random from [`#3498db`, `#9b59b6`, `#1abc9c`, `#f39c12`, `#ecf0f1`]
- UI text: `#ffffff` (white)
- Score/Speed: `#00ff88` (neon green)
- Game over overlay: `rgba(0, 0, 0, 0.85)`

**Typography**
- Font family: `"Orbitron", sans-serif` (Google Fonts - futuristic racing feel)
- Title: 48px, bold
- Score/Speed: 24px, bold
- Instructions: 16px

**Visual Effects**
- Road scrolling animation (continuous downward movement)
- Car shadow for depth
- Collision flash effect (screen shake + red tint)
- Speed lines when going fast
- Particle effects on collision (sparks)

### Components

**Player Car**
- Size: 40px wide × 70px tall
- Shape: Rounded rectangle with windshield detail
- Movement: Left/Right arrow keys or A/D keys
- Boundary: Cannot leave road edges

**Enemy Cars**
- Size: 40px wide × 70px tall
- Spawn: Random lane (3 lanes), top of screen
- Movement: Straight down at varying speeds
- Despawn: When passing bottom of screen

**Road**
- 3 lanes, each ~120px wide
- Dashed white lane dividers
- Solid yellow edges
- Continuous scroll effect

**HUD Elements**
- Score: "SCORE: XXXXX" (increases over time + bonus for near-misses)
- Speed: "XXX km/h" (visual feedback)
- Lives: 3 car icons (lose one per collision)

## 3. Functionality Specification

### Core Features

1. **Player Movement**
   - Left/Right movement with arrow keys or A/D
   - Smooth acceleration/deceleration
   - Constrained to road boundaries

2. **Traffic System**
   - Enemy cars spawn at random intervals (1-2 seconds)
   - Random lane selection
   - Varying speeds (slower than max player speed)
   - Maximum 5 enemy cars on screen

3. **Collision System**
   - Hitbox-based collision detection
   - On collision: Lose 1 life, car slows down temporarily, brief invincibility (1.5s)
   - Screen shake + flash effect on hit

4. **Scoring**
   - Base score: +1 per frame survived
   - Near-miss bonus: +50 points (passing within 20px of enemy)
   - Speed bonus: Higher speed = more points

5. **Difficulty Progression**
   - Enemy speed increases every 1000 points
   - Spawn rate increases over time
   - Maximum difficulty cap at 5000 points

6. **Game States**
   - START: Show title screen, wait for input
   - PLAYING: Active gameplay
   - GAME_OVER: Show final score, restart option

### User Interactions

- **Start Game**: Click "START" button or press Space
- **Move Left**: Left Arrow or A key
- **Move Right**: Right Arrow or D key
- **Restart**: Click "RESTART" button or press Space after game over

### Edge Cases

- Prevent player from leaving road bounds
- Handle rapid key presses smoothly
- Ensure enemies don't spawn on top of each other
- Handle window blur (pause game)

## 4. Acceptance Criteria

- [ ] Game loads without errors
- [ ] Player car moves smoothly left/right
- [ ] Road scrolls continuously creating forward motion illusion
- [ ] Enemy cars spawn and move down
- [ ] Collision detection works accurately
- [ ] Score increases during gameplay
- [ ] Lives decrease on collision
- [ ] Game over triggers at 0 lives
- [ ] Restart functionality works
- [ ] Visual effects (shake, flash) trigger on collision
- [ ] All colors match specification
- [ ] Font loads correctly (Orbitron)