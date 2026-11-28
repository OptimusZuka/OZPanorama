<p align="center">
  <img src="docs/banner.png" alt="Zuka Force presents OZPanorama - triple monitors done right in simulators, created by OptimusZuka">
</p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/github/v/release/OptimusZuka/OZPanorama?include_prereleases&label=version&color=FFCC00&labelColor=111111" alt="version"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/OptimusZuka/OZPanorama/total?label=downloads&color=FFCC00&labelColor=111111" alt="downloads"></a>
  <img src="https://img.shields.io/badge/Windows-11-FFCC00?labelColor=111111" alt="Windows 11">
  <img src="https://img.shields.io/badge/languages-EN%20%7C%20PT%20%7C%20ES%20%7C%20FR-FFCC00?labelColor=111111" alt="languages">
  <img src="https://img.shields.io/badge/price-free-FFCC00?labelColor=111111" alt="free">
  <a href="https://ko-fi.com/optimuszuka"><img src="https://img.shields.io/badge/support-Ko--fi-FFCC00?logo=kofi&logoColor=white&labelColor=111111" alt="Support on Ko-fi"></a>
</p>

<p align="center">
  <a href="../../releases"><b>⬇ Download the Beta</b></a> ·
  <a href="docs/LIMITATIONS.md">Known limitations</a> ·
  <a href="../../issues/new/choose">Report a problem</a> ·
  <a href="https://ko-fi.com/optimuszuka"><b>☕ Support on Ko-fi</b></a>
</p>

<table align="center"><tr>
  <td><a href="https://ko-fi.com/optimuszuka"><img src="docs/images/apoiar.png" alt="OptimusZuka with a coffee" width="72"></a></td>
  <td>OZPanorama is <b>free</b>. If it saved you hours of setup,<br><a href="https://ko-fi.com/optimuszuka"><b>buy the author a coffee on Ko-fi</b></a> · PayPal or card, no account needed.</td>
</tr></table>

---

## The problem

With three monitors, most simulators show a stretched or misaligned image at the joins: bent roads, objects that change
size when they move from one screen to the next. Fixing it by hand means working out angles, FOV and bezels, differently
for every game.

## The solution

**OZPanorama** does that maths from the real measurements of your rig (screen sizes, side angle, bezels and eye distance)
and **writes the right values into the game's files**, with a backup and a check.

<p align="center">
  <img src="docs/images/screenshot-jogo.png" alt="OZPanorama: choosing the simulator, previewing what will change and the Apply button" width="900">
  <br><sub>Beta 0.1.8 with the example rig: the seven simulators, and what will change in the Le Mans Ultimate file (current and new value) before applying.</sub>
</p>

<p align="center">
  <img src="docs/images/screenshot-monitores.png" alt="OZPanorama: monitor measurements and top view to scale" width="900">
  <br><sub>Monitor measurements, top view to scale with your head, and the quality of the joins.</sub>
</p>

<p align="center">
  <img src="docs/images/screenshot-dois-monitores.png" alt="OZPanorama: two monitors, main on the right and side window on the left monitor" width="900">
  <br><sub>Two monitors (ETS2, ATS and MSFS 2024): choose which side the second monitor is on.</sub>
</p>

> **Beta.** Try it first at a time when you can go back. Every change has a backup and can be restored inside the app.

## Simulators in this Beta

| Simulator | Status | What the app writes |
|---|---|---|
| Microsoft Flight Simulator 2024 | Tested (three monitors); two monitors experimental | Only the rotation of the extra windows that already exist in `UserCfg.opt` (two, or one with two monitors) |
| Euro Truck Simulator 2 | Tested (three monitors); two monitors experimental | `multimon_config.sii` and `r_multimon_mode "4"` in `config.cfg` |
| American Truck Simulator | Tested (three monitors); two monitors experimental | Same as ETS2 |
| iRacing | Tested | 7 settings in `rendererDX11Monitor.ini` |
| RaceRoom Racing Experience | Tested | Triple screen settings in `graphics_options.xml` (distance, screen sizes, bezels, angles) |
| Assetto Corsa | Tested (with Content Manager) | `triple_screen.ini` (position of each screen) and `MODE=TRIPLE` in `video.ini` |
| Le Mans Ultimate | Tested | The three views (`SubViews=2`) and `ViewParams` / `LeftView` / `RightView` in `Config_DX11.ini` |

**Two monitors** (main monitor plus one side monitor, left or right) work in ETS2, ATS and MSFS 2024. iRacing, RaceRoom,
Assetto Corsa and Le Mans Ultimate only have three-screen modes, so they need three monitors.

"Tested" means tested by the author on his own rig (three 27" monitors). Other rigs may behave differently:
use **Report a problem** in the app.

## What it does for you

- **Detect monitors**: reads each monitor's name and size, even with NVIDIA Surround on, and places them left / center / right. With two monitors it also picks the two-monitor mode and the side of the second one.
- **Bezels**: calculated from the manufacturers' sheets for known monitors, with the **recommended NVIDIA bezel correction** in pixels (and a warning when the Surround hides a different amount).
- **Side angle**: enter the distance between the outer ends of the left and right monitors and the angle appears by itself.
- **Top view to scale**: your monitors and a head with real proportions, so you can see if it looks right.
- **Update notice**: tells you when a new version is out (from 0.1.9 on; it can be turned off).
- **NVIDIA Surround on/off with one click**: uses profiles saved by the NVIDIA driver itself, with confirmation.

## How to use

1. Download **OZPanorama_Setup.exe** from the Releases page (or the portable zip) and check the published SHA-256.
2. Run the installer (no administrator rights needed) and open OZPanorama from the Start menu. With the zip: extract it and open `OZPanorama.exe`.
3. **Monitors and position:** enter your measurements (or press "Detect monitors").
4. **Game and apply:** choose the simulator, check what will change and press Apply. The app creates and checks a backup and only then asks if you want to continue.
5. Close the game before applying: games rewrite their settings when they exit.

## Safety

- Writes only the settings listed above; the rest of the file, its encoding and line endings stay the same.
- Before writing: a checked backup in `Documents\OZPanorama\backups` (never deleted or overwritten).
- Atomic write, read-back and check; if anything fails, the originals are put back automatically.
- If the file changes between the preview and the write (by the game or another program), nothing is written.
- **Windows is only changed when you press Turn Surround on/off.** The app asks you to confirm and, with no answer in 20 s, puts back the previous setup. Resolution and the rest stay as they are.
- The only internet access is the **update check**: when the app opens, it asks GitHub's public API for the latest version number (no data about you or your rig). If there is a newer one, a notice in the side panel opens its Releases page; nothing is downloaded or installed by itself. You can turn it off with "Check for updates when opening".
- "Report a problem" only opens GitHub with a text you have read and can edit. "Support OZPanorama" only opens the Ko-fi page in your browser.

## Windows SmartScreen and antivirus

`OZPanorama.exe` in this Beta has no digital signature. When you open it, Windows may show "Windows protected your PC".
Only continue (More info → Run anyway) if the zip came from the official Releases page and the SHA-256 matches.
Some antivirus programs distrust new unsigned programs; that does not prove the program is safe or unsafe.
The full source code is in this repository (`src/` and `app/`).

## Known limitations

See [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Languages

English, Português (Brasil), Español and Français. The app picks the Windows language; you can change it in the side panel.

## For developers

- `build.cmd` builds `OZPanorama.exe` and `OZPanorama.Tests.exe` with the C# compiler that comes with Windows (.NET Framework 4.x). `build.cmd test` runs the tests of the write core.
- Interface and calculation tests: see [tests/README.md](tests/README.md).

---

## Support the project

OZPanorama is free and stays free. If it saved you hours of setup, you can support its development (and the
OptimusZuka videos) on **[Ko-fi](https://ko-fi.com/optimuszuka)**. No account is needed to donate.

---

<p align="center">Created by <b>OptimusZuka</b> · Zuka Force</p>
