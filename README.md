# Red Dead Redemption 2 — Mod Setup Blueprint

Snapshot of the RDR2 mod stack from `C:\Games\Red Dead Redemption 2` (game `v1.0.1491.50`, Vulkan), packaged so an AI assistant (e.g., Claude) can recreate the exact mod list, load order, and custom configs on another machine.

## Contents

- [`rdr2_mod_inventory.md`](./rdr2_mod_inventory.md) — Complete verified inventory, directory tree, active vs. inactive mods (`36` active `.asi` plugins, `2` disabled `.asi.off`, `57` active / `3` disabled LML mods), conflict resolution, ReShade & DLSS state, and setup gotchas.
- [`configs/`](./configs/) — Exact `.ini`, `.xml`, and `.json` configuration files:
  - [`configs/lml/mods.xml`](./configs/lml/mods.xml) — LML mod list and load order
  - [`configs/ReShade.ini`](./configs/ReShade.ini) & [`configs/ReShadePreset.ini`](./configs/ReShadePreset.ini) — ReShade Vulkan config (`YASSGI` + `MartyMods_Sharpen`)
  - [`configs/RampageFiles/`](./configs/RampageFiles/) — Rampage Trainer `Hotkeys.json` & `Settings.json`
  - Root & subfolder `.ini` configs (`PedDamageOverhaul.ini`, `J10CinematicCameraRDR2.ini`, `Sing.ini`, `RoleplayersDream.ini`, `CombatRoll.ini`, `TPU.ini`, etc.)
  - [`configs/disabled/`](./configs/disabled/) — Configs for disabled mods (`Houses.ini`, `Seasons.ini`)
- [`reference/RDR2_MOD_SETUP_CONTEXT_2026-11-26.md`](./reference/RDR2_MOD_SETUP_CONTEXT_2026-11-26.md) — Earlier session handoff notes (contains Nexus mod IDs; partially superseded by `rdr2_mod_inventory.md`).

## Quick Notes for Recreation

1. Use [`rdr2_mod_inventory.md`](./rdr2_mod_inventory.md) as the source of truth for **what is active vs. disabled**.
2. Set RDR2 graphics API to **Vulkan** (required by Upscaled MegaPack + `TPU.asi` + ReShade Vulkan layer).
3. Clean up the duplicate `/` vs. `\` nested entries when regenerating `lml/mods.xml` on the new machine (see §7 of `rdr2_mod_inventory.md`).
4. Note that `ReShade` is loaded via the global Vulkan layer (`ReShade64.dll`), not a local `dxgi.dll`, and `NodixDualSense.asi` expects DSX running on `127.0.0.1:6969`.
