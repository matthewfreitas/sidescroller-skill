# Combat, Enemies, Bosses & Audio Design

Grounded in Masahiro Sakurai's *Creating Games*, Vlambeer's *The Art of Screen Shake*, *Hollow Knight*, *Dead Cells*, *Cuphead*, and *Mega Man* combat/boss analyses, and 2D side-scroller audio design.

---

## 1. Asymmetric Hitbox & Hurtbox Fairness

Strict pixel-perfect collision feels unfair because players judge by intent and silhouette. Skew collision math in the player's favor:

- **Shrink the player hurtbox:** Inset it several pixels inside the sprite (in shmups, shrink to a clearly marked core pixel). Narrowly slipping past danger feels heroic.
- **Enlarge enemy hurtboxes slightly:** Missing an attack by 2 pixels breaks flow and feels buggy.
- **Shave hazard hitboxes:** Make spikes, saws, lasers, and fireboxes *smaller* than their art—never let an outer glow pixel kill the player.
- **Generous melee sweeps:** Use sweeping arcs/capsules rather than a tiny weapon-tip point, and linger active frames 1–2 frames so fast enemies don't dash through a swing unpunished.
- **Decouple from animation smears:** Never let squash-and-stretch, capes, or motion smears expand the player's vulnerable hurtbox.

---

## 2. Enemy Archetype Taxonomy

Great enemy rosters create spatial puzzles when combined—avoid reskinning the same walking HP bar:

| Archetype | Spatial Role | Classic Examples | Design Rule |
| :--- | :--- | :--- | :--- |
| **Patroller / Walker** | Controls flat ground | Goomba, Mettaur | Predictable pace; teaches basic spacing/stomping |
| **Turret / Sniper** | Projects horizontal/angled threat lines | Octorok, Sniper Joe, Wall Cannon | Crisp muzzle flash + audio wind-up before firing |
| **Aerial / Flier** | Pressures jump arcs & vertical space | Medusa Head, Primal Aspid | Readable sine/dive trajectory; never spawn off-screen on top of ledges |
| **Rusher / Charger** | Forces reactive dodges or jumps | Charging enemies, Armored Knights | Long wind-up pose + skid recovery window to punish |
| **Shield / Heavy** | Blocks mindless spam; demands flanking or timing | Darknut, Shield Knight | Clear weak-side visual cue; teaches subweapons, parries, or jumps |

**Rule of Combination:** Introduce each enemy alone (safe room), then combine complementary spatial threats (e.g., a Ground Patroller + an Aerial Flier) so the player solves a spatial dance rather than mashing attack.

---

## 3. Telegraphing, Commitment & I-Frames

- **3-Phase Attack Structure:**
  1. **Wind-up (Telegraph):** Exaggerated silhouette pose + color/glint cue + distinct audio cue (~250–450 ms for standard attacks; longer for heavy hits).
  2. **Active Frames:** High-contrast strike hitbox.
  3. **Recovery (Punish Window):** Vulnerable settling pose rewarding dodges, parries, or counter-attacks.
- **Intentional Animation Commitment:** Decide deliberately between snappy canceling and committed recovery (*Dead Cells* enforces strict end-lag on heavy finishers; *Hollow Knight* uses short fixed recovery so spacing and rhythm matter).
- **Invincibility Frames (I-Frames) & Knockback:**
  - Grant brief post-hit i-frames (0.6–1.2 s) with clear blinking/flashing so multi-frame hazard contact never instant-kills.
  - Knock the player cleanly away from hazards—avoid cheap knockback straight into bottomless pits unless designed around it.

---

## 4. Boss Design (*Mega Man*, *Hollow Knight*, *Cuphead*)

- **Deterministic, Readable Tells:** Players should be able to earn a "no-hit" victory purely by learning audio-visual tells and spatial safe zones (floor markers, charge glints, distinct poses).
- **Multi-Phase Escalation (2–3 Phases):**
  - *Phase 1:* Teaches the boss's core vocabulary in isolation.
  - *Phase 2 (~60–66% HP):* Escalates speed, overlaps two Phase-1 moves, or modifies the arena.
  - *Phase 3 (~30–33% HP — Desperation):* Dramatic transformation or heightened pressure test.
  - **Transition Breather:** Use a brief roar, transformation, or stagger between phases to clear projectiles and signal that the rules just evolved.
- **Arena as a Mechanic:** Avoid empty flat boxes. Use platforms, wall-jump walls, destructible cover, or edge hazards to prevent corner-camping and force meaningful positioning choices.
- **Rhythm of Offense & Recovery:** Build deliberate punish/heal windows (like *Hollow Knight*'s stagger moments) so fights feel like a back-and-forth dance rather than nonstop bullet spam.

---

## 5. Impact Juice & Trauma-Based Screen Shake

When a heavy hit lands, fire these simultaneously on frame 0:
1. **Hitstop (Hit Freeze):** Freeze attacker and defender (or world) briefly to sell physical mass:
   - Light jab / rapid shot: **2–3 frames** (33–50 ms)
   - Standard melee hit: **4–6 frames** (65–100 ms)
   - Heavy finisher / parry / boss kill: **8–15 frames** (130–250 ms)
2. **Squash & Stretch + Hit Flash:** Compress the struck sprite along the impact axis and flash its silhouette white for 1–3 frames, then launch knockback + directional sparks once hitstop ends.
3. **Trauma-Based Screen Shake (*Vlambeer*):** Maintain `trauma` in `[0, 1]` that decays linearly; drive smooth noise offsets using `trauma²` (or `trauma³`). Always pair with an accessibility toggle.

### Reference Pseudocode: Trauma-Based Screen Shake

```text
function addTrauma(cam, amount):
    cam.trauma = min(1.0, cam.trauma + amount)

function updateShake(cam, time, dt, shakeScale):
    // shakeScale = user accessibility setting (0.0 to 1.0)
    cam.trauma = max(0.0, cam.trauma - decayRate * dt)
    shake = (cam.trauma * cam.trauma) * shakeScale

    cam.shakeOffsetX = maxOffsetX * shake * noise1D(seedX, time * shakeFreq)
    cam.shakeOffsetY = maxOffsetY * shake * noise1D(seedY, time * shakeFreq)
    cam.shakeAngle   = maxAngle   * shake * noise1D(seedR, time * shakeFreq)
```

---

## 6. Audio as Invisible UI

Because eyes track movement and platforms, sound carries early warnings and tactile rhythm:
- **Zero-Latency Action Feedback (<50 ms):** Layer a crisp high-frequency transient ("whoosh"/"click") over a weightier body sound for jumps, dashes, and attacks.
- **Off-Screen & 3-Stage Threat Cues:** Pan cues in stereo and pair danger with a 3-stage arc (*rising wind-up → sharp hit transient → low recovery thud*).
- **Prevent Ear Fatigue:** Use **3–4+ round-robin variations** with subtle pitch/volume randomization for footsteps, jumps, and basic shots.
- **Dynamic Mix Ducking:** Duck music by **3–6 dB** whenever critical enemy telegraphs or heavy impacts fire.
- **Adaptive Music Pacing:** Use vertical stem layering for escalating intensity, horizontal bar-synced transitions between exploration and combat, BPM-synced environmental hazards where appropriate, and a brief low-pass filter on death instead of hard-cutting the track.
