# MS Launcher

**Modern open-source Minecraft Java Edition launcher for Windows 10/11 (x64).**

Built with Electron, React, TypeScript, and Tailwind CSS.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue.svg)](#)

---

## Features

- **Modrinth** — search and install mods, modpacks, resource packs, shaders
- **CurseForge** — optional (your own API key in Settings)
- **Loaders** — Vanilla, Fabric, Quilt, Forge, NeoForge
- **OptiFine** — import official JARs from [optifine.net](https://optifine.net/) (no scraping)
- **Microsoft account** — device-code login (Azure Client ID required)
- **Offline session** — singleplayer testing only (not for official multiplayer)
- **Modpacks** — create, edit, play, isolated instances
- **Downloads** — progress, speed, cancel
- **Mod updates** — check and update installed mods
- **Diagnostics** — crash log hints and repair suggestions
- **Languages** — English + Persian (full RTL)
- **UI** — dark theme with green / electric-blue accents

---

## Screenshots

> Add screenshots here after you run the app on Windows.

---

## Install (end users)

1. Build the installer (see below) or download a release if published.
2. Run `MS-Launcher-Setup-1.0.0-x64.exe`.
3. Or use the portable build: `MS-Launcher-Portable-1.0.0-x64.exe`.

**Note:** Builds are **not code-signed**. Windows SmartScreen may warn; choose *More info → Run anyway* only if you trust the binary.

### First run

1. **Settings** → set Minecraft directory  
2. **Settings** → detect or set Java (17+ / 21 recommended)  
3. Optional: Microsoft Client ID, CurseForge API key  
4. **Versions** → install a version → **Play**

### Uninstall

- **Installer:** Windows Settings → Apps → MS Launcher → Uninstall  
- **Portable:** delete the EXE folder  

---

## Develop

**Requirements:** Node.js 18+, npm, Windows recommended for packaging.

```bash
git clone https://github.com/YOUR_USER/ms-launcher.git
cd ms-launcher
npm install --legacy-peer-deps

# UI only (browser)
npm run dev

# Full Electron app
npm run electron:dev

# Tests
npm test

# Typecheck
npm run typecheck
