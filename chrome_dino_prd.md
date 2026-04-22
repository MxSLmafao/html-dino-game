# PRD: Chrome Dino Clone (Project Bolan)

## 1. Project Overview
**Goal:** Create a high-fidelity, browser-based clone of the "Chrome Dinosaur Game" (T-Rex Runner). The game should be an endless runner where a pixelated dinosaur avoids obstacles (cacti and pterodactyls) to achieve a high score.

**Target Environment:** Modern Web Browsers (Chrome, Firefox, Safari).
**Tech Stack:** HTML5, CSS3, JavaScript (Canvas API preferred for performance).

---

## 2. Core Gameplay Mechanics

### 2.1 Physics & Movement
- **Gravity:** Constant downward force acting on the Dino.
- **Jumping:** Triggered by `Space` or `ArrowUp`. Dino should have a peak height and a fast descent (snappy feel).
- **Ducking:** Triggered by `ArrowDown`. Dino's hitbox must shrink, and its sprite must change to a "crouching" animation.
- **Speed:** The game starts at a base speed (e.g., 6px per frame) and increases gradually as the score rises.

### 2.2 Obstacles
- **Cacti:** - Variety: Single small, double small, triple small, single large, double large.
  - Spawning: Random intervals, but with a minimum gap to ensure jumpability.
- **Pterodactyls:**
  - Unlock: Start appearing only after a score of **450**.
  - Heights: 
    - Low: Must be jumped over.
    - Mid: Can be jumped or ducked.
    - High: Can be ducked or ignored.
  - Animation: Simple 2-frame flapping animation.

### 2.3 Scoring System
- **Incremental Score:** 1 point added for every ~100ms of survival.
- **High Score:** Persist the high score using `localStorage`.
- **Milestones:** Play a "beep" sound every 100 points reached.

---

## 3. Visuals & Environment

### 3.1 Art Style
- **Monochrome Pixel Art:** Use `#535353` for sprites on a light background.
- **Day/Night Cycle:**
  - **Day Mode:** Light grey/white background (`#F7F7F7`).
  - **Night Mode:** Dark grey background (`#202124`) with inverted sprite colors.
  - **Transition:** Switch at **700 points**, **1400 points**, and every 700-point interval thereafter. Use a smooth CSS transition or immediate flip.

### 3.2 UI Elements
- **Start State:** Display "No Internet" text and a static Dino. Game starts on first jump.
- **Game Over State:** Display "G A M E O V E R" text, a "Restart" icon, and the final score.
- **Clouds:** Background clouds moving at a slower speed than the ground to create a parallax effect.

---

## 4. Technical Requirements

### 4.1 Collision Detection
- Use **AABB (Axis-Aligned Bounding Box)** collision detection.
- **Hitbox Padding:** The hitbox should be slightly smaller than the actual sprite to be "player-friendly" (forgiving collisions).

### 4.2 Performance
- Use `requestAnimationFrame` for the game loop to ensure 60fps.
- Clean up off-screen obstacles from the array to prevent memory leaks.

---

## 5. Easter Eggs & Debugging (God Mode)
The code must expose specific hooks to the `window` object to allow for console-based hacks as per the original game:

1.  **Invincibility:** Override the `gameOver` function.
    - `Runner.instance_.gameOver = function() {}`
2.  **Speed Hack:** - `Runner.instance_.setSpeed(val)`
3.  **Jump Height:** - `Runner.instance_.tRex.setJumpVelocity(val)`

---

## 6. Project Files Structure
- `index.html`: Contains the layout and the `<canvas>` element.
- `style.css`: Minimal styling for centering the game and handling the night mode transition.
- `script.js`: The game engine, input handling, and sprite rendering.

---

## 7. Success Criteria
1.  Game starts on `Space` press.
2.  Difficulty increases linearly.
3.  Collision with a cactus or pterodactyl triggers Game Over.
4.  High score is saved even after page refresh.
5.  Day/Night cycle triggers accurately at 700 points.
