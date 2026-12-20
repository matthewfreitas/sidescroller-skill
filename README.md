# Sidescroller Skill

An engine-agnostic AI agent skill for designing, building, tuning, and auditing **2D and 2.5D side-scrolling games**.

Synthesized from canonical GDC talks, studio postmortems (*Celeste*, *Shovel Knight*, *Spelunky*, *Hollow Knight*, *Dead Cells*, *Vlambeer*), classic studio philosophies (Nintendo, Sega, Capcom, Konami, Square, Rare, Sakurai), and `r/gamedev` community consensus.

Built with **progressive disclosure** (following the [Agent Skills](https://agentskills.io) standard): a concise `SKILL.md` core playbook + 7 modular reference files loaded only when needed.

---

## What It Covers

Works for **any** side-scrolling subgenre and **any** engine (Godot, Unity, GameMaker, Phaser, Three.js, Canvas, LÖVE, Unreal, custom):

- **Classic & Precision Platformers** — *Super Mario Bros.*, *Celeste*, *Super Meat Boy*
- **Momentum Platformers** — *Sonic*, *Donkey Kong Country*, *Rayman Legends*
- **Classic Action-Platformers** — *Castlevania*, *Mega Man*, *Shovel Knight*
- **Metroidvanias & Action-Adventures** — *Super Metroid*, *Symphony of the Night*, *Hollow Knight*, *Dead Cells*
- **Run & Gun / Action Shooters** — *Contra*, *Metal Slug*, *Cuphead*
- **Beat 'em Ups / Brawlers** — *Streets of Rage*, *TMNT*, *Battletoads*
- **Horizontal Shmups / Space Shooters** — *Gradius*, *R-Type*, *Einhänder*
- **Cinematic & Puzzle-Platformers** — *Limbo*, *Inside*, *Prince of Persia*

### Inside `skills/sidescroller/`

```text
skills/sidescroller/
├── SKILL.md                                # Core mental model, 6-step workflow, Mandatory Tuning Table gate, Scored Audit Mode, Anti-Pattern Audit
└── references/
    ├── game-feel-and-physics.md            # Pittman jump math, Celeste forgiveness stack + pseudocode, crisp vs. momentum vs. committed arcs
    ├── camera-and-readability.md           # Scroll Back camera + pseudocode, 2.5D sweeps, parallax bands, figure-ground, Squint Test
    ├── level-design-and-pacing.md          # Metrics sheet, Kishōtenketsu, silent tutorials, breadcrumbs, high/low roads, Spelunky chunks, checkpoints
    ├── combat-bosses-and-audio.md          # Asymmetric hitboxes, enemy archetypes, boss phases & arenas, hitstop & trauma-shake pseudocode, audio UI
    ├── subgenres.md                        # Playbooks for 8 subgenres, Gradius Syndrome fix, Z-shadows, aim-lock, finding your hook
    ├── accessibility-and-assist.md         # Celeste-style Assist Mode mixing board, outlines, motion/flash safety, input ergonomics
    └── sources-and-canon.md                # Curated credit list of the talks, postmortems, essays, and threads behind the skill
```

---

## Installation

### Universal Installer (`skills` CLI)

Works across Claude Code, Codex, Cursor, Antigravity, Windsurf, GitHub Copilot, and more:

```bash
npx skills add matthewfreitas/sidescroller-skill
```

---

### Manual Installation by Harness

Clone the repo first:

```bash
git clone https://github.com/matthewfreitas/sidescroller-skill.git
```

Then copy `skills/sidescroller` into your tool's skills directory (global or project-local):

| AI Harness / Tool | Global Path | Project-Local Path |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/sidescroller` | `.claude/skills/sidescroller` |
| **Google Antigravity** | `~/.gemini/config/skills/sidescroller` | `.agents/skills/sidescroller` |
| **OpenAI Codex CLI** | `~/.codex/skills/sidescroller` | `.agents/skills/sidescroller` |
| **Cursor** | `~/.cursor/skills/sidescroller` | `.cursor/skills/sidescroller` |
| **GitHub Copilot (VS Code)** | — | `.github/skills/sidescroller` |
| **Windsurf / Cline / OpenCode / Generic** | `~/.agents/skills/sidescroller` | `.agents/skills/sidescroller` |

#### Quick Copy Commands (macOS / Linux)

```bash
# Claude Code (global)
mkdir -p ~/.claude/skills && cp -r sidescroller-skill/skills/sidescroller ~/.claude/skills/

# Google Antigravity (global)
mkdir -p ~/.gemini/config/skills && cp -r sidescroller-skill/skills/sidescroller ~/.gemini/config/skills/

# OpenAI Codex CLI (global)
mkdir -p ~/.codex/skills && cp -r sidescroller-skill/skills/sidescroller ~/.codex/skills/

# Cursor (global)
mkdir -p ~/.cursor/skills && cp -r sidescroller-skill/skills/sidescroller ~/.cursor/skills/

# Project-local (works across Antigravity, Codex, OpenCode, Windsurf, etc.)
mkdir -p .agents/skills && cp -r sidescroller-skill/skills/sidescroller .agents/skills/
```

---

## Example Prompts

Once installed, your agent activates the skill automatically when you work on a side-scroller—or you can invoke it directly:

- **Start a new game:**
  > *"Use the sidescroller skill to design a 2.5D horizontal space shooter inspired by Einhänder with scavenged enemy gunpods, readable bullet contrast, and no Gradius death spiral."*
- **Fix floaty controls & camera:**
  > *"Use the sidescroller skill to refactor our player controller to Pittman jump math with coyote time, jump buffering, apex anti-gravity, and a lookahead jump-window camera."*
- **Audit an existing build:**
  > *"Run a sidescroller skill audit on this repo and give me a scored table plus the top 3 highest-leverage feel and readability fixes."*
- **Design a boss or level:**
  > *"Use the sidescroller skill to design a 3-phase boss arena and a Kishōtenketsu-structured level introducing our grapple mechanic."*

---

## License

MIT — see [LICENSE](./LICENSE).
