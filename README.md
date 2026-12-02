**English** | [한국어](./README.ko.md)

# Vexa MD — Downloads

> Ultra-lightweight Markdown viewer / editor — the official installer channel for **Vexa MD**

This repository hosts only the **installers** and **auto-update manifests** for the Vexa MD desktop app. The source code is maintained in a separate repository.

---

## 📥 Download

The links below always point to the **latest version** (the URL stays the same when a new version ships).

| Platform | Download | How to install |
|----------|----------|----------------|
| **Windows** (x64) | [Vexa-MD-windows-x64-setup.exe](https://github.com/sevenpeaksone/vexaMD/releases/download/stable/Vexa-MD-windows-x64-setup.exe) | NSIS installer — run it to install |
| **macOS** (Apple Silicon) | [Vexa-MD-macos-arm64.dmg](https://github.com/sevenpeaksone/vexaMD/releases/download/stable/Vexa-MD-macos-arm64.dmg) | Open the DMG → drag the app into Applications |
| **Linux** (AppImage) | [Vexa-MD-linux-x86_64.AppImage](https://github.com/sevenpeaksone/vexaMD/releases/download/stable/Vexa-MD-linux-x86_64.AppImage) | Make it executable, then run it |

- The current version for each platform is listed in the table on the [**stable**](../../releases/tag/stable) release.
- Version history and the Linux `.deb` package are in the per-platform releases (`win-v*` · `mac-v*` · `linux-v*`) under [**Releases**](../../releases). Each platform ships on its own schedule, so the latest version number can differ between platforms.

Files such as `.app.tar.gz`, `.exe.sig`, `.AppImage.sig` and `latest-*.json` are used by the auto-updater — you don't need to download them yourself.

> **Intel Mac users**: the official macOS build currently supports Apple Silicon (M1/M2/M3…) only and does not run on Intel Macs. If you need an Intel build, please let us know in [Issues](../../issues) — we may add it back depending on demand.

---

## 🔒 Security warnings on first install

macOS builds are **notarized by Apple** and open without any warning. Windows and Linux builds are **not code-signed** yet — follow the steps below if your system shows a warning.

### Windows
- If you see "Windows protected your PC" (SmartScreen), click **"More info" → "Run anyway"**.
- Authenticode code signing is planned.

### macOS
- Normally no warning appears. If you ever see an "unidentified developer" message:
  1. In Finder, **Control-click** (or right-click) the app → **Open**
  2. Click **Open** again in the dialog
- Or go to **System Settings → Privacy & Security** and click **"Open Anyway"** next to the blocked app.

### Linux
- The `.AppImage` needs execute permission after downloading:
  ```bash
  chmod +x Vexa-MD-linux-x86_64.AppImage
  ./Vexa-MD-linux-x86_64.AppImage
  ```
- For the `.deb`, run `sudo dpkg -i <file>` and then `sudo apt -f install` to pull in dependencies.

---

## 🔄 Auto-update

Vexa MD checks for new versions in the background after launch.

- **When**: one background check about 3 seconds after the app starts
- **Manually**: menu → Help → "Check for Updates"
- **Verification**: every update is integrity-checked with a minisign signature
- **Manifests**: per OS — `https://github.com/sevenpeaksone/vexaMD/releases/download/stable/latest-{windows|darwin|linux}.json` (versions 1.5.6 and earlier move to the new version via `releases/latest/download/latest.json`)
- **Microsoft Store installs** are updated by the Store

To postpone an update, choose **"Later"** in the update dialog — the automatic prompt won't appear again for that version. Manual checks always work.

---

## 💻 System requirements

| OS | Minimum |
|----|---------|
| Windows | 10 (1809+) / Server 2019+, x64, WebView2 Runtime (usually installed automatically) |
| macOS | 11 (Big Sur) or later, Apple Silicon (M1 or later) |
| Linux | glibc 2.31+ (Ubuntu 20.04 / Debian 11 or later recommended), `libwebkit2gtk-4.1` |

Runs in under 100 MB of memory and under 50 MB of disk space (excluding your own documents).

---

## ✨ Features

- 📄 Viewer for Markdown (`.md`, `.markdown`) plus `.txt`, `.log`, `.json`, `.html`, `.js` and `.vmd`
- ✏️ Edit mode + split mode (live preview with synchronized scrolling)
- 🎨 Light/dark modes, 6 color themes and unlimited custom themes
- 🌍 UI in 4 languages: 한국어 / English / 日本語 / 简体中文
- 🔐 **`.vmd` encrypted format**: AES-256-GCM, user key management, multiple keys
- 🖼️ Presentation mode (F5)
- 🧩 Plugin system (8 built-in + user-installed)
- 🖨️ Print-ready output (automatic A4 pagination, PDF export)
- 🔍 Full-text search, zoom (50%–200%), table-of-contents sidebar, status bar

For details, see **Help** inside the app and the release notes under [Releases](../../releases).

---

## 📜 Changelog

Changes for each version are in the release notes on the [Releases](../../releases) page, in Korean and English.

---

## 🐞 Feedback / bug reports

- **Bugs and feature requests**: please open an issue in this repository's **[Issues](../../issues)**. English and Korean are both welcome.
- Inside the app, **Help (?) → Feedback / Report a Bug** opens the issue page directly.
- The source code is private, so all user feedback is collected in **this repository's Issues (sevenpeaksone/vexaMD)**.

---

## 🔗 Links

- **Latest download**: [stable](../../releases/tag/stable) · **Version history**: [Releases](../../releases)
- **Feedback / bug reports**: [Issues](../../issues)
- **Auto-update manifests**: `latest-windows.json` · `latest-darwin.json` · `latest-linux.json` in the [stable](../../releases/tag/stable) release

---

## ⚖️ License

This software is distributed under copyright **© 2026 7peaks**. Use of the installers is governed by the End User License Agreement (EULA) in this repository's [LICENSE](./LICENSE) file.

Summary:
- ✅ Free for personal and business use
- ❌ No unauthorized redistribution, resale, reverse engineering, modification, trademark misuse or disguised distribution
- Updates are applied only after minisign signature verification; no telemetry is collected
- Provided "AS IS", without warranty

Please read the full text (in Korean) in the [LICENSE](./LICENSE) file.
