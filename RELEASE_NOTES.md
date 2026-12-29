# 📋 ProTracker Release Notes

![Version](https://img.shields.io/badge/Version-v1.0.5-FF6B00?style=for-the-badge&logo=github&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local--First-16A34A?style=for-the-badge&logo=shield&logoColor=white)
![SHA-256](https://img.shields.io/badge/Integrity-SHA--256%20Verified-0284C7?style=for-the-badge&logo=letsencrypt&logoColor=white)

> Complete version history, fixes, and verification details for **ProTracker** by **[@surubyte](https://github.com/surubyte)**.

---

## 🚀 v1.0.5 — `2026-12-29` *(Latest)*

| 📦 Asset | ℹ️ Details |
| :--- | :--- |
| **Installer** | [`ProTracker_Setup.exe`](https://github.com/surubyte/protracker-releases/releases/download/v1.0.5/ProTracker_Setup.exe) |
| **File Size** | `26,152,942 bytes` (~24.94 MB) |
| **SHA-256** | `cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9` |
| **Manifest** | [`latest.json`](https://github.com/surubyte/protracker-releases/releases/download/v1.0.5/latest.json) |

### ✨ Highlights & Fixes
* 🛠️ **Fixed Inno Setup `{comspec}` Runtime Error:** Replaced invalid `{comspec}` constant usage during `PrepareToInstall` with a safe `GetShellPath()` helper (`COMSPEC` with `cmd.exe` fallback).
* 🛑 **Clean Installer Shutdown Signal:** Added a local-only named shutdown signal (`Local\ProTracker_InstallerShutdown_v1`) and idempotent exit guards to eliminate the `.NET` / `pywebview` (`'master'`) crash and *"unable to automatically close applications"* dialog during upgrades.
* ✅ **Live End-to-End Updater Verified:** Confirmed full in-app download, SHA-256 verification, silent upgrade, data preservation (`%APPDATA%\ProTracker\`), and clean automatic relaunch.

### 🔐 Quick SHA-256 Verification (PowerShell)
```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\ProTracker_Setup.exe" -Algorithm SHA256).Hash.ToLower()
```

---

## 🔄 v1.0.4 — `2026-12-29`

* 🧩 **Release Pipeline Alignment:** Verified automated installer generation and `latest.json` release manifest formatting.

---

## 🧪 v1.0.3 — `2026-12-29`

* ⚡ **In-App Updater Verification:** Live end-to-end upgrade validation build (`v1.0.2` ➔ `v1.0.3`) confirming release tag asset resolution and update flow.

---

## 🛡️ v1.0.2 — `2026-12-29`

* 🔒 **Frozen Windows SSL / `certifi` Fix:** Bundled `certifi/cacert.pem` directly into PyInstaller builds and added ordered CA bundle fallback resolution in `_build_ssl_context()`, fixing `GitHub certificate verification failed`.
* 🔤 **UI Encoding & Copy Cleanup:** Resolved corrupted text artifacts and standardized all in-app copy to clean English backed by an automated encoding guard.
* 🩺 **Non-PII Update Diagnostics:** Added concise error reason codes (`timeout`, `ssl_cert`, `dns`, `http_*`) without exposing any personal data.
* 🧹 **Session Cleanup:** Removed noisy 0-second manual session entries and polished in-app privacy notices.

---

## 🎉 v1.0.0 – v1.0.1 — Initial Public Release

* 💿 **Windows Installer (`ProTracker_Setup.exe`):** Inno Setup package with custom multi-resolution icon, Desktop & Start Menu shortcuts, uninstaller, and non-admin (`PrivilegesRequired=lowest`) installation.
* 🎨 **Suru 2-Layer Theme & Branding:** Crisp Dark & Light modes with Orange / White / Charcoal accents and `@surubyte` branding.
* ⏱️ **Automatic Time & File Tracking:** 100% local, metadata-only tracking across **VS Code**, **OpenCode**, **Antigravity**, and **Freebuff** via WAL-safe read-only SQLite access.
* 📊 **Analytics & 1-Click Exports:** 120-day Activity Heatmap, client/tags & billing rates (`INR` / `USD`), native PDF / JSON / Markdown export, and optional localhost-only Ollama summaries (`127.0.0.1:11434`).
* 🔄 **Privacy-First In-App Updater:** GitHub Releases-only update checks with strict SHA-256 verification and zero telemetry.

---

<p align="center">
  Built with 🧡 by <a href="https://github.com/surubyte"><strong>@surubyte</strong></a> · 100% Local-First · Zero Telemetry
</p>
