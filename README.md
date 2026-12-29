<div align="center">

# ⚡ ProTracker

### *Track your real coding hours — zero cloud, zero snooping, pure local vibes.*

![Version](https://img.shields.io/badge/Version-v1.0.5-FF6B00?style=for-the-badge&logo=github&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(64--bit)-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local--First-16A34A?style=for-the-badge&logo=shield&logoColor=white)
![Telemetry](https://img.shields.io/badge/Telemetry-Zero-0F172A?style=for-the-badge)
![Integrity](https://img.shields.io/badge/Installer-SHA--256%20Verified-0284C7?style=for-the-badge&logo=letsencrypt&logoColor=white)

<br />

### 👇 Grab the Latest Build

**[⬇️ Download ProTracker v1.0.5 (`ProTracker_Setup.exe`)](https://github.com/surubyte/protracker-releases/releases/download/v1.0.5/ProTracker_Setup.exe)**

*24.94 MB · Windows 10/11 (64-bit) · No Admin UAC required · [View Release Notes](./RELEASE_NOTES.md)*

</div>

---

## ☕ What's the Vibe?

Ever bounce between **VS Code**, **OpenCode**, **Antigravity**, and **Freebuff** all day and then wonder, *"Wait… how many hours did I actually put into that client project?"*

**ProTracker** quietly sits in the background and figures that out for you — tracking real project time, file edits (`+lines / -lines`), and token/session metadata automatically. No sign-ups, no subscriptions, no shady cloud sync, and zero code snooping. Just open it, code like you normally do, and get clean numbers when you need them.

---

## 📦 Latest Release — `v1.0.5`

| Detail | Info |
| :--- | :--- |
| **Version** | `v1.0.5` *(Latest)* |
| **Released** | `2026-12-29` |
| **Installer** | [`ProTracker_Setup.exe`](https://github.com/surubyte/protracker-releases/releases/download/v1.0.5/ProTracker_Setup.exe) |
| **File Size** | `26,152,942 bytes` (~24.94 MB) |
| **SHA-256** | `cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9` |
| **Release Page** | [`releases/tag/v1.0.5`](https://github.com/surubyte/protracker-releases/releases/tag/v1.0.5) |

---

## ✨ Why You'll Love It

* ⏱️ **Automatic Time & File Tracking** — Aggregates real coding time and line deltas (`+lines / -lines`) across **VS Code**, **OpenCode**, **Antigravity**, and **Freebuff**.
* 💼 **Projects, Tags & Billing** — Attach client names, custom tags, and hourly rates (`INR` / `USD`), plus inspect a clean activity heatmap and expandable session timeline.
* 📄 **1-Click Reports** — Export polished native **PDF**, **JSON**, or **Markdown** reports whenever a client (or future-you) asks for a breakdown.
* 🎨 **Suru 2-Layer Theme** — Crisp **Dark** and **Light** modes with warm Orange / Charcoal accents that feel easy on the eyes during late-night builds.
* 🔄 **Privacy-First In-App Updates** — Checks GitHub Releases directly and verifies every download via **SHA-256** before installing (`Settings → Updates`).
* 🧠 **Optional Local Ollama Summaries** — Got Ollama running on `127.0.0.1:11434`? ProTracker can generate metadata-only session summaries locally. No Ollama? Instant deterministic summaries work right out of the box.

---

## 🛡️ The Privacy Promise

* 🏠 **100% Local-First** — No accounts, no cloud databases, no analytics, no telemetry.
* 🙈 **Metadata Only** — Never reads, stores, or transmits your source code bodies, chat prompts, or API keys.
* 🔒 **Safe Read-Only Access** — Reads external AI tool databases strictly via WAL-safe read-only copies so nothing ever gets locked or corrupted.
* 💾 **Your Data Stays Yours** — Everything lives neatly in `%APPDATA%\ProTracker\` and stays untouched across updates and uninstalls.

---

## 🚀 Quick Install (Takes ~30 Seconds)

1. Download **`ProTracker_Setup.exe`** from the [v1.0.5 Release](https://github.com/surubyte/protracker-releases/releases/tag/v1.0.5).
2. *(Optional, for extra peace of mind)* Verify the **SHA-256** hash in PowerShell:

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\ProTracker_Setup.exe" -Algorithm SHA256).Hash.ToLower()
```

Expected hash:
`cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9`

3. Double-click **`ProTracker_Setup.exe`** and let it do its thing (no Admin UAC prompt needed).
4. Launch ProTracker and enjoy the calm. 😌

---

## 💬 Frequently Asked Questions (FAQ)

<details>
<summary><strong>🕵️ Does ProTracker read my source code, prompts, or API keys?</strong></summary>
<br />
Nope — never. ProTracker strictly collects safe metadata (timestamps, project folders, file line counts, and token counts). Your actual source code, AI chat contents, and secrets stay completely untouched.
</details>

<details>
<summary><strong>⚠️ Why did Windows SmartScreen show a warning when I opened the installer?</strong></summary>
<br />
Because ProTracker is an independent build without a paid code-signing certificate yet, Windows SmartScreen may show an "Unknown publisher" notice on first run. Verify the SHA-256 hash above, then click <strong>More info → Run anyway</strong> to install safely.
</details>

<details>
<summary><strong>🦙 Do I need Ollama installed for ProTracker to work?</strong></summary>
<br />
Not at all! Ollama (<code>127.0.0.1:11434</code>) is 100% optional. If you don't have it installed or running, ProTracker automatically generates clean, deterministic summaries with zero errors.
</details>

<details>
<summary><strong>💾 Will updating or uninstalling wipe my tracked history?</strong></summary>
<br />
No. Your local SQLite database and settings live safely inside <code>%APPDATA%\ProTracker\</code>, completely separate from the app binaries. Upgrading or reinstalling keeps all your projects and logs intact.
</details>

<details>
<summary><strong>🔄 How does the in-app updater work without tracking me?</strong></summary>
<br />
It only fetches the public <code>latest.json</code> manifest from GitHub Releases — no account tokens, no machine IDs, and no telemetry. When you click <strong>Download & Update Now</strong>, it verifies the installer's SHA-256 hash locally and deletes the file automatically if anything doesn't match. You can also toggle automatic startup checks off anytime in <strong>Settings → Updates</strong>.
</details>

<details>
<summary><strong>🛠️ What's new in v1.0.5?</strong></summary>
<br />
<ul>
  <li>Fixed the Inno Setup <code>{comspec}</code> runtime error during upgrades with a safe <code>GetShellPath()</code> fallback.</li>
  <li>Added a clean local shutdown signal so running <code>ProTracker.exe</code> exits gracefully before updating.</li>
  <li>Hardened frozen Windows <code>certifi</code> SSL verification and end-to-end SHA-256 update checks.</li>
</ul>
Check out the full changelog in <a href="./RELEASE_NOTES.md"><code>RELEASE_NOTES.md</code></a>.
</details>

---

<p align="center">
  Built with 🧡 by <a href="https://github.com/surubyte"><strong>@surubyte</strong></a><br />
  <sub>100% Local-First · Metadata Only · Zero Telemetry</sub>
</p>
