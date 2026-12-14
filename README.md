# rust-hack

> **Rust Hacker** — Rust Cheat, Rust AimBot, Rust ESP, Rust WallHack

An external **Rust** cheat built around a lightweight overlay: **ESP**, **aimbot**,
**no recoil**, **rapid fire** and **skeleton** rendering. Runs outside the game
process, no injection, works in borderless windowed mode.

```
Game      Rust (Steam)
Cheat     External overlay (DX11 / ImGui)
Status    Undetected
Updated   2026-12-14
```

---

## Features

### ESP / Visuals
- Players — boxes, skeletons, health bars, armor, distance, weapon, name
- NPCs and scientists — same visual set, separate toggle
- Loot — crates, barrels, dead bodies, dropped items, stash detection
- World — vehicles, turrets, tool cupboards, sleeping bags
- Snaplines, team check, visibility check, stream-proof mode
- Fully customizable colors, thickness and font scale

### Aimbot
- FOV-based target select with smoothing
- Hitbox: head / neck / chest / nearest
- Visibility check + team check
- Recoil compensation and prediction
- Humanized aim curve, configurable smoothing factor

### Combat
- No recoil (vertical + horizontal)
- Rapid fire
- Fast reload
- Instant hit / projectile assist

### Misc
- Stream-proof (hides overlay from capture)
- Configurable menu theme and keybinds
- Auto-save settings to `config.json`

---

## Hotkeys

| Key  | Action                |
|------|-----------------------|
| Insert | Toggle menu         |
| F1   | ESP on/off            |
| F2   | Aimbot on/off         |
| F3   | No recoil             |
| F4   | Rapid fire            |
| F5   | Skeleton projection   |
| F6   | Loot ESP              |
| F7   | Stream-proof mode     |
| End  | Unload                |

---

## Menu

The overlay menu has four tabs — **Visuals**, **Aimbot**, **Combat**, **Settings**.
Every setting is live-applied, no restart required. Layout is drag-and-drop.

---

## Requirements

- Windows 10 / 11 x64
- Rust (Steam, latest build)
- Borderless windowed or fullscreen-windowed mode
- DirectX 11

---

## Quick start

1. Start Rust and load into a server
2. Run `rust-hack.exe` as administrator
3. Press **Insert** — the menu appears
4. Configure visuals and aimbot, close the menu with **Insert**

---

## Config example

```json
{
  "esp": {
    "players": true,
    "skeleton": true,
    "distance": true,
    "loot": false,
    "fov_circle": true
  },
  "aimbot": {
    "enabled": true,
    "fov": 140,
    "smoothing": 4.5,
    "hitbox": "head",
    "visible_only": true,
    "recoil_compensation": true
  },
  "combat": {
    "no_recoil": true,
    "rapid_fire": false
  },
  "misc": {
    "stream_proof": false,
    "keybind": "Insert"
  }
}
```

---

## Notes

- Use borderless windowed — exclusive fullscreen is not supported.
- Media player or browser in the background may block overlay capture.
- Don't change settings while the game is saving — wait for the server sync.
- Config is stored next to the executable as `config.json`.

---

## Changelog

**2026-12-14**
- Added skeleton projection
- Reworked aimbot smoothing
- Faster loot scanning

**2026-12-08**
- No recoil update for the latest Rust patch
- Fixed overlay flicker in borderless

---

```
rust-hack / rust-cheat / rust-aimbot / rust-esp / rust-wallhack
rust-wh / rust-skeleton / rust-no-recoil / rust-rapid-fire
```
