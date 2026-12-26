# ErrorServerHub `v2.2.0`
> **by ErrorServer** • Open-Source • Keyless • WindUI + Fallback

Clean, modular Roblox/Luau hub built around **WindUI** with an OLED fallback interface, theme switching (`Dark` / `Light`), presets, and full unload support.

## Features
- **ESP:** boxes, names, skeleton, head outline, tracers, health bars, distance, wall-check, RGB, refresh rate
- **Aimbot:** FOV & circle, angle-clamped smoothing, `Head` / `HumanoidRootPart`, keybinds, friend filter, kill cooldown & immunity
- **Movement:** WalkSpeed, Fly, Noclip, Spinbot
- **Rage:** follow mode with distance, height offset, and camera snap
- **Weapons:** FireRate, Auto Fire, Inf Ammo, Magic Bullet *(anti-cheat dependent)*
- **Configs:** `Legit` / `Rage` / `Movement` presets, 5-letter codes, clipboard JSON

## Controls
- `Right Shift` — Toggle UI visibility
- `Unload Hub` — Disconnects loops, restores modified values, and removes UI/ESP objects

## Safety & Transparency
- **100% Open-Source Luau:** inspect every hook, loop, and remote before running.
- **Keyless & No Obfuscation:** direct raw source with a local fallback if WindUI CDN is unreachable.
- **Server Reality:** client-side weapon and rage tweaks depend on place anti-cheat; visuals and camera assists are most consistent.
