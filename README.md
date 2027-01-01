<p align="center"><a href="https://rigsmithgame.vercel.app"><img src=".github/banner.jpg" alt="RIGSMITH: A PC building and repair simulator. Assemble, cable and test PCs, and grow a garage into a business." width="100%"></a></p>

<p align="center"><b>A free desktop game for Windows and macOS by <a href="https://boseitstudio.vercel.app">Boseit Studio</a>.</b> It is not a browser game.</p>
<p align="center"><a href="https://rigsmithgame.vercel.app"><b>Website</b></a> · <a href="https://rigsmithgame.vercel.app/download"><b>Download</b></a> · <a href="https://boseit.itch.io/rigsmith"><b>itch.io</b></a> · <a href="https://www.youtube.com/watch?v=H2DCCIOcW0I"><b>Trailer</b></a> · <a href="https://github.com/boseit-dev/boseit-builds/releases?q=rigsmith"><b>All releases</b></a></p>

> [!NOTE]
> This is the public showcase for RIGSMITH. The game is free to play but it is not open source: the source code is private, and this repository holds no game code. Downloads come from [boseit-builds](https://github.com/boseit-dev/boseit-builds).

## Download

Latest version: **<!-- sync:version:rigsmith -->1.0.4<!-- /sync -->**, released <!-- sync:date:rigsmith -->1 January 2027<!-- /sync -->.

<!-- sync:downloads:rigsmith -->
| Build | Download | Size |
|---|---|---|
| Windows installer (64-bit) | [RIGSMITH-1.0.4-windows-x64-setup.exe](https://github.com/boseit-dev/boseit-builds/releases/download/rigsmith-1.0.4/RIGSMITH-1.0.4-windows-x64-setup.exe) | 152 MB |
| macOS, Apple silicon | [RIGSMITH-1.0.4-macos-arm64.dmg](https://github.com/boseit-dev/boseit-builds/releases/download/rigsmith-1.0.4/RIGSMITH-1.0.4-macos-arm64.dmg) | 172 MB |
| macOS, Intel | [RIGSMITH-1.0.4-macos-x64.dmg](https://github.com/boseit-dev/boseit-builds/releases/download/rigsmith-1.0.4/RIGSMITH-1.0.4-macos-x64.dmg) | 179 MB |
<!-- /sync -->

Installed copies update themselves. Installing steps are [below](#installing).

<details><summary>SHA-256 checksums</summary>

<!-- sync:checksums:rigsmith -->
| File | SHA-256 |
|---|---|
| `RIGSMITH-1.0.4-windows-x64-setup.exe` | `16fb7811b1a2beabf3f2148c5941bb99cc80296d39c7e4ae10434bb93aab7af6` |
| `RIGSMITH-1.0.4-macos-arm64.dmg` | `39fffc0b9bda4fff3a5996d4af5a03a34002eb2c32b29b120c18f723d0b475a0` |
| `RIGSMITH-1.0.4-macos-x64.dmg` | `e151867ede51686a8fc241e854156de4b33d41eca852f3475090f18a1638f1ca` |
<!-- /sync -->

To check a download on a Mac, run `shasum -a 256` followed by the file name in Terminal. On Windows, run `certutil -hashfile` followed by the file name and `SHA256` in Command Prompt. The result should match the table.
</details>

## Trailer

<a href="https://www.youtube.com/watch?v=H2DCCIOcW0I"><img src="https://img.youtube.com/vi/H2DCCIOcW0I/maxresdefault.jpg" alt="RIGSMITH official trailer on YouTube" width="100%"></a>

## Screenshots

<img src="screenshots/01-finished-rig.jpg" alt="RIGSMITH: finished rig" width="49%"> <img src="screenshots/02-workshop-overview.jpg" alt="RIGSMITH: workshop overview" width="49%"> <img src="screenshots/03-installing-cpu.jpg" alt="RIGSMITH: installing cpu" width="49%"> <img src="screenshots/04-cable-management.jpg" alt="RIGSMITH: cable management" width="49%"> <img src="screenshots/05-rigmark-benchmark.jpg" alt="RIGSMITH: rigmark benchmark" width="49%"> <img src="screenshots/06-stresslab-test.jpg" alt="RIGSMITH: stresslab test" width="49%">

<img src="screenshots/rigsmith-gameplay-1.gif" alt="RIGSMITH gameplay clip 1" width="49%"> <img src="screenshots/rigsmith-gameplay-2.gif" alt="RIGSMITH gameplay clip 2" width="49%">

**RIGSMITH** is a free downloadable desktop game for Windows and macOS by Boseit Studio. It is not a browser game. It is a single-player PC building and repair simulator.

Order the parts, seat the CPU, route the cables and press the power button. Then find out if it posts. Build, repair and upgrade PCs for customers with budgets, deadlines and opinions, and grow a garage workshop into a PC building business. Parts must be compatible and installed in the right order. Every brand and product is fictional, but the way parts fit together is modelled on real hardware.

## Features
- 97 parts from 22 fictional brands, with realistic specs, sockets and clearances
- Step-by-step assembly: CPU, paste, cooler, RAM, M.2 drives, screws and cables
- Cable management and airflow, scored for quality and temperatures
- POST, debug LEDs, BIOS, OS install, benchmarks and stress tests
- New builds, 15 repair faults, upgrades and bulk contracts
- Four suppliers with changing prices, deals and used parts
- Six staff roles and five workshop levels
- Free Build sandbox, photo mode and 27 achievements

## Multiplayer

RIGSMITH is single player only.

## Platforms and system requirements
- **Windows:** Windows 10 or 11, 64-bit (x64), with a WebGL 2 capable GPU and up-to-date drivers.
- **macOS:** macOS 13 Ventura or later, on Apple silicon (M1 or newer) or Intel (separate downloads).
- **Older Macs:** on macOS 11 or 12, use [version 1.0.3](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-1.0.3). It has the same game, and it's the last version for older Macs.
- **Memory:** 8 GB RAM. **Storage:** about 500 MB free.
- **Internet:** not needed to play. It is used for cloud saves, signing in, update checks and bug reports.
- Linux, phones and tablets aren't supported.
- Testing status, as stated on the official site: the Apple silicon build has had install and update tests on the packaged app. The Intel Mac build is built but hasn't been launched on an Intel Mac, and the Windows build was built on a Mac and hasn't yet been run on Windows.

## Controls
- Tools: 1 hand, 2 cable, 3 airflow
- P: take the side panel off or put it back on. O: switch the PC on or off
- F: fasten all screws at once (needs the electric driver)
- H or ?: open Help, which tells you the next step. Esc: close Help
- While the PC boots: Delete or F2 enters the BIOS, and F1 continues past a warning

Build steps are done with the mouse. Gamepad support isn't listed on the official site.

## Accessibility
- Press H (or the ? button) to open Help. It looks at what you are doing and tells you the next step, with a button that does it.
- Build jobs have a parts checklist in the parts tray.
- Graphics settings run from Low to High.

## Installing

RIGSMITH isn't code-signed or notarised, so Windows SmartScreen and macOS each show a warning the first time you open it. That means the file has no publisher certificate, not that a problem was found. You only need to approve it once.

### Mac
- Pick the build for your Mac: Apple silicon for M1 and newer, Intel for older Macs.
- Open the .dmg and drag RIGSMITH into Applications. With the .zip, double-click it and move the app to Applications.
- The first time, right-click (or Control-click) the app and choose Open, then Open again.
- If macOS still blocks it, go to System Settings, then Privacy & Security, and click Open Anyway.

### Windows
- Run the installer and follow the steps. With the .zip, extract it anywhere and run RIGSMITH.exe.
- If SmartScreen shows "Windows protected your PC", click More info, then Run anyway.

## FAQ

### Is it free?

Yes. It is free to download and play.

### Is it a browser game?

No. It is a downloadable desktop game for Windows and macOS. There is no Linux, phone or console version.

### Why does my Mac or PC warn me?

The Windows files are not code-signed and the Mac app is ad-hoc signed only, not notarised. On Mac, right-click the app, choose Open, then Open again, or use System Settings → Privacy & Security → Open Anyway. On Windows, click More info, then Run anyway. You only need to do this once.

### Do I need an account or internet?

No. The whole game works offline. A free Boseit account adds cloud saves, so your careers and settings follow you between computers.

### My PC won't turn on or won't POST. Is that a bug?

Usually not, that is part of the game. Check the power cables (24-pin and CPU power), that the RAM is seated, and that the GPU has its power connectors. The debug LEDs on the motherboard and the Help button point at the problem.

### Are the parts real?

No. Every brand, product and benchmark is fictional, but the way parts fit and work together is modelled on real hardware. The game is not a guide to working on real computers.

### Where are my saves?

In the game's own data folder on your computer, and in the cloud too if you are signed in. Deleting the game does not delete them.

## Free Boseit account

The game works fully offline. A free Boseit account adds cloud saves, so your careers and settings follow you between computers.

## Support and bug reports

In the game, use the main menu or Settings → Report a bug. This attaches your game version. You can also use the [RIGSMITH support page](https://rigsmithgame.vercel.app/support) or the [Boseit Studio support page](https://boseitstudio.vercel.app/support). To delete your Boseit account, see [account deletion](https://rigsmithgame.vercel.app/account-deletion).

## Credits and licences

RIGSMITH is made by Boseit Studio (Aarush). The 3D hardware, workshop and people are made for the game. Some sound effects are by Kenney (kenney.nl), public domain (CC0 1.0). The game also uses open-source software including Electron, React, Three.js, React Three Fiber, drei and Zustand, credited in the game under Credits. See the [software information page](https://rigsmithgame.vercel.app/software).

## Privacy

Without an account, your saves, settings and achievements stay on your computer. With a Boseit account, the game stores your email, username, display name, optional picture, cloud saves, settings and achievements. Bug reports include what you write and basic system details. Nothing is sold. Read the [RIGSMITH privacy policy](https://rigsmithgame.vercel.app/privacy) and [terms](https://rigsmithgame.vercel.app/terms).

## Version history

<!-- sync:history:rigsmith -->
| Version | Released | Release notes |
|---|---|---|
| 1.0.4 | 1 January 2027 | [What's new in 1.0.4](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-1.0.4) |
| 1.0.3 | 1 January 2027 | [What's new in 1.0.3](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-1.0.3) |
| 1.0.2 | 28 December 2026 | [What's new in 1.0.2](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-1.0.2) |
| 1.0.1 | 6 December 2026 | [What's new in 1.0.1](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-1.0.1) |
| 1.0.0 | 6 December 2026 | [What's new in 1.0.0](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-1.0.0) |
| 0.1.1 | 28 October 2026 | [What's new in 0.1.1](https://github.com/boseit-dev/boseit-builds/releases/tag/rigsmith-0.1.1) |
<!-- /sync -->

Every release, with full notes and checksums, is on the [releases page](https://github.com/boseit-dev/boseit-builds/releases?q=rigsmith).

## Security

Please report security problems privately, as described in the [security policy](https://github.com/boseit-dev/rigsmith-game/security/policy). Don't post them in a public issue.

---

RIGSMITH © Boseit Studio. All rights reserved. Screenshots and clips are from the real game.
