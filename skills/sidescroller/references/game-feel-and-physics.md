# Game Feel & Movement Physics

Grounded in Kyle Pittman's GDC talk (*Building a Better Jump*), Maddy Thorson's *Celeste* movement breakdown, classic *Sonic* / *Donkey Kong Country* momentum physics, and classic *Castlevania* committed jump arcs.

---

## 1. Designer-Driven Jump Math (Pittman)

Never tune raw gravity and jump impulse by trial and error—changing one breaks the other. Expose two designer-facing metrics instead:
- **$h$**: desired jump apex height (tiles or world units)
- **$t$**: desired time to reach the apex (seconds; snappy platformers typically use `0.30s–0.45s`)

Derive launch velocity and base gravity directly:
$$v_0 = \frac{2h}{t} \qquad g = \frac{2h}{t^2}$$

### Breaking the Pure Parabola for Snappy Feel
A symmetric parabola feels floaty. Break symmetry intentionally:
- **Heavier fall gravity:** Multiply $g$ by **1.5× to 3.0×** once $v_y$ turns downward.
- **Terminal velocity cap:** Clamp max fall speed so long drops remain controllable and readable.
- **Variable jump height (jump cut):** On early jump release while ascending, multiply upward velocity by **~0.45×** (or apply a **2×–3×** low-jump gravity multiplier).
- **Fixed-timestep integration:** Run movement physics on a fixed timestep using semi-implicit (symplectic) Euler (`v += a * dt; p += v * dt`) or Verlet so jump height never varies with frame rate.

---

## 2. The Forgiveness Stack (*Celeste* Standard)

Real human reaction times and input polling latency make strict frame-exact grounding feel broken. Implement these invisible assists (unless your subgenre explicitly relies on rigid commitment):

| Mechanic | Typical Window / Value | Behavior |
| :--- | :--- | :--- |
| **Coyote time** | **80–120 ms** (5–7 frames @ 60 fps) | Starts the frame the player walks off a ledge (never after jumping). Pressing jump before expiry executes a ground jump. |
| **Jump buffering** | **100–150 ms** (6–9 frames @ 60 fps) | Timestamps jump presses while airborne. Landing within the window immediately consumes the buffer and jumps on frame 1. |
| **Apex anti-gravity** | **~0.5× gravity** when $\|v_y\| < \text{threshold}$ | Holding jump near the peak halves gravity briefly (and optionally adds a small air-speed boost) for crisp landing control. |
| **Corner correction** | **3–6 px** nudge | If the player's outer head/body edge clips a ceiling or ledge corner during a jump/dash, raycast inward and nudge them smoothly past it instead of stopping momentum ("bonking"). |
| **Action input buffer** | **80–120 ms** | Queues attack, dash, or roll inputs pressed during the last recovery frames of the prior action. |

### Reference Pseudocode: Jump + Forgiveness Loop (Fixed Timestep)

```text
// Derived once from designer metrics (jumpHeight, timeToApex)
jumpVel = (2 * jumpHeight) / timeToApex
baseGravity = (2 * jumpHeight) / (timeToApex * timeToApex)

function updateJump(player, input, dt):
    // 1. Update timers
    if player.onGround:
        player.coyoteTimer = 0.10      // 100 ms
    else:
        player.coyoteTimer = max(0, player.coyoteTimer - dt)

    if input.jumpJustPressed:
        player.jumpBufferTimer = 0.12  // 120 ms
    else:
        player.jumpBufferTimer = max(0, player.jumpBufferTimer - dt)

    // 2. Consume buffered jump if grounded or within coyote window
    if player.jumpBufferTimer > 0 and player.coyoteTimer > 0:
        player.vy = jumpVel            // assuming +Y is up; negate if +Y is down
        player.onGround = false
        player.coyoteTimer = 0
        player.jumpBufferTimer = 0

    // 3. Variable jump cut on early release
    if input.jumpJustReleased and player.vy > 0:
        player.vy *= 0.45

    // 4. Gravity shaping (apex hang vs. heavy fall)
    gravMult = 1.0
    if abs(player.vy) < apexThreshold and input.jumpHeld:
        gravMult = 0.5                 // apex anti-gravity
    else if player.vy < 0:
        gravMult = 2.0                 // snappy descent (1.5x - 3.0x)

    // 5. Semi-implicit Euler + terminal velocity clamp
    player.vy = max(player.vy - baseGravity * gravMult * dt, -maxFallSpeed)
    player.y += player.vy * dt
```

---

## 3. Three Horizontal Movement Archetypes

Pick one intentionally—never slip into accidental "ice physics":

1. **Crisp / Precision (*Mario*, *Celeste*, *Hollow Knight*, *Mega Man*):**
   - Fast acceleration (~50–100 ms), near-instant deceleration (~30–80 ms), boosted **turnaround acceleration** when reversing direction, and high air control (70–100% of ground accel).
2. **Momentum / Slope-Driven (*Sonic*, *Donkey Kong Country*):**
   - Slopes convert potential energy to kinetic speed (downhill accelerates, uphill decelerates; rolling lowers friction and boosts downhill gain).
   - Lower deceleration only works when levels are built as kinetic velocity puzzles with wide runways and slopes—never on tiny precision tiles.
3. **Committed / Deliberate (*Classic Castlevania*, *Ghosts 'n Goblins*):**
   - Locked or heavily restricted mid-air jump arcs turn every leap into a tactical commitment.
   - **Rule:** If you remove air control, every enemy trajectory and platform timing *must* be deterministically readable and fair before the player leaves the ground.

---

## 4. Separating Collision Layers

Never reuse one bounding box for world geometry, taking damage, and dealing damage:

1. **Body Collider (World Geometry):** Handles floors, walls, slopes, and one-way platforms. Make it slightly narrower than the sprite so the player doesn't snag on vertical tile seams.
2. **Hurtbox (Incoming Damage):** Inset inside the body collider and kept **stable** across idle/run/jump frames (never let squash-and-stretch or cloth smears expand it).
3. **Hitbox (Outgoing Attacks):** Sized generously to match perceived weapon sweep rather than literal sprite pixels.

---

## 5. Wall-Jump Guardrails

- Prevent single-wall infinite scaling with a brief horizontal push-off lock (100–150 ms), stamina limits, or visually marked climbable walls.
- Add **wall-coyote time** (60–100 ms) so pressing away from a wall a split-second before pressing jump still triggers a clean wall-jump.
