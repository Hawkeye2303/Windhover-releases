<p align="center">
  <img src="images/logo.svg" width="96" alt="Windhover logo">
</p>

<h1 align="center">Windhover</h1>

<p align="center">
  A Path of Exile 2 overlay for Windows that tracks your maps, prices your items,
  compares gear with your Path of Building build and writes your search regexes,
  all while staying within GGG's rules.
</p>

<p align="center">
  <a href="https://github.com/Hawkeye2303/Windhover-releases/releases/latest"><b>Download the latest version</b></a>
</p>

This page holds Windhover's releases: the installer, its checksum and its signature. Windows 10
or 11 (64-bit). Free, MIT licence.

## A quick look

<p align="center">
  <img src="images/overlay.png" width="386" alt="The map overlay">
</p>
<p align="center"><em>The map overlay: the running map, its timer, and your session at a glance.</em></p>

<table>
  <tr>
    <td width="50%"><img src="images/price-check.png" alt="A price check"></td>
    <td width="50%"><img src="images/build-compare.png" alt="The build comparison"></td>
  </tr>
  <tr>
    <td><em>Price check (Ctrl+Alt+D): the item's stats as search filters, the cheapest listings and an estimate.</em></td>
    <td><em>Build comparison (Ctrl+Alt+B): what an item would change for your build, slot by slot.</em></td>
  </tr>
</table>

<img src="images/find-upgrades.png" alt="Find upgrades on the Build page">
<p align="center"><em>Find upgrades: which stats help your build most, one trade search, and every listing measured against your gear.</em></p>

<img src="images/runs-loot.png" alt="The Runs page with loot and profit">
<p align="center"><em>The Runs page: every map with its time, the loot you logged, its costs and the profit.</em></p>

<img src="images/regex-builder.png" alt="The waystone regex builder">
<p align="center"><em>A regex builder: pick the mods you want or don't, copy the regex, paste it into the game's search box.</em></p>

<img src="images/regex-saved.png" alt="The Saved page">
<p align="center"><em>The Saved page: your regexes as cards, in the order of the in-game wheel (Ctrl+Alt+R).</em></p>

<img src="images/themes.png" alt="The overlay in the Gold, Blue and Violet themes">
<p align="center"><em>Three themes: Gold, Blue and Violet, for the main window and the in-game windows separately.</em></p>

The pictures use made-up runs, builds and prices.

## What it does

**Map tracking**
- Maps, bosses and league areas are tracked by themselves from the game's log file: time, deaths, level-ups.
- A small overlay shows the running map's timer and your session: maps, maps per hour, median time. It stays hidden until you press **Ctrl+Alt+O**.
- The map timer pauses while you are in your hideout or a town (a switch in Settings).
- Your runs stay on your PC; maps played while Windhover was closed (up to 7 days) are added at the next start.

**Price checks**
- **Ctrl+Alt+D** on an item: its stats as search filters, one trade search, the cheapest listings and an estimate. A magic or white item is compared with items of its own rarity (one click turns that off).
- Currency, runes, omens and other stackables are priced from GGG's own Currency Exchange data.
- A currency exchange window (**Ctrl+Alt+E**) with the last hour's rates.

**Your build**
- **Ctrl+Alt+B** compares an item with your Path of Building build: the item under the mouse or, if nothing can be copied there, the item you last copied (for example from the trade site). The numbers come from your own installed Path of Building for PoE2.
- **Find upgrades** (Build page): which stats would help a slot most, a trade search for them, and every listing compared with what you wear.

**Loot and profit**
- Loot mode (the overlay's Loot button): **Ctrl+Alt+C** logs the hovered item to the map you are running, valued at that hour's exchange rates.
- Waystone and tablet costs per map; revenue, costs and profit per run, per day and in total.

**Regex**
- Builders for waystones, tablets, relics and items.
- Saved regexes, and an in-game wheel (**Ctrl+Alt+R**) that copies one with a click.

Also: **F5** takes you to your hideout. Every hotkey can be changed, or switched off, in Settings → Hotkeys.

## Installing

1. Download `Windhover-<version>-setup.exe` from the
   [latest release](https://github.com/Hawkeye2303/Windhover-releases/releases/latest).
2. Run it. The installer isn't signed with a paid certificate, so Windows may show
   **"Windows protected your PC"**: click **More info**, then **Run anyway**.
3. It installs for your Windows user only, without administrator rights, with a Start menu
   entry (a desktop shortcut if you tick it).

Each release lists the installer's SHA-256 if you want to check the download:
`Get-FileHash .\Windhover-<version>-setup.exe` in PowerShell shows it.

**Uninstall** in Windows Settings → Apps → Windhover. It closes a running Windhover, removes
the program, its shortcuts and the registry entries it wrote, and asks once whether to delete
your data too (**Keep my data** comes first).

## First steps

At the first start a short setup walks you through it (started while the game is in front,
Windhover shows a notification, "Windhover is ready", instead of a window over the game: click it):
1. **Game data:** download the trade data and item names (about a minute; it carries on in the
   background while you go on).
2. **League:** pick the league you play.
3. **The game's log** (`Client.txt`): found by itself in Steam's libraries, the Epic Games
   Launcher or the standalone client's folder; if not, choose it.
4. **Character names**, **Path of Building** (if you use it) and **your hotkeys**.

Every step can be skipped; Settings → Appearance → "Run the setup again" brings it back.
Then start Path of Exile 2 and press **Ctrl+Alt+O** in the game to show the overlay.

Windhover sits in the tray (the gold logo near the clock); its menu opens the main window.

## Updates

Windhover checks this page for a newer version once a day when it starts: one request to
GitHub, nothing else. When there is one, a banner at the top of the main window and one Windows
notification (never while the game is in front) say so; **Download and install** (on the banner
or on the About page) fetches it, checks its
signature and checksum, installs it over the old one and starts Windhover again. Your data stays.
You can switch the daily check off on the About page and check by hand instead.

If **Check for updates** says "certificate verify failed: unable to get local issuer
certificate" (Windhover 1.0.0.1 and older, on some PCs), download the newest installer from
this page and run it once by hand. Your data is kept, and updates work from then on.

## What it reads and sends

Windhover is built to stay within Grinding Gear Games' Terms of Use and their policy for
third-party tools:

- **Hotkeys work only while the game is the window in front.** Everywhere else your keys are left alone.
- **One action per key press.** A hotkey sends at most one thing to the game (one item copy, or
  the `/hideout` command), and only when you press it. Never from a timer, never from the log.
- **One clipboard read per key press**, right after the copy. The clipboard is never watched.
- **It never reads the screen, the game's memory or the game's files.** No screenshots, no pixel
  reading, nothing injected into the game. From the game it reads only its log file
  (`Client.txt`), to track your maps.
- **Trade requests only on your click or key press**, to `www.pathofexile.com`, with GGG's rate
  limits followed and an honest name in every request. No background price checks, no live
  searches. Item pictures come from GGG's `web.poecdn.com`.
- **Item names** from the community wiki (`www.poe2wiki.net`) and RePoE (`repoe-fork.github.io`),
  only when you click "Update item names" (the setup does it once).
- **Updates** from GitHub, as described above.
- **No account, no login, no telemetry.** It never asks for your password or your session cookie.
  Your data stays on your PC, in `%LOCALAPPDATA%\Windhover`.

The in-app page **"What this tool reads"** lists everything it reads, sends and writes, and when.

## Licence

Windhover is released under the [MIT License](LICENSE).
Copyright (c) 2026 The Windhover contributors.

It builds on the work of others, with thanks: Path of Building Community (PoE2), ExileLens,
Qt / PySide6 and RePoE-fork. Their licences come with the program (`THIRD_PARTY_NOTICES.md`,
installed with it).

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
