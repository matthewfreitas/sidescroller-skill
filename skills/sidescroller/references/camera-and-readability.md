# Camera Systems & Visual Readability

Grounded in Itay Keren's GDC talk / *Game Developer* essay (*Scroll Back: The Theory and Practice of Cameras in Side-Scrollers*), *Einhänder*'s 2.5D camera choreography, and figure-ground art direction from *Hollow Knight*, *Dead Cells*, *Rayman Legends*, and *Spelunky 2*.

---

## 1. Camera Behavior Toolbox (*Scroll Back*)

Center-locking the camera directly on the player wastes half the screen behind them and causes blind leaps ahead. Combine these techniques:

### Horizontal Framing
- **Lookahead (Forward Focus):** Offset the camera ahead of the player's facing or velocity direction (typically placing the player **30–40% from the trailing edge**).
- **Horizontal Deadzone (Hysteresis):** Let the player move inside a small center window before flipping lookahead direction so tiny micro-adjustments don't whip the camera back and forth.

### Vertical Framing
- **Vertical Jump Window (Deadzone):** Keep the camera vertically steady during standard hops using a deadzone roughly equal to **1.0× standard jump height**.
- **Platform Snapping (Ground Lock):** Smoothly update the camera's vertical anchor when the player lands on a new elevation (or drops past the bottom of the deadzone). This eliminates motion-sickness bobbing.
- **Manual Peek (Up/Down Look):** In vertical or drop-heavy levels, let holding Up/Down briefly pan the camera so players can scout drops before leaping.

### Smoothing, Bounds & Room Transitions
- **Frame-rate-independent damping:** Use exponential smoothing (`1 - exp(-speed * dt)`) rather than rigid locking or raw `lerp(a, b, 0.1)`.
- **Bounds & Lock Zones:** Clamp cleanly to level edges, boss arenas, or room walls so players never see void space or adjacent-room spoilers.
- **Zero-Surprise Transitions:** During room pans (Metroidvania / *Celeste*), briefly freeze hazards/player state so players never take damage mid-transition.

### 2.5D Cinematic Camera Sweeps (*Einhänder*, *DKC Returns*)
In 2.5D side-scrollers built in a 3D engine:
- Dynamic camera angles (slight diagonal sweeps, overhead tilts, dramatic boss-entry zooms) add huge spectacle, **provided the player's movement and bullet/hazard collision remain on a strict, readable 2D plane**.
- Never skew perspective so aggressively that players misjudge whether a projectile or platform aligns with their plane.

### Reference Pseudocode: Lookahead + Jump-Window Camera

```text
function updateCamera(cam, player, dt):
    // 1. Horizontal lookahead with hysteresis
    if abs(player.x - cam.anchorX) > deadzoneHalfW:
        cam.facingDir = sign(player.x - cam.anchorX)
        cam.anchorX = player.x - cam.facingDir * deadzoneHalfW
    targetX = cam.anchorX + cam.facingDir * lookaheadDist

    // 2. Vertical ground-lock + jump-window deadzone
    if player.onGround:
        cam.targetY = player.y + verticalOffset
    else if player.y < cam.targetY - jumpWindowDown:
        cam.targetY = player.y + jumpWindowDown      // falling below window
    else if player.y > cam.targetY + jumpWindowUp:
        cam.targetY = player.y - jumpWindowUp        // climbing above window

    // 3. Exponential damping (frame-rate independent)
    tx = 1 - exp(-smoothSpeedX * dt)
    ty = 1 - exp(-smoothSpeedY * dt)
    cam.x = clamp(lerp(cam.x, targetX, tx), bounds.minX, bounds.maxX)
    cam.y = clamp(lerp(cam.y, cam.targetY, ty), bounds.minY, bounds.maxY)
```

---

## 2. Figure-Ground Separation (The Readability Rule)

Because a side-scroller flattens depth into one plane, players must parse **solid ground**, **lethal hazards**, **interactive objects**, and **pure scenery** in under 100 ms.

- **Gameplay Layer (Figure):** Crisp edges, higher local contrast, distinct value band, and saturated accents for the player, enemies, collectibles, and hazards.
- **Background Layers (Ground):** Lower contrast, desaturated or cooler atmospheric tones (haze), softer edges, or flat dark silhouettes (*Hollow Knight*, *Dead Cells*).
- **Danger Color Consistency:** Reserve one unmistakable high-visibility palette (e.g., bright warm red/orange/magenta or white-hot core with dark outline) exclusively for lethal hazards and enemy projectiles. Never reuse it on harmless scenery.
- **Silhouettes:** Make the player, every enemy type, and every hazard recognizable from its **black silhouette alone**.

---

## 3. Parallax Scrolling Discipline

| Layer | Camera Speed Ratio | Purpose & Rules |
| :--- | :--- | :--- |
| **Far Background** (sky, distant peaks, space) | **5–10%** | Sets mood/horizon. Heavy atmospheric haze, very low contrast, minimal detail. |
| **Mid Background** (ruins, trees, cityscapes) | **20–50%** | Builds sense of place. Never place high-contrast horizontal ledges directly behind gaps where they mimic solid bridges. |
| **Playable Slice** (platforms, hazards, actors) | **100% (1:1)** | **Only interactive gameplay elements** belong at 1:1 speed with crisp borders. |
| **Foreground** (silhouetted beams, foliage) | **115–140%** | Adds cinematic depth. Use sparingly; **never** occlude active enemies, spikes, bullets, or landing pads. |

---

## 4. The Squint Test & Sightline Audit

Run these checks on every biome and screen:
1. **The Squint Test:** Blur a screenshot (or squint). Can you instantly trace the player, every walkable ledge, and every hazard/bullet? If platforms melt into the background, widen the value/contrast gap.
2. **Edge Clarity:** Do platform tops and ledge lips have unmistakable visual caps (trim, grass, bevel, rim light) showing exactly where collision ends?
3. **Reaction Sightlines:** At full run/scroll speed, can the player see incoming enemies, pits, and projectiles with enough screen distance to react comfortably ($\ge 350$–500 ms)?
