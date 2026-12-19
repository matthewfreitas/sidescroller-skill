# Level Design, Silent Teaching & Pacing

Grounded in Koichi Hayashida's *Game Developer* interview on Nintendo's *Kishōtenketsu*, *Mega Man X*'s silent-tutorial conveyance, *Sonic*'s high/low road layering, Derek Yu's *Spelunky* procedural chunks, *Donkey Kong Country* / *Rayman Legends* guidance, Yacht Club Games' *Shovel Knight* checkpoint postmortem, and *Battletoads*'s level-variety lessons.

---

## 1. Start With a Metrics Sheet

Never eyeball platform spacing. Lock a metrics table before greyboxing:
- **Tile / Grid Unit:** Base unit (e.g., `16 px` or `1.0 unit`).
- **Player Dimensions:** Standing width/height, crouching/sliding height.
- **Jump Envelope:**
  - *Max Jump Height* & *Comfortable Jump Height* (~70–80% of max).
  - *Max Running Gap* & *Comfortable Gap* (~60–75% of max). Reserve 85–95% gaps for optional secrets or mastery paths, never mandatory progression.
- **Ceiling Clearance:** Minimum corridor height that allows comfortable hops without constant head-bonking (typically $\ge 2.5\times$ player height in action games).
- **Safe Drop vs. Blind Drop:** Max vertical drop visible in the lower viewport. Any deeper drop requires a peek camera, safe landing pad, or breadcrumb trail.

---

## 2. Kishōtenketsu (4-Beat Mechanic Progression)

Structure every stage or zone around one featured mechanic using Nintendo's 4-beat cadence:

1. **Ki (Introduce Safely):** Present the mechanic in an isolated, zero-risk space where failing costs nothing.
2. **Sho (Develop / Practice):** Require using the mechanic to progress under mild, readable stakes.
3. **Ten (Twist / Combine):** Subvert expectations—combine it with a second hazard, invert timing, move it vertically, or add time/momentum pressure. This is the level's "aha!" centerpiece.
4. **Ketsu (Conclude / Payoff):** Deliver a brisk final test right before the goal or checkpoint, then retire the gimmick to make room for the next idea.

### Silent Tutorials (*Mega Man X* Conveyance)
- **Constraint Funnel:** Block forward progress with a safe obstacle that *only* the new move solves (e.g., a shallow pit requiring a wall-climb or dash), letting the player discover the mechanic organically instead of reading a popup.
- **Contextual Stakes:** Show environmental danger happening before the player touches it (crumbling highway, enemy walking into a trap) so rules are learned by observation.

---

## 3. Silent Visual Guidance

Direct the player's gaze *before* they commit to a move:
- **Breadcrumbs / Collectibles:** Place coins, bananas (*DKC*), or Lums (*Rayman Legends*) along the exact jump parabola over pits, above bounceable enemies, or curving into hidden alcoves.
- **Leading Lines:** Angle background architecture, light beams, vines, cables, or slopes toward the next landing or secret.
- **Landmarking:** Give major rooms, shafts, and intersections unmistakable visual props/silhouettes so players form a mental map without staring at a minimap (vital in Metroidvanias and branching stages).

---

## 4. Verticality, Variety & Procedural Chunks

Avoid monotonous "hold right" corridors:
- **High Road / Low Road (*Sonic* Velocity Layering):** Split stages into interconnected vertical tiers. Skilled play keeps the player on the faster, more rewarding high road; mistakes drop them to a slower, hazard-heavier low road rather than instant death—turning failure into a pacing tax instead of a reset screen.
- **Set-Piece Variety Without Whiplash (*Battletoads* Lesson):** Radical genre-switching set pieces (minecarts in *DKC*, speeder bikes/rappelling in *Battletoads*) create memorable pacing spikes, **only if** the new rules are safely introduced first and hazards remain readable at speed rather than demanding rote death-memorization.
- **Macro-Procedural, Micro-Handcrafted (*Spelunky*):** Never place tiles purely at random. Generate a coarse macro-grid with a **guaranteed solvable critical path**, then fill each cell from a library of **handcrafted room chunks** with randomized optional traps/rewards. Pair procedural layouts with player improvisation tools (bombs, ropes, dashes).

---

## 5. Pacing, Checkpoints & Risk/Reward

- **Tension & Release Curve:** Follow intense combat gauntlets or precision rooms with quiet breathing rooms, vistas, or low-stakes exploration.
- **Respawn Speed Matches Lethality:** High-difficulty games (*Celeste*, *Super Meat Boy*) require **near-instant respawns** (<0.5 s) and per-room or pre-gauntlet checkpoints. Long walks through trivial filler before a hard obstacle breed resentment.
- **Visible, Tactile Checkpoints (*Shovel Knight*):** Make checkpoints unmistakable visual milestones that deliver psychological relief. If adding risk/reward (breakable treasure checkpoints), prevent accidental activation via the **Rule of 3** (3 deliberate hits, showing progressive cracks on hits 1 and 2 to telegraph interactivity without text).
- **Greybox First, Kill Your Darlings:** Playtest ugly blockouts and watch *where* players hesitate, die, or look confused—not just what they say. Cut clever ideas that stall flow.
