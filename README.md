<a id="malayalam"></a>
**Language:** [മലയാളം](#malayalam) | [English](#english)

# ProTracker (`by surubyte`)

**ProTracker** ഒരു 100% ലോക്കൽ-ഫസ്റ്റ് (Local-First), പ്രൈവസി-ഫോക്കസ്ഡ് Windows ഡെസ്ക്ടോപ്പ് ആപ്പാണ്. VS Code, OpenCode, Antigravity, Freebuff തുടങ്ങിയ ടൂളുകളിൽ മാറിമാറി കോഡ് ചെയ്യുമ്പോൾ, ഓരോ പ്രോജക്റ്റിലും നിങ്ങൾ ശരിക്കും എത്ര മണിക്കൂർ ചെലവാക്കി, ഏതൊക്കെ ഫയലുകൾ എഡിറ്റ് ചെയ്തു, എത്ര ടോക്കണുകൾ ഉപയോഗിച്ചു എന്നെല്ലാം ഇത് തനിയെ ട്രാക്ക് ചെയ്യും.

---

## Latest Release: `v1.0.5`

* **Version:** `1.0.5`
* **Released:** `2026-12-29`
* **Platform:** Windows 10 / 11 (64-bit)
* **Installer:** `ProTracker_Setup.exe` (26,152,942 bytes / ~24.94 MB)
* **SHA-256:** `cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9`

**[Download ProTracker v1.0.5 (ProTracker_Setup.exe)](https://github.com/surubyte/protracker-releases/releases/download/v1.0.5/ProTracker_Setup.exe)**

---

## പ്രധാന ഫീച്ചറുകൾ

* **ഓട്ടോമാറ്റിക് ടൈം & ഫയൽ ട്രാക്കിംഗ്:** VS Code, OpenCode, Antigravity, Freebuff എന്നിവയിൽ നിന്നുള്ള പ്രോജക്റ്റ് സമയവും ഫയൽ മാറ്റങ്ങളും (`+lines / -lines`) ഓട്ടോമാറ്റിക്കായി കണക്കാക്കുന്നു.
* **പ്രൊജക്റ്റ് & ബില്ലിംഗ് മാനേജ്മെന്റ്:** ക്ലയന്റ് നെയിം, ടാഗുകൾ, മണിക്കൂറിനുള്ള നിരക്ക് (INR / USD), ആക്റ്റിവിറ്റി ഹീറ്റ്മാപ്പ്, എക്സ്പാൻഡബിൾ സെഷൻ ടൈംലൈൻ.
* **1-Click റിപ്പോർട്ടുകൾ:** പ്രോജക്റ്റ് റിപ്പോർട്ടുകൾ നേറ്റീവ് PDF ആയോ JSON / Markdown ആയോ എളുപ്പത്തിൽ എക്സ്പോർട്ട് ചെയ്യാം.
* **Suru 2-Layer തീം:** Dark & Light മോഡുകളോട് കൂടിയ വൃത്തിയുള്ള UI.
* **സ്വയം അപ്‌ഡേറ്റ് ചെയ്യാവുന്ന സൗകര്യം:** GitHub Releases വഴി SHA-256 വെരിഫൈ ചെയ്ത സുരക്ഷിതമായ ഓട്ടോമാറ്റിക് അപ്‌ഡേറ്റുകൾ (`Settings -> Updates`).
* **ഓപ്ഷണൽ Ollama സമ്മറികൾ:** ലോക്കൽ `127.0.0.1:11434` വഴി മെറ്റാഡാറ്റ മാത്രം ഉപയോഗിച്ച് സെഷൻ സമ്മറികൾ (Ollama ഇല്ലെങ്കിലും ഡിറ്റർമിനിസ്റ്റിക് സമ്മറികൾ ലഭ്യമാണ്).

## പ്രൈവസി & ഡാറ്റാ സുരക്ഷ

* **100% Local-First:** അക്കൗണ്ടോ ക്ലൗഡ് സിങ്കോ ടെലിമെട്രിയോ ഇല്ല.
* **Metadata Only:** സോഴ്സ് കോഡ് ഉള്ളടക്കമോ ചാറ്റ് പ്രോംപ്റ്റുകളോ API കീകളോ ഒരിക്കലും ശേഖരിക്കുകയോ സേവ് ചെയ്യുകയോ ചെയ്യുന്നില്ല.
* **Read-Only Access:** മറ്റ് AI ടൂളുകളുടെ ഡാറ്റാബേസുകൾ WAL-safe read-only മോഡിൽ മാത്രമേ വായിക്കുകയുള്ളൂ.
* **ഡാറ്റാ സംരക്ഷണം:** പ്രോജക്റ്റ് ഡാറ്റയും സെറ്റിംഗ്സും `%APPDATA%\ProTracker\` ഫോൾഡറിൽ സൂക്ഷിക്കുന്നു; അപ്‌ഡേറ്റുകളിലോ അൺഇൻസ്റ്റാളിലോ നഷ്ടപ്പെടില്ല.

## ഇൻസ്റ്റാളേഷൻ

1. [Releases പേജിൽ](https://github.com/surubyte/protracker-releases/releases/tag/v1.0.5) നിന്ന് **`ProTracker_Setup.exe`** ഡൗൺലോഡ് ചെയ്യുക.
2. **(ഓപ്ഷണൽ) SHA-256 ഹാഷ് പരിശോധിക്കുക:**

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\ProTracker_Setup.exe" -Algorithm SHA256).Hash.ToLower()
```

പ്രതീക്ഷിക്കുന്ന ഹാഷ്: `cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9`

3. `ProTracker_Setup.exe` ഡബിൾ ക്ലിക്ക് ചെയ്ത് ഇൻസ്റ്റാൾ ചെയ്യുക (Admin UAC ആവശ്യമില്ല). ആദ്യ തവണ Windows SmartScreen വന്നാൽ **More info -> Run anyway** ക്ലിക്ക് ചെയ്യാം.

## `v1.0.5` പ്രധാന മാറ്റങ്ങൾ

* Inno Setup അപ്‌ഗ്രേഡിൽ വന്ന `{comspec}` റൺടൈം എറർ പരിഹരിച്ചു (`GetShellPath()` fallback).
* ക്ലീൻ ഷട്ട്‌ഡൗൺ സിഗ്നൽ വഴി അപ്‌ഡേറ്റ് സമയത്ത് `ProTracker.exe` സുരക്ഷിതമായി ക്ലോസ് ചെയ്യാനുള്ള ഫിക്സ്.
* Frozen Windows ബിൽഡുകളിലെ `certifi` CA bundle SSL പിന്തുണയും SHA-256 വെരിഫിക്കേഷനും.

---

<a id="english"></a>
**Language:** [മലയാളം](#malayalam) | [English](#english)

# ProTracker (`by surubyte`)

**ProTracker** is a 100% local-first, privacy-focused Windows desktop app that tracks how much real time you spend per project, which files you edit, and your token/session metadata across VS Code, OpenCode, Antigravity, and Freebuff.

---

## Latest Release: `v1.0.5`

* **Version:** `1.0.5`
* **Released:** `2026-12-29`
* **Platform:** Windows 10 / 11 (64-bit)
* **Installer:** `ProTracker_Setup.exe` (26,152,942 bytes / ~24.94 MB)
* **SHA-256:** `cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9`

**[Download ProTracker v1.0.5 (ProTracker_Setup.exe)](https://github.com/surubyte/protracker-releases/releases/download/v1.0.5/ProTracker_Setup.exe)**

---

## Key Features

* **Automatic Time & File Tracking:** Aggregates project time and line deltas (`+lines / -lines`) across VS Code, OpenCode, Antigravity, and Freebuff.
* **Project & Billing Management:** Client names, tags, hourly rates (INR / USD), activity heatmap, and expandable session timelines.
* **1-Click Reports:** Export native PDF, JSON, or Markdown summaries.
* **Suru 2-Layer Theme:** Clean Dark and Light modes.
* **In-App Updater:** Privacy-first GitHub Releases updates with SHA-256 verification (`Settings -> Updates`).
* **Optional Ollama Summaries:** Local `127.0.0.1:11434` metadata-only summaries, with instant deterministic fallbacks when offline.

## Privacy & Data Safety

* **100% Local-First:** No accounts, cloud sync, or telemetry.
* **Metadata Only:** Never stores source code bodies, chat prompts, or API keys.
* **Read-Only Access:** Reads external tool databases strictly via WAL-safe read-only copies.
* **Data Persistence:** Data and settings live in `%APPDATA%\ProTracker\` and are preserved across upgrades and uninstalls.

## Installation

1. Download **`ProTracker_Setup.exe`** from the [v1.0.5 Release](https://github.com/surubyte/protracker-releases/releases/tag/v1.0.5).
2. **(Optional) Verify SHA-256:**

```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\ProTracker_Setup.exe" -Algorithm SHA256).Hash.ToLower()
```

Expected hash: `cf65390d0920d508fbd6b1d21a7968531432b672b69c264dd4bca8e94f322ee9`

3. Run `ProTracker_Setup.exe` (no Admin UAC required). If Windows SmartScreen appears on an unsigned independent build, select **More info -> Run anyway**.

## What's New in `v1.0.5`

* Fixed the Inno Setup `{comspec}` runtime error (`GetShellPath()` fallback).
* Added a clean shutdown signal so running `ProTracker.exe` exits safely during upgrades.
* Hardened `certifi` CA bundle SSL verification and SHA-256 checks for frozen Windows builds.

---

Built with care by **[@surubyte](https://github.com/surubyte)**
