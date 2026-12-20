<div align="center">

<img src="assets/logo.png" alt="TLD-Linux Logo" width="110" />

# TLD-Linux

[![Version](https://img.shields.io/badge/Version-v1.0.4-blue.svg)](https://github.com/Qyzom/TheLongDrive-ModLoader-Linux/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-2021_Edition-orange.svg)](https://www.rust-lang.org/)
[![UI](https://img.shields.io/badge/UI-GTK4_%2B_Libadwaita-blueviolet.svg)](https://gnome.pages.gitlab.gnome.org/libadwaita/)

Native Linux mod loader & workshop manager for *The Long Drive* built with **Rust**, **GTK4**, and **Libadwaita**.

<br/>

<img src="images/workshop.png" alt="TLD-Linux Workshop" width="760"/>

</div>

---

## Overview

**TLD-Linux** is a fast, native Linux replacement for `TLDWorkshop.exe` written in pure Rust with **GTK4** and **Libadwaita**. It integrates **TLDLoader** and **UnityDoorstop** directly into your Steam Proton prefix without Wine, Mono, or Java mod-manager wrappers.

---

## Features

- **Automatic Steam & Proton Discovery:** Detects Native, Flatpak (`com.valvesoftware.Steam`), and Snap Steam installations, `libraryfolders.vdf`, Steam beta branches, `WINEDLLOVERRIDES` in `localconfig.vdf`, and `compatdata/1017180`.
- **TLDLoader & Doorstop Integration:** Atomic staged installation with rollback-safe `Mods/Assets` replacement, repair, game version check (`news.txt`), IL2CPP branch guard, and clean uninstall.
- **Workshop & Dependency Resolution:** Searchable mod catalog with categories, cached preview images, changelogs, recursive dependency resolution, and automatic GitLab Pages mirror fallback (`kolbenlp.gitlab.io`).
- **Installed Mods & Modpacks:** Live search, enable/disable switches (`.dll` / `.dll.disabled`), batch updates (`Update All`), local `.dll`/`.zip` import, broken archive detection & repair (**Settings → Reload Mods**), curated Workshop modpacks, and custom local `.txt` modpacks.
- **Native Launcher:** Persistent `Play / Launching... / Close Game` control via `/proc` monitoring and one-click `WINEDLLOVERRIDES="winhttp=n,b" %command%` copy.

---

## Installation

### Prebuilt Releases

Download AppImage, `.deb`, `.rpm`, or `.tar.gz` for `x86_64` and `aarch64` from [**Releases**](https://github.com/Qyzom/TheLongDrive-ModLoader-Linux/releases/latest).

- **AppImage:** `chmod +x TLD-Linux-*.AppImage && ./TLD-Linux-*.AppImage`
- **Debian / Ubuntu:** `sudo apt install ./tld-linux_*_amd64.deb`
- **Fedora / RHEL:** `sudo dnf install ./TLD-Linux-*-1.x86_64.rpm`
- **Arch Linux:** Build using [`packaging/arch/PKGBUILD`](packaging/arch/PKGBUILD)

### Building from Source

```bash
cargo build --release
./target/release/tld-linux
```

Requires Rust toolchain, GTK4 (`libgtk-4-dev` / `gtk4`), and Libadwaita (`libadwaita-1-dev` / `libadwaita`).

---

## Usage

1. Launch **TLD-Linux** and verify Steam, game, and Proton prefix paths in **Settings** (or click **Auto-Detect All**).
2. Click **Install TLDLoader** and add `WINEDLLOVERRIDES="winhttp=n,b" %command%` to *The Long Drive* launch options in Steam.
3. Browse **Workshop** or **Modpacks** to install mods, toggle or update them in **Installed**, and use **Play** (or `Ctrl+R` / `F5` to refresh).

---

## License

MIT License — see [LICENSE](LICENSE) for details.
