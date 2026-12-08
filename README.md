<p align="center">
  <img src="assets/icon.png" width="128" alt="Conversio icon">
</p>

<h1 align="center">Conversio</h1>

<p align="center">
  <b>Windows games from Steam on your Mac</b><br>
  Free. No Windows, no virtual machine, no subscription · by <a href="https://github.com/theoron-apps">Theoron</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/theoron-apps/Conversio?include_prereleases&style=flat-square&label=version&color=128AD8" alt="version"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/theoron-apps/Conversio/total?style=flat-square&label=downloads&color=30D158&logo=github&logoColor=white" alt="downloads"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B-1C1C1E?style=flat-square&logo=apple&logoColor=white" alt="macOS 15+">
  <img src="https://img.shields.io/badge/Apple%20silicon-M1%2B-1C1C1E?style=flat-square" alt="Apple silicon">
  <a href="https://t.me/TheoronApps"><img src="https://img.shields.io/badge/news-@TheoronApps-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://theoron.app/en/conversio"><img src="https://img.shields.io/badge/website-theoron.app-1C1C1E?style=flat-square&logo=safari&logoColor=white" alt="theoron.app"></a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Mac-0A84FF?style=for-the-badge&logo=apple&logoColor=white" height="40" alt="Download for Mac"></a>
</p>

<p align="center">
  English · <a href="README.ru.md">Русский</a> · <a href="README.uk.md">Українська</a>
</p>

<p align="center">
  <img src="assets/hero-en.jpg" width="900" alt="The Conversio game library on a MacBook">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#a-look-inside">A look inside</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#games">Games</a> ·
  <a href="#installation-in-detail">Installation</a> ·
  <a href="#using-conversio">Using Conversio</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#questions">Questions</a> ·
  <a href="#guides">Guides</a>
</p>

> [!IMPORTANT]
> **Conversio is in open beta.** The app is still taking shape, so some things may not work as expected yet. It is provided “as is”, without warranty of any kind, and the developer is not liable for any problems that may arise from its use.
>
> You can help it grow: if something breaks or behaves oddly, please [report it in Issues](../../issues/new/choose). Every report makes the next release better — thank you for testing!

---

Conversio runs the Windows version of Steam and your Windows games on a Mac with Apple silicon — like CrossOver, but **free**. It sets everything up with one button, keeps your games on a wall of Steam covers, picks the right graphics for every game and lets you tune each one separately.

## Quick start

<p align="center">
  <img src="assets/steps-en.jpg" width="900" alt="Three steps: download, install everything, play">
</p>

1. **Download** `Conversio-<version>.dmg` from [Releases](../../releases/latest), open it and drag **Conversio** into **Applications**.
2. **Open Conversio and click Install Everything.** It installs Rosetta 2 (macOS asks for your password), downloads Wine (about 300 MB) and DXVK, creates a bottle and puts Steam into it.
3. **Sign in to Steam, install a game and press Play.** The game shows up in Conversio as soon as Steam finishes downloading it.

You need a Mac with Apple silicon (M1 or later), macOS 15 Sequoia or later, and about 2 GB of free space plus room for your games.

> [!IMPORTANT]
> **The first time you open it,** macOS says it can't verify the developer: Conversio isn't signed with a paid Apple Developer ID yet. Click **Done**, open **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway**. You do this once.

> [!TIP]
> One command in Terminal does the same: `xattr -dr com.apple.quarantine /Applications/Conversio.app`

## A look inside

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/stage-en.webp" alt="A game page in Conversio"><br>
      <b>A page for every game</b><br>
      Steam art, the graphics it runs on, size on disk and one Play button.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screens/game-en.webp" alt="Game settings in Conversio"><br>
      <b>Settings for every game</b><br>
      Launch mode, graphics, an FPS limit and Metal HUD — without touching other games.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/setup-en.webp" alt="The Conversio welcome screen"><br>
      <b>One-click setup</b><br>
      Everything the games need, downloaded and installed for you.
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/screens/menubar-en.webp" width="300" alt="The Conversio menu bar panel"><br>
      <b>Downloads in the menu bar</b><br>
      Speed, time left and running games, without opening the window.
    </td>
  </tr>
</table>

## Features

<p align="center">
  <img src="assets/features-en.jpg" width="900" alt="Conversio features">
</p>

- **One-click setup** — Rosetta 2, Wine, DXVK and Steam for Windows, downloaded and installed for you.
- **Your Steam library** — installed games appear by themselves, with Steam covers, search and recently played games.
- **Automatic graphics** — Conversio picks D3DMetal or DXVK for each game. If a game fails to start, it retries with the other one and remembers what worked.
- **Settings for every game** — graphics, Metal HUD with FPS, an FPS limit, low latency, launch arguments and environment variables.
- **Game profiles** — GTA V Enhanced and Legacy, Euro Truck Simulator 2, American Truck Simulator, Hearts of Iron IV and Dota 2 set themselves up the first time they appear.
- **DirectX 12** — since 2.4 Conversio installs Apple's D3DMetal by itself, and DirectX 11 and 12 games run on Metal.
- **Looks after your game** — warns when screen recording or low memory slows a game down, keeps the Mac awake while you play or download, and shows downloads in the menu bar.
- **Bottles and other programs** — separate Windows installations, like in CrossOver; run any `.exe`, `.msi` or `.bat`, not only Steam games.

In English, Ukrainian and Russian.

<p align="center">
  <img src="assets/demo.gif" width="800" alt="Conversio: the wall of covers, a game page, and a game starting through D3DMetal">
</p>

## How it works

Windows games don't run on macOS by themselves. Conversio puts a few free layers in between:

<p align="center">
  <img src="assets/how-en.jpg" width="900" alt="A Windows game goes through Wine, then D3DMetal or DXVK, to Metal">
</p>

| Layer | What it does | Where it comes from |
|---|---|---|
| **Wine** | Runs Windows programs: translates Windows calls into macOS ones | Our own builds of CrossOver's open-source Wine: [conversio-wine](https://github.com/theoron-apps/conversio-wine) |
| **DXVK** | Translates DirectX 9–11 into Vulkan, and MoltenVK turns it into Metal | [DXVK-macOS](https://github.com/Gcenx/DXVK-macOS) |
| **D3DMetal** *(optional)* | Apple's own translation of DirectX 11 and 12 into Metal | Apple's free [Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/); since 2.4 Conversio downloads it by itself |
| **Rosetta 2** | Runs Intel code on Apple silicon | Built into macOS |

Nothing has to be bought. Wine, DXVK and, since 2.4, D3DMetal are downloaded automatically. Apple's license allows D3DMetal to be shared for non-commercial use, so Conversio takes it from its own GitHub — no Apple ID needed. In 2.3 and earlier you download it yourself with a regular Apple ID — [the guide](docs/guides/d3dmetal.md) takes two minutes.

## Games

Whether a game works depends on the game:

- **Usually work:** most DirectX 9–12 single-player games and many indie games.
- **Often don't work:** games with kernel-level anti-cheat (some EasyAntiCheat, BattlEye, Vanguard, Ricochet setups), and games that need AVX2 instructions Rosetta 2 can't translate on older macOS versions.

Checked on a MacBook Pro with M5 Pro, macOS 26:

| Game | Status | Notes |
|---|---|---|
| GTA V Enhanced | ✅ Works | Story mode, 85–120 FPS at 1728×1117. Needs D3DMetal from Game Porting Toolkit 4.0 beta 3 or later — [guide and settings](docs/guides/gta-v-enhanced.md) |
| GTA V Legacy | ✅ Works | Story mode, borderless window |
| Euro Truck Simulator 2 | ✅ Works | D3DMetal |
| The Stanley Parable: Ultra Deluxe | ✅ Works | D3DMetal |
| R.E.P.O. | ✅ Works | D3DMetal |
| Age of History 3 | ✅ Works | |
| Dota 2 | ✅ Works | Audio set up by the game profile |
| Not For Broadcast | ✅ Works | Use the borderless window: exclusive fullscreen is cropped |
| City Car Driving | ✅ Works | 32-bit, DXVK is chosen automatically |
| Hearts of Iron IV | ⚠️ Works without the launcher | The Paradox Launcher stays blank, so Conversio starts the game directly |

Found a game that works or doesn't? [Open a game report](../../issues/new/choose) — it helps everyone.

## Questions

<details>
<summary><b>Is it really free?</b></summary>
<br>
Yes. Conversio, Wine, DXVK and Apple's D3DMetal are all free, and since 2.4 Conversio downloads D3DMetal for you, without an Apple ID. You play the games you already own on Steam.
</details>

<details>
<summary><b>Do I need Windows or a virtual machine?</b></summary>
<br>
No. Games run as ordinary Mac processes: Wine translates Windows calls and D3DMetal or DXVK translate DirectX into Metal. There is no Windows license and no second system to keep running.
</details>

<details>
<summary><b>How is it different from CrossOver?</b></summary>
<br>
CrossOver is a paid product with official support and a much wider range of Windows software. Conversio is free and focused on one thing — Steam games — and uses Wine built from CrossOver's open-source code.
</details>

<details>
<summary><b>Does multiplayer work?</b></summary>
<br>
Where the game's anti-cheat allows it. Dota 2 works; GTA Online doesn't, because BattlEye needs a Windows kernel driver. Games with kernel-level anti-cheat usually don't start at all.
</details>

<details>
<summary><b>Is my Steam account safe?</b></summary>
<br>
You sign in inside the genuine Windows Steam client. Conversio never sees your password and has no servers of its own — see <a href="#privacy">Privacy</a>.
</details>

<details>
<summary><b>Why does macOS warn me on the first launch?</b></summary>
<br>
The app isn't signed with a paid Apple Developer ID yet, so macOS asks you to confirm the first launch once. The steps are in <a href="#quick-start">Quick start</a>.
</details>

<details>
<summary><b>Does it work on an Intel Mac?</b></summary>
<br>
No. Conversio needs Apple silicon (M1 or later) and macOS 15 or later.
</details>

<details>
<summary><b>Can I run programs that aren't on Steam?</b></summary>
<br>
Yes. Open any <code>.exe</code>, <code>.msi</code> or <code>.bat</code> with Conversio, or add a program to the library from a bottle's page.
</details>

<details>
<summary><b>A game doesn't start. What now?</b></summary>
<br>
Right-click its cover and choose <b>Why Won't It Start?…</b> — Conversio shows what it found. Then try the other graphics (D3DMetal ↔ DXVK) or the other launch mode. More in <a href="#troubleshooting">Troubleshooting</a>.
</details>

## Guides

Step by step, in English and Russian:

- **[Install](docs/guides/install.md)** — from the DMG to the first game
- **[D3DMetal for DirectX 12](docs/guides/d3dmetal.md)** — installed by itself since 2.4; how to take a newer version from Apple
- **[GTA V Enhanced](docs/guides/gta-v-enhanced.md)** — first launch and tested graphics settings
- **[Troubleshooting](docs/guides/troubleshooting.md)** — when a game doesn't start or runs slowly

## Installation in detail

Everything that happens from the download to your first game, and how long it takes. Usually 10–15 minutes plus the game's own download.

**You need:** a Mac with Apple silicon (M1 or later), macOS 15 Sequoia or later, about 2 GB of free space plus room for games, and a Steam account. Administrator rights are needed once, for Rosetta 2.

### 1. Download and open Conversio

1. Download `Conversio-<version>.dmg` from [Releases](../../releases/latest) and open it.
2. Drag **Conversio** onto the **Applications** folder in the DMG window.
3. Open Conversio from Applications. macOS says “Conversio” wasn't opened — click **Done**, then go to **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway**. You do this once; after that Conversio opens normally.

### 2. Install Everything

On the welcome screen, click **Install Everything**. Conversio installs whatever is missing, one step at a time — finished steps are skipped:

| Step | What happens | How long |
|---|---|---|
| **Rosetta 2** | macOS asks for an administrator password and installs Apple's translator for Intel apps | 1–2 minutes |
| **Wine** | Our Wine build downloads from GitHub, about 300 MB | 1–5 minutes |
| **DXVK** | The DirectX 9–11 to Metal translation downloads | under a minute |
| **D3DMetal** *(since 2.4)* | Apple's DirectX 11–12 to Metal translation downloads from Conversio's GitHub, about 17 MB | under a minute |
| **A bottle with Steam** | A “Windows” is created in Conversio's folder and Steam for Windows is installed into it | 1–3 minutes |

Progress shows at the bottom of the window. Since version 2.1 the current step also says what is happening, and if it takes too long, “Not working?” tips open by themselves.

If something stops with an error, just click **Install Everything** again — Conversio picks up where it left off.

### 3. Steam's first start and signing in

After installing, Steam downloads its own files once (a few hundred megabytes) and then shows the **Sign in to Steam** window by itself. This usually takes a minute or two.

- Sign in with your account. The quickest way is the QR code in the Steam mobile app — no password to type.
- The Steam Guard code arrives in the Steam mobile app or in your account's email.
- You type your password only into Steam itself. Conversio never sees it.

Steam's window may open on another desktop or behind other windows — click **Open Steam** in Conversio and it comes to the front.

### 4. Your first game

1. In the Steam library, pick a game and click **Install**. Keep the default folder — that is Steam inside Conversio's bottle.
2. The game appears in Conversio as soon as Steam starts downloading it; the download also shows in the menu bar.
3. When it's done, open the game in Conversio and click **Play**.

The first launch of every game is usually slower and may stutter: Metal is compiling shaders. From the second launch on they come from the cache.

### 5. D3DMetal for DirectX 12

Many newer DirectX 12 games need Apple's D3DMetal. Since 2.4 **Install Everything** sets it up by itself, and if it's missing, **Settings → Engine** has a **Download** button. Apple's site is only needed in Conversio 2.3 and earlier, or for a version newer than the one Conversio ships (4.0 beta 3):

1. In Conversio, click **Download from Apple** — on the welcome screen or in **Settings → Engine**. Apple's download page opens.
2. Sign in with a regular Apple ID and click **Download** next to the newest **Evaluation environment for Windows games** (4.0 beta 3 or later for GTA V Enhanced and other new games).
3. Conversio notices the file in Downloads and imports it. If macOS shows Apple's license, click **Agree**.

If Steam is open at that moment, Conversio 2.1 and later offers to close it for the import and opens it again afterwards. Details are in the [D3DMetal guide](docs/guides/d3dmetal.md).

## Using Conversio

### Library

- **The cover wall** shows every Steam game in the bottle. **Enter** opens the game you played last; search is below it.
- **A game's page** has art from Steam, the graphics in use, the size on disk and a **Play** button. The **…** menu holds the game settings, “Why Won't It Start?…”, “Show in Finder”, the Steam store page and uninstalling.
- **Programs** lists everything not from Steam: installed programs and `.exe` files you added yourself.
- **Recent** shows what you played last.

### Playing and stopping

- **Play** starts the game through Steam, the way Windows does. Steam opens by itself if it isn't running yet.
- While a game runs, the bottom of the window and the menu bar show how long you've been playing, with a **Stop** button. **Force Quit Game** in the game's menu force-quits a game that hangs.
- If a game has its own settings and Steam is already running with others, Conversio offers to restart Steam — it takes a few seconds.
- If Steam asks a question before launching (for example, the game is running on another computer), Conversio tells you to answer it in Steam's window.
- When you quit Conversio it can close Steam, keep it running or ask each time — **Settings → General → Steam when Conversio quits**.

### Graphics

For each game Conversio translates DirectX to Metal in one of these ways:

| Option | What it's for |
|---|---|
| **Automatic** *(default)* | Conversio checks the game's DirectX version and bitness and picks for you. If the game closes within seconds, it tries the other option and remembers the one that works |
| **D3DMetal** | DirectX 11 and 12, 64-bit games. Installed with everything else since 2.4 (earlier: imported from the Game Porting Toolkit) |
| **DXVK** | DirectX 9–11, including 32-bit games |
| **DXMT** *(experimental)* | DirectX 10–11 straight to Metal. Downloaded in **Settings → Engine**, chosen only by hand |
| **Same as bottle** | Whatever the bottle uses |

Switch graphics when a game doesn't start, shows a black screen or renders with glitches.

### Menu bar and notices

- The menu bar icon shows Steam downloads, running games and Steam itself without opening the window. Turn it on in **Settings → General → Menu bar icon**; with it, Conversio keeps running after you close the window.
- Your Mac doesn't go to sleep while a game runs or a download is in progress.
- Conversio warns you when screen recording, low memory or Low Power Mode slows a game down.

### Engine

**Settings → Engine** lists Rosetta 2, Wine, DXVK, DXMT and D3DMetal: what's installed, and buttons to update, download, import or remove. The engine can't be updated while Steam or games are running; since 2.1 Conversio offers to close them for you.

<details>
<summary><b>Launch modes</b></summary>
<br>

Each game can start in one of two ways — pick it in **Game Settings** (right-click the cover):

| Mode | How it works | When to use it |
|---|---|---|
| **Through Steam** *(default)* | Conversio asks Steam to start the game, just like on Windows | Most games, especially ones with launchers and DRM |
| **Directly** | Steam runs in the background and Conversio starts the game's `.exe` itself | When the game's own settings need to apply without restarting Steam |

Games started through Steam inherit Steam's settings. If a game has its own settings and Steam is already running with different ones, Conversio offers to restart Steam.

</details>

<details>
<summary><b>Game settings</b></summary>
<br>

| Setting | What it does |
|---|---|
| Graphics | **Automatic**, **D3DMetal** (when installed), **DXVK**, **DXMT** (when downloaded) or the bottle's choice |
| DLSS on MetalFX | Apple's upscaling for games that support DLSS — D3DMetal only |
| DXVK async shaders | Less stutter while shaders compile |
| Metal HUD | FPS, frame time and GPU load on top of the game |
| Low latency | One frame in flight and no VSync — DXVK only |
| FPS limit | 30, 60, 90, 117 or 120 — works with D3DMetal and DXVK |
| Launch arguments | For example `-dx11` or `-windowed` |
| Environment variables | `KEY=value`, one per line |

Sync (**MSync**) and Retina mode are set for the whole bottle, on the bottle's page.

</details>

<details>
<summary><b>Bottles</b></summary>
<br>

A bottle is a separate Windows: its own C: drive, registry, installed programs and settings. One bottle with Steam is enough for most people. Create another one (**File → New Bottle…**) when a game needs a different Windows version or settings that would break other games.

A bottle's page opens Steam, runs any Windows installer or program, adds a program to the library, shows drive C: in Finder, opens Wine settings, the registry or the task manager, and stops everything running in the bottle.

</details>

<details>
<summary><b>Updates</b></summary>
<br>

Conversio checks for a new version at every launch and every six hours. When one is out, it offers to **Download** it, remind you **Later** or **Skip** that version. Open the new DMG and replace the app in Applications — bottles, games and settings stay, and Conversio shows what's new.

Turn the check off or check by hand in **Settings → About → Updates**. The engine updates separately in **Settings → Engine**.

</details>

<details>
<summary><b>Where things live</b></summary>
<br>

| What | Where |
|---|---|
| Engine (Wine, DXVK, DXMT, D3DMetal) | `~/Library/Application Support/Conversio/Engine` |
| Bottles with games and saves | `~/Library/Application Support/Conversio/Bottles` |
| Logs | `~/Library/Logs/Conversio` |
| Covers | `~/Library/Caches/Conversio` |

</details>

<details>
<summary><b>Uninstalling</b></summary>
<br>

Quit Conversio, delete it from Applications and, if you want to remove games and saves too, delete `~/Library/Application Support/Conversio`.

</details>

## Troubleshooting

Find what you're seeing and try the tips in order. Nothing helped? [Tell us](#reporting-a-problem).

### Conversio won't open

- **“Conversio” wasn't opened / the developer can't be verified.** Click **Done**, then **System Settings → Privacy & Security → Open Anyway**. Or run `xattr -dr com.apple.quarantine /Applications/Conversio.app` in Terminal.
- **“The app is damaged.”** Run the same Terminal command. If that doesn't help, download the DMG again — it may be incomplete.
- **It quits right after launch.** Update to the latest version: 1.6 crashed on the first launch on a new Mac; 2.0 fixes it.

### Installation

- **Rosetta won't install.** It needs the Mac's administrator password and internet. Without admin rights, ask the Mac's owner to run `softwareupdate --install-rosetta --agree-to-license` in Terminal.
- **The Wine or DXVK download is stuck or fails.** Check your internet, VPN and traffic filters: `github.com` must be reachable. Then click **Install Everything** again.
- **“The command “wine” did not respond in time” while creating the bottle.** Click **Install Everything** again. If it repeats, update Conversio: 2.0 waits longer for the first Windows setup.
- **Steam says “Failed to load steamui.dll”.** Close the error and open Steam from Conversio again: it finishes downloading its files. If the error stays, update Conversio to 2.0 or later.

### Steam

- **The sign-in window isn't visible.** Click **Open Steam** in Conversio — the window comes to the front. Check other desktops and Mission Control.
- **Steam's window is empty, white or black.** Quit Steam (**Quit Steam** on the bottle's page) and open it again.
- **Steam says it has no connection or asks for activation.** Check your internet and VPN; Steam must reach Valve's servers.
- **A game waits and doesn't start.** Steam may be asking something in its own window — for example, that your account is already playing on another computer. Open Steam's window and answer.
- **A game isn't in Conversio.** Install it in the Steam that Conversio opens, into the default folder. Games from Steam for Mac don't show up here.

### D3DMetal

- **D3DMetal didn't download during Install Everything.** Click **Download** in **Settings → Engine**. Setup goes on without it, and DirectX 11 games still run on DXVK.
- **“The selected file doesn't contain D3DMetal”.** It must be the **Evaluation environment for Windows games**, not other Game Porting Toolkit downloads.
- **“The image never got mounted”.** Open the DMG yourself, click **Agree** in Apple's license and import again.
- **“Close Steam, games, and any other programs…”.** Close Steam and games and try again. Since 2.1 Conversio does this for you after asking.
- **A DirectX 12 game says D3D12 is unavailable (for example `ERR_GFX_D3D_NOD3D12`).** Import a newer version — 4.0 beta 3 or later.

### A game doesn't start

1. In the game's menu choose **Why Won't It Start?…** — Conversio shows what it found in the log and what to try.
2. Change the graphics in **Game Settings**: D3DMetal ↔ DXVK, and DXMT for DirectX 10–11.
3. Change the launch mode: **Directly** instead of **Through Steam** helps games whose launcher doesn't open.
4. Games with kernel-level anti-cheat (some EasyAntiCheat, BattlEye, Vanguard, Ricochet setups) usually don't start under Wine or work only without multiplayer.
5. If a game says the processor doesn't support AVX, add the environment variable `ROSETTA_ADVERTISE_AVX=1` to that game only — it can lower FPS in other games.

### A game runs slowly

- **Screen recording.** Any screen or system-audio capture (including apps that “watch” the screen) sends frames through the macOS compositor and FPS drops. Conversio warns you about it.
- **Low Power Mode.** Choose **Automatic** or **High Power** in **System Settings → Battery**. Conversio tells you when the mode gets in the way.
- **Low memory.** Close the browser and other heavy apps. Conversio warns when macOS starts swapping heavily.
- **Stutter in the first minutes** is Metal compiling shaders; it goes away over time.
- Turn on **Metal HUD** in the game settings to see FPS and frame time. Borderless windowed usually runs as well as fullscreen.

### Sound and controllers

- **Sound crackles or cuts out** in SDL games. Add the environment variable `WINESDL_AUDIODRIVER=directsound` (SDL2 games) or `WINESDL_AUDIO_DRIVER=directsound` (SDL3). Dota 2 and Hearts of Iron IV already have it in their profiles.
- **DualSense** works as a native PlayStation controller. If a game only understands Xbox controllers, try turning on Steam Input for it in the game's properties in Steam.

### Reporting a problem

1. Open **Why Won't It Start?…** and click **Copy Report** or **Save Report…** — home folder paths are hidden in it.
2. For detailed logs, turn on **Settings → General → Detailed Wine logs** and reproduce the problem. Logs are in `~/Library/Logs/Conversio`.
3. Open an [issue](../../issues/new/choose) or write to Telegram [@TheoronApps](https://t.me/TheoronApps) or [theoronapps@gmail.com](mailto:theoronapps@gmail.com): your Mac and macOS, the game, what happens — and attach the report.

## What's next

- A newer Wine built from CrossOver 27 sources, with better DirectX 12 support, once they are public.
- Retina mode for a single game instead of the whole bottle.
- macOS Game Mode for Windows games.
- More game profiles — [game reports](../../issues/new/choose) decide which ones come first.

## Privacy

- Conversio collects no analytics.
- Network access is limited to downloading the engine from GitHub, the Steam installer and game covers from Valve's servers, and the update check against this GitHub repository, which sends nothing about you.
- Your Steam account is only ever entered into Steam itself.

## License and thanks

Conversio is free to download and use. The app's source code is not public; the Wine builds it uses are open source under the LGPL in [conversio-wine](https://github.com/theoron-apps/conversio-wine). © 2026 Theoron.

Conversio stands on the shoulders of [Wine](https://www.winehq.org) (LGPL), [DXVK](https://github.com/doitsujin/dxvk) (zlib), [MoltenVK](https://github.com/KhronosGroup/MoltenVK) (Apache 2.0), the macOS builds by [Gcenx](https://github.com/Gcenx), and Apple's Game Porting Toolkit. Steam is a trademark of Valve Corporation. Conversio is not affiliated with Valve, Apple, Microsoft or CodeWeavers. The games on the illustrations and in the animation are made up; game art on the screenshots belongs to its publishers.

---

<p align="center">
  Conversio is free. If it helped you, you can <a href="https://send.monobank.ua/jar/2jGp4yDQPd"><b>support development</b></a> with any Visa or Mastercard, Apple Pay or Google Pay.
</p>

<p align="center">
  News and support — Telegram <a href="https://t.me/TheoronApps">@TheoronApps</a> · <a href="mailto:theoronapps@gmail.com">theoronapps@gmail.com</a>
</p>
