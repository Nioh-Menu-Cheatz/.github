<h1>Nioh Menu Cheatz — tabs, config and setup</h1>

[![Download Nioh Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Stamina, flasks and poise — the numbers a hard fight turns on.**

A trainer menu for Nioh: stamina, flask charges, poise, rune and soul values, and a damage multiplier that can be dialled from generous to absurd. Built for the offline run and for testing a build without a forty-hour farm.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 👁️ Vision & info | Markers, distance, health and last-known state | 8 |
| 🧰 Trainer controls | Health, ammo, damage, spawn and movement | 8 |
| 🗡️ Combat values | trainer menu specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Skeleton distance scaling for long-range readability
- Name labels with team and enemy colour separation
- Streamproof rendering so the overlay stays out of captures
- Skeleton rendering with joint points
- Loot and objective highlighting with per-category filters
- Box thickness, fill opacity and distance fade controls
- Off-screen direction arrows for threats behind you
- Visibility state — visible, occluded, last known

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Skill and attribute points
- One-hit kill with a per-weapon toggle
- Infinite health, stamina and focus as separate switches
- Weight and carry-limit removal
- Currency and resource editing
- God mode toggle with a damage-type breakdown
- Item spawner with a search field
- Freeze AI with a radius limit

</details>

<details>
<summary><b>🗡️ Combat values</b> — 8 options</summary>

- Damage multiplier on outgoing hits
- Weapon upgrade material count
- Enemy aggression radius
- Stamina drain and regeneration rate
- Incoming damage multiplier
- Poise and stagger resistance
- Flask and consumable charge count
- Soul, rune and currency amounts

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Applied-module log so you can see what was on at the time
- Font size and language hints for non-English Windows
- Panic key that resets every tab to default
- Menu FPS counter with a toggle
- Config export and import as a single file
- Menu scale, opacity and theme controls
- Multi-profile slots for different playstyles
- Hotkey editor with conflict detection

</details>

## How it works

Soulslikes are arithmetic performed under pressure. Stamina regen and poise decide whether a trade is survivable, and the game rations the numbers. The menu surfaces them and lets you change one at a time, which is what makes a build test meaningful instead of a fog of guesswork.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Nioh and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Nioh and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
nioh-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

nioh menu cheatz, nioh menu cheats, nioh cheat menu, nioh mod menu, nioh menu, nioh cheats, nioh hacks, nioh cheat panel, nioh cheat download, nioh menu download 2026, nioh cheats 2026, nioh trainer, nioh trainer download, nioh god mode, nioh god mode download, nioh infinite stamina

nioh infinite stamina download, nioh infinite flasks, nioh infinite flasks download, nioh souls editor, nioh souls editor download, nioh damage multiplier, nioh damage multiplier download, nioh poise editor, nioh poise editor download, nioh item spawner, nioh item spawner download, nioh esp, nioh esp download, nioh mod menu download, nioh cheat panel download, nioh trainer menu

nioh trainer menu download, nioh external trainer, nioh external trainer download, nioh cheat features, nioh menu tabs, nioh cheat overlay, nioh external overlay, nioh cheat config, nioh cheat profile, nioh menu settings, nioh cheat guide, nioh cheat setup, nioh cheat tutorial, nioh cheat not working, nioh cheat update, nioh cheat reddit

nioh cheat github, nioh cheat working, nioh menu cheatz download, nioh best cheats, nioh cheat pc, nioh cheat windows 10, nioh cheat windows 11, nioh cheat system requirements

[![Download Nioh Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
