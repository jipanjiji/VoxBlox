<div align="center">

<img src="assets/logo.png" alt="VoxBlox Foundry Logo" width="180" />

# VoxBlox Foundry

**All-in-one Antigravity plugin & AI skill suite for end-to-end Roblox game creation**

Procedural Blender Maps · Stud/Voxel 3D Models & Rigs · Vibrant Stud UI & HUD · 4,100+ Bundled Icons

![Version](https://img.shields.io/badge/version-1.0.0-00c8ff?style=flat-square)
![Platform](https://img.shields.io/badge/Roblox-Studio-ff8c00?style=flat-square)
![Blender](https://img.shields.io/badge/Blender-4.2%2B-ea7600?style=flat-square)
![Python](https://img.shields.io/badge/Python-Pillow%20%2B%20NumPy-3776ab?style=flat-square)

</div>

---

**VoxBlox Foundry** bundles four coordinated AI skills and a searchable icon pack into a single Antigravity plugin (`plugin.json`), turning prompts into complete, Roblox-ready environments, animated stud/voxel creatures & bosses, and vibrant cartoon UI menus.

## Showcase

<table>
  <tr>
    <td align="center" width="50%">
      <img src="skills/voxblox-map/references/screenshots/onsen_beauty.jpg" alt="Yumori Springs Map" /><br />
      <sub><b>Procedural Map</b> — Tiered diorama & lighting (<code>voxblox-map</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="skills/voxblox-map/references/screenshots/sky_overview.jpg" alt="Skyrise Islands Map" /><br />
      <sub><b>Multi-Biome World</b> — Floating sky island zones (<code>voxblox-map</code>)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="skills/voxblox-models/examples/previews/Duck_sheet.png" alt="Box-Rig Duck Pet" /><br />
      <sub><b>Box-Rig Pet</b> — Animated stud critter exported to Luau (<code>voxblox-models</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="skills/voxblox-models/examples/previews/EmberDragon_sheet.png" alt="Ember Dragon Boss" /><br />
      <sub><b>Brick-Pipeline Boss</b> — Rigged voxel boss exported to GLB (<code>voxblox-models</code>)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="skills/voxblox-ui/references/images/rebirth.png" alt="Stud UI Rebirth Window" /><br />
      <sub><b>Vibrant Stud UI</b> — Rebirth window & progress bar (<code>voxblox-ui</code>)</sub>
    </td>
    <td align="center" width="50%">
      <img src="skills/voxblox-ui/references/images/exclusive-shop-bundles.png" alt="Stud UI Shop Bundles" /><br />
      <sub><b>Shop & Bundles UI</b> — Animated cards, outlines & icons (<code>voxblox-ui</code>)</sub>
    </td>
  </tr>
</table>

---

## Included Skills & Resources

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **`voxblox-studio`** *(Master)* | [`skills/voxblox-studio/SKILL.md`](skills/voxblox-studio/SKILL.md) | Master orchestrator running a **5-Phase Unified Game Pipeline** (`GAME_BRIEF.md` → Map → Models → UI/Icons → Integration) across all pillars. |
| **`voxblox-map`** | [`skills/voxblox-map/SKILL.md`](skills/voxblox-map/SKILL.md) | Headless Blender map builder with 20 worked map archetypes + realistic tree kit, prop close-up QA, Stud/Parts (`.rbxmx`) or GLB MeshPart export, generated `Setup.lua` / `KitPrep.lua` / `Hooks.lua`, and strict triangle & clip/float budgets. |
| **`voxblox-models`** | [`skills/voxblox-models/SKILL.md`](skills/voxblox-models/SKILL.md) | Stud/LEGO-style 3D model generator in headless Blender: **Box Rig** critters/pets (exported to Luau `Data` + `Clips`) and **Brick Pipeline** bosses, mobs, vehicles, buildings, props, weapons, and terrain (exported to rigged `.glb` with `<= 20k` tris per MeshPart). |
| **`voxblox-ui`** | [`skills/voxblox-ui/SKILL.md`](skills/voxblox-ui/SKILL.md) | Ready-to-run vibrant stud UI framework (`FolkStudUI.lua` + `FolkStudClient.lua`) featuring Left Rail HUD, Shop, Quests, Backpack, Index, Settings, and Rebirth windows with animations and Studio MCP workflow. |
| **Icon Pack** | [`assets/icon-pack/`](assets/icon-pack/) | **4,123 icons** (PNG + SVG) across 6 categories, automatically discovered and searched via `skills/voxblox-ui/scripts/icons.py`. |

---

## Installation

### 1. Install as an Antigravity Plugin (Recommended)

Clone this repository directly into your Antigravity plugins folder:

**Windows (PowerShell):**
```powershell
git clone https://github.com/jipanjiji/VoxBlox.git "$env:USERPROFILE\.gemini\config\plugins\voxblox"
```

**macOS / Linux:**
```bash
git clone https://github.com/jipanjiji/VoxBlox.git ~/.gemini/config/plugins/voxblox
```

Antigravity automatically reads `plugin.json` and loads all four skills (`voxblox-studio`, `voxblox-map`, `voxblox-models`, `voxblox-ui`).

### 2. Use Individual Skills Standalone

Each folder under `skills/` is a self-contained skill (`SKILL.md`, `scripts/`, `references/`, `examples/`). You can copy or reference any single skill folder if you only need maps, 3D models, or UI.

---

## Prerequisites

| Dependency | Required For | Setup |
| :--- | :--- | :--- |
| **Blender 4.2+** | `voxblox-map`, `voxblox-models` | Add `blender` to `PATH`, set `BLENDER` / `BLENDER_EXE`, or install to the default `C:\Program Files\Blender Foundation\` location. |
| **Python 3** (`Pillow` + `numpy`) | Post-processing, contact sheets, icon search | `pip install pillow numpy` |
| **Roblox Studio MCP** *(Optional)* | Live Studio install & testing | Required only for direct edits inside an open Roblox Studio session. Offline `.glb`, `.rbxmx`, and `.luau` generation works without it. |

---

## Quick Start

### Example Agent Prompts

Try any of these prompts once the plugin is active:

- *"Build a complete Roblox pet simulator game with a lobby map, 3 animated stud pets, and HUD + Shop UI"*
- *"Create a stud-voxel boss creature with rig and preview sheet for Roblox"*
- *"Build and install a full Roblox HUD, Shop, Quests, Backpack, Index, Settings, and Rebirth UI with icons"*
- *"Design a floating sky-island hub map in Blender and export it Roblox-ready"*

### Useful CLI Scripts

**Search & extract bundled UI icons:**
```powershell
py skills/voxblox-ui/scripts/icons.py where
py skills/voxblox-ui/scripts/icons.py find coin gem shop quest backpack rebirth
py skills/voxblox-ui/scripts/icons.py get ./selected_icons "<icon_path_from_find>"
```

**Render & export a Box-Rig critter (Luau + preview sheet + walk GIF):**
```powershell
powershell -File skills/voxblox-models/scripts/run.ps1 skills/voxblox-models/examples/duck.py all
```

**Build, rig & render a Brick-Pipeline boss/model (rigged GLB + sheet):**
```powershell
powershell -File skills/voxblox-models/scripts/run_brick.ps1 skills/voxblox-models/examples/brick/war_rhino_brick.py
```

**Export a Blender map to Roblox (GLB kit + Luau setup + budget/clipping validator):**
```bash
blender -b <map>.blend --python skills/voxblox-map/scripts/roblox_export.py -- --name <MapName>
```

---

## 5-Phase Unified Game Pipeline (`voxblox-studio`)

When building a complete Roblox experience, `voxblox-studio` coordinates all skills in order:

```text
Phase 1: Unified Brief      ──▶  GAME_BRIEF.md (core loop, palette, scale, shared IDs)
Phase 2: World & Map        ──▶  voxblox-map (prop kit → layout → QA renders → GLB / .rbxmx + Hooks.lua)
Phase 3: 3D Models & Rigs   ──▶  voxblox-models (Box-Rig Luau pets & Brick-Pipeline rigged GLB bosses)
Phase 4: Stud UI & Icons    ──▶  voxblox-ui + icons.py (HUD, Shop, Quests, Backpack, Index, Settings, Rebirth)
Phase 5: Integration & QA   ──▶  Wire Hooks.lua triggers, verify budgets & previews, test in Studio Play
```

---

## Bundled Templates & Examples

<details>
<summary><b>20 Map Archetypes + Realistic Tree Kit (<code>voxblox-map/examples/</code>)</b></summary>

| Example | Theme / Archetype |
| :--- | :--- |
| `candyland` | Board-game trail candy hub with chocolate river & castle |
| `canyonbazaar` | Linear desert canyon market run with stepped mesa strata |
| `cavemap` | Enclosed underground cavern hub with glowing lake & ore carts |
| `creaturelab` | Interior-first circular creature care centre & research wing |
| `dunedesert` | Open-world radial dune sea with step pyramid & oasis POIs |
| `eggplots` | Low-poly "Steal a ___" facing plot rows & hatchery conveyor |
| `fishcenter` | Radial stilt boardwalk lagoon with aquarium lighthouse |
| `frostpeak` | Snow village hub with level building pads |
| `medievalbattle` | Mirrored PvP river-crossing siege arena with two keeps |
| `moonclean` | Terraced lunar crater simulator with rocket peak & `--materials` |
| `onsenvillage` | Tiered hot-spring diorama stage with flared Asian pagoda roofs |
| `petsim` | Island-chain chibi pet simulator with breakable nodes |
| `plusspeed` | Classic Stud/Parts (`.rbxmx`) +1 Speed Run straight zone strip |
| `skyrise` | Floating sky-island zone simulator across 4 biomes |
| `sugarworks` | Candy-industrial tycoon plots with sunset lighting |
| `towncity` | Parametric city grid hub with clock tower, bank & train station |
| `valleylake` | Hidden valley bowl with hand-painted 1024 atlas & skin trees |
| `voidrealm` | Orbital obsidian shards around a black-hole singularity |
| `warehouse` | Photoreal steel distribution hall with Cycles preview pass |
| `whispering_grove` | Forest hub bowl starter template |
| `oaktrees` | Alpha-card tree library (oaks, birch, firs, palms, street trees) |

</details>

<details>
<summary><b>25+ 3D Model Templates (<code>voxblox-models/examples/</code>)</b></summary>

- **Box-Rig Critters & Pets (7):** `arctic_fox`, `axolotl`, `bunny`, `duck`, `owl`, `penguin`, `red_panda`
- **Animal Bosses (12):** `abyssal_angler`, `bone_hydra`, `ember_dragon`, `frost_mammoth`, `kraken`, `scorpion_king`, `storm_griffin`, `swamp_croc`, `tyrant_rex`, `venom_widow`, `volcano_tortoise`, `war_rhino`
- **Non-Animal Enemies & Vehicles (6):** `arcane_train`, `lich_king`, `living_armor`, `mimic_chest`, `scarecrow_king`, `war_mech`
- **Buildings, Props, Weapons & Terrain:** `shop_brick`, `tower_brick`, `gate_brick`, `props_brick` (trees, gym, blades, ranged weapons, village props), `terrain_brick` (cliffs, waterfalls, castle walls)

</details>

<details>
<summary><b>Bundled Icon Pack Breakdown (<code>assets/icon-pack/</code>)</b></summary>

| Category | Icons |
| :--- | ---: |
| Keyboard Keys | 1,824 |
| Ranks | 726 |
| Currency and Items | 691 |
| Menu and Controls | 508 |
| Emojis | 224 |
| Eggs | 150 |
| **Total** | **4,123** |

</details>

---

## Repository Structure

```text
VoxBlox/
├── plugin.json                     # Antigravity plugin manifest
├── README.md                       # Documentation
├── .gitignore
├── assets/
│   ├── logo.png                    # Plugin logo
│   └── icon-pack/                  # 4,123 categorized UI icons (PNG & SVG)
└── skills/
    ├── voxblox-studio/             # Master orchestrator skill
    ├── voxblox-map/                # Headless Blender map builder, scripts, references & 21 examples
    ├── voxblox-models/             # Box-rig & brick-pipeline 3D model builder, scripts & previews
    └── voxblox-ui/                 # FolkStudUI Luau kit, client scripts, icon helper & references
```

---

## Licensing & Attribution Notes

- **Icon Pack (`assets/icon-pack/`):** `Ranks` and `Keyboard Keys` are by **RhosGFX** under **CC0** (see individual `License.txt` files in those folders). Other folders originate from the [UI Icon Pack Catalog](https://noobiscool0.github.io/UI-Icon-Pack-Catalog/) with no explicit license attached — verify asset rights before shipping a commercial game.
- **Individual Skills:** Check each skill's `SKILL.md` and `CHANGELOG.md` for original author attributions and usage terms before redistributing third-party assets or templates.
