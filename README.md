<div align="center">

# Zeus — Public Releases

**The session-aware download engine, desktop client, CLI, and browser capture layer for humans and AI agents.**

[![Latest Release](https://img.shields.io/badge/release-v0.1.0--alpha.3-1d56a8)](https://github.com/Vernesystems/zeus-releases/releases/tag/v0.1.0-alpha.3)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20x64%20%C2%B7%20Linux%20x64-106938)](#download-v010-alpha3)
[![Engine](https://img.shields.io/badge/core-zeus--core%20(Apache--2.0)-5a636e)](https://github.com/Vernesystems/zeus-core)

[Website](https://zeus-site-bay.vercel.app) · [All Releases](https://github.com/Vernesystems/zeus-releases/releases) · [zeus-core Engine](https://github.com/Vernesystems/zeus-core) · [Zeus TUI](https://github.com/Vernesystems/zeus-tui)

<br />

<img alt="Zeus Desktop segmented downloads workspace with parallel chunks and verified hashes" src="docs/screenshots/downloads.png" width="900" />

<table>
  <tr>
    <td width="33%">
      <img alt="Zeus Desktop managed files and hash audit view" src="docs/screenshots/files.png" />
      <p align="center"><sub><b>Managed Files</b> — SHA-256 provenance and content-addressed library</sub></p>
    </td>
    <td width="33%">
      <img alt="Zeus Desktop site grabber and multi-link discovery" src="docs/screenshots/grabber.png" />
      <p align="center"><sub><b>Site Grabber</b> — batch link extraction and filtered queuing</sub></p>
    </td>
    <td width="33%">
      <img alt="Zeus TUI terminal companion" src="docs/screenshots/zeus-tui-downloads.png" />
      <p align="center"><sub><b>Terminal Companion</b> — Bubble Tea TUI attached to the desktop daemon</sub></p>
    </td>
  </tr>
</table>

</div>

---

This repository hosts public Windows and Linux binaries, browser extension archives, signed Tauri updater metadata (`latest.json`), checksums, and release notes for **Zeus**. The desktop application source is private; the embeddable Rust engine ([`zeus-core`](https://github.com/Vernesystems/zeus-core)) and terminal companion ([`zeus-tui`](https://github.com/Vernesystems/zeus-tui)) are public.

## Download (`v0.1.0-alpha.3`)

> **Alpha notice:** Windows binaries are currently unsigned (SmartScreen may prompt on first launch). Signed updater payloads (`*.sig` + `latest.json`) verify in-app updates.

| Component | Platform | File | Size |
| --- | --- | --- | --- |
| **Zeus Desktop (Installer)** | Windows x64 | [`Zeus_0.1.0-alpha.3_x64-setup.exe`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/Zeus_0.1.0-alpha.3_x64-setup.exe) | 30.11 MB |
| **Zeus Desktop (Portable)** | Windows x64 | [`zeus-client-0.1.0-alpha.3-windows-x64-portable.zip`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/zeus-client-0.1.0-alpha.3-windows-x64-portable.zip) | 39.65 MB |
| **Zeus Desktop (AppImage)** | Linux x64 | [`Zeus_0.1.0-alpha.3_amd64.AppImage`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/Zeus_0.1.0-alpha.3_amd64.AppImage) | 112.49 MB |
| **Zeus Desktop (Debian/Ubuntu)** | Linux x64 | [`Zeus_0.1.0-alpha.3_amd64.deb`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/Zeus_0.1.0-alpha.3_amd64.deb) | 42.11 MB |
| **Zeus CLI** | Windows x64 | [`zeus-cli-0.1.0-alpha.3-windows-x64.zip`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/zeus-cli-0.1.0-alpha.3-windows-x64.zip) | 29.89 MB |
| **Zeus CLI** | Linux x64 | [`zeus-cli-0.1.0-alpha.3-linux-x64.tar.gz`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/zeus-cli-0.1.0-alpha.3-linux-x64.tar.gz) | 30.15 MB |
| **Browser Extension** | Chromium (Chrome/Edge/Brave) | [`zeus-extension-chromium-0.1.0-alpha.3.zip`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/zeus-extension-chromium-0.1.0-alpha.3.zip) | 0.39 MB |
| **Browser Extension** | Firefox | [`zeus-extension-firefox-0.1.0-alpha.3.zip`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/zeus-extension-firefox-0.1.0-alpha.3.zip) | 0.39 MB |
| **Checksums** | All | [`SHA256SUMS.txt`](https://github.com/Vernesystems/zeus-releases/releases/download/v0.1.0-alpha.3/SHA256SUMS.txt) | — |

---

## Verify Downloads

```powershell
# Windows (PowerShell)
Get-FileHash .\Zeus_0.1.0-alpha.3_x64-setup.exe -Algorithm SHA256
# Compare with SHA256SUMS.txt from the release
```

```sh
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## Ecosystem

- [zeus-site-bay.vercel.app](https://zeus-site-bay.vercel.app) — Product overview & documentation
- [Vernesystems/zeus-core](https://github.com/Vernesystems/zeus-core) — Open-source Rust transfer engine (Apache-2.0)
- [Vernesystems/zeus-tui](https://github.com/Vernesystems/zeus-tui) — Keyboard-first Go Bubble Tea terminal companion

Designed and built by [Verne Ltd.](https://vernesystems.com)
