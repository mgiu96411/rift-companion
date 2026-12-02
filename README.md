# Rift Companion — League of Legends overlay for Mac

[![Latest release](https://img.shields.io/github/v/release/mgiu96411/rift-companion?label=latest&color=6f2ccf)](https://github.com/mgiu96411/rift-companion/releases/latest)
![Platform](https://img.shields.io/badge/platform-macOS%2014%2B%20·%20Apple%20silicon-111)
![Price](https://img.shields.io/badge/price-free-2a9d5c)

The native macOS overlay for League of Legends. Popular runes and builds the moment you lock your
champion, matchup/counter-build and gold-lead panels pinned to your live game, and click-to-mark
enemy summoner-spell cooldowns. The first native overlay built for the Mac League client — and
still the only one; every other established companion (Porofessor, Blitz, Mobalytics) runs on
Overwolf and is Windows-only.

**[⬇ Download for Mac](https://riftcompanion.com/download)** · macOS 14+ · Apple silicon · free ·
no account

**[⬇ Download for Windows (unsigned open beta)](https://riftcompanion.com/download#windows)** · Windows 10/11 ·
64-bit (x64) · free · no account · no invitation code · the installer is **not signed**, so Windows
may warn about an unknown publisher

> Rift Companion is a free, **closed-source** app. This repository is its official public home for
> downloads ([Releases](../../releases)), documentation, changelog, and support — the product site
> is [riftcompanion.com](https://riftcompanion.com/).

![Champ select: popular runes and build](screenshots/champ-select.png)

## Why it exists

Mac players had no native League overlay. Overwolf — what Porofessor, Blitz and Mobalytics are
built on — doesn't run on macOS. Rift Companion fills that gap natively: the first companion
app of its kind built for the Mac. A League overlay is no longer a Windows-only thing.

## Rift Companion vs the Windows-only companions, on Mac

| | Rift Companion | Porofessor / Blitz / Mobalytics |
|---|:---:|:---:|
| Runs natively on macOS (Apple silicon) | ✅ | ❌ (Overwolf is Windows-only) |
| In-game overlay on Mac | ✅ | ❌ |
| Champ-select runes & builds | ✅ | ✅ (Windows) |
| Enemy summoner-spell timers | ✅ (click to mark) | ✅ (Windows) |
| macOS permissions required | Accessibility for in-game dragging (asked once, outside a match) | n/a |
| Price | Free | Freemium |

## What it does

- **Champ select** — popular runes and the current-patch build the moment you lock your champion.
- **In game** — build and matchup/counter-build panels pinned beside the League window.
- **Cooldowns** — click an enemy summoner spell when it's used; the panel counts it back up,
  item- and level-aware. Manual marking, no automation.
- **Gold** — hold Tab for your lane gold lead and per-champion totals; release and it's gone.
- Panels show on your terms (hold Tab, tap the shop key, or always-on). Drag any panel in game
  to move it; positions are saved per game mode — Summoner's Rift, ARAM and Arena.
- **New in 1.5.1** — builds from Blitz first with OP.GG as the fallback; 22 app languages with
  official Riot names in all 28 languages; a customizable Shop key combination (including
  Cmd+F); individual always-visible pins for overlay panels; balanced Settings cards.

![In-game build and matchup panels](screenshots/overlay-builds.png)
![Enemy summoner-spell cooldown timers](screenshots/cooldowns.png)
![Gold lead on Tab](screenshots/gold.png)

## Install

1. Download the `.dmg` from [riftcompanion.com/download](https://riftcompanion.com/download) or
   the [latest GitHub Release](../../releases/latest).
2. Open it and drag **Rift Companion** into **Applications**.
3. Launch it — the app lives in your menu bar. Start League and it does the rest.

The app is Developer ID-signed and Apple-notarized, so macOS opens it without warnings. From
version 1.3 it updates itself in-app. Full steps and fixes: **[docs/install.md](docs/install.md)**.

## Windows 1.0.0 open beta (unsigned)

Rift Companion also has a separate, native **Windows 1.0.0 open beta** (Windows 10 and 11, 64-bit
x64). It is a free public download: no invitation code, no account, no payment. It is a beta —
expect rough edges and updates — and it is **not** the Mac app running on Windows.

- **Download:** [riftcompanion.com/download#windows](https://riftcompanion.com/download#windows)
  (`RiftCompanion-Windows-Public-Beta-Setup-1.0.0-windows-public-beta.3-win-x64.exe`).
- **Requirements:** Windows 10 or 11, x64, on a physical PC with League of Legends installed.
  Windows on ARM and virtual machines are not claimed as compatible.
- **Unsigned installer:** this beta installer and app are **not signed**, so Windows may warn about
  an unknown publisher or show a SmartScreen prompt, and some PCs that use Smart App Control or an
  organization policy can block an unsigned app. We do not ask you to turn off any Windows
  security feature. Compare your download
  against the published SHA-256 — see [docs/verify.md](docs/verify.md#windows-open-beta).
- **What it does:** Live, Home, What's New and Setup; popular runes and builds (Blitz first, OP.GG
  as the fallback); Apply Runes only when you choose it and confirm; item-set export to a JSON file
  you choose (no direct import into League on Windows); app language picker in Setup; a
  customizable shop key chord (for example Ctrl+Alt+P) and per-panel Always visible.
- **Not tested against a live match yet:** it has not been verified in an actual League/Vanguard
  match, and Riot has not approved it.
- **Updates:** the app checks a signed update feed and can be marked as requiring an update, or
  switched off remotely if something is wrong; the app then tells you what to do next.
- **Not in the Windows beta:** the iPhone companion, phone pairing, accounts and payments.

The Mac app stays Developer ID-signed and Apple-notarized; none of the Mac specifics on this page
(menu bar, Accessibility, Input Monitoring, notarization) apply to Windows. Step-by-step:
**[docs/windows.md](docs/windows.md)**.

## Verify your download

Every release ships with a `SHA256SUMS-<version>.txt` you can check the `.dmg`/`.zip` against,
and the app's code signature and notarization are verifiable with built-in macOS tools. How-to:
**[docs/verify.md](docs/verify.md)**.

## Built to stay clean

- **No injection or memory reading.** The app uses local League APIs and writes only when you
  choose Apply Runes and confirm each create or update of one rune page that Rift Companion owns;
  it never deletes pages or replaces yours. The experimental Import Item Set, also only after you
  confirm, tries to add one new item set, counts it as saved only after reading it back, and never
  replaces or deletes your own sets; it may not work on every client version. Item-set export saves
  a JSON file you choose and does not change League; you import it yourself.
- **Official local APIs only** — the same ones Riot's guidelines permit.
- **Showing panels with Tab needs no permissions.** In-game panel dragging needs Accessibility,
  which the app asks for once, outside a match; enabling Shop uses a letter key by default and
  requires Input Monitoring.
- Runs alongside the embedded Vanguard anti-cheat on macOS.

Riot's policies can change, and your account is your responsibility.

## Privacy

Build recommendation requests to Blitz carry the champion, queue, role and opposing champion, not
League client credentials or account identity. Rank lookups send Riot IDs and region to op.gg. Expanding a loading-review player row sends that
player's game name, tag line, region, and a recent-match limit. The op.gg response includes match
identifiers and participant champion names; the app uses only the champion names for its summary.
The macOS app sends a basic heartbeat at launch and roughly every five minutes: a random, stable
per-install identifier, app version, macOS major version only, platform (Mac), build channel and
CPU architecture; it has no in-app off switch. Optional detailed usage statistics are on by
default (coarse time the app was open per broad League phase, daily feature use, and setup and
connection status; no Riot IDs, match or champion data), and a Settings switch turns off and
discards only those details. Optional feedback and surveys reuse the identifier. Showing the main
window fetches the optional survey configuration; availability checks run at launch and before
previewing and performing a confirmed Rune Apply or experimental Import Item Set. Cloudflare processes
these requests and can see IP addresses. The Windows open beta has no account or payment and
contacts riftcompanion.com for availability, update checks and a basic heartbeat tied to a random
install identifier (app version, coarse Windows version, platform, channel, architecture). Full
details: [riftcompanion.com/privacy](https://riftcompanion.com/privacy).

## Requirements

macOS 14 (Sonoma) or later · Apple silicon · League of Legends installed · free, no account.

Windows 1.0.0 open beta: Windows 10 or 11 · 64-bit (x64) physical PC · League of Legends installed ·
free, no account. No ARM or virtual-machine claim.

## Docs

- [FAQ](FAQ.md) — including *"Is there a League of Legends overlay for Mac?"* and
  *"Will it get me banned?"*
- [Install & troubleshooting](docs/install.md) (Mac)
- [Windows open beta guide](docs/windows.md)
- [Verify a download](docs/verify.md) (Mac and Windows)
- [Product facts](docs/facts.md) — canonical one-page summary
- [Use cases](docs/use-cases.md) — what players actually use it for
- [Changelog](CHANGELOG.md) · full history at
  [riftcompanion.com/changelog](https://riftcompanion.com/changelog)

## Support & feedback

Bugs and feature requests welcome in [Issues](../../issues), questions in
[Discussions](../../discussions) — see [SUPPORT.md](SUPPORT.md) for all channels.

## License

Rift Companion is proprietary software, free to download and use — see [LICENSE.md](LICENSE.md).
It is **not** open source; no source code is published in this repository.

## Credits

Build data from Blitz first, with fallback, counter and rank-lookup data from [op.gg](https://op.gg). Champion, item and rune data from Riot's
Data Dragon. In-app updates delivered by the open-source
[Sparkle](https://sparkle-project.org) framework.

Not affiliated with or endorsed by Riot Games. League of Legends and Riot Games are trademarks of
Riot Games, Inc.
