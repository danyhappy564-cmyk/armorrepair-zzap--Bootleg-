<p align="center">
  <a href="README.md"><img alt="한국어" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-6e7681?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English (this page)" src="https://img.shields.io/badge/English-This%20page-1f6feb?style=for-the-badge"></a>
</p>

### ⚠️ IMPORTANT NOTICE / DISCLAIMER

- **Original Author:** 파인애플애호가 (PineappleLover)
- **Original Repository:** RaidArmorRepair / MiniArmorRepairKit
- **Original Link:** https://arca.live/b/tarkovspt/179689279 (files: https://drive.google.com/drive/folders/1_ZyEmQPeDzEZioCpLmk_8d7zNYCJ2dTh?usp=sharing)
- **License:** No LICENSE file; mod metadata declares MIT
- **This Port By:** R_F (danyhappy564-cmyk) — unofficial, AI-assisted port. Not affiliated with or endorsed by the original author.

1. **Reflection & Take-Downs:** I deeply reflect on the ECOT incident. As an AI-assisted "vibe coder," I will immediately delete files if the original authors ask.
2. **No Re-Distribution:** These ported builds are unverified, temporary fixes. Please do NOT re-upload or share them anywhere else.
3. **Do Not Pester Original Authors:** Never report bugs or pester original modders regarding issues from my unofficial ports.
4. **Full Credit & Respect:** I will always credit original creators on GitHub and prioritize their decisions above all else.
5. **Support Original Creators:** Instead of using my ports, please visit the original authors' Forge pages to leave kind words or tips.

## Changelog

The full changelog (9 entries) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

---

# armorrepair-zzap4.1

A mod for repairing armor during a raid. Ported to **SPT 4.1.5**.

> **Original: 파인애플애호가 (PineappleLover)** — Original post: https://arca.live/b/tarkovspt/179689279 / Original distribution folder:
> https://drive.google.com/drive/folders/1_ZyEmQPeDzEZioCpLmk_8d7zNYCJ2dTh?usp=sharing
>
> This repository is **an SPT 4.1 port of the original**, rather than the original mod itself.
> The original has no LICENSE file and only states `License = "MIT"` in its metadata,
> so notifying the original author before redistributing is recommended.

---

## What does it do?

**Hold J during a raid** to repair the armor you are wearing.

- Repairs once immediately, then once per second (configurable)
- Continues while held; **stops when released**
- Uses a **work animation** while repairing (the same action as generator repair; default in 1.7.0) — must be stationary to start, and movement is blocked while working
- Enable **레거시 방식(모션 없음) (Legacy mode, no animation)** in F12 to repair while standing, with "느리게 걷기 (Slow walking) / 움직이면 취소 (Cancel on movement) / 제한 없음 (Unrestricted)" options (1.5.0)
- Shows repair progress in **a single notification line** (`전체 수리 완료까지: 63%` (Until fully repaired: 63%); switch to per-part details in F12), plus a **repair-complete sound** when everything is repaired (1.9.0)
- **Cannot fire while repairing** (your character only — bots are unaffected since 1.4.0)
- **Automatically finds armor repair kits** in your backpack/rig/pockets/secure container and consumes their resources (weapon repair kits are not used)
- Repairs armor plates too
- Higher Intellect increases repair per tick and reduces maximum durability loss

## Useful to know — the progress window opens and closes without repairing

A reported issue was that pressing J during a raid showed only a "수리 시작" (Repair started) notification,
then the progress window closed almost immediately without restoring durability.

**The 4.1.5 API itself is fine.** All types used by this mod (`EquipmentSlot`,
`ArmorComponent.Repairable`, `RepairableComponent.Durability/.MaxDurability`,
`RepairKitComponent.Resource`, `ArmorHolderComponent.ArmorPlates`, `Item.RaiseRefreshEvent`,
etc.) were compared against the actual 4.1.5 client assemblies; all names and signatures
are identical to 4.0.

**Actual cause: message order when pressing the key without a repair kit.** The report was confirmed
to involve entering a raid without a repair kit in the inventory. That case was already handled
correctly — when `TryRepairArmor` cannot find a kit, it explicitly says "인벤토리에 사용 가능한
방어구 수리 키트가 없습니다." (No usable armor repair kit in your inventory) and stops.

The problem was the **order**. Pressing the key unconditionally displayed
"방어구 수리를 시작합니다..." (Starting armor repair...) before checking whether repair was possible.
Only after `RepairTickInterval` (default 5 seconds) elapsed did the first tick report "no kit" and close the window.
From a player's perspective, it looked like repair started, then silently stopped a few seconds later
without doing anything. The failure message was simply late and followed a message suggesting success;
the logic itself had been correct from the start.

**Fix:** immediately on key press (in `StartRepairSession`), check for armor and a repair kit first.
If repair is impossible, show only one accurate failure message **right away**, without a "starting" message.
Only a valid repair displays the usual "starting" message and progress window.

Additional safeguards were retained: exceptions in `TryRepairArmor` are caught with try/catch
and logged (also notifying the user that repair was canceled due to an error), and a UI refresh
(`RaiseRefreshEvent`) failure does not undo durability already restored.

> The progress window's extra +2-second margin was later **removed in 1.3.0** —
> try/catch already handled the situation it was meant to protect against, making the margin unnecessary.
> Keeping it only made every countdown appear 2 seconds too long.
> See the "1.3.0" section below for details.

## 1.3.0 — 2-second display error / responsiveness improvements (2026-09-16)

**Report: "When 4 seconds actually remain, it overshoots and shows 6"** — exactly right.
`ShowProgressPanel` passed `RepairTickInterval + 2초` to the progress window,
and that extra 2 seconds became the countdown's initial value, **making every tick display
exactly 2 seconds too long**.

The +2 seconds was originally a safeguard — if a tick exception prevented our update,
it stopped the vanilla progress window from closing early on its own timer (see "Useful to know"
above). But the current `TryRepairArmor` already catches those exceptions and returns `false`,
after which `Update()` immediately calls `ResetRepairState()`→`ClosePanel()`
to close the window itself. The situation that safeguard was meant to prevent no longer occurs,
so the +2 seconds only made the display inaccurate and was removed.

**Also: "repair immediately on press"** — pressing the key now repairs once **immediately**,
without waiting for the first tick. While held, subsequent repairs repeat every `RepairTickInterval`
as before. The default `RepairTickInterval` was also reduced from 5 seconds to **1 second**
(the configurable range remains 1~30 seconds).

- With the immediate response and 1-second interval, full repair takes roughly 3~4 seconds
  at the default `RepairPercentPerUse` (30%). If that feels too fast, adjust
  `RepairPercentPerUse` or `KitResourceCostPerUse` in F12. To slow the interval itself,
  raise `RepairTickInterval` again.

## Components

| Project | Location | Purpose |
| --- | --- | --- |
| `RaidArmorRepair` | `BepInEx\plugins\` | Client plugin — all repair logic |
| `MiniArmorRepairKit` | `SPT\user\mods\MiniArmorRepairKit\` | Server mod — adds a **Field Repair Kit** item that fits special slots |

The server mod is optional. Without it, use vanilla repair kits.

## Build

```
dotnet build RaidArmorRepair/RaidArmorRepair.csproj  -c Release
dotnet build MiniArmorRepairKit/MiniArmorRepairKit.csproj -c Release
```

The default SPT installation path is `E:\SPT 4.1`. If yours differs:

```
dotnet build ... -c Release -p:SptRoot="D:\내SPT경로"
```

Building automatically copies each component to its location in the table above.

## F12 settings (`레이드 방어구 수리 (Raid Armor Repair)` — BepInEx Configuration Manager)

Since 1.6.0, the F12 interface is entirely Korean. Names inside the config file (`BepInEx/config/com.pineapplelover.raidarmorrepair.cfg`) remain in English, so **your existing values are preserved**. Names in parentheses are the cfg keys.

**1. 기본 (General)**

| F12 name | Default | Description |
| --- | --- | --- |
| 수리 단축키 (Repair key) (`RepairKey`) | `J` | Hold to repair worn armor; release to stop |
| 한 번에 고치는 양 (Repair amount per use) (`RepairPercentPerUse`) | 30% | Percentage of that part's maximum durability restored per tick |
| 수리 간격 (초) (Repair interval, seconds) (`RepairTickInterval`) | 1 | Repairs immediately on press, then repeats at this interval |
| 한 번에 쓰는 수리킷 양 (Kit resource cost per use) (`KitResourceCostPerUse`) | 20 | Kit resources used for a full tick's repair (partial repairs use less) |
| 지력 최대일 때 추가 회복량 (Extra repair at max Intellect) (`IntellectMaxBonusMultiplier`) | 50% | Repairs 1.5× at max Intellect; scales down at lower levels |
| 알림 표시 (Show notifications) (`ShowNotifications`) | On | All notifications on the right (turning off also hides progress notifications) |
| 상세 수리 진행도 표시 (Detailed repair progress) (`DetailedProgress`) | Off | Off: one `전체 수리 완료까지: 63%` (Until fully repaired: 63%) line; on: per-part details |
| 수리 완료 효과음 (Repair-complete sound) (`PlayRepairSound`) | On | Plays the trader repair-complete sound once when everything is repaired |

**2. 수리 동작 · 이동 (Repair animation · movement)**

| F12 name | Default | Description |
| --- | --- | --- |
| 작업 모션 종류 (Work animation type) (`RepairMotion`) | 멀티툴로 작업 (Work with multitool) | `멀티툴로 작업` (Work with multitool; keeps stance) / `쪼그려 앉아 작업` (Work crouched; lowers stance) |
| 레거시 방식 사용 (모션 없음) (Use legacy mode, no animation) (`UseLegacyRepair`) | Off | Repairs while standing without animation; applies the '레거시:' (Legacy:) settings below |
| 레거시: 수리 중에 움직이면 (Legacy: movement while repairing) (`MoveWhileRepairing`) | 느리게 걷기 (Slow walking) | `느리게 걷기` (Slow walking) / `움직이면 취소` (Cancel on movement) / `제한 없음` (Unrestricted) |
| 레거시: 느리게 걷기 속도 (Legacy: slow walking speed) (`RepairMoveSpeedMultiplier`) | 40% | Percentage of normal maximum walking speed allowed |

**3. 최대내구도 마모 (Maximum durability wear)**

| F12 name | Default | Description |
| --- | --- | --- |
| 수리하면 최대내구도도 줄어듦 (Repairs also reduce maximum durability) (`EnableMaxDurabilityDegradation`) | On | Off prevents maximum durability loss |
| 최대 감소량 (지력 0, 세라믹 기준, %) (Maximum loss, Intellect 0, ceramic, %) (`MaxDurabilityLossAtWorstCase`) | 40 | Per full tick's repair. Steel/UHMWPE lose much less; glass loses more |
| 최소 감소량 (지력 최대, %) (Minimum loss, max Intellect, %) (`MaxDurabilityLossAtBestCase`) | 5 | Loss at maximum Intellect |
| [고급] 기준 재질 값 ([Advanced] Reference material value) (`WorstCaseReferenceEfficiency`) | 0.26 | Reference material for 'maximum loss' above (0.26 = ceramic) |
| [고급] 재질을 모를 때 쓸 값 ([Advanced] Unknown material fallback) (`DefaultArmorMaterialEfficiency`) | 1 | Used when material cannot be read (1 = aramid) |

**4. 디버그 (Debug)**

| F12 name | Default | Description |
| --- | --- | --- |
| 디버그 로그 (Debug logging) (`DebugLog`) | Off | Logs repair details to `BepInEx/LogOutput.log` as `[RaidArmorRepair][디버그]`. Enable only when reporting problems |

> The original Arca post said maximum durability was not reduced at the time,
> but the decompiled code included wear calculations. The feature was retained,
> with **`EnableMaxDurabilityDegradation = false` available to disable it**.

---

## Changes in the 4.1 port

SPT 4.1 deobfuscates the client assemblies, replacing obfuscated type names with readable names.
Checking each against the actual 4.1.5 `Assembly-CSharp.dll` showed **exactly 3 renamed types**.

| 4.0 (obfuscated) | 4.1 (actual name) |
| --- | --- |
| `SkillClass` | `EFT.Skill` |
| `ArmorPlateItemClass` | `EFT.InventoryLogic.ArmorPlate` |
| `NotificationManagerClass` | `EFT.Communications.NotificationManager` |

`RepairableComponent`, `RepairKitComponent`, `InventoryEquipment`, `SkillManager`,
`ArmorComponent`, `EquipmentSlot`, and `Player.FirearmController.SetTriggerPressed`
were all unchanged.

Other changes:

- Client: `net4.8` → `netstandard2.1`; added `ItemComponent.Types` / `Sirenix.Serialization` references
- Server: `net9.0` → `net10.0`; packages `SPTarkov.*` → `SPTushonka.*` (4.1.5)
- Server: `AbstractModMetadata` → `IModMetadata`; `IOnLoad.OnLoad()` → `OnLoadAsync(CancellationToken)`
- Uses a three-stage search for `GamePlayerOwner`; if all fail, only the progress panel is disabled and repairs continue

## ⚠️ Reconstructed parts (may differ from the original)

The received files were **decompiled output**, with some data missing.
The following values were **reconstructed from the Arca post and reasonable assumptions** and may differ slightly from the original.

- **All Field Repair Kit details** — the server mod's entire `OnLoad` body was lost during
  decompilation, leaving **only 2 item IDs**. All of the following are therefore reconstructions:
  - Item name / description / Korean locale
  - Price 42,000₽, handbook category (Barter items → Tools)
  - 1 cell · 5kg (based on the Arca post)
  - Special-slot filter registration
  - **The original `MiniArmorRepairKit.dll` would allow the exact values to be restored.**
- **Two array contents** — compiled through `RuntimeHelpers.InitializeArray`, so their contents
  were missing from decompiled output. Reconstructed from how the code uses them:
  - Repair target slots: body armor / tactical rig / headwear
  - Kit search slots: backpack / tactical rig / pockets / secure container
- **Armor material repair efficiency table** — filled using vanilla EFT values
  (aramid 1 · UHMWPE 3 · steel 3 · titanium 0.63 · combined materials 0.4 · ceramic 0.26 · glass 0.15)

## Bug found during an actual run

The first actual startup log showed:

```
[MiniArmorRepairKit] Field Repair Kit registered (...), allowed in 0 special slot(s)
```

The item was created, but **it fit no special slots at all**, despite that being the point of this mod.

Cause: special slots belong to **Pockets** templates, not the base inventory template (`55d7217a4bdc2d86028b456d`).
There are also **2 templates** — standard and Unheard Edition:

```
627a4e6b255f7527fb05a0f6
65e080be269cbd5c5005e529
```

This was confirmed by checking that WTT-ServerCommonLib's `SpecialSlotsHelper` uses exactly these two.
The mod now finds `SpecialSlot*` slots in both templates and expands their filters; slots without filters
get new ones. The log reports how many slots were actually changed, so you can check at the next startup.

## Status

- Build: **successful** (1.9.0 client checked; both projects checked at 1.4.0 — compiled against the actual 4.1.5 `Assembly-CSharp.dll`. The 1.3.0 code was also compiled during that check)
- Server startup: **confirmed** (as of 1.2.0) — item registration works
- In-game testing: **1.9.0 confirmed working (user, 2026-10-10)** — 1.8.0 logs show repair, notifications, and work animation; 1.9.0 adds single-line progress and the completion sound. The 3 movement rules in legacy mode (no animation) have not been checked separately. If something is wrong, enable F12 `디버그 로그` (Debug logging), reproduce it once, and send `LogOutput.log`. The following are expected from the code (unverified):
  - Work animation: uses the same state as generator repair (`Plant`). The animation's naturalness, the appearance of the gun-holding hands, and whether releasing the key makes you stand up immediately need actual observation.
  - Slowing down (legacy): pressing sprint may briefly show a sprint pose before canceling it (sprint is checked and disabled every frame).
  - Sound: plays through UI audio (`GUISounds`) created at game startup and kept alive during raids. In 1.8.0 it played on every repair, but only the first was audible (cause unknown — suspected that the game ignores consecutive playback of the same sound). Since 1.9.0 it plays only once when everything is repaired.
  - Part names: slot IDs (`Front_plate`, etc.) are displayed as Korean names. Slots absent from the translation table retain their English IDs.
