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

The full changelog (10 entries) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

# Raid Armor Repair

**Hold J** in a raid to repair the armor you are wearing.

**Current target: SPT 5.0**

On SPT 4.1, use the [previous release (1.9.0)](https://github.com/danyhappy564-cmyk/armorrepair-zzap--Bootleg-/releases/tag/1.9.0). Its source is on the [`4.1` branch](https://github.com/danyhappy564-cmyk/armorrepair-zzap--Bootleg-/tree/refs/heads/4.1).

> Original: **PineappleLover (파인애플애호가)**, [original post](https://arca.live/b/tarkovspt/179689279). This repository is a port, not the original.

## How to use

1. Carry an armor repair kit in your backpack, rig, pockets, secure container or a special slot.
2. Stand still (standing or crouched) and hold J. It repairs once right away, then once every second.
3. Let go to stop. When everything is repaired you get a notification and a sound.

- Body armor, rigs, helmets and the plates inside them are all repaired.
- Weapon repair kits are not used.
- Your character plays a work animation meanwhile and cannot walk or shoot.
- A higher Intellect skill repairs more at a time and costs less maximum durability.

## Field Repair Kit

A one-cell armor repair kit that fits a special slot. It weighs 5 kg and sells on the flea market for about 42,000 roubles. It is optional: the normal armor repair kit works just the same.

## Settings (F12)

The menu itself is in Korean. The names below follow the order in the menu.

**1. Basics**

| Setting | Default | Meaning |
|---|---|---|
| Repair key | J | Repairs while held |
| Amount per repair | 30% | Share of the part's maximum durability |
| Interval (seconds) | 1 | Time between repairs |
| Kit resource per repair | 20 | For a full repair step. Smaller repairs use less |
| Bonus at maximum Intellect | 50% | 1.5 times at maximum, less below it |
| Notifications | On | Also hides the progress line when off |
| Detailed progress | Off | Shows the amount for every part |
| Completion sound | On | Once, when everything is repaired |

**2. Animation and movement**

| Setting | Default | Meaning |
|---|---|---|
| Work animation | Multitool | Can be changed to the crouched one |
| Legacy mode (no animation) | Off | Repairs while standing. The two settings below then apply |
| Legacy: when you move | Walk slowly | Or cancel, or no limit |
| Legacy: slow walking speed | 40% | Of your normal maximum walking speed |

**3. Maximum durability loss**

| Setting | Default | Meaning |
|---|---|---|
| Repairs reduce maximum durability | On | Off keeps the maximum unchanged |
| Largest loss | 40 | Percent, at Intellect 0 on a ceramic plate. Steel loses far less, glass more |
| Smallest loss | 5 | Percent, at maximum Intellect |
| Two advanced values | 0.26, 1 | Material reference values. Normally left alone |

**4. Debug** has a debug log for problem reports. It writes the repair steps to `BepInEx/LogOutput.log`.

## Install

Extract `armor-repair-2.0.0.zip` into the SPT folder.

| Part | Location | What it does |
|---|---|---|
| Client | `BepInEx/plugins/RaidArmorRepair/` | The whole repair feature |
| Server | `SPT_Runtime/user/mods/MiniArmorRepairKit/` | Adds the Field Repair Kit. Optional |

## Build

```
dotnet build MiniArmorRepairKit/MiniArmorRepairKit.csproj -c Release
```

This builds the client as well and writes `release/armor-repair-<version>.zip`. No game install is needed.

## Where it may differ from the original

The Field Repair Kit's settings were missing from the files we received, so its name, description, price and weight were chosen anew. The repair efficiency per material follows the game's values.

## License

The original has no license file. Its mod information says MIT.
