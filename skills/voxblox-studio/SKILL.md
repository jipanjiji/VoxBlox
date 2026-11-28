---
name: voxblox-studio
description: >-
  VoxBlox Foundry master end-to-end Roblox game builder that orchestrates map generation (voxblox-map), stud/voxel 3D models (voxblox-models: pets, critters, mobs, bosses, weapons, buildings), vibrant stud UI menus & HUD (voxblox-ui: shop, quests, backpack, index, settings, rebirth), the bundled icon pack, and Roblox Studio integration as one cohesive workflow. Use whenever the user asks to build a full Roblox game, combine map + models + UI, start a Roblox simulator/tycoon/obby/arena/pet-collector/steal-a-style project, or invokes voxblox / voxblox-studio.
---

# VoxBlox Studio (Master Orchestrator)

Top-level coordinator for the **VoxBlox Foundry** plugin. It unites three specialist pipelines and a bundled icon pack into one coherent Roblox game-building workflow while keeping every specialist's scripts, examples, and assets intact.

## Specialist Skills & Assets in This Plugin

All paths below are relative to this skill's folder (`skills/voxblox-studio/`):

| Pillar | Skill / Resource | Read When |
| :--- | :--- | :--- |
| **Maps & Worlds** | `../voxblox-map/SKILL.md` | Building maps, hubs, lobbies, zones, terrains, prop kits, lighting, or exporting worlds to Roblox |
| **3D Models & Creatures** | `../voxblox-models/SKILL.md` | Building stud/voxel pets, animated critters (box rig -> Luau), bosses, mobs, vehicles, weapons, or stud buildings (brick pipeline -> rigged GLB) |
| **UI & HUD** | `../voxblox-ui/SKILL.md` | Building or tuning vibrant stud-style menus (Left Rail HUD, Shop, Quests, Backpack, Index, Settings, Rebirth) in Roblox Studio |
| **Icon Pack** | `../../assets/icon-pack/` | Searching and picking menu/currency/rank/item icons via `py ../voxblox-ui/scripts/icons.py` |

## Routing Rule (Always Check First)

- **Single-pillar request** (e.g., only a boss model, only a shop UI, only a lobby map): read that specialist's `SKILL.md` directly and follow its exact procedure.
- **Full-game or multi-pillar request** (e.g., "build a Roblox game", "make a pet simulator with map, pets, and UI", "create a boss arena + boss + HUD"): follow the **5-Phase Unified Pipeline** below, loading each specialist `SKILL.md` as you enter its phase.

---

## 5-Phase Unified Roblox Game Pipeline

### Phase 1 — Unified Game Brief (`GAME_BRIEF.md`)
Before running any Blender or Studio script, write a concise `GAME_BRIEF.md` in the project workspace so every pillar stays visually and structurally aligned:

1. **Core Loop & Genre:** e.g., Pet Simulator, "Steal a ___", Boss Arena, Tycoon, Zone Runner, Obby Hub.
2. **Visual Style Contract:**
   - **Classic Stud Look:** Use `voxblox-map` Section 5b (**Stud / Parts mode**, `scripts/blocks.py` -> `.rbxmx`) + `voxblox-models` (square Roblox studs) + `voxblox-ui`.
   - **Stylised Low-Poly World + Stud Accents:** Use `voxblox-map` Mesh pipeline (`pro_lib.py` -> `.glb` + `Setup.lua`) + `voxblox-models` for pets/bosses/items + `voxblox-ui`.
3. **Shared Palette & Scale Contract:**
   - Define 3–5 base colours + 2–4 accents shared across map districts, creatures, and UI accent tokens.
   - Standard Roblox scale: player avatar ~5.5–6 studs tall; doors >= 8 studs tall x 5 wide; front = `-Z`, Y up, X east, Z south.
4. **Shared Registry (Map <-> Models <-> UI):**
   - List exact IDs/names for **Zones/Stations** (used in map `Hooks.lua`), **Creatures/Pets/Bosses/Items** (used in model output names and UI Backpack/Index/Shop configs), and **Currencies/Stats** (used in HUD/Shop/Rebirth/Quests).

### Phase 2 — Environment & Map (`../voxblox-map/SKILL.md`)
Read `../voxblox-map/SKILL.md` and build the playable world first so gameplay spaces and anchor coordinates exist:
- Choose a distinct layout archetype (`references/map_archetypes.md`) and palette sheet.
- Build the prop kit (`<build>_props.py`) and QA close-ups with `prop_studio.py`.
- Build the map (`<build>_map.py`), emit gameplay anchors (`Hooks.lua` / `anchors.json` for spawn, shops, egg/pet stations, boss arenas, portals), and verify top-down plan + beauty renders.
- Export Roblox-ready files (`scripts/roblox_export.py` or `.rbxmx` in Stud mode) and verify triangle + placement/clipping budgets pass with zero `EXPORT_FAILED`.

### Phase 3 — 3D Models: Pets, Mobs, Bosses & Key Assets (`../voxblox-models/SKILL.md`)
Read `../voxblox-models/SKILL.md` and build the game's creatures/assets matching the shared palette and scale:
- **Pets / Cute Animated Critters:** Copy the closest `examples/*.py` Box Rig template -> run `scripts/run.ps1` -> inspect `sheet.png` + `loop.gif` -> outputs `<Name>Data.luau` and `<Name>Clips.luau` (plus `references/roblox/ModelBuild.luau` & `ModelAnimator.luau`).
- **Bosses / Mobs / Vehicles / Weapons / Stud Buildings:** Copy the closest `examples/brick/*_brick.py` template -> run `scripts/run_brick.ps1` -> inspect `sheet.png` + `<ID>_rigrest.png` / `<ID>_posed.png` (`RIG_OK`) -> outputs rigged `<ID>_rig.glb` + `stud_mul.png` (every MeshPart <= 20k tris).
- Keep all generated model scripts and outputs organized inside the user's project workspace (never pollute the plugin folder).

### Phase 4 — Stud UI, HUD & Icons (`../voxblox-ui/SKILL.md`)
Read `../voxblox-ui/SKILL.md` and `../voxblox-ui/references/studio-workflow.md`:
- Find matching icons from the bundled pack (`../../assets/icon-pack/`):
  ```powershell
  py "<plugin>/skills/voxblox-ui/scripts/icons.py" where
  py "<plugin>/skills/voxblox-ui/scripts/icons.py" find coin gem shop quest backpack pet rebirth settings
  ```
- Copy only the chosen icons to a temporary workspace folder with `icons.py get` for upload (never upload the whole pack).
- Customize `sample_config.lua` with the game's real currencies, items, pets/bosses (for Index/Backpack), quests, and rebirth tiers from `GAME_BRIEF.md`.
- Install `ReplicatedStorage.FolkStudUI`, `StarterPlayerScripts.FolkStudClient`, and `StarterGui` windows via Roblox Studio MCP (`multi_edit` + `execute_luau`) or save clean `.luau` files in the project if Studio MCP is not connected.

### Phase 5 — Integration & Verification
Wire all three pillars together into a playable Roblox experience:
1. **Map <-> UI Triggers:** Connect map `Hooks.lua` station pads / ProximityPrompts (Shop pad, Rebirth pad, Egg/Hatchery station, Quest board) to open the corresponding UI window via `M.show(gui, true)`.
2. **Models <-> Gameplay:** Place or spawn Box Rig critters with `ModelBuild` + `ModelAnimator`, and import rigged Brick GLBs via Avatar/3D Importer (scale = Stud, custom rig) with `AnimationController` + `Animator`.
3. **End-to-End Check:**
   - Verify map export `report.md` passes triangle & collision budgets.
   - Verify every model preview (`sheet.png`, `RIG_OK`) has no floating parts or visual defects.
   - Verify UI windows open/close cleanly from the left rail HUD and test in Studio Play mode if connected.

---

## Environment & Prerequisites Check

Before executing Blender-based phases (Phase 2 or Phase 3), verify:
- **Blender 4.2+**: Auto-detected from `PATH`, `$env:BLENDER`, `$env:BLENDER_EXE`, or `C:\Program Files\Blender Foundation\*\blender.exe`.
- **Python (`py`)**: Needs `Pillow` and `numpy`.
- **Roblox Studio MCP**: Required only for live Studio installation/editing; map/model Blender builds and `.luau`/`.glb`/`.rbxmx` file generation work completely offline without Studio MCP.
