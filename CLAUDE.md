# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

No build step is required. Open `index.html` directly in a browser. There are no dependencies, npm packages, or compilation steps.

## Architecture

The game is a single-file (`index.html`) browser-based arcade dogfighting game using vanilla JavaScript and the Canvas API. Everything — HTML, CSS, and JS — lives in one file (~480 lines).

**View:** Side-scrolling 2D. World +Y is up (altitude); canvas Y is inverted in `toScr`. `toScr(wx,wy)` returns `[wx-camX+W/2, H/2-(wy-camY)]`. Ground is at world Y=0; ceiling at `MAX_ALT=4000`.

**Game loop:** `startGame()` initializes state on page load; `requestAnimationFrame(loop)` drives the loop at ~60 FPS. Each frame calls `update(dt)` then `render()`.

**Entity collections:**
- `player` — single object with position, angle, speed, health, shoot cooldown, stall timer
- `enemies[]` — AI planes; each has a `mode` of `'patrol'` or `'chase'`
- `bullets[]` — projectiles from both sides
- `particles[]` — visual effects (explosions, sparks, rings)
- `clouds[]` — decorative background elements

**AI state machine:** enemies switch from `'patrol'` to `'chase'` when the player enters 650 px, and back when beyond 950 px. Enemies only fire when facing the player within 18 degrees.

**Physics constants** are grouped at the top of the `<script>` block and are the primary tuning knobs:

```
STALL = 70        // speed threshold below which stall begins (2.5s nose-drop → crash)
MAX_SPD = 380     // top speed
PITCH_RATE = 70   // deg/sec pitch rate
BULLET_SPD = 750
GROUND_Y = 0      // world Y of ground; hitting it destroys the player
MAX_ALT = 4000    // world Y ceiling
WORLD_HW = 6000   // half-width of horizontal world (wraps on crossing)
```

**Wave progression:** `nextWave()` spawns `2 + wave` enemies (capped at 8). After wave 3, enemies get 2 HP instead of 1.

**Rendering order:** sky gradient (altitude-tinted) → ground fill + terrain lines → ceiling band → clouds → particles → bullets → enemies (with HP bars if HP > 1) → player → off-screen enemy indicators → HUD.

**HUD layout:** speed panel + altitude/pitch panel + health panel on left; wave panel top-right; vertical altitude bar far right. Warnings (`STALL`, `PULL UP`) appear centred at top.

**Controls:** W/S throttle, A/D pitch (A = nose up, D = nose down), Space fire, R restart. Input is tracked via a `Set` on `keydown`/`keyup`.
