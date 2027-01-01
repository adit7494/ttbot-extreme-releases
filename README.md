<p align="center">
  <img src="assets/banner.png" alt="TTBOT Extreme, a TTWars desktop automation app for Windows: auto build, Natar and oasis farming, centralized troop training, and multi-account" width="100%">
</p>

<h1 align="center">TTBOT Extreme: the TTWars bot for Windows</h1>

<p align="center">
  <b>Rounds last days. Your villages shouldn't wait for you.</b><br>
  TTBOT Extreme is a TTWars bot for Windows. It builds, farms, trains and defends while you sleep, work or play something else.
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
  <a href="https://ttbot.brixapp.id"><b>Website</b></a> ·
  <a href="#download-and-install"><b>Download</b></a> ·
  <a href="https://ttbot.brixapp.id/guides">Guides</a> ·
  <a href="#key-features">Features</a> ·
  <a href="#free-trial-and-license-key">Free trial</a> ·
  <a href="#light-on-your-pc">RAM and CPU</a> ·
  <a href="#good-to-know-before-you-start">Good to know</a> ·
  <a href="#faq">FAQ</a>
</p>

![TTBOT Extreme account page with seven TTWars villages, hero status, Gold PLUS badge and license status](assets/screenshots/account.png)

## Why players use it

A TTWars village never stops needing attention. A building finishes at 3 a.m., the warehouse fills up, farm lists fall behind, troops sit idle, and an attack is on its way. TTBOT Extreme handles the routine and shows every account and village in one desktop window.

- **Available in 6 languages:** English (default), Bahasa Indonesia, 日本語, 中文, Türkçe, and Deutsch, across the UI, tray menu, notifications, logs, and changelogs.
- **Set it once.** Queue your buildings, configure centralized troop training, import Natar or oasis farms, and let the scheduler run.
- **Background farm tab.** Farm lists, farm sync, and report sync run in a separate browser tab so your main village tasks are not interrupted.
- **See every village at a glance.** Stock, production, population, construction, troops, and incoming attacks without clicking through the game.
- **Stay in control.** Every automation has its own toggle per village or per account, plus an embedded Browser page to inspect or take over at any time.
- **Run multiple accounts.** Separate login, settings, proxy, and Chrome profile per account.
- **Small footprint.** Built with Rust and Tauri, with a live CPU and RAM readout in the bottom-right status bar ([measured](#light-on-your-pc)).

## Free trial and license key

A serial key is required to run the bot. To try it, open the **License** page in the app and press **Try free for 4 hours**: the app creates the trial key by itself, once per computer and login email (version 0.3.0 or newer). The first hour has every feature, the next three the basic ones.

| Feature | Free trial | With a key |
| --- | --- | --- |
| Login, sync and the Browser page | Included | Included |
| Reports, messages and attack alerts | Included | Included |
| Building queue and instant finish | Included | Included |
| Troop training | Included | Included |
| Hero adventures and care | Included | Included |
| Daily rewards and quests | Included | Included |
| Sleep schedule and auto refresh | Included | Included |
| Farm lists and oasis raids | First hour only | Included |
| Evade, recall and reinforcements | First hour only | Included |
| Catapult | First hour only | Included |
| Wonder mode | First hour only | Included |
| Map, target search and auto settle | First hour only | Included |
| NPC, trade routes and sending resources | First hour only | Included |
| Celebrations, Smithy and Academy | First hour only | Included |

- Your settings are kept when the first hour ends.
- One key works on one PC with one TTWars login email (on any TTWars server). Accounts that use another login email need another key.
- To move a license to another PC or email yourself, once every 7 days, use [ttbot.brixapp.id/license](https://ttbot.brixapp.id/license).
- Get a key on [ttbot.brixapp.id](https://ttbot.brixapp.id/pro).

## Key features

Every feature has a [guide on the website](https://ttbot.brixapp.id/guides).

### Build automatically

Plan upgrades on a visual map of your village and let the queue run. Prerequisites are queued automatically, and a step that cannot start yet never stalls the rest of the queue.

![Village view with the building map, construction timer and bot queue](assets/screenshots/village.png)

- Reorderable build queue, plus **upgrade all resource fields** and **upgrade all buildings**
- Role-based templates (**MaxPop**, **FastExpand**, **Attacker**, **Defender**, **Farm**), bulk template apply across villages, and automatic setup for newly settled villages. Rally Point Lv 1 is built before Auto Settle when missing.
- **New village defaults:** set the automation defaults once under All villages > Automation, with 5 quick presets and copy-from-village
- Roman double queue, hero resources when stock runs short, and optional instant finish with a gold reserve limit
- **Gold PLUS detection** in the top bar and on the Account page, with build slot counts on Buildings
- Per-village automation switches with one-click copy to other villages

![Automation cards: build, train troops, NPC trading, celebration, smithy and attack evade](assets/screenshots/automation.png)

### City and World Wonder villages

- **City support:** cities are detected automatically and shown on a visual map with moat, city walls for all seven tribes, and the extra building slots 41 to 43. Non-capital cities allow resource fields up to level 12.
- **World Wonder page:** detects Wonder villages, checks storage live, alerts on construction plan changes, and tracks Natar attacks. A top-priority WW mode runs Wonder upgrades ahead of other work while you choose which task groups stay active. Layout presets (Standard, Max Storage), max-level queueing and feeder route shortcuts are included. Prohibited actions (Gold instant complete, NPC merchant, celebrations) are skipped on Wonder villages.

![City village with moat, walls and extra building slots](assets/screenshots/city.png)

![World Wonder page with Wonder progress, storage, the next Natar attack and the tasks that stay active](assets/screenshots/wonder.png)

### Farm and raid

Keep raiding on schedule across many villages. Farm lists, farm sync, and report sync run in a separate background browser tab so building and training continue.

![Raid oases list with interval, last result and next raid for each oasis](assets/screenshots/oases.png)

![Farm lists with automatic sending and losing-target protection](assets/screenshots/farm.png)

- **Natar Farm importer**: load Natar `Farm - xxx` villages from the game profile, sort closest-first, set a target limit (`50 / 100 / 200 / All`), skip coordinates that are already listed, and split into groups of 100
- **Oasis Farm importer**: scan nearby oases, filter by ownership, wild animals and bonus type, cap by count, and add into an existing list or new groups
- **Gold Club Farm Lists**: T4.6 support, automatic expansion of collapsed lists, Rally Point village selection, loss-streak skipping, and per-target toggles
- **High Priority farm mode** on its own tab with last run, next run and total runs per list, and fast sending without page reloads
- **Farm troop adjustment**: auto, add/subtract or fixed modes with reserve and max limits, and a preview before applying
- **Farm group management**: origin village, default troops, search, bulk toggle, move, copy, rename, delete, duplicate cleanup, and removal of losing targets
- **Oasis Raids (no Gold Club required)**: re-checks the map before every send and skips any oasis that gains animals or an owner. Animal-occupied oases can be searched and raided too, with attack mode, animal count filters, sorting and a map radius up to 600. **Include hero** adds the hero to oasis raids.

### Catapult page

A dedicated page (Ctrl+5) for catapult waves: search players and their villages, send waves from several origin villages at once, use interval presets (down to 1 second), and save templates. Waves run as sessions you can watch, with a P0 priority so they go ahead of other work. Random mode picks Random for both catapult targets.

![Catapult page with four jobs, their targets, intervals, troops and progress](assets/screenshots/catapult.png)

### Centralized troop training, research and warfare

Manage your army from one page without opening each village.

- **Centralized troop training** (**Military → Train troops**): apply one training template across selected villages, clone settings from any village, filter by status, role or tribe, toggle Great Barracks and Great Stable inline, or set every village individually
- **Training modes**: fixed random range, keep a stock reserve percentage, or train when storage is nearly full (with optional NPC trading). **Fast Mode** speeds up training and Marketplace sending.
- **Academy and Smithy**: automatic research and queued upgrades
- **Auto Recover** (per village): rebuilds catapult damage first, with optional instant finish and hero resources. Training settings are kept and resume at Lv 1 if military buildings were destroyed.
- **Gather troops and Call back**, **Evade attacks and Ask for help**, and reinforcements to all villages with exclusions

![Centralized troop training with per-village template and status](assets/screenshots/train.png)

![Gather troops dialog: pick the target village and which villages send troops](assets/screenshots/gather.png)

### Keep resources moving

The **Marketplace** page handles trading for all villages in one place.

- **Quick send**, **Resource Hub**, **Crop feed** and multi-village send, with filters
- **Trade routes**: top-up, fixed amount, overflow, pull and **Balance** modes that count shipments already on the way, with per-route history, next-run countdown and an Issues filter
- **Auto NPC trading** before the granary or warehouse overflows, respecting your gold reserve, plus bulk Auto-NPC
- **Celebrations across all villages**: configure small/great celebrations (and Teuton Brewery) once, including newly settled villages

![Marketplace page with trade routes, free merchants and totals](assets/screenshots/market.png)

### Look after your hero

Adventures, automatic ointments, revival, attribute weights, daily rewards, and village/general quests. Hero tasks run in the background tab.

![Hero page with health, daily reward points, inventory and hero automation](assets/screenshots/hero.png)

### All villages in one table

Compare population, role, active construction, warehouse/granary fill, culture points, troops, and incoming attacks, plus an automation toggle matrix with column bulk toggles. An animated badge marks villages that are recovering.

![Overview table of seven villages](assets/screenshots/overview.png)

### More highlights

- **Map search and auto-settle** for 9/15 croppers, oases, and inactive players. The Natar grey zone is skipped automatically.
- **Reports, messages and centralized stats** inside the app (**Activity → Results**)
- **Human-like pacing**: working and resting hours, daily online limit, and randomized click and task delays
- **Built-in Browser view** to monitor or take over the bot's Chrome window
- **Live app CPU and RAM monitor** in the bottom-right status bar
- **Windows notifications and system tray** for incoming attacks, CAPTCHAs, and status alerts
- **License page** with every login, its status and the time left
- **Bulk account importer** with per-login proxy support and one-click proxy test

![Map search for croppers, oases and inactive players](assets/screenshots/map.png)

### Your language, your theme

English, Bahasa Indonesia, 日本語, 中文, Türkçe, and Deutsch, in dark or light parchment theme.

| Six languages | Parchment theme |
| --- | --- |
| ![Language menu with six languages](assets/screenshots/language.png) | ![The same village in the light parchment theme](assets/screenshots/light.png) |

<sub>Screenshots show sample data.</sub>

## Light on your PC

TTBOT Extreme is written in Rust, and its window uses Microsoft Edge WebView2 already built into Windows instead of shipping an extra bundled Electron browser. Measured on the release build:

| What is running | Window open, idle | Minimized |
| --- | ---: | ---: |
| Bot engine (`ttbot-extreme.exe`) | **4.5 MB**, 0.0% CPU | **4.5 MB**, 0.0% CPU |
| App window (Microsoft Edge WebView2, part of Windows 11) | 117 MB, 0.2% CPU | 110 MB, 0.2% CPU |

**Also:** about 13 MB installer download, startup in about 0.4 s (warm launch), and a live **CPU / RAM** meter for `ttbot-extreme.exe` in the bottom-right status bar.

<details>
<summary><b>How this was measured, and what it does not include</b></summary>

- PC: AMD Ryzen 5 7500F (6 cores, 12 threads), 32 GB RAM, Windows 11.
- RAM is the private working set ("Memory" column in Task Manager), averaged over 20 to 30 seconds. CPU is share of the full processor.
- Sample data: one account with seven villages, bot stopped.
- **Google Chrome (which plays the game) is separate.** Set the max concurrent browser cap and sleep-close threshold to control Chrome's memory usage across accounts.

</details>

## Download and install

**[Get the latest version from Releases](https://github.com/adit7494/ttbot-extreme-releases/releases/latest)**

| File | For |
| --- | --- |
| `…_x64-setup.exe` | Standard Windows installation |
| `…_x64-portable.zip` | Portable: extract to a folder and run `ttbot-extreme.exe`. Data stays in the `data` folder beside it. |

**Requirements:** Windows 10 or 11 (64-bit), [Google Chrome](https://www.google.com/chrome/), and Microsoft Edge WebView2 Runtime (built into Windows 11 and most Windows 10 PCs).

**Windows SmartScreen notice:** binaries are not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info → Run anyway** only if downloaded from this repository. Verify file integrity against the SHA-256 hash on the release page:

```powershell
Get-FileHash .\TTBOT.Extreme_*_x64-setup.exe
```

### Start in four steps

1. Open the app and add your account (server address, nickname, login email, and password). The login must be an email address.
2. On the **License** page, press **Try free for 4 hours**, or paste your serial key and press **Activate**.
3. Configure automation on the **Account**, **Village**, **Farm**, and **Military** pages.
4. Press **Start bot**, and watch the run live on the **Browser** page.

### Updates

Click the version number at the bottom left. TTBOT Extreme shows the changelog in your language, checks file size and SHA-256 against GitHub, and installs the update.

![Version dialog with the list of changes](assets/screenshots/version.png)

## Your data and privacy

- Accounts, settings, passwords, cookies, proxies, and history stay on your PC.
- Credentials are encrypted with Windows DPAPI, bound to your Windows user profile.
- No analytics.
- Uses your installed Google Chrome with an isolated profile per account, separate from everyday browsing.

**What is sent to the license server.** To check your license, the app sends the following to the seller's license server when the trial is started or a key is activated, and about once an hour while the app is open: the license key, a hash that identifies your PC, the login email, the app version, and the game server and player name of each account that uses that email. Passwords, cookies, and proxies are never sent.

The app also asks GitHub for new versions.

## Good to know before you start

- **Respect server rules.** Automation may violate game rules and carry suspension or ban risk. Use responsibly at your own discretion.
- **Actively updated.** See [Releases](https://github.com/adit7494/ttbot-extreme-releases/releases). Start small and watch the first run on the Browser page, especially when moving troops or spending resources/gold.
- **CAPTCHA and Cloudflare checks are never bypassed.** The bot pauses and notifies you to handle them directly on the Browser page.
- **Protected players.** The license server also gives the app a short list of protected players kept by the seller. The bot does not attack or raid players on it.
- **Offline grace period.** After a license was verified, the bot keeps working for up to 72 hours without a connection to the license server.
- **Built for TTWars.** Not designed for official Travian servers.
- **Runs locally.** Keep your PC powered on while automation is running.

## FAQ

**Can I try it first?**
Yes. There is a free 4-hour trial, once per PC and login email, with every feature in the first hour. See [Free trial and license key](#free-trial-and-license-key).

**Can I move my license to another PC?**
Yes. You can move a license to another PC or login email yourself, once every 7 days, at [ttbot.brixapp.id/license](https://ttbot.brixapp.id/license).

**What happens when my key runs out?**
The bot stops at its next task. Your accounts, settings, and history stay. Renewing keeps the same key.

**What languages does TTBOT Extreme support?**
Six languages: English (default), Bahasa Indonesia, 日本語, 中文, Türkçe, and Deutsch.

**Does it work on Mac, Linux, or mobile?**
No. Windows 10 and 11 (64-bit) only.

**Can I run more than one account?**
Yes. Each account has its own settings, login, browser profile, and optional proxy. A key covers one login email, so accounts with another login email need another key. Check your server rules before running multiple accounts.

**Can it get me banned?**
Yes, automation can always trigger detection or rule enforcement. Human-like delays and resting schedules make pacing calmer, not immune to bans.

**Where is the source code?**
TTBOT Extreme is closed source. This repository hosts official releases, documentation, and the license.

**Found a bug or have a suggestion?**
[Open an issue](https://github.com/adit7494/ttbot-extreme-releases/issues/new/choose) with your app version and steps to reproduce. Never post passwords, cookies, or login details, and never post your serial key in an issue.

## License and disclaimer

© 2026 adit7494. All rights reserved. Use is governed by the [TTBOT Extreme License](LICENSE); redistribution, resale, and modification are not permitted. Open-source components are listed in [Third-party notices](THIRD_PARTY_NOTICES.md).

TTBOT Extreme is an independent project and is not affiliated with, endorsed by, or supported by TTWars or Travian Games GmbH. Travian is a trademark of Travian Games GmbH. Game names, graphics, and other game content shown in the app and screenshots belong to their respective owners.
