---
name: sidescroller
description: >-
  Engine-agnostic design, physics, camera, level architecture, combat, boss
  design, audio, readability, and accessibility playbook for any 2D or 2.5D
  side-scrolling game—platformers (Mario, Celeste, DKC, Sonic), classic action
  and metroidvanias (Castlevania, Metroid, Hollow Knight, Dead Cells),
  run-and-guns (Contra, Metal Slug, Cuphead, Mega Man), beat 'em ups (Streets
  of Rage, Battletoads), horizontal space shooters / shmups (Gradius, R-Type,
  Einhänder), and cinematic puzzle-platformers. Use when designing, building,
  tuning, or auditing any side-scroller.
---

# Sidescroller Design & Engineering Playbook

A distilled, engine-agnostic playbook synthesized from canonical side-scroller discourse—GDC talks, studio postmortems (*Celeste*, *Shovel Knight*, *Spelunky*, *Hollow Knight*, *Dead Cells*, *Vlambeer*), classic studio philosophies (Nintendo, Sega, Capcom, Konami, Square, Rare, Sakurai), and `r/gamedev` community consensus.

## Core Mental Model

1. **Perception beats literal physics.** Players judge fairness by *intent*, not pixel-exact collision or real-world gravity. Skew timing windows, jump arcs, and hitboxes slightly in the player's favor.
2. **Drive physics from designer metrics, not magic numbers.** Choose jump height ($h$) and time-to-apex ($t$) first, then derive velocity and gravity. Anchor every gap, ledge, and ceiling to a written metrics sheet.
3. **Teach through geometry, not text.** Use safe rooms, spatial constraints, and collectible arcs so players discover mechanics by playing.
4. **Separate figure from ground at a glance.** The 100%-speed gameplay layer must pop cleanly against receding, lower-contrast backgrounds—even in 2.5D or bullet-heavy chaos.
5. **Respect the player's time and earn attention with a hook.** Avoid generic defaults and punishing death spirals (*Gradius* syndrome, long checkpoint walks); pair tight controls with one unmistakable mechanical twist.

---

## Workflow: Building or Tuning a Sidescroller

Load only the reference files needed for the active step.

### 1. Lock the Subgenre & Core Hook
- Identify the subgenre and its spatial rules (platformer, momentum, classic action / metroidvania, run-and-gun, beat 'em up, horizontal shmup, or cinematic puzzle-platformer).
- Define one **core mechanical hook** that changes how the player reads 2D space (e.g., momentum slopes, weapon-pod scavenging, ability-gated traversal, breakable checkpoints, 8-way aim-lock, destructible terrain).
- Read [subgenres.md](./references/subgenres.md) for subgenre-specific loops, classic pitfalls (like *Gradius* syndrome or *Battletoads* memorization spikes), and hook-finding tests.

### 2. Tune Controls & Physics Before Building Levels
- Derive jump velocity and gravity from target height and time-to-apex; use heavier fall gravity ($1.5\times$–$3\times$) to kill floatiness.
- Add the forgiveness stack unless the subgenre intentionally uses committed arcs (e.g., classic *Castlevania*):
  - **Coyote time:** 80–120 ms (5–7 frames @ 60 fps)
  - **Jump buffering:** 100–150 ms (6–9 frames @ 60 fps)
  - **Variable jump cut:** dampen upward velocity on early release (~0.45×)
  - **Apex anti-gravity:** brief ~0.5× gravity near the jump peak when holding jump
  - **Corner correction:** nudge 3–6 px around grazed ceiling/ledge corners
- Separate **body collider**, **hurtbox**, and **hitbox** into distinct collision layers.
- Read [game-feel-and-physics.md](./references/game-feel-and-physics.md) for exact formulas, pseudocode, acceleration models, and wall-jump guardrails.

### 3. Configure Camera & Visual Hierarchy
- Add **horizontal lookahead** (player ~30–40% from trailing edge) with hysteresis so players see upcoming threats instead of wasted space behind them.
- Use a **vertical jump-window deadzone** (~1.0× standard jump height) or ground-lock snapping so the camera doesn't bob on every hop.
- In 2.5D games (*Einhänder*, *DKC Returns*), keep cinematic camera sweeps locked to readable 2D dodging geometry.
- Enforce **parallax speed discipline**: far background 5–10%, mid 20–50%, playable slice 100%, foreground >100% (never occluding hazards).
- Run the **Squint Test** on every biome.
- Read [camera-and-readability.md](./references/camera-and-readability.md) for camera pseudocode, room transitions, and figure-ground rules.

### 4. Architect Levels Around Metrics, Silent Teaching & Pacing
- Lock a **Metrics Sheet** (tile size, player size, comfortable vs. max jump, safe drop) before greyboxing.
- Structure featured mechanics with **Kishōtenketsu** (*Introduce safely → Develop → Twist/combine → Payoff*).
- Guide sightlines with **leading lines** and **breadcrumbs/collectibles** tracing jump arcs and secrets.
- Alternate high-tension rooms with breathing rooms; match respawn speed to lethality (<0.5 s for high-difficulty precision games).
- Read [level-design-and-pacing.md](./references/level-design-and-pacing.md) for silent tutorials, high/low roads, procedural chunks, and checkpoint psychology.

### 5. Dial In Combat, Enemies, Bosses & Audio
- Apply **asymmetric collision fairness**: smaller player hurtbox, slightly larger enemy hurtbox, shaved hazard bounds, decoupled from animation smears.
- Build enemy rosters from distinct spatial archetypes (patroller, turret, rusher, aerial, shield/heavy) and give every attack a readable **wind-up → active → recovery** telegraph.
- Structure bosses in **escalating phases** with clear arena roles, audio-visual tells, and fair punish/heal windows.
- Layer impact juice: scaled **hitstop** (2–15 frames), **squash-and-stretch**, white hit flash, and **trauma-based decaying screen shake** ($shake \propto trauma^2$).
- Use audio as invisible UI: <50 ms action transients, off-screen threat cues, round-robin variation, and 3–6 dB music ducking.
- Read [combat-bosses-and-audio.md](./references/combat-bosses-and-audio.md) for boss/enemy patterns, trauma-shake pseudocode, and adaptive audio.

### 6. Build In Accessibility & Assist Options
- Offer a granular, non-stigmatizing **Assist Mode** mixing board (game speed 50–100%, invincibility/pit-bounce, extra movement charges, hold-vs-toggle) plus visual/motion safety (screen-shake & flash toggles, high-contrast outlines, remappable inputs).
- Read [accessibility-and-assist.md](./references/accessibility-and-assist.md) for implementation guidance.

---

## Mandatory Tuning Table (Done Gate)

Whenever you build or tune a side-scroller's controls, camera, or combat, **do not claim completion without printing a Tuning Table** showing the exact values wired into code (plus file and line). Never fabricate or round numbers—read them from the code you wrote. Mark subgenre-inapplicable rows `N/A (<reason>)` (e.g., jump math in a space shmup).

| Category | Parameter | Value + Unit | Code Location |
| :--- | :--- | :--- | :--- |
| **Jump Math** | Apex height ($h$), time-to-apex ($t$), derived $v_0$ / $g$, fall gravity mult | e.g. `4.0 tiles / 0.35 s / 2.0×` | `file:line` |
| **Forgiveness** | Coyote time, jump buffer, jump-cut mult, apex grav mult, corner correction | e.g. `100 ms / 120 ms / 0.45× / 0.5× / 4 px` | `file:line` |
| **Movement** | Ground/ship accel & decel, turnaround mult, air control %, max speed / fall cap | e.g. `...` | `file:line` |
| **Camera** | Horizontal lookahead, deadzone, vertical jump window, damping speed, 2.5D sweep bounds | e.g. `...` | `file:line` |
| **Combat & Hitboxes** | Player hurtbox vs. visual bounds, enemy/hazard bias, hitstop frames, i-frames, shake decay | e.g. `core 4 px vs 32 px ship / 4 f / 1.0 s` | `file:line` |
| **Subgenre Receipts** | Shmup bullet speed & sightline ms, respawn/power-up retention, Z-lane depth, aim-lock, or checkpoint spacing | e.g. `>=400 ms sightline / keep gunpod on respawn` | `file:line` |

If any applicable feel parameter is missing or left as an arbitrary magic constant, fix it before declaring the build done.

---

## Audit Mode (Reviewing an Existing Sidescroller)

When asked to review, critique, or debug an existing side-scroller (code, playable build, video, or design doc), output a **Scored Audit Table** (1–5 per pillar) followed by the top 3 highest-leverage fixes:

| Pillar | What to Check |
| :--- | :--- |
| **1. Controls & Feel** | Jump math, fall gravity, coyote time, input buffering, turnaround snappiness, corner correction |
| **2. Camera & Readability** | Lookahead, vertical deadzone, parallax separation, Squint Test, danger palette consistency |
| **3. Level Flow & Pacing** | Metrics discipline, silent teaching, sightlines/breadcrumbs, checkpoint fairness, respawn speed |
| **4. Combat, Enemies & Bosses** | Asymmetric hitboxes, telegraph clarity, hitstop/shake/flash, boss phase escalation, death-spiral prevention |
| **5. Subgenre Fit & Hook** | Distinct mechanical identity, subgenre-specific ergonomics (e.g., Z-shadows, aim-lock, micro-hitbox) |
| **6. Audio & Accessibility** | Zero-latency cues, off-screen telegraphs, ducking/variation, shake/flash toggles, assist options |

### Quick Anti-Pattern Red Flags
- **Floaty / icy controls** → Increase fall gravity ($1.5\times$–$3\times$); raise turnaround acceleration.
- **Dead ledge/landing inputs** → Add 80–120 ms coyote time and 100–150 ms jump buffer.
- **Blind leaps of faith** → Add lookahead, manual up/down peek, or breadcrumb arcs.
- **Pixel-perfect mandatory jumps** → Size standard gaps to 60–75% of max jump distance.
- **Visual noise / fake platforms** → Desaturate backgrounds, sharpen 1:1 edges, pass the Squint Test.
- **Cheap off-screen hits** → Telegraph visually/audibly with $\ge 250$ ms reaction window.
- **Punishing death loops / *Gradius* syndrome** → Fast respawns, fair checkpoints, and recoverable power-ups/weapons.
- **Abusable wall-jumps** → Add push-off lock, stamina, or dedicated climbable surfaces.
- **Genre-switch whiplash** → Telegraph new mechanics safely before demanding mastery.

---

## Reference Index

| Reference | When to Read |
| :--- | :--- |
| [game-feel-and-physics.md](./references/game-feel-and-physics.md) | Jump math, forgiveness stack + pseudocode, crisp vs. momentum vs. committed arcs, colliders, wall-jumps |
| [camera-and-readability.md](./references/camera-and-readability.md) | Lookahead/deadzone camera + pseudocode, 2.5D camera sweeps, parallax bands, figure-ground, Squint Test |
| [level-design-and-pacing.md](./references/level-design-and-pacing.md) | Metrics sheet, *Kishōtenketsu*, silent tutorials, breadcrumbs, high/low roads, procedural chunks, checkpoints |
| [combat-bosses-and-audio.md](./references/combat-bosses-and-audio.md) | Asymmetric hitboxes, enemy archetypes, boss phases & arenas, hitstop & trauma-shake pseudocode, audio UI |
| [subgenres.md](./references/subgenres.md) | Playbooks for Mario/Celeste, Sonic/DKC, Castlevania/Metroid, Contra/Cuphead, Streets of Rage/Battletoads, Gradius/Einhänder, Limbo |
| [accessibility-and-assist.md](./references/accessibility-and-assist.md) | Granular Assist Mode sliders, visual contrast/outlines, motion/flash safety, ergonomic inputs |
| [sources-and-canon.md](./references/sources-and-canon.md) | Canonical GDC talks, postmortems, essays, and community threads behind this playbook |
