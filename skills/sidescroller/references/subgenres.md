# Sidescroller Subgenres & Finding Your Hook

Side-scrolling is a perspective, not one genre. Adapt movement, camera, level layout, and progression to the specific subgenre.

---

## Subgenre Matrix

| Subgenre | Reference Classics | Spatial Focus | Core Loop | Camera Bias |
| :--- | :--- | :--- | :--- | :--- |
| **Classic / Precision Platformer** | *Super Mario Bros.*, *Celeste*, *Super Meat Boy* | Tight 2D arcs & rhythm | Jump mastery, timing, flow | Jump-window deadzone + room bounds |
| **Momentum Platformer** | *Sonic*, *Donkey Kong Country*, *Rayman Legends* | Slopes, vertical tiers | Speed conservation, route selection | Strong horizontal lookahead + dynamic zoom |
| **Classic Action-Platformer** | *Castlevania I/III*, *Mega Man*, *Shovel Knight* | Deliberate spacing & subweapons | Tactical commitment, pattern mastery | Room-by-room / steady forward scroll |
| **Metroidvania / Action-Adventure** | *Super Metroid*, *Castlevania: SotN*, *Hollow Knight*, *Dead Cells* | Interconnected 2D map | Ability-gated exploration + combat | Room transitions + vertical peek |
| **Run & Gun / Action Shooter** | *Contra*, *Metal Slug*, *Cuphead* | Platforming + 8-way aim | Dodging + continuous firepower | Wide forward sightline + boss arenas |
| **Beat 'em Up / Brawler** | *Streets of Rage*, *TMNT*, *Battletoads* | 2.5D belt (X + Z depth lane) | Crowd control, Z-alignment, combos | Arena-locked ("GO" gates) |
| **Horizontal Shmup / Space Shooter** | *Gradius*, *R-Type*, *Einhänder* | Screen-space bullet geometry | Micro-dodging, weapon/score mastery | Auto-scrolling (2D or 2.5D sweeps) |
| **Cinematic / Puzzle-Platformer** | *Limbo*, *Inside*, *Prince of Persia* | Grounded weight & atmosphere | Environmental puzzles, pacing, tension | Wide atmospheric framing, minimal HUD |

---

## Subgenre-Specific Playbooks

### 1. Classic & Precision Platformers (*Mario*, *Celeste*, *Super Meat Boy*)
- Prioritize the full forgiveness stack (coyote time, jump buffer, apex anti-gravity, corner correction).
- Pair tough rooms with **<0.5 s instant respawns** and per-room checkpoints.
- Drive stage variety through **Kishōtenketsu** mechanic evolution rather than inflating gap widths.

### 2. Momentum Platformers (*Sonic*, *Donkey Kong Country*, *Rayman Legends*)
- Level geometry (slopes, barrel cannons, springs, loops) is half the moveset.
- Never place abrupt walls or un-telegraphed hazards at the bottom of high-speed downhill runs.
- Reward speed with the **high road**; demote mistakes to a slower, denser **low road** rather than cheap bottomless pits.

### 3. Classic Action-Platformers (*Castlevania*, *Mega Man*, *Shovel Knight*)
- If using committed jump arcs (*Castlevania*), make every enemy pattern and stair/ledge interaction strictly fair and deterministic.
- Design **subweapons / secondary tools** to cover the primary weapon's geometric blind spots (e.g., *Castlevania*'s Axe for overhead arcs, Holy Water for ground denial).
- Use silent tutorials (*Mega Man X*) and tactile risk/reward checkpoints (*Shovel Knight*).

### 4. Metroidvanias & Action-Adventures (*Super Metroid*, *SotN*, *Hollow Knight*)
- Design traversal upgrades (double-jump, dash, wall-climb, morph ball, grapple) to **rewrite old spaces**, turning slow early corridors into fast shortcuts.
- Give every biome a distinct palette, silhouette language, and landmark rooms so players navigate organically.
- Integrate combat and traversal (e.g., *Hollow Knight*'s nail-pogoing works on both enemies and spikes).

### 5. Run & Gun / Action Shooters (*Contra*, *Metal Slug*, *Cuphead*)
- Decouple movement from aiming: include 8-way aim plus an **aim-lock / stand-still** button so players can fire diagonally without walking into hazards.
- Because lethality is high, enemy spawns and projectiles must pop with crisp silhouettes against busy art.
- Culminate stages in multi-phase, hand-telegraphed spectacle bosses.

### 6. Beat 'em Ups / Brawlers (*Streets of Rage*, *TMNT*, *Battletoads*)
- **Z-axis clarity:** Put a crisp **ground shadow** directly under every fighter and airborne object so players can read Z-lane alignment instantly.
- **Crowd control:** Use an attacker-slot token system (only 1–2 enemies attack at once while others circle) and prevent off-screen cheap shots.
- **Core kit:** Hit-stun combo strings, throws/knockdowns that bowl into crowds, and a "get-off-me" crowd-clear move (costing a sliver of health or meter).
- ***Battletoads* variety caveat:** Vehicle/set-piece stages are great palate cleansers, but always give players a safe introduction and readable sightlines instead of blind memorization walls.

### 7. Horizontal Shmups / Space Shooters (*Gradius*, *R-Type*, *Einhänder*)
- **Micro-hitbox:** Shrink the player's lethal hurtbox to a tiny, clearly marked core at the center of the ship so bullet-grazing feels thrilling.
- **Bullet readability:** Bright, high-contrast cores with dark outlines for enemy fire; lower visual priority (semi-transparent or cooler tones) for player shots so you never blind the player with their own firepower.
- **Avoid *Gradius* Syndrome (The Power-Up Death Spiral):** Never strip a player down to a helpless, slow pea-shooter mid-stage where recovery is impossible. Mitigate with:
  - Retaining partial upgrades or speed on respawn,
  - Immediate post-death power-up pods, or
  - **Opportunistic weapon scavenging (*Einhänder*):** Finite-ammo modular gunpods dropped by enemies keep players adapting dynamically instead of hoarding one fragile god-loadout.
- **2.5D Spectacle (*Einhänder*):** Dynamic camera swoops during boss intros and set pieces elevate drama as long as dodging stays locked to a crisp 2D plane.

### 8. Cinematic / Puzzle-Platformers (*Limbo*, *Inside*)
- Trade snappy arcade responsiveness for deliberate, weighted animation and grounded momentum—**only** when challenges are puzzle-driven rather than twitch-driven.
- Communicate everything diegetically (lighting, sound, physics props, silhouettes) with zero HUD clutter.

---

## Beating Saturation: Finding Your Hook

Before building, pressure-test any concept against three questions:
1. **What single rule changes how the player reads 2D space?** (*Celeste*'s 8-way dash + climb stamina, *Einhänder*'s enemy gunpod scavenging, *Spelunky*'s destructible terrain, *Shovel Knight*'s pogo + breakable checkpoints).
2. **Does your core mechanic serve more than one system?** (Traversal + combat, or combat + resource risk/reward).
3. **Is the silhouette, palette, and sound rhythm unmistakable in a 3-second clip?**
