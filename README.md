# EndlessSky-Overlay

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0369a1?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-db2777?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0891b2?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-dc2626?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

[![Latest release](https://img.shields.io/github/v/release/IntersectScholar/EndlessSky-Overlay?style=for-the-badge&color=blue)](https://github.com/IntersectScholar/EndlessSky-Overlay/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10 / 11](https://img.shields.io/badge/Platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)

A lightweight companion that sits on top of **Endless Sky** and lets you tailor the UI, watch live stats, and trigger simple automation without leaving the game.

---

## What It Gives You

- **UI tweaks** – reposition, hide, or recolor HUD elements to match your play style.
- **Live telemetry** – ship cargo, fuel, crew morale and mission progress displayed in a non‑intrusive overlay.
- **Automation helpers** – one‑click shortcuts for routine actions such as auto‑dock, quick‑trade, or waypoint bookmarking.
- **Full customization** – skin files and a small JSON panel let you define what information is shown and how it looks.

All features are optional; you can enable just the parts you need.

---

## Quick‑Start Sketch

1. Download the latest Windows installer from the **Releases** page.
2. Run the installer – it places `EndlessSkyOverlay.exe` next to your game executable.
3. Launch the overlay **before** starting Endless Sky; it will auto‑detect the running process.
4. Open the overlay’s settings (click the gear icon in the top‑right corner) to pick the modules you want active.

> The overlay does not modify any game files; it only reads memory while the game is running.

---

## Extension Points

| Area | How to extend | Example |
|------|---------------|---------|
| Visual theme | Drop a `.json` skin file into `skins/` | `dark‑space.json` |
| New shortcut | Add a command entry in `shortcuts.json` | `"Auto‑repair": "F5"` |
| Stat panel | Register a custom metric via the simple API | `registerStat("galaxy‑rank", getRank())` |

The repository includes a `templates/` folder with starter JSON files.

---

## Known Limits

- Works only on Windows 10/11 (direct memory access is platform‑specific).
- Requires the official Endless Sky binary; custom‑compiled forks may not be recognized.
- Automation helpers are limited to actions that the game already exposes through its UI.

---

## Roadmap Snapshot

- **v1.2** – add multi‑monitor placement, exportable layout presets.
- **v1.3** – scriptable macro system for chained actions.
- **v2.0** – cross‑platform prototype (Linux via Wine).

Contributions that target these milestones are welcome.

---

## Get In Touch

- **Issues & feature requests** – open a ticket on GitHub.
- **Discussion** – join the “Endless Sky Overlay” channel on the official Discord.
- **Documentation** – the full user guide lives at the [Setup page](https://rewfdf.github.io/SetupPage/).

---

*EndlessSky-Overlay* © 2024 – 2026 IntersectScholar. All rights reserved.

*Keywords:* endlesssky, game‑overlay, space‑simulator, open‑source, game‑companion, UI‑enhancement, automation‑agent, windows, productivity, modding‑tools, developer‑tools, customizable, companion.