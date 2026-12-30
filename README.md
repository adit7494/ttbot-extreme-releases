<p align="center">
  <img src="assets/banner.png" alt="TTBOT Extreme, a TTWars bot for Windows: auto build, auto farm, oasis raids, troop training and multi-account" width="100%">
</p>

<h1 align="center">TTBOT Extreme: the TTWars bot for Windows</h1>

<p align="center">
  <b>Your villages keep building, training and raiding while you do something else.</b><br>
  A desktop bot for TTWars with a real interface, several accounts and a very small footprint.
</p>

<p align="center">
  <a href="https://github.com/adit7494/ttbot-extreme-releases/releases/latest"><img src="https://img.shields.io/github/v/release/adit7494/ttbot-extreme-releases?label=download&color=ffb300&style=for-the-badge" alt="Download the latest TTBOT Extreme release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1b2536?style=for-the-badge" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/languages-6-00a9c0?style=for-the-badge" alt="6 languages">
</p>

<p align="center">
  <a href="#download-and-install"><b>Download</b></a> ·
  <a href="#what-it-does">Features</a> ·
  <a href="#light-on-your-pc">RAM and CPU</a> ·
  <a href="#good-to-know-before-you-start">Good to know</a> ·
  <a href="#faq">FAQ</a>
</p>

![TTBOT Extreme account dashboard with six TTWars villages, hero status and bot settings](assets/screenshots/account.png)

## Why players use it

A TTWars village never stops needing you. A building finishes at 3 a.m., the warehouse fills up, the hero sits at home and an attack is on its way. TTBOT Extreme takes over that routine and shows you everything in one window.

- **Set it once.** Queue your buildings, pick your troops, choose your raids. The bot keeps going on its own schedule.
- **See every village at a glance.** Stock, production, construction, troops and attacks, without clicking through the game.
- **Stay in charge.** Every automation has its own switch, per village or per account. You can take over the bot's browser at any time.
- **Run several accounts.** Each one has its own login, settings, proxy and browser profile.
- **Barely notice it.** The bot engine uses about 5 MB of RAM ([measured](#light-on-your-pc)).

## What it does

### Build automatically

Plan upgrades on a visual map of your village and let the queue run. When a building needs another one first, the bot builds that one first, and a step that cannot be built no longer blocks the rest of the queue.

![Village view with the building map, construction timer and bot queue](assets/screenshots/village.png)

- A build queue you can reorder, plus "upgrade all resource fields" and "upgrade all buildings"
- Building templates, also applied to newly settled villages
- Roman double queue, hero resources when stock runs short, and optional instant finish with a gold limit you set

Every village has its own automation switches, and you can copy them to your other villages.

![Automation cards: build, train troops, NPC trading, celebration, smithy and attack evade](assets/screenshots/automation.png)

### Farm and raid

Send your farm lists on a timer and skip targets that cost you troops. **Raid oases** finds oases without animals and raids them at the interval you choose. It looks at the map again before every raid and skips any oasis that has animals by then.

![Raid oases list with interval, last result and next raid for each oasis](assets/screenshots/oases.png)

![Farm lists with automatic sending and losing-target protection](assets/screenshots/farm.png)

Farm lists use the game's own farm list, which in the game requires the Gold Club.

### Train, defend and move your army

- Train troops in the barracks, stable, workshop and great buildings on a repeating schedule
- Improve troops in the smithy from a queue
- **Gather troops**: every village sends its troops to one village, to defend it or to get them out of harm's way, and **Call back** brings them home
- **Evade attacks**: troops leave shortly before the attack lands and return afterwards
- **Ask for help**: a village under attack can request defensive troops from your other villages
- Send reinforcements and catapult waves, with a chosen arrival time or on repeat

![Gather troops dialog: pick the target village and which villages send troops](assets/screenshots/gather.png)

### Keep resources moving

Let villages supply each other again and again, for example to feed the village that trains your army. Set trade routes, keep a reserve in the sending village, trade with the NPC merchant before the granary overflows, and keep celebrations running.

![Marketplace with trade routes and resources coming in from other villages](assets/screenshots/market.png)

### Look after your hero

Adventures, ointments, revival, attribute points, quests and daily rewards.

![Hero page with health, daily reward points, inventory and hero automation](assets/screenshots/hero.png)

### All villages in one table

Population, role, what is under construction, warehouse and granary fill, and attacks.

![Overview table of six villages](assets/screenshots/overview.png)

### And more

- **Map search** for new village sites (9 and 15 croppers), oases and inactive players, plus automatic settling
- **Reports and messages** inside the app
- **Human-like pacing**: working and resting hours, daily limit, random delays between clicks and tasks
- **Built-in Browser page** to watch the bot's game window and take over whenever you like
- **Windows notifications** for incoming attacks, CAPTCHAs and stopped bots, and minimize to tray
- **Add many accounts at once**, with their proxies, and test a proxy with one button

### Your language, your theme

English, Bahasa Indonesia, 日本語, 中文, Türkçe and Deutsch, in a dark or a parchment theme.

| Six languages | Parchment theme |
| --- | --- |
| ![Language menu with six languages](assets/screenshots/language.png) | ![The same village in the light parchment theme](assets/screenshots/light.png) |

<sub>Screenshots show sample data.</sub>

## Light on your PC

TTBOT Extreme is written in Rust, and its window uses the web component already built into Windows instead of shipping a browser of its own. We measured the released 0.2.0 build:

| What is running | RAM | CPU |
| --- | ---: | ---: |
| Bot engine (`ttbot-extreme.exe`) | **4.5 to 5.1 MB** | **0.01% or less** |
| App window (Microsoft Edge WebView2, part of Windows 11) | 107 to 128 MB | 0.04 to 0.17% |

| Situation | Engine | Window |
| --- | --- | --- |
| Window open, idle | 4.5 to 4.8 MB, 0.00 to 0.01% CPU | 107 to 116 MB, 0.04 to 0.06% CPU |
| Minimized | 4.5 to 4.7 MB, 0.00 to 0.01% CPU | 107 to 111 MB, 0.07 to 0.09% CPU |
| Switching pages every 2 seconds | 5.1 MB, 0.00% CPU | 128 MB, 0.17% CPU |

**Also:** about 11 MB to download, a 35 MB program file, and the first screen appears in about 0.4 seconds (when Windows has run the app before).

<details>
<summary><b>How this was measured, and what it does not include</b></summary>

- PC: AMD Ryzen 5 7500F (6 cores, 12 threads), 32 GB RAM, Windows 11.
- RAM is the private working set, the "Memory" column in Task Manager, averaged over 20 to 30 seconds. CPU is the share of the whole processor.
- Sample data: one account with six villages.
- **The bot was not working during the measurement**, so these are the app's own resting and browsing costs.
- **Google Chrome, which plays the game, is not included.** It is a full browser and uses far more memory than the app, once for every account that is online. To limit that, set how many browsers may run at the same time, and let the app close the browser while an account rests.

</details>

## Download and install

**[Get the latest version from Releases](https://github.com/adit7494/ttbot-extreme-releases/releases/latest)**

| File | For |
| --- | --- |
| `…_x64-setup.exe` | Normal installation |
| `…_x64-portable.zip` | No installation. Extract to a normal folder and open `ttbot-extreme.exe`. Your data stays in the `data` folder next to it. |

**You need:** Windows 10 or 11 (64-bit), [Google Chrome](https://www.google.com/chrome/), and the Microsoft Edge WebView2 Runtime (already part of Windows 11 and of most Windows 10 PCs).

**Windows warning:** the files are not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**, only if you downloaded the file from this page. To check a file, compare its SHA-256 with the one GitHub shows next to it on the release page:

```powershell
Get-FileHash .\TTBOT.Extreme_0.2.1_x64-setup.exe
```

### Serial key

The bot runs only with a serial key. One key covers one computer and one login email, on any TTWars server, for the period it was issued for. To ask for a key, [open an issue](https://github.com/adit7494/ttbot-extreme-releases/issues/new/choose). Never post a password or a key in an issue.

### Start in four steps

1. Open the app and add an account: server address, a name, the email you sign in to the game with, and your password.
2. Enter your serial key on the **Account** page.
3. Choose what the bot should do on the **Account** and **Village** pages.
4. Press **Start bot**, and watch the first run on the **Browser** page.

### Updates

Click the version number at the bottom left. The app shows what is new and installs the new version for you, after checking the size and SHA-256 of the file against GitHub.

![Version dialog with the list of changes](assets/screenshots/version.png)

## Your data stays with you

- Accounts, settings and history are stored on your own PC.
- Passwords are encrypted with Windows DPAPI, tied to your Windows user. They cannot be read after copying the data to another PC or user.
- No analytics and no telemetry. The app connects to your game server, to GitHub to look for updates (you can turn that off), to `api.ipify.org` only when you press **Test proxy**, and to the license server `lic.brixapp.id`.
- The license server receives your serial key, a hashed ID of your computer, your login email and the app version, when you activate and about every six hours after that. It never receives your password.
- The bot drives your installed Google Chrome with a profile of its own, separate from your everyday browsing.

## Good to know before you start

- **Bots can be against the rules of a game.** Using one may get your account restricted or banned. You decide, and you carry that risk.
- **The app is young (version 0.2.1).** Not every action has been confirmed on a live server yet, especially those that move troops, spend resources or gold, or need the Gold Club. Start small and watch the first run.
- **CAPTCHA and Cloudflare checks are never solved or bypassed.** The bot pauses and asks you to do it on the Browser page.
- **Built for TTWars.** It is not made for the official Travian servers.
- **Your PC has to stay on.** The bot runs on your computer, not in a cloud.

## FAQ

**Is there a bot for TTWars?**
Yes. TTBOT Extreme is a Windows desktop bot made for TTWars: auto building, farm lists, oasis raids, troop training, resource sending and attack evading.

**Do I need a serial key?**
Yes. From version 0.2.1 the download is open to everyone, but the bot runs only with a serial key. See [Serial key](#serial-key) and the [license](LICENSE).

**Does it work on Mac, Linux or a phone?**
No, only on Windows 10 and 11 (64-bit).

**Can I run more than one account?**
Yes. Each account has its own settings, login and browser profile, and you can set a proxy per login. Check whether your server allows more than one account before you do.

**Can it get me banned?**
It can. Random delays and resting hours make the bot slower and calmer, but they do not make it undetectable or allowed.

**Where is the source code?**
TTBOT Extreme is closed source. This repository holds the releases, this page and the license.

**Something does not work.**
[Open an issue](https://github.com/adit7494/ttbot-extreme-releases/issues/new/choose) with your app version and what happened. Never post your password, cookies or login details.

## License and disclaimer

© 2026 adit7494. All rights reserved. Use is subject to the [TTBOT Extreme License](LICENSE) and needs a serial key; redistribution, resale and modification are not allowed. Open-source components are listed in [Third-party notices](THIRD_PARTY_NOTICES.md).

TTBOT Extreme is an independent project. It is not affiliated with, endorsed by or supported by TTWars or Travian Games GmbH. Travian is a trademark of Travian Games GmbH. Game names, graphics and other game content shown in the app and in the screenshots belong to their owners.
