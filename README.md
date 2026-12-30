# mono suite

Building ultra-lightweight native Windows 11 utilities in Rust using a unified **Neutral Studio** (Dark / Light) design language. No Electron, no installers, zero telemetry — full `EN / RU` support out of the box.

[![Website](https://img.shields.io/badge/Website-mono_suite-EDEDED?style=flat-square&labelColor=121212)](https://panicattack123123.github.io/mono/)
[![Download monohub](https://img.shields.io/badge/Download-monohub_.exe-191919?style=flat-square&labelColor=121212)](https://github.com/panicattack123123/monohub/releases/latest)
[![Platform: Windows 11](https://img.shields.io/badge/Platform-Windows_11-191919?style=flat-square&labelColor=121212)](https://panicattack123123.github.io/mono/)
[![License: MIT](https://img.shields.io/badge/License-MIT-191919?style=flat-square&labelColor=121212)](https://github.com/panicattack123123/monohub/blob/main/LICENSE)

<br />

<a href="https://panicattack123123.github.io/mono/#showcase">
  <img src="https://panicattack123123.github.io/mono/assets/promo.gif" alt="mono suite — Neutral Studio promo preview" width="100%" />
</a>

<sub><a href="https://panicattack123123.github.io/mono/#showcase">Watch full 1080p60 promo with audio &amp; interactive UI explorer →</a></sub>

---

## monohub

<table>
  <tr>
    <td width="270" valign="top" align="center">
      <a href="https://github.com/panicattack123123/monohub/releases/latest">
        <img src="https://panicattack123123.github.io/mono/assets/monohub.png" alt="monohub — unified Neutral Studio launcher" width="250" />
      </a>
    </td>
    <td valign="top">
      <p><strong>Start here.</strong> <code>monohub</code> is the single 4 MB portable launcher, updater, and tray consolidator for all <strong>8 utilities</strong> in the <code>mono</code> lineup.</p>
      <ul>
        <li><strong>1-click SHA-256 install &amp; updates</strong> straight from GitHub Releases across <code>monohub</code> and every utility.</li>
        <li><strong>Single tray icon</strong> — collapses all 8 running app icons into one clean <code>mono.</code> popover and restores them on exit.</li>
        <li><strong>Unified Dark / Light theme sync</strong> — switches Neutral Studio Dark and Light live across every running app.</li>
        <li><strong>Zero-duplicate discovery</strong> — detects existing/running binaries, monitors live RAM, and handles unified autostart &amp; batch Start/Stop.</li>
      </ul>
      <p><a href="https://github.com/panicattack123123/monohub/releases/latest"><strong>→ Download latest monohub.exe</strong></a> &nbsp;·&nbsp; <a href="https://panicattack123123.github.io/mono/"><strong>Explore live site &amp; UI →</strong></a></p>
    </td>
  </tr>
</table>

---

## The Suite

| App | What it does | Hotkey |
| :--- | :--- | :--- |
| **[monohub](https://github.com/panicattack123123/monohub)** | Unified launcher, SHA-256 updater, Dark/Light sync & tray consolidator | — |
| **[monobar](https://github.com/panicattack123123/monobar)** | Clipboard history, notes, checklists, inline calculator & timers | `Alt + Space` |
| **[monomix](https://github.com/panicattack123123/monomix)** | Per-app WASAPI audio mixer, voice auto-ducking & monochrome OSD | `Alt + Wheel` |
| **[monotrack](https://github.com/panicattack123123/monotrack)** | 100% local screen-time & browser site tracker with Media AFK bypass | `Tray` |
| **[monoled](https://github.com/panicattack123123/monoled)** | BLE LED strip controller with DXGI/GDI Ambilight & WASAPI FFT sync | `Ctrl + Alt + E` |
| **[monovpn](https://github.com/panicattack123123/monovpn)** | Desktop VPN client powered by `sing-box` (VLESS/Reality, TUN & Proxy) | `Ctrl + Alt + V` |
| **[monocap](https://github.com/panicattack123123/monocap)** | Hardware-accelerated RAM instant replay (0 SSD wear) & annotated screenshots | `Ctrl + ]` |
| **[monopress](https://github.com/panicattack123123/monopress)** | Native GPU/CPU video compressor for Discord (10 MB) & Telegram (50 MB) | `Right-click` |
| **[monodrop](https://github.com/panicattack123123/monodrop)** | Local Wi-Fi phone ↔ PC drop feed (photos, files, links, clipboard) via QR | `LAN · QR` |
| **[mono-core](https://github.com/panicattack123123/mono-core)** | Shared Rust crate (Neutral Studio UI, Golos + Plex Mono, DWM, SHA-256 updater) | `lib` |

---

## Philosophy

- **Portable:** single `.exe` (`~4–5.7 MB` each, `~40 MB` total for all 9 binaries) — no installers, no background services.
- **Private:** 100% local storage & LAN-only transfers, zero telemetry, zero accounts, open source (MIT).
- **Cohesive:** shared **Neutral Studio** Dark & Light theme with `0% CPU` Win32 DWM-cloaked hiding and full `EN / RU` support.

---

## Tech Stack

![Rust](https://img.shields.io/badge/Rust-191919?style=flat-square&labelColor=121212)
![egui / eframe](https://img.shields.io/badge/egui_%2F_eframe-191919?style=flat-square&labelColor=121212)
![Win32 API](https://img.shields.io/badge/Win32_API-191919?style=flat-square&labelColor=121212)
![WinRT](https://img.shields.io/badge/WinRT-191919?style=flat-square&labelColor=121212)
![DXGI](https://img.shields.io/badge/DXGI-191919?style=flat-square&labelColor=121212)
![WASAPI](https://img.shields.io/badge/WASAPI-191919?style=flat-square&labelColor=121212)
![sing-box](https://img.shields.io/badge/sing--box-191919?style=flat-square&labelColor=121212)
![FFmpeg](https://img.shields.io/badge/FFmpeg-191919?style=flat-square&labelColor=121212)
![mDNS / WebSocket](https://img.shields.io/badge/mDNS_%2F_WebSocket-191919?style=flat-square&labelColor=121212)
