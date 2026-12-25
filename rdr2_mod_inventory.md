# Red Dead Redemption 2 — Complete Mod Inventory, Tree & Recreation Blueprint

> **Audit Date:** 2026-12-24 (latest game run logs on disk: `2026-11-30 19:34–19:43`)  
> **Game Folder:** `C:\Games\Red Dead Redemption 2`  
> **Note on Existing Context File:** [RDR2_MOD_SETUP_CONTEXT.md](file:///C:/Games/Red%20Dead%20Redemption%202/RDR2_MOD_SETUP_CONTEXT.md) is from `2026-11-26` and is **partially outdated** (several mods, ReShade, DLSS, and LML changes were applied on `2026-11-29`–`2026-11-30`, and the `2026-11-30` logs show an active 8+ minute gameplay session at 50–74 FPS with no crashes).

---

## 1. Base Game & Core Environment

| Component | Observed Value / Status |
|---|---|
| **Executable** | `RDR2.exe` v`1.0.1491.50` (`89,562,608` bytes) |
| **Distribution / Crack** | Repack (`Launcher.exe`, `Launcher_with_cracktro.exe`, `1911.dll`, `_Unlocker/`, `Language Changer/`, `Force *.bat`) |
| **Graphics API** | Vulkan (verified via `ReShade.log` and `TPU.log`) |
| **DLSS DLL** | `nvngx_dlss.dll` updated to **v310.9.16.0** (`58,956,912` bytes, `2026-11-29`) |
| **DLSSTweaks** | **INACTIVE** — `dxgi.dll.off` (v`0.310.5.0`), `dlsstweaks.ini` (defaults), `DLSSTweaksConfig.exe`, `dlsstweaks.log` |
| **ReShade** | **ACTIVE** — v`6.8.0.2158` (64-bit) loaded globally as a Vulkan layer from `C:\ProgramData\ReShade\ReShade64.dll`, configured by local [ReShade.ini](file:///C:/Games/Red%20Dead%20Redemption%202/ReShade.ini), [ReShadePreset.ini](file:///C:/Games/Red%20Dead%20Redemption%202/ReShadePreset.ini), and `reshade-shaders/` (73 files) |

### Core Mod Loaders (Root)

| File | Purpose | Status |
|---|---|---|
| `dinput8.dll` | ASI Loader (from ScriptHookRDR2 V2 by kepmehz) | **Active** (loads all `*.asi` in root) |
| `ScriptHookRDR2.dll` | ScriptHookRDR2 V2 (`Build: Jul 16 2024 Version: 1.9 Tester` in log; PE `0.1`) | **Active** |
| `ScriptHookConfig.ini` | Lua enabled (`Load on startup = true`), Interface enabled, Overlay disabled, Open key `Shift+Insert` (`16`/`45`) | **Active** (`scripts/` is empty) |
| `vfs.asi` | Sir Joseph's LML Startup Crash Fix v`1.4.2` (`CrashGuard` active: `outfit guards: on, on`) | **Active** |
| `ModManager.Core.dll` / `ModManager.NativeInterop.dll` / `NLog.dll` / `ModManager/` | Lenny's Mod Loader (LML) core + UI (`ModManager.UI.exe`) | **Active** |
| `lml.ini` | `LogLevel=2`, `DisableStreamFolder=false`, `DisableReplaceFolder=false` | **Active** |

---

## 2. Summary Counts (Verified on Disk)

- **Root `.asi` plugins:** **36 active** (34 ScriptHook script threads + `TPU.asi` + `vfs.asi`), **2 disabled** (`Houses.asi.off`, `Seasons.asi.off`).
- **Root DLL wrappers:** **1 disabled** (`dxgi.dll.off` / DLSSTweaks); ReShade is injected via system-wide Vulkan layer (`C:\ProgramData\ReShade\ReShade64.dll`).
- **LML `mods.xml` entries:** **80 XML entries** representing **60 unique mods** (20 nested mods are listed twice—once with `/` and once with `\`):
  - **57 unique mods ENABLED**
  - **3 unique mods DISABLED** (`Persistent Dirt`, `Seasons`, `Dominator's RDRII Full Game Overhaul DX12 compatible`)
- **LML direct folders (`lml/stream/` & `lml/replace/`):**
  - `lml/replace/textures_0/textures/water.ytd` — **Active** (mounted in `vfs.log`)
  - `lml/stream/hair_gen_999_*` (3 `.ytd` files) — **Active** (mounted in `vfs.log`)
  - `lml/stream/beta douglas fir/` & `lml/stream/Beta Bald Cypress/` — **Present on disk, NOT loaded** (see §7 Gotchas)
- **Lua scripts (`scripts/`):** **Empty** (`0` files).

---

## 3. Folder Tree (Mods & Support Structure)

```text
C:\Games\Red Dead Redemption 2\
├── [Core Loaders & Wrappers]
│   ├── dinput8.dll                        (ACTIVE - ASI Loader)
│   ├── ScriptHookRDR2.dll                 (ACTIVE - ScriptHook V2)
│   ├── ScriptHookConfig.ini
│   ├── vfs.asi                            (ACTIVE - LML Crash Fix 1.4.2)
│   ├── ModManager.Core.dll / ModManager.NativeInterop.dll / NLog.dll
│   ├── lml.ini
│   ├── nvngx_dlss.dll                     (ACTIVE - DLSS v310.9.16.0)
│   ├── dxgi.dll.off                       (INACTIVE - DLSSTweaks 0.310.5.0)
│   ├── dlsstweaks.ini / DLSSTweaksConfig.exe / dlsstweaks.log
│   ├── ReShade.ini / ReShadePreset.ini / ReShade.log
│   └── reshade-shaders\                   (ACTIVE - 73 files: iMMERSE/MartysMods, SweetFX, YASSGI)
│
├── [36 Active Root .asi Plugins + Configs/Data]
│   ├── 1907.asi                           (Toast's Ped Pack companion)
│   ├── AMJMTransport.asi + .ini / .dat / _CustomPeds.txt / _StoredWagons.dat
│   ├── AutoGreet1.1.asi
│   ├── AutoLooting.asi
│   ├── BankRobbery.asi
│   ├── BodyguardSpawner.asi + .ini / .dat / _CustomPeds.txt
│   ├── CampAnywhere.asi + .ini
│   ├── CharlesRobbery.asi                 (Toast's Ped Pack companion)
│   ├── CombatRoll.asi + .ini
│   ├── DeadPed.asi                        (Toast's Ped Pack companion)
│   ├── DogComapnion.asi + DogCompanion\   (Dog.dat, DogCompanion.ini, DogMeta.dat, Lang.dat, TutorialFlags.dat)
│   ├── Dynamic Shove & Throw.asi + .ini
│   ├── Gang.asi                           (Toast's Ped Pack companion)
│   ├── GraphicsYTDFix.asi
│   ├── GunTricks.asi + GunTricks\         (GunTricks.ini + Mech\*.ycd)
│   ├── HatBlip2.0.asi
│   ├── J10CinematicCameraRDR2.asi + .ini
│   ├── JavierRobbery.asi                  (Toast's Ped Pack companion)
│   ├── KeepGunsInTowns.asi
│   ├── Mason.asi                          (Toast's Ped Pack companion)
│   ├── NoBlackBars.asi + .ini
│   ├── NodixDualSense.asi + Nodix_DualSense.ini / .log
│   ├── NoGlowingPickups.asi
│   ├── NoHolstering.asi
│   ├── NonStickyHats1.0.asi
│   ├── OpenAllInteriors.asi + .ini
│   ├── PedDamageOverhaul.asi + .ini
│   ├── PetCats.asi
│   ├── Rampage.asi + RampageFiles\        (Hotkeys.json, Settings.json, Lists\, Textures\, Plugins\fmod*.dll)
│   ├── Roleplayer's Dream.asi + RoleplayersDream.ini
│   ├── SeanRobbery.asi                    (Toast's Ped Pack companion)
│   ├── Sing.asi + .ini
│   ├── StashThatLantern2.8.asi
│   ├── TPU.asi + .ini / .log              (Terrain Parallax Unblurred)
│   └── UnlimitedHorseWhistlingDistance.asi
│
├── [2 Inactive Root .asi Plugins + Leftover Data]
│   ├── Houses.asi.off + Houses.ini / .dat + Houses\ (32 house XMLs)
│   └── Seasons.asi.off + Seasons.ini / seasons.dat + Seasons\ + SeasonsVestigia\
│
├── ModManager\                            (LML Mod Manager UI v... + modmanager.ini)
├── scripts\                               (EMPTY - no Lua scripts)
└── lml\
    ├── mods.xml                           (LML registry & load order; 80 entries / 60 unique mods)
    ├── -Xtreme Grass-\                    [ACTIVE, OW=true]
    ├── A.E.M\                             [ACTIVE, OW=true]
    ├── Ambient Abandoned Wagons\          [ACTIVE]
    ├── Animation Fixes\
    │   └── Maize_Sack_Fix\                [ACTIVE]
    ├── Big Valley Reforestation\          [ACTIVE]
    ├── CharactersOverhaul\                [ACTIVE, OW=true]
    ├── Colorful_Weapon_Icons\             [ACTIVE]
    ├── crime_law\                         [ACTIVE]
    ├── Dark Minimap\                      [ACTIVE]
    ├── Dense Forests - Grizzlies West\    [ACTIVE]
    ├── Dense Tall Trees\                  [ACTIVE, OW=true]
    ├── Dominator`s RDRII Full Game Overhaul DX12 compatible\  [DISABLED, OW=true]
    ├── Equine Improvements\               [ACTIVE, OW=true]
    ├── Fur Fix - Animals\                 [ACTIVE]
    ├── Gun_Metal_Rework\                  [ACTIVE]
    ├── HD Texture Unlocker ~ 4k User\     [ACTIVE]
    ├── Holstering animation 1.2.2\        [ACTIVE]
    ├── Improved Wildlife\                 [ACTIVE]
    ├── ImprovementsInBlood\               [ACTIVE]
    ├── LegalAndMainMenuSkip\              [ACTIVE]
    ├── lodscale 1.25-1.5\                 [ACTIVE]
    ├── Model Fixes\
    │   ├── Arthur's Eyebrows Fix\         [ACTIVE]
    │   ├── Micah's Coat Fix\              [ACTIVE]
    │   └── Micah's Hair Fix\              [ACTIVE]
    ├── No Kill Cam Filter\                [ACTIVE]
    ├── Online Content Unlocker\           [ACTIVE]
    ├── PDO v2.0 Extended Features\        [ACTIVE] (overwritten by A.E.M)
    ├── Period Accurate Currency\          [ACTIVE]
    ├── Persistent Dirt\                   [DISABLED] (values merged into Visual_Redemption\visualsettings.dat)
    ├── PS Buttons Dualsense\              [ACTIVE]
    ├── R.W.A.O\                           [ACTIVE]
    ├── RDR2 Spawns Fix 3.1\               [ACTIVE, OW=true]
    ├── Remove Screen Effects 1.4\         [ACTIVE]
    ├── Roleplayer's Dream\                [ACTIVE]
    ├── Seasons\                           [DISABLED]
    ├── Shove NPCs\                        [ACTIVE]
    ├── Simple Bronze Lanterns\            [ACTIVE]
    ├── Speed Limit Remover\               [ACTIVE]
    ├── Terrain Textures Overhaul\         [ACTIVE]
    ├── Terrain Textures Overhaul - South\ [ACTIVE]
    ├── Toast's Restored Ped Pack\         [ACTIVE, OW=true]
    ├── Upscaled Textures\
    │   ├── Upscaled AIO MegaPack Part1\   [ACTIVE]
    │   ├── Upscaled AIO MegaPack Part2 Individual Mods\
    │   │   ├── Upscaled HUD\              [ACTIVE]
    │   │   ├── Upscaled Player Textures\  [ACTIVE, OW=true in duplicate]
    │   │   ├── Upscaled Statues\          [ACTIVE]
    │   │   ├── Upscaled Vegetation\       [ACTIVE]
    │   │   └── Upscaled Weather\          [ACTIVE]
    │   ├── Upscaled Doors\                [ACTIVE]
    │   ├── Upscaled Eyes\                 [ACTIVE]
    │   ├── Upscaled Generic Swatches\     [ACTIVE]
    │   ├── Upscaled Pocket Watches\       [ACTIVE]
    │   └── Upscaled Shadows\              [ACTIVE]
    ├── Visual_Redemption\                 [ACTIVE, OW=true]
    ├── WhyEm's Particles\                 [ACTIVE]
    ├── WhyEm's Rain\                      [ACTIVE, OW=true]
    ├── WickedHorseMan\
    │   ├── Gameplay\Penetration\          [ACTIVE]
    │   ├── Textures\ColoredLoading\       [ACTIVE]
    │   ├── Textures\Weapons\Main\         [ACTIVE]
    │   ├── UI\Durations\                  [ACTIVE]
    │   └── VFX\GunFX\                     [ACTIVE]
    ├── replace\
    │   └── textures_0\textures\water.ytd  [ACTIVE via lml/replace]
    └── stream\
        ├── hair_gen_999_c0_999_ab.ytd     [ACTIVE via lml/stream]
        ├── hair_gen_999_c0_999_ab+hi.ytd  [ACTIVE via lml/stream]
        ├── hair_gen_999_c0_999_m+hi.ytd   [ACTIVE via lml/stream]
        ├── Beta Bald Cypress\ (12 files)  [NOT LOADED — nested subfolder]
        └── beta douglas fir\ (3 files)    [NOT LOADED — nested subfolder]
```

---

## 4. Complete Mod List — Active vs. Inactive

### A. Root `.asi` Plugins (36 Active, 2 Inactive)

| Plugin File | Mod / Role | Status | Key Config / Notes |
|---|---|---|---|
| `vfs.asi` | Sir Joseph's LML Startup Crash Fix (`1.4.2`) | **Active** | Replaces stock LML `vfs.asi`; CrashGuard active |
| `TPU.asi` | Terrain Parallax Unblurred (`1.0` loader) | **Active** | `TPU.ini`: Vulkan enabled, embedded shaders on, external overrides off |
| `Rampage.asi` | Rampage Trainer (`1.6.9.0`) | **Active** | `RampageFiles\Hotkeys.json`: `F2` cursor, `F3` teleport; `Settings.json`: controller support on |
| `NodixDualSense.asi` | Next-Gen DualSense Features | **Active** | `Nodix_DualSense.ini`: `Enabled=1`, `LedEnabled=1`; UDP `127.0.0.1:6969` to DSX |
| `AMJMTransport.asi` | AMJM Transport | **Active** | `AMJMTransport.ini`: `JOB_PROMPT_KEY=1` (G / D-Pad Up), `NEW_AUSTIN=1` |
| `AutoGreet1.1.asi` | Auto Greet | **Active** | — |
| `AutoLooting.asi` | Auto Looting | **Active** | — |
| `BankRobbery.asi` | Bank Robbery | **Active** | — |
| `BodyguardSpawner.asi` | Bodyguard Spawner | **Active** | `BodyguardSpawner.ini`: `Home` menu, `0` attack, `LAlt` follow |
| `CampAnywhere.asi` | Camp Anywhere | **Active** | `CampAnywhere.ini`: `K` prompt (`USE_CONTROLLER=0`) |
| `CombatRoll.asi` | Combat Roll | **Active** | `CombatRoll.ini`: `JOHN_ONLY=1`, `DISABLE_ON_FIRST_PERSON=1` |
| `DogComapnion.asi` | Dog Companion (`1.0.1`) | **Active** | `DogCompanion\DogCompanion.ini`: `ShowCores=1`, `MarkHuntedAnimals=1`, `InvincibleDog=0` |
| `Dynamic Shove & Throw.asi` | Dynamic Shove & Throw | **Active** | `Dynamic Shove & Throw.ini`: `GrappleThrowRagdoll=1`, `50%` ragdoll chance |
| `GraphicsYTDFix.asi` | Graphics YTD Fix | **Active** | — |
| `GunTricks.asi` | Gun Tricks | **Active** | `GunTricks\GunTricks.ini`: `LCtrl (162) + Tab (9)` + `Mech\*.ycd` |
| `HatBlip2.0.asi` | Hat Blip | **Active** | — |
| `J10CinematicCameraRDR2.asi` | J10 Cinematic Camera (`5.3.0`) | **Active** | `J10CinematicCameraRDR2.ini`: Menu key `F6` (rebound from F8) |
| `KeepGunsInTowns.asi` | Keep Weapon Loadout / Always Keep Longarms | **Active** | — |
| `NoBlackBars.asi` | No Black Bars (`1.01`) | **Active** | `NoBlackBars.ini`: `ToggleBars=11` (`F11` / VK toggle) |
| `NoGlowingPickups.asi` | No Glowing Pickups | **Active** | — |
| `NoHolstering.asi` | No Auto Horse Holstering | **Active** | — |
| `NonStickyHats1.0.asi` | Non-Sticky Hats | **Active** | — |
| `OpenAllInteriors.asi` | Open All Interiors | **Active** | `OpenAllInteriors.ini`: `Map Blips=false`, `Markers=true`, `Enabled on Missions=false` |
| `PedDamageOverhaul.asi` | Ped Damage Overhaul (`2.0`) | **Active** | `PedDamageOverhaul.ini`: `F9` toggle, `F8` kill wounded, `F7` bleedout, `F2` friendly fire |
| `PetCats.asi` | Pet Cats | **Active** | — |
| `Roleplayer's Dream.asi` | Roleplayer's Dream | **Active** | `RoleplayersDream.ini`: `HOTKEY=X` |
| `Sing.asi` | Sing | **Active** | `Sing.ini`: `SingKey=0x79` (`F10`, rebound from X) |
| `StashThatLantern2.8.asi` | Stash That Lantern | **Active** | — |
| `UnlimitedHorseWhistlingDistance.asi` | Unlimited Horse Whistling Distance | **Active** | — |
| `1907.asi` | Toast's Restored Ped Pack companion | **Active** | Part of Toast's Restored Ped Pack |
| `CharlesRobbery.asi` | Toast's Restored Ped Pack companion | **Active** | Robbery outfit script |
| `DeadPed.asi` | Toast's Restored Ped Pack companion | **Active** | Part of Toast's Restored Ped Pack |
| `Gang.asi` | Toast's Restored Ped Pack companion | **Active** | Part of Toast's Restored Ped Pack |
| `JavierRobbery.asi` | Toast's Restored Ped Pack companion | **Active** | Robbery outfit script |
| `Mason.asi` | Toast's Restored Ped Pack companion | **Active** | Albert Mason (`rcm_mason4`) script |
| `SeanRobbery.asi` | Toast's Restored Ped Pack companion | **Active** | Robbery outfit script |
| `Houses.asi.off` | Buyable Properties | **INACTIVE** | Renamed `.off`; `Houses.ini` has `ARTHUR_MODE=0` |
| `Seasons.asi.off` | Dynamic Seasons | **INACTIVE** | Renamed `.off`; disabled due to 16:9 pillarboxing on 3440x1440 |

### B. LML Mods (`lml/mods.xml` — 57 Active, 3 Disabled)

Listed in effective load order (earlier loads first; later mods—especially `Overwrite=true`—win collisions):

#### Active LML Mods (by category & effective order)
1. **Fixes & Base Unlocks**
   - `Animation Fixes/Maize_Sack_Fix` (Maize Sack Fix v1.1, iAbokai)
   - `Model Fixes/Arthur's Eyebrows Fix` (v1.0, iAbokai)
   - `Model Fixes/Micah's Coat Fix` (v1.0, iAbokai)
   - `Model Fixes/Micah's Hair Fix` (v1.3, iAbokai)
   - `Online Content Unlocker` (v3.0, Daan)
2. **Upscaled Textures Hub (`Upscaled Textures/...`)**
   - `Upscaled AIO MegaPack Part1` (v3.0, garbageman42069 + LlyrLumen) — 7,332 resources
   - `Upscaled AIO MegaPack Part2 Individual Mods/Upscaled HUD` (v1.0)
   - `Upscaled AIO MegaPack Part2 Individual Mods/Upscaled Player Textures` (v3.5) *(later overridden in part by CharactersOverhaul)*
   - `Upscaled AIO MegaPack Part2 Individual Mods/Upscaled Statues` (v1.0)
   - `Upscaled AIO MegaPack Part2 Individual Mods/Upscaled Vegetation` (v3.0)
   - `Upscaled AIO MegaPack Part2 Individual Mods/Upscaled Weather` (v1.0)
   - `Upscaled Doors` (v1.0)
   - `Upscaled Eyes` (v2.0)
   - `Upscaled Generic Swatches` (v1.0)
   - `Upscaled Pocket Watches` (v1.0)
   - `Upscaled Shadows` (v1.0)
3. **WickedHorseMan Suite (`WickedHorseMan/...`)**
   - `Gameplay/Penetration` (v1.0)
   - `Textures/ColoredLoading` (v1.0)
   - `Textures/Weapons/Main` (Weapon Texture Upscale v2.0)
   - `UI/Durations` (SnappyUI v1.0)
   - `VFX/GunFX` (v1.1)
4. **Gameplay, Peds & Scenarios**
   - `Roleplayer's Dream` (Milferino)
   - `RDR2 Spawns Fix 3.1` (Syyyke) — `[OW=true]`
   - `crime_law` (Crime and Law Rebalance)
   - `Toast's Restored Ped Pack` (v6.0, ClassyToast) — `[OW=true]`
   - `PDO v2.0 Extended Features` (HughJanus & fitfondue)
   - `A.E.M` (v1.7, VolaticWolf) — `[OW=true]`
   - `Shove NPCs` (v1.2, 14N001st)
   - `Improved Wildlife` (v0.3 in xml / 0.7.1 mod, Innx)
   - `Speed Limit Remover` (v1.0, Suika)
   - `ImprovementsInBlood` (v1, Cazanu)
5. **Terrain, Vegetation & World**
   - `Terrain Textures Overhaul` (v4.1, nopoPak)
   - `Terrain Textures Overhaul - South` (v4.1, nopoPak) *(re-enabled since 11/26)*
   - `-Xtreme Grass-` (v1.0.0, Dick Hertz) — `[OW=true]`
   - `Dense Tall Trees` (v1.0, Derek) — `[OW=true]`
   - `Big Valley Reforestation` (v1.0, BigiApra)
   - `Dense Forests - Grizzlies West` (v2.1, BigiApra)
   - `lodscale 1.25-1.5` (Geometry level of detail slider v1.0, Omdehoek)
   - `Ambient Abandoned Wagons` (v1.1, BigiApra)
6. **Character, Horse, Weapon, Prop & VFX/Visuals**
   - `CharactersOverhaul` (Character Textures Overhaul v2.0, instanity) — `[OW=true]`
   - `Equine Improvements` (v2.1.1 in xml / 2.1.2, xuru & TahitianMango) — `[OW=true]`
   - `Fur Fix - Animals` (v1.0, Tahitian Mango)
   - `Gun_Metal_Rework` (v1.0, Alsharad / Gunslinger)
   - `R.W.A.O` (v11.20 / V12, Oakous)
   - `Holstering animation 1.2.2` (alfabravozapa)
   - `Period Accurate Currency` (v2.00, Oakous)
   - `Simple Bronze Lanterns` (v1.0, xuru)
   - `WhyEm's Particles` (v1.0.3.2, WhyEm)
   - `HD Texture Unlocker ~ 4k User` (v1, ClassyToast)
   - `Visual_Redemption` (v2024, Razed & _CP_) — `[OW=true]`
   - `WhyEm's Rain` (v1.0.0.2, WhyEm) — `[OW=true]`
7. **UI, Camera & Screen Effects**
   - `No Kill Cam Filter` (v1.1, GetGibbed)
   - `Remove Screen Effects 1.4` (v1.1 in xml, alfabravozapa)
   - `Colorful_Weapon_Icons` (v1.0, KristianD3)
   - `Dark Minimap` (v1.0, ali9x1)
   - `LegalAndMainMenuSkip` (v1.0.0, WesternGamer)
   - `PS Buttons Dualsense` (v2.0, vStar925)

#### Inactive / Disabled LML Mods (3)
1. `Persistent Dirt` (`Enabled=false`) — Its 8 dirt parameters (`ped.dirtWashMult 0.0`, `peddirt.interp.rate 120.0`, etc.) were **manually merged into `lml/Visual_Redemption/visualsettings.dat`**.
2. `Seasons` (`Enabled=false`) — Paired with `Seasons.asi.off` (caused ultrawide pillarboxing).
3. `Dominator's RDRII Full Game Overhaul DX12 compatible` (`Enabled=false`, `OW=true`) — Present in `lml/` only; not loaded.

---

## 5. Observed Conflict Resolution & Overwrites (from `ModManager.log` & `vfs.log`)

Verified from the `2026-11-30 19:34` launch logs:
- **Upscaled Player Textures** overwrites **526** files from `Upscaled AIO MegaPack Part1`.
- **Character Textures Overhaul (`CharactersOverhaul`)** overwrites **137** files across `Upscaled Player Textures` and `Toast's Restored Ped Pack`.
- **Upscaled Doors** overwrites **21** files from `Upscaled AIO MegaPack Part1`.
- **Terrain Textures Overhaul** has **4** overwrites (`ModManager.log`).
- **WhyEm's Rain** overwrites **4** weather files from `Visual_Redemption` (`rainstorm_render_drop.xml`, `rainstorm_render_ground.xml`, `thunder_render_drop.xml`, `thunder_render_ground.xml`) and adds `drizzle_render_drop.xml` and `thunder_render_sheet.xml`; `Visual_Redemption` keeps `sleet_render_drop.xml`, `visualsettings.dat`, `time.xml`, `weather.xml`, `timecycle_mods_*.xml`, and `w_*.xml`.
- **A.E.M** overwrites **1** file (`physicstasks.ymt`) from `PDO v2.0 Extended Features`.
- **RDR2 Spawns Fix 3.1** overwrites **1** file (`propscenarios.meta`) from `Roleplayer's Dream` (and uses its Roleplayer's Dream compatibility `propscenarios.meta`).
- **HD Texture Unlocker ~ 4k User** replaces `update:/common/packs/base/content.xml` and `update:/pack_patch/patchpack001/content.xml` (taking priority over Toast's `content.xml` replacement); its unreferenced `ytd/multiwheel_weapons.ytd` is **not** in `install.xml`, so `Colorful_Weapon_Icons/TXD1/multiwheel_weapons.ytd` remains active.

---

## 6. ReShade Configuration

- **Injector:** Global Vulkan layer (`C:\ProgramData\ReShade\ReShade64.dll` v6.8.0.2158) — **not** a local `dxgi.dll` in the game folder.
- **Active Preset (`ReShadePreset.ini`):**
  - `YASSGI@YASSGI.fx`
  - `MartyMods_Sharpen@MartysMods_SHARPEN.fx`
- **Shader Packs Installed in `reshade-shaders/Shaders/`:** `iMMERSE` (`MartysMods_*`: `FILMGRAIN`, `LAUNCHPAD`, `MXAO`, `SHARPEN`, `SMAA`, `SOLARIS`), `SweetFX`, `YASSGI`, and standard ReShade FX headers/effects (`CAS.fx`, `Deband.fx`, `FXAA.fx`, `SMAA.fx`, `Vibrance.fx`, etc.).
- **Overlay Key:** `Home` (`KeyOverlay=36,0,0,0`), FPS counter enabled (`ShowFPS=2`).

---

## 7. Important Quirks & Gotchas for Recreating on Another System

1. **Duplicate `/` and `\` entries in `lml/mods.xml`:**  
   All 20 nested mods appear twice in `lml/mods.xml` (once with `/` at the top of `<LoadOrder>`, once with `\` lower down). In `ModManager.log`, LML actually loads each nested mod **once** at the forward-slash position (top of load order). When recreating on a new machine, write a clean `mods.xml` using **only forward slashes (`/`)** and place nested mods in their intended positions (for example, `Weapon Texture Upscale` after `Gun_Metal_Rework`, and `Upscaled Player Textures` before `CharactersOverhaul`).
2. **Nested folders in `lml/stream/` are NOT loaded:**  
   `lml/stream/hair_gen_999_*` (placed directly in `lml/stream/`) loaded in `vfs.log`, whereas `lml/stream/beta douglas fir/` and `lml/stream/Beta Bald Cypress/` did **not** appear anywhere in `vfs.log`. Instead, `Upscaled Vegetation` is currently providing `p_tree_douglasfir_*` and `p_tree_baldcypress_*`. If you actually want the beta trees to load on the new system, move their `.ydr`/`.yft`/`.ytd` files directly into `lml/stream/` (no subfolders) and remove or override those entries in `Upscaled Vegetation`.
3. **Custom INI keybind remaps to preserve:**
   - `J10CinematicCameraRDR2.ini`: Menu rebound **F8 → F6** (avoids PDO `F8` Kill Wounded).
   - `Sing.ini`: `SingKey=0x79` (**F10**, avoids Roleplayer's Dream `X`).
   - `RoleplayersDream.ini`: `HOTKEY=X`.
   - `CombatRoll.ini`: `JOHN_ONLY=1`, `DISABLE_ON_FIRST_PERSON=1`.
   - `PedDamageOverhaul.ini`: `NPCHealthMin/Max=75`, `KnockbackThreshold=70`, `DyingMovementThreshold=50/30`, `DyingThreshold=20`, `NPCWeaponModifier=230`, `TorsoDamageModifier=120`, `HeadDamageModifier=150`.
   - `Nodix_DualSense.ini`: Requires DSX running with Xbox 360 emulation + Incoming UDP on `127.0.0.1:6969`.
4. **Manual file edits to preserve:**
   - `lml/Visual_Redemption/visualsettings.dat` contains the 8 merged dirt values from `Persistent Dirt`.
   - `lml/RDR2 Spawns Fix 3.1/propscenarios.meta` is the Roleplayer's Dream compatibility version.
   - `Upscaled AIO MegaPack Part1` & `Part2` have the 3 official crash fixes applied (wagons, snow/ice, player textures).
5. **ReShade requires global Vulkan layer install:**  
   Because RDR2 runs on **Vulkan** here, simply copying `ReShade.ini`, `ReShadePreset.ini`, and `reshade-shaders/` won't activate ReShade on a new PC unless you also run the ReShade 6.8.0+ installer and enable ReShade for **Vulkan** (or install its Vulkan layer).
6. **External dependencies not in the game folder:**
   - DSX (Steam v3 beta) for DualSense adaptive triggers/LEDs.
   - Game settings (`Documents\Rockstar Games\Red Dead Redemption 2\Settings\system.xml` — must use **Vulkan**).
   - Repack saves live in `%APPDATA%\.1911\Red Dead Redemption 2\profile` (use the new system's Steam/RGL/repack save path as appropriate).
