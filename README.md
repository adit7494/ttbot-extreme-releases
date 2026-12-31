<p align="center">
  <img src="assets/banner.png" alt="TTBOT Extreme, a TTWars desktop automation app for Windows: auto build, Natar and oasis farming, centralized troop training, and multi-account" width="100%">
</p>

<h1 align="center">TTBOT Extreme: the TTWars bot for Windows</h1>

<p align="center">
  <b>Your villages keep building, training and raiding while you do something else.</b><br>
  A modern multi-account desktop automation app for TTWars with a fast native interface and minimal footprint.
</p>

<p align="center">
  <b>Languages:</b> English · Bahasa Indonesia · 日本語 · 中文 · Türkçe · Deutsch
</p>

<p align="center">
  <a href="https://github.com/adit7494/ttbot-extreme-releases/releases/latest"><img src="https://img.shields.io/github/v/release/adit7494/ttbot-extreme-releases?label=download&color=ffb300&style=for-the-badge" alt="Download the latest TTBOT Extreme release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1b2536?style=for-the-badge" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/languages-6-00a9c0?style=for-the-badge" alt="6 languages: English, Indonesian, Japanese, Chinese, Turkish, German">
  <img src="https://img.shields.io/badge/multi--account-ready-2e7d32?style=for-the-badge" alt="Multi-account ready">
</p>

<p align="center">
  <a href="#download-and-install"><b>Download</b></a> ·
  <a href="#key-features">Features</a> ·
  <a href="#light-on-your-pc">RAM and CPU</a> ·
  <a href="#good-to-know-before-you-start">Good to know</a> ·
  <a href="#faq">FAQ</a>
</p>

![TTBOT Extreme account dashboard with six TTWars villages, hero status and bot settings](assets/screenshots/account.png)

## Why players use it

A TTWars village never stops needing attention. A building finishes at 3 a.m., the warehouse fills up, farm lists fall behind, troops sit idle, and an attack is on its way. TTBOT Extreme handles the routine and shows every account and village in one clean desktop window.

- **Available in 6 languages:** English (default), Bahasa Indonesia, 日本語, 中文, Türkçe, and Deutsch — across the UI, tray menu, notifications, logs, and changelogs.
- **Set it once.** Queue your buildings, configure centralized troop training, import Natar or oasis farms, and let the scheduler run automatically.
- **Background farm tab.** Farm lists, farm sync, and reports/messages sync run in a dedicated background browser tab so your main village tasks are never interrupted.
- **See every village at a glance.** Stock, production, population, construction, troops, and incoming attacks without clicking through the game.
- **Stay in control.** Every automation has its own toggle per village or per account, plus an embedded Browser page to inspect or take over anytime.
- **Run multiple accounts.** Separate login, settings, proxy, and Chrome profile per account.
- **Ultra-light footprint.** Powered by Rust + Tauri with a live CPU and RAM readout in the bottom-right status bar ([measured](#light-on-your-pc)).

## Key features

### Build automatically

Plan upgrades on a visual map of your village and let the queue run. Prerequisites are queued automatically, and a step that cannot start yet never stalls the rest of the queue.

![Village view with the building map, construction timer and bot queue](assets/screenshots/village.png)

- Reorderable build queue, plus **upgrade all resource fields** and **upgrade all buildings**
- Role-based templates (including **MaxPop**, **FastExpand**, **Attacker**, **Defender**, and **Farm**), bulk template apply across villages, and automatic setup for newly settled villages
- Roman double queue, hero resources when stock runs short, and optional instant finish with a gold reserve limit
- Per-village automation switches with one-click copy to other villages

![Automation cards: build, train troops, NPC trading, celebration, smithy and attack evade](assets/screenshots/automation.png)

### Farm and raid (with background tab execution)

Keep raiding on schedule even across dozens of villages. Gold Club farm lists, farm syncing, and report syncing run in a separate background browser tab so building and training continue uninterrupted.

![Raid oases list with interval, last result and next raid for each oasis](assets/screenshots/oases.png)

![Farm lists with automatic sending and losing-target protection](assets/screenshots/farm.png)

- **Natar Farm importer**: load Natar `Farm - xxx` villages from the game profile, sort closest-first, set a target limit (`50 / 100 / 200 / All`) to split cleanly across villages, skip already-listed coordinates automatically, and split into groups of 100
- **Oasis Farm importer**: scan nearby oases, filter instantly by ownership (all / unowned / owned), wild animals (all / empty / has animals), and bonus type, cap by count, and add into an existing list or new chunked groups
- **Gold Club Farm Lists**: full T4.6 DOM support, automatic collapsed-list expansion, Rally Point village selection, loss-streak skipping, and per-target toggles
- **Oasis Raids (no Gold Club required)**: finds empty oases, re-checks the map before every send, and skips any oasis that gains animals or an owner

### Centralized troop training, research & warfare

Manage your entire army from one page without opening each village one by one.

- **Centralized troop training** (**Military → Train troops**): apply one training template across selected villages, clone settings from any village, filter by status/role/tribe, toggle Great Barracks & Great Stable inline, or customize every village individually
- **Flexible training modes**: fixed random range, keep a stock reserve percentage, or train when storage approaches full (with optional NPC trading)
- **Academy & Smithy**: automatic Academy troop research and queued Smithy upgrades with inline toggles
- **Gather troops & Call back**: rally troops from multiple villages to defend or move them to safety, then recall with one click
- **Evade attacks & Ask for help**: send troops out before impact and optionally request defensive reinforcements from your other villages
- **Reinforcements & catapult waves**: timed arrivals or repeating schedules

![Gather troops dialog: pick the target village and which villages send troops](assets/screenshots/gather.png)

### Keep resources moving

Keep your economy balanced automatically across every village.

- **Trade routes & multi-village send**: top-up, fixed amount, overflow, and resource pull requests
- **Auto NPC trading**: exchange before the granary or warehouse overflows, respecting your gold reserve
- **Celebrations across all villages**: configure small/great celebrations (and Teuton Brewery) once for every village, including newly settled ones

![Marketplace with trade routes and resources coming in from other villages](assets/screenshots/market.png)

### Look after your hero

Adventures, automatic ointments, revival, attribute weights, daily rewards, and village/general quests.

![Hero page with health, daily reward points, inventory and hero automation](assets/screenshots/hero.png)

### All villages in one table

Compare population, role, active construction, warehouse/granary fill, culture points, troops, and incoming attacks — plus a full automation toggle matrix with column bulk toggles.

![Overview table of six villages](assets/screenshots/overview.png)

### More highlights

- **Map search & auto-settle** for 9/15 croppers, oases, and inactive players
- **Reports, messages & centralized stats** inside the app (**Activity → Results**)
- **Human-like pacing**: working and resting hours, daily online limit, and randomized click/task delays
- **Built-in Browser view** to monitor or take over the bot's Chrome window anytime
- **Live app CPU & RAM monitor** in the bottom-right status bar (updates every second)
- **Windows notifications & system tray** for incoming attacks, CAPTCHAs, and status alerts
- **Bulk account importer** with per-login proxy support and one-click proxy test

### Your language, your theme

English, Bahasa Indonesia, 日本語, 中文, Türkçe, and Deutsch — in dark or light parchment theme.

| Six languages | Parchment theme |
| --- | --- |
| ![Language menu with six languages](assets/screenshots/language.png) | ![The same village in the light parchment theme](assets/screenshots/light.png) |

<sub>Screenshots show sample data.</sub>

## Light on your PC

TTBOT Extreme is written in Rust, and its window uses Microsoft Edge WebView2 already built into Windows instead of shipping an extra bundled Electron browser. Measured on the release build:

| What is running | RAM | CPU |
| --- | ---: | ---: |
| Bot engine (`ttbot-extreme.exe`) | **4.5 to 5.1 MB** | **0.01% or less** |
| App window (Microsoft Edge WebView2, part of Windows 11) | 107 to 128 MB | 0.04 to 0.17% |

| Situation | Engine | Window |
| --- | --- | --- |
| Window open, idle | 4.5 to 4.8 MB, 0.00 to 0.01% CPU | 107 to 116 MB, 0.04 to 0.06% CPU |
| Minimized | 4.5 to 4.7 MB, 0.00 to 0.01% CPU | 107 to 111 MB, 0.07 to 0.09% CPU |
| Switching pages every 2 seconds | 5.1 MB, 0.00% CPU | 128 MB, 0.17% CPU |

**Also:** about 11 MB installer download, fast startup (~0.4 s warm launch), and a live **CPU / RAM** meter for `ttbot-extreme.exe` right in the bottom-right status bar.

<details>
<summary><b>How this was measured, and what it does not include</b></summary>

- PC: AMD Ryzen 5 7500F (6 cores, 12 threads), 32 GB RAM, Windows 11.
- RAM is the private working set ("Memory" column in Task Manager), averaged over 20 to 30 seconds. CPU is share of the full processor.
- Sample data: one account with six villages, resting/browsing state.
- **Google Chrome (which plays the game) is separate.** Set the max concurrent browser cap and sleep-close threshold to control Chrome's memory usage across accounts.

</details>

## Download and install

**[Get the latest version from Releases](https://github.com/adit7494/ttbot-extreme-releases/releases/latest)**

| File | For |
| --- | --- |
| `…_x64-setup.exe` | Standard Windows installation |
| `…_x64-portable.zip` | Portable — extract to a folder and run `ttbot-extreme.exe`. Data stays in the `data` folder beside it. |

**Requirements:** Windows 10 or 11 (64-bit), [Google Chrome](https://www.google.com/chrome/), and Microsoft Edge WebView2 Runtime (built into Windows 11 and most Windows 10 PCs).

**Windows SmartScreen notice:** binaries are not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info → Run anyway** only if downloaded from this repository. Verify file integrity against the SHA-256 hash on the release page:

```powershell
Get-FileHash .\TTBOT.Extreme_0.2.7_x64-setup.exe
```

### Start in three steps

1. Open the app and add your account (server address, nickname, login email, and password).
2. Configure automation on the **Account**, **Village**, **Farm**, and **Military** pages.
3. Press **Start bot**, and watch the run live on the **Browser** page.

### Updates

Click the version number at the bottom left. TTBOT Extreme displays the changelog in your language, checks file size and SHA-256 against GitHub, and installs the update smoothly.

![Version dialog with the list of changes](assets/screenshots/version.png)

## Your data stays with you

- Accounts, settings, and history stay locally on your PC.
- Credentials are encrypted with Windows DPAPI, bound to your Windows user profile.
- Zero analytics and zero telemetry.
- Uses your installed Google Chrome with an isolated profile per account, separate from everyday browsing.

## Good to know before you start

- **Respect server rules.** Automation may violate game rules and carry suspension or ban risk. Use responsibly at your own discretion.
- **Actively updated (`v0.2.7`).** Start small and watch the first run on the Browser page, especially when moving troops or spending resources/gold.
- **CAPTCHA and Cloudflare checks are never bypassed.** The bot pauses and notifies you to handle them directly on the Browser page.
- **Built for TTWars.** Not designed for official Travian servers.
- **Runs locally.** Keep your PC powered on while automation is running.

## FAQ

**What languages does TTBOT Extreme support?**
Six languages: English (default), Bahasa Indonesia, 日本語, 中文, Türkçe, and Deutsch.

**Does it work on Mac, Linux, or mobile?**
No — Windows 10 and 11 (64-bit) only.

**Can I run more than one account?**
Yes. Each account has its own settings, login, browser profile, and optional proxy. Check your server rules before running multiple accounts.

**Can it get me banned?**
Yes, automation can always trigger detection or rule enforcement. Human-like delays and resting schedules make pacing calmer, not immune to bans.

**Where is the source code?**
TTBOT Extreme is closed source. This repository hosts official releases, documentation, and the license.

**Found a bug or have a suggestion?**
[Open an issue](https://github.com/adit7494/ttbot-extreme-releases/issues/new/choose) with your app version and steps to reproduce. Never post passwords, cookies, or login details.

## License and disclaimer

© 2026 adit7494. All rights reserved. Use is governed by the [TTBOT Extreme License](LICENSE); redistribution, resale, and modification are not permitted. Open-source components are listed in [Third-party notices](THIRD_PARTY_NOTICES.md).

TTBOT Extreme is an independent project and is not affiliated with, endorsed by, or supported by TTWars or Travian Games GmbH. Travian is a trademark of Travian Games GmbH. Game names, graphics, and other game content shown in the app and screenshots belong to their respective owners.
