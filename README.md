# mono suite

Building ultra-lightweight native Windows 11 utilities in Rust. No Electron, no installers, zero telemetry — full `EN / RU` support out of the box.

[![Website](https://img.shields.io/badge/Website-mono_suite-18181B?style=flat-square&labelColor=09090B)](https://panicattack123123.github.io/mono/)
[![Download monohub](https://img.shields.io/badge/Download-monohub-FAFAFA?style=flat-square&labelColor=09090B)](https://github.com/panicattack123123/monohub/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181B?style=flat-square&labelColor=09090B)](https://github.com/panicattack123123/monohub/blob/main/LICENSE)
[![Platform: Windows 11](https://img.shields.io/badge/Platform-Windows_11-18181B?style=flat-square&labelColor=09090B)](https://panicattack123123.github.io/mono/)

---

## monohub

<a href="https://github.com/panicattack123123/monohub/releases/latest">
  <img src="https://panicattack123123.github.io/mono/assets/monohub.png" alt="monohub — unified launcher and updater for mono suite" width="840" />
</a>

Start here. **`monohub`** is the unified launcher and updater for the entire `mono` lineup.

- Install & update all 7 utilities in 1 click directly from GitHub Releases (with SHA-256 verification).
- Built-in 1-click in-app auto-updater across `monohub` and every utility.
- Collapses all 7 tray icons into a single `monohub` icon.
- Automatically detects existing/running utilities without duplicate downloads.
- Live RAM monitor, unified autostart, and global hotkey sheet.

**[→ Download latest monohub (.exe)](https://github.com/panicattack123123/monohub/releases/latest)**

---

## The Suite

| App | What it does | Hotkey |
| :--- | :--- | :--- |
| **[monohub](https://github.com/panicattack123123/monohub)** | Unified launcher, updater & tray consolidator | — |
| **[monobar](https://github.com/panicattack123123/monobar)** | Clipboard history, scratchpad, checklist, calculator & timers | `Alt + Space` |
| **[monomix](https://github.com/panicattack123123/monomix)** | Per-app WASAPI volume mixer, auto-ducking & monochrome OSD | `Alt + Wheel` |
| **[monotrack](https://github.com/panicattack123123/monotrack)** | Local screen time & website tracker with Media AFK bypass | `Tray` |
| **[monoled](https://github.com/panicattack123123/monoled)** | BLE LED controller with GDI Ambilight & WASAPI FFT visualizer | `Ctrl + Alt + E` |
| **[monovpn](https://github.com/panicattack123123/monovpn)** | Desktop VPN client powered by `sing-box` (TUN & Proxy, routing) | `Ctrl + Alt + V` |
| **[monocap](https://github.com/panicattack123123/monocap)** | Zero-SSD-wear RAM Instant Replay & annotated screenshots | `Ctrl + ]` |
| **[monopress](https://github.com/panicattack123123/monopress)** | Native GPU/CPU video compressor for Discord & Telegram size limits | `Right-click` |
| **[mono-core](https://github.com/panicattack123123/mono-core)** | Shared Rust crate (Monochrome Glass UI, DWM, tray, 1-click updater) | `lib` |

---

## Philosophy

- **Portable:** single `.exe` (~6.5–7.5 MB each), no installers or background bloat.
- **Private:** 100% local storage, zero telemetry, open source (MIT).
- **Bilingual:** full `EN / RU` interface out of the box.

---

## Tech Stack

![Rust](https://img.shields.io/badge/Rust-18181B?style=flat-square&labelColor=09090B)
![egui / eframe](https://img.shields.io/badge/egui_%2F_eframe-18181B?style=flat-square&labelColor=09090B)
![Win32 API](https://img.shields.io/badge/Win32_API-18181B?style=flat-square&labelColor=09090B)
![WinRT](https://img.shields.io/badge/WinRT-18181B?style=flat-square&labelColor=09090B)
![DXGI](https://img.shields.io/badge/DXGI-18181B?style=flat-square&labelColor=09090B)
![WASAPI](https://img.shields.io/badge/WASAPI-18181B?style=flat-square&labelColor=09090B)
![sing-box](https://img.shields.io/badge/sing--box-18181B?style=flat-square&labelColor=09090B)
