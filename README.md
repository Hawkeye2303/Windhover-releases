> **Downloads and updates have moved to [github.com/Hawkeye2303/Windhover](https://github.com/Hawkeye2303/Windhover/releases).** Windhover 1.0.2 is the last release published here: installed copies update from the new place by themselves.

<p align="center">
  <img src="images/logo.svg" width="96" alt="Windhover logo">
</p>

<h1 align="center">Windhover</h1>

<p align="center">
  A Path of Exile 2 overlay for Windows that tracks your maps, prices your items,
  compares gear with your Path of Building build and writes your search regexes.
  One action per key press, no automated gameplay.
</p>

<p align="center">
  <a href="https://github.com/Hawkeye2303/Windhover/releases/latest"><b>Download the latest version</b></a>
</p>

Windhover's releases, its source code and its up-to-date README now live at
[github.com/Hawkeye2303/Windhover](https://github.com/Hawkeye2303/Windhover). This page keeps the releases up to 1.0.2.
Windows 10 or 11 (64-bit). Free and open source, MIT licence.

## New in 1.0.1

- **The price check is Ctrl+D** (was Ctrl+Alt+D, which let the game's own Inspect prompt cover
  small items). If you used Ctrl+Alt+D, it moves to Ctrl+D by itself once.
- **Fairer exchange prices:** an item's price comes from all its markets that hour, weighted by
  how much was traded, not from one thin market.
- **The Regex tabs open at once.**
- **Find upgrades, redesigned:** three parts (your item, what to look for, the results) that
  rearrange to fit the window; stats measured on the item as you wear it; a stat at its cap
  searched as a floor.
- **Path of Building 0.25 and 0.26** (PoE2 1.0) are supported.
- **Windhover quits faster**, and the optional browser extension now works with the installed
  program (Settings → Browser extension).
- **New-look drop-downs** in every theme.
- **Yule, a Christmas theme**, with snow, garlands and wreaths ([Themes](#themes)).

## A quick look

<p align="center">
  <img src="images/overlay.png" width="482" alt="The map overlay, full and minimised">
</p>
<p align="center"><em>The map overlay: the running map, its timer and your session; minimised, just the timer.</em></p>

<table>
  <tr>
    <td width="50%"><img src="images/price-check.png" alt="A price check"></td>
    <td width="50%"><img src="images/build-compare.png" alt="The build comparison"></td>
  </tr>
  <tr>
    <td><em>Price check (Ctrl+D): the item's stats as search filters, the cheapest listings and an estimate.</em></td>
    <td><em>Build comparison (Ctrl+Alt+B): what the item would change for your build, slot by slot.</em></td>
  </tr>
</table>

<p align="center">
  <img src="images/exchange.png" width="440" alt="The currency exchange window">
</p>
<p align="center"><em>Currency exchange (Ctrl+Alt+E): the last hour's rates from GGG's own exchange data.</em></p>

<img src="images/session.png" alt="The Session page">
<p align="center"><em>The Session page: your maps, their times and where the time went.</em></p>

<img src="images/find-upgrades.png" alt="Find upgrades on the Build page">
<p align="center"><em>Find upgrades: which stats help your build most, one trade search, and every listing measured against your gear.</em></p>

<img src="images/runs-loot.png" alt="The Runs page with a run's loot open">
<p align="center"><em>The Runs page: every map with its time, the loot you logged, its costs and the profit.</em></p>

<img src="images/regex-builder.png" alt="The waystone regex builder">
<p align="center"><em>A regex builder: pick the mods you want or don't, copy the regex, paste it into the game's search box.</em></p>

<img src="images/regex-saved.png" alt="The Saved page">
<p align="center"><em>The Saved page: your regexes as cards, in the order of the in-game wheel (Ctrl+Alt+R).</em></p>

The pictures use made-up runs, builds and prices.

## What it does

**Map tracking**
- Maps, bosses and league areas are tracked by themselves from the game's log file: time, deaths, level-ups.
- A small overlay shows the running map's timer and your session: maps, maps per hour, median time. It stays hidden until you press **Ctrl+Alt+O**.
- The map timer pauses while you are in your hideout or a town (a switch in Settings).
- Your runs stay on your PC; maps played while Windhover was closed (up to 7 days) are added at the next start.

**Price checks**
- **Ctrl+D** on an item: its stats as search filters, one trade search, the cheapest listings and an estimate. A magic or white item is compared with items of its own rarity (one click turns that off).
- Currency, runes, omens and other stackables are priced from GGG's own Currency Exchange data, across all of an item's markets.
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

## Themes

Four themes. Settings → Appearance picks one for the **main window** and one for the
**in-game windows**, separately, and applies it at once.

<table>
  <tr>
    <td width="50%"><img src="images/theme-gold.png" alt="The Gold theme"></td>
    <td width="50%"><img src="images/theme-blue.png" alt="The Blue theme"></td>
  </tr>
  <tr>
    <td><em><b>Gold</b>, the default: warm and quiet, gold on near-black, a menu on the left.</em></td>
    <td><em><b>Blue</b>: cool and crisp, rounded cards on deep navy and a slim icon bar.</em></td>
  </tr>
  <tr>
    <td><img src="images/theme-violet.png" alt="The Violet theme"></td>
    <td><img src="images/theme-yule.png" alt="The Yule theme"></td>
  </tr>
  <tr>
    <td><em><b>Violet</b>: dusky and ornate, engraved plates and a menu along the top.</em></td>
    <td><em><b>Yule</b>: Christmas. Pine green, a velvet-red menu, snow and lights.</em></td>
  </tr>
</table>

**Yule** goes all out: snow falls over the main window, garlands with bows, baubles and lights
hang across its top and lie on every in-game window, the Session figures and the price
estimate are wrapped as presents, the logo wears a Santa hat, and the minimised overlay and
the regex wheel sit inside a wreath.

<p align="center">
  <img src="images/yule-popups.png" alt="The build comparison and the currency exchange in Yule">
</p>
<p align="center"><em>Every in-game window gets its garland; clicks go straight through it.</em></p>

<table>
  <tr>
    <td width="58%"><img src="images/yule-ingame.png" alt="The overlay in Yule, full and minimised in its wreath"></td>
    <td width="42%"><img src="images/yule-wheel.png" alt="The regex wheel in its wreath"></td>
  </tr>
  <tr>
    <td><em>The overlay with its garland, and minimised: the logo in its hat, inside a wreath.</em></td>
    <td><em>The regex wheel (Ctrl+Alt+R) in its wreath.</em></td>
  </tr>
</table>

Yule's snow and twinkling lights stop while the game is in front, so they never cost the game
anything; over the game the decorations stand still (an opt-in lets the lights twinkle in town
and your hideout). Each part can be switched off in Settings → Appearance.

<img src="images/settings-appearance.png" alt="Settings, Appearance">
<p align="center"><em>Settings → Appearance: one theme for the main window, one for the in-game windows.</em></p>

## Installing

1. Download `Windhover-<version>-setup.exe` from the
   [latest release](https://github.com/Hawkeye2303/Windhover/releases/latest).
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

Windhover checks its GitHub releases for a newer version once a day when it starts: one request
to GitHub, nothing else. From 1.0.2 on that is [github.com/Hawkeye2303/Windhover](https://github.com/Hawkeye2303/Windhover/releases);
1.0.0 to 1.0.1 check this page, find 1.0.2 here and move over with it. When there is one, a banner at the top of the main window and one Windows
notification (never while the game is in front) say so; **Download and install** (on the banner
or on the About page) fetches it, checks its
signature and checksum, installs it over the old one and starts Windhover again. Your data stays.
You can switch the daily check off on the About page and check by hand instead.

If **Check for updates** says "certificate verify failed: unable to get local issuer
certificate" (Windhover 1.0.0.1 and older, on some PCs), download the newest installer from
the [latest release](https://github.com/Hawkeye2303/Windhover/releases/latest) and run it once by hand. Your data is kept, and updates work from then on.

## What it reads and sends

Windhover only acts when you press a key or click: one action per key press, no automated
gameplay, and it keeps to the trade site's rate limits. Like other price-check tools, it uses
the trade site's own search. As with every third-party tool, GGG doesn't officially endorse it.
In detail:

- **Hotkeys work only while the game is the window in front.** Everywhere else your keys are left alone.
- **One action per key press.** A hotkey sends at most one thing to the game (one item copy, or
  the `/hideout` command), and only when you press it. Never from a timer, never from the log.
- **One clipboard read per key press**, right after the copy. The clipboard is never watched.
- **It never reads the game's memory or the game's files**, and injects nothing into the game.
  From the game it reads only its log file (`Client.txt`), to track your maps.
- **The screen only with the Runeshape option on** (Settings → Hotkeys, under the price key;
  off by default, since 1.0.2): once per press of the price key, one picture of the game
  window's left part, where the Runeshape panel is. It stays in memory and is dropped after
  the read.
- **Price checks use the trade site's own search** (`www.pathofexile.com`), the way your browser
  does. It isn't an official, documented API. Windhover searches only when you press the price
  key or click, follows the limits the site sends in its answers, names itself in every request
  and sends no login cookie. No background price checks, no live searches. Item pictures come
  from GGG's `web.poecdn.com`.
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
