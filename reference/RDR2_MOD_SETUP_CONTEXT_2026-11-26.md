# RDR2 PC mod setup: full context for handoff

> **Update 05:35:** at the user's request, everything was reverted to the setup from the 01:43 run, the last one the user confirmed working. That means TTO South back in, Upscaled Vegetation's original install.xml, `mods.xml` restored from `mods.xml.before-slash-fix.bak` plus the TTO South entry, and 25 plugins renamed from `.asi.recoveryoff` back to `.asi`, for 35 plugins in total. All logged files were verified. Not yet tested in game.

Written 2026-11-26 about 02:15 local time. Everything below was set up in one long session with another AI assistant. **The current problem is at the bottom: the game now hangs right after launch.**

---

## 1. System and game

| Item | Value |
|---|---|
| OS | Windows 11 Pro |
| CPU / GPU / RAM | Ryzen 7 9800X3D, RTX 5080 16 GB (plus AMD iGPU), 31 GB RAM |
| Display | 3440x1440 ultrawide (main) + 1080x1920 second monitor |
| Game folder | `C:\Games\Red Dead Redemption 2` |
| Game version | RDR2.exe 1.0.1491.50 |
| Copy | Not Steam or RGL. It's a repack (`_Unlocker`, `1911.dll`, `Launcher.exe`); saves are in `%APPDATA%\.1911\Red Dead Redemption 2\profile` |
| Graphics API | Vulkan (required by the Upscaled MegaPack) |
| Graphics settings file | `Documents\Rockstar Games\Red Dead Redemption 2\Settings\system.xml` (DLSS on, `nvngx_dlss.dll` is the old 2.2.10) |
| Free disk | C: about 330 GB, D: about 68 GB |
| Controller | DualSense over USB, through **DSX** (Steam version v3 beta). DSX is set to **Xbox 360 emulation** with **Incoming UDP on 127.0.0.1:6969** |
| Download tool | Free Download Manager catches Chrome downloads. Nexus Premium is active |

## 2. Loaders and core files (game root)

| File | What it is |
|---|---|
| `dinput8.dll` | ASI loader from **ScriptHookRDR2 V2** by kepmehz (Nexus 1472, "Mod Loader") |
| `ScriptHookRDR2.dll` | **ScriptHookRDR2 V2 2.0** (Nexus 1472) |
| `vfs.asi` | **Sir Joseph's LML Startup Crash Fix 1.5** (Nexus 8928), replacing Lenny's original. The original is backed up in `D:\RDR2Mods\records\vfs.asi.original` |
| `ModLoader` files + `ModManager\` | **Lenny's Mod Loader beta 11** (rdr2mods.com), with the Mod Manager UI in `ModManager\` |
| `lml\mods.xml` | LML load order. **Nested mod folders must use forward slashes**, e.g. `Upscaled Textures/Upscaled Eyes`. Using backslashes made LML add duplicate entries |
| `lml.ini` | `LogLevel=2` |

Logs, which are overwritten on each launch: `vfs.log`, `ModManager.log`, `asiloader.log`, `ScriptHookRDR2.log`, `TPU.log`, `Nodix_DualSense.log`, `DogCompanion.log`.

## 3. What was installed (two phases)

### Phase A: the user's first picks
- **Next-Gen DualSense Features** (Nexus 9297): `NodixDualSense.asi`, F5 menu, talks to DSX on UDP 6969
- **Visual Redemption 2.40** (razedmods.com): `lml\Visual_Redemption`
- **Terrain Textures Overhaul 4.1 Main** (Nexus 2189): `lml\Terrain Textures Overhaul`. *The South (New Austin) part was installed, then removed at the user's request; it's in `D:\RDR2Mods\removed`*
- **Terrain Parallax Unblurred 1.2** (Nexus 11536): `TPU.asi` + `TPU.ini`
- **Character Textures Overhaul 2.01** (Nexus 4987): `lml\CharactersOverhaul`
- **Equine Improvements 2.1.2** (Nexus 6436), main file only: `lml\Equine Improvements`
- **Dynamic Seasons 1.6** (Nexus 1557): installed but **turned off** (`Seasons.asi` renamed to `Seasons.asi.off`, disabled in mods.xml). It was the likely cause of 16:9 pillarbox bars on the ultrawide screen. With all graphics mods off, the full width came back; after re-enabling everything except Seasons, the user reported no more bars
- **NoBlackBars 1.01** (Nexus 349): `NoBlackBars.asi`, F11 toggle
- **PlayStation Icons Replacement PS5** (Nexus 660): `lml\PS Buttons Dualsense`
- **Improvements in Blood 1.5.0** (rdr2mods.com): `lml\ImprovementsInBlood`
- **Ped Damage Overhaul 2.0 Beta 7, Standard** (rdr2mods.com): `PedDamageOverhaul.asi/.ini` + `lml\PDO v2.0 Extended Features`. Keys: F9 toggle, F8 kill wounded, F7 longer bleedout, F2 friendly fire
- Lenny's Simple Trainer: downloaded to `D:\RDR2Mods\staging\lst` but **not installed** (old, adds its own `version.dll` loader, key clashes, save-corruption warning)

### Phase B: the "INTER" video list
The user asked for the mod list from youtube `hjEEx3YQFBk` ("I Installed 70 RDR2 Mods..", PDF "RDR2 Mods List - INTER" on Google Drive). The user excluded **Dynamic Seasons, Autumn Vegetation, The Definitive Snow and all Mexico / Nuevo Paraiso mods** (never installed). The user's own extras were kept.

LML mods (`lml\...`): Online Content Unlocker 3.0 (1688) · RDR2 Spawns Fix 3.1 base, with its Roleplayer's Dream compatibility `propscenarios.meta` applied (5495) · Xtreme Grass, normal (5239) · Increased Geometry LOD `lodscale 1.25-1.5` (3751) · Speed Limit Remover (5258) · No Kill Cam Filter (1057) · Remove Screen Effects 1.4 (1001) · Micah's Hair Fix, "Model Fixes" with 3 subfolders (1689) · Gun Metal Rework (648) · Weapon Texture Upscale main + patch, `WickedHorseMan/Textures/Weapons/Main` (928) · Dense Tall Trees (5853) · Big Valley Reforestation (6714) · Dense Forests Grizzlies West (6486) · R.W.A.O. V12 (2848) · Holstering Animations 1.2.2 (876) · Ambient Abandoned Wagons (6366) · Penetration hotfix, `WickedHorseMan/Gameplay/Penetration` (2605) · Animal Fur Fix (5359) · Persistent Dirt (4610), **disabled; its 8 dirt values were merged into Visual Redemption's `visualsettings.dat`** · Toast's Restored Pedestrian Pack (1862, plus 7 root .asi) · Period Accurate Currency (3653) · Crime and Law Rebalance `crime_law` (569) · Simple Bronze Lanterns (4876) · Improved Wildlife 0.7.1 (1527) · A.E.M. (1675) · Shove NPCs 1.2 (1703) · Roleplayer's Dream (3276, plus .asi/.ini) · GunFX (1186) · WhyEm's Particles Standard (1526) · Corn/Maize Sack Fix (1425) · Colored Loading (1881) · Colorful Weapon Icons (1985) · Beautiful Dark Minimap (1691) · Legal and Main Menu Skip (1469) · Snappy UI (971)
- **Upscaled (Nexus 3805 / 3642):** Upscaled AIO MegaPack v3 Part 1 and Part 2 (HUD, Player Textures, Statues, Vegetation, Weather), with the 3 official crash fixes (wagons, snow/ice, player textures) applied. Also from the hub: Eyes, Generic Swatches, Doors, Shadows, Pocket Watches
- **Stream folder:** `lml\stream\beta douglas fir` (5547), `lml\stream\Beta Bald Cypress` (5733)

Root .asi script mods: Cinematic Camera 5.3 (677; menu key changed **F8 to F6**) · Non-Sticky Hats · Stash That Lantern · Dog Companion · Bodyguard Spawner · Pet Cats · Unlimited Horse Whistling · No Auto Horse Holstering · Buyable Properties `Houses.asi` (820; `ARTHUR_MODE=0`, so it's off while playing as Arthur) · Bank Robbery · Keep Weapon Loadout ("Always Keep Longarms", `KeepGunsInTowns.asi`) · Gun Tricks (818, newer file with mech animations) · Sing (key changed **X to F10**) · Combat Roll · Dynamic Shove & Throw · Open All Interiors · Camp Anywhere · AMJM Transport · AutoGreet · Auto Looting · No Glowing Pickups · Hat Blip. That's **35 .asi files** in total.

## 4. Load order decisions (`lml\mods.xml`, 56 entries, 54 enabled)
Order (top loads first; later + Overwrite wins): Online Content Unlocker → Roleplayer's Dream → **Spawns Fix (OW)** → crime_law → **Toast's peds (OW)** → Upscaled hub items → MegaPack Part1 → Part2 HUD/Statues/Vegetation/Weather → **Upscaled Player Textures (OW)** → TTO → **Xtreme Grass (OW)** → **Dense Tall Trees (OW)** → other world/gameplay mods → Weapons Main after Gun Metal Rework → Persistent Dirt (off) → Seasons (off) → PDO Extended → **A.E.M (OW)** → **CharactersOverhaul (OW)** → **Visual_Redemption (OW)** → **Equine Improvements (OW)** → PS Buttons → ImprovementsInBlood.

Clash results:
- Character Textures beats Upscaled Player Textures (125 files) and Toast's (12 files).
- A.E.M beats PDO's `physicstasks.ymt`.
- Spawns Fix (with its Roleplayer's Dream patch) beats Roleplayer's `propscenarios.meta`.
- Improvements in Blood beats Upscaled Bullet Holes (`fxdecal.ytd`).
- Roleplayer's Dream wins its Valentine scenario ymts.
- No real clash: crime_law, Remove Screen Effects and Colorful Weapon Icons list files in install.xml that they don't ship.
- **Upscaled Vegetation `install.xml` was edited:** 34 FileReplacement entries for the beta Douglas fir / bald cypress files were removed so the `lml\stream` beta trees load. The original is in `D:\RDR2Mods\records\UpscaledVegetation-install.xml.original`.

## 5. Records and rollback
- `D:\RDR2Mods\records\installed-files.csv`: every file added, with mod name and SHA256 (MegaPack/weapons files recorded as `size:N`)
- `D:\RDR2Mods\records\baseline-game-files.csv`: the 149 original game files. All were still unchanged at the last check
- `D:\RDR2Mods\records\notes.txt`: change log
- mods.xml backups: `mods.xml.all-enabled.bak`, `mods.xml.before-video-mods.bak`, `mods.xml.before-megapack.bak`, `mods.xml.before-slash-fix.bak`
- Save backup: `D:\RDR2Mods\records\save-backup-20261126-004800`. A free-roam save (Nexus 6181, "Chapter 2 Open Map") was added as `SRDR30001`
- About 57 GB of mod archives are still in `C:\Users\<user>\Downloads`

## 6. Timeline of runs
| Time | Result |
|---|---|
| ~23:39 (earlier, fewer mods) | One crash, `ntdll.dll` 0xc0000005 |
| 01:43 launch with everything (Phase A + B + MegaPack) | **Ran fine** per the user. Logs: no errors, no "Crash prevented" |
| ~02:05–02:08 (game still running) | Assistant changes: TTO South **disabled and its folder moved out while the game was running**, Upscaled Vegetation install.xml edited, mods.xml rewritten with forward slashes. **02:07:58: Windows logged AppHangB1 ("stopped interacting and was closed")**, likely the running game losing files under it |
| 02:10:21 launch | LML/vfs loaded fine (`vfs.log`: mount done 10.5 s, game init 20.2 s, data files 38.1 s). ScriptHook started all scripts at 02:11:21. `ScriptHookRDR2.log` 02:11:33: `[Error] [Invoker] Error executing native 0x96275889B8E0EE0 at 0x140F8EAA0`. **02:12:37: AppHangB1 again**, so it hung rather than crashing (no Event 1000) |
| 02:12:26 | A new RDR2 process had started again (the user relaunched?) |

## 7. Current problem and suspects (not yet diagnosed)
The game **hangs about 1–2 minutes after launch** (AppHangB1, Windows closes it). No Event 1000 crash, and no "Crash prevented" in `vfs.log`. It worked at 01:43 before these changes:
1. `lml\mods.xml` rewritten with forward-slash keys and a new order (backup: `mods.xml.before-slash-fix.bak`). The intended order now really applies to the nested mods, so the MegaPack loads in a different position than in the working 01:43 run. In that run, LML's auto-added slash entries had put the nested mods at the top
2. Upscaled Vegetation install.xml edit, so the beta tree stream files now load. Those are older models (`p_tree_douglasfir_03/04/05`, bald cypress), possibly built for an older game build
3. Removal of Terrain Textures Overhaul - South
4. The ScriptHook native error at 02:11:33 right before the hang. It comes from one of the 35 .asi script mods (candidates: AMJM Transport, whose author warns about ScriptHook V2; Buyable Properties, which needs version.dll; Gun Tricks, Toast's ped scripts)

Suggested next steps:
1. Restore `mods.xml.before-slash-fix.bak` and the original Upscaled Vegetation install.xml one at a time, testing after each, to pin it down
2. If it still hangs, rename script .asi files to `.asi.off` in batches to find the bad one
3. Set `LogLevel=0` in `lml.ini` for a full trace

**Always close the game fully before changing mod files.**
