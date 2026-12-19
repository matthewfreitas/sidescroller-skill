# Accessibility & Assist Mode Design

Grounded in *Celeste*'s gold-standard Assist Mode philosophy and modern 2D game accessibility guidelines.

---

## 1. Deconstruct Difficulty Into a Granular Mixing Board

Instead of a patronizing "Easy Mode" or binary god-mode checkbox, treat difficulty modification as player empowerment. Give players independent levers so they can solve *their specific friction point* without dismantling the rest of the game:

| Lever | What It Solves | Implementation Pattern |
| :--- | :--- | :--- |
| **Game Speed (50%–100%)** | Reaction-time barriers without altering level geometry | Scale simulation `dt` (and optionally pitch-preserve audio) in 10% increments |
| **Invincibility + Pit Bounce** | Punishment fatigue / narrative exploration | Ignore hazard damage; bounce player cleanly back up from bottomless pits |
| **Resource / Movement Assist** | Fine-motor or stamina barriers | Extra air-dashes, infinite climb stamina, or slower meter drain |
| **Aim / Dash Assist** | Directional stick precision barriers | Brief time-freeze while aiming a directional dash or 8-way shot |
| **Hold vs. Toggle Inputs** | Ergonomic fatigue (grip, grab, auto-fire) | Offer toggle/auto-fire alternatives for any sustained-hold button (essential in shmups and run-and-guns) |
| **Chapter / Stage Skip** | Hard progression walls | Allow unlocking or skipping past a single blocking encounter |

**Framing Rule:** Call it **Assist Mode**, explain the intended challenge transparently without stigma, and never mock the player or lock them out of finishing the story.

---

## 2. Visual & Motion Safety

- **Screen Shake Slider (0% / 50% / 100%):** Mandatory in any game with impact shake or explosions.
- **Flash / Photosensitivity Toggle:** Replace full-screen white flashes and rapid strobing hit-flashes with softer color tints or rim highlights.
- **High-Contrast / Silhouette Outlines:** Optional toggle to add crisp outlines around the player, enemies, interactive ledges, and enemy bullets against busy backgrounds.
- **Colorblind-Safe Danger Cues:** Never rely on red vs. green alone to distinguish enemy fire from pickups or friendly shots—differentiate by **shape, brightness/value, outline, and motion**.

---

## 3. Input Ergonomics

- **Full Button Remapping:** Support both keyboard and gamepad remapping, including deadzone tuning for analog sticks and D-pad preference.
- **Auto-Fire Option:** In shmups (*Gradius*, *Einhänder*) and run-and-guns (*Contra*, *Cuphead*), holding fire should fire continuously—never force repetitive button mashing for baseline DPS.
