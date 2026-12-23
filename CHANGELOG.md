# Changelog

All notable releases of Rift Companion, newest first. The canonical changelog lives at
[riftcompanion.com/changelog](https://riftcompanion.com/changelog); download the latest at
[riftcompanion.com/download](https://riftcompanion.com/download) or from
[GitHub Releases](../../releases).

Mac releases use `MAJOR.MINOR.PATCH`. Fixes increase the patch number, new features
increase the minor number, and major redesigns of the whole app increase the major number.
Early releases used shorter labels. Versions 1.1 and 1.2 shipped as builds 1.1.1 and 1.1.2.

The version entries below are Mac releases. The separate, unsigned Windows open beta has its own
section at the end of this file.

## 1.7.1 — December 2026

- Updates download in the background. You choose when to install. Shared Windows links now go straight to the Windows download section.

## 1.7.0 — December 2026

- Search your match history, compare champions and patches, and export result cards. New matches can show purchases, skill upgrades and more reliable lane matchups.

## 1.6.3 — December 2026

- Match stats now keep more bottom lane matchups when other players switch roles and catch skill upgrades made just before the game ends.

## 1.6.2 — December 2026

- Match stats can now recover missing lane matchups after a game and keep earlier skill upgrades across reconnects.

## 1.6.1 — December 2026

- Match stats now capture lane matchups and skill upgrade order more reliably.

## 1.6.0 — December 2026

- Free match history is here. Open History to see your recent results, win rate, KDA, CS per minute and most-played champions. Matches you play with Rift Companion running are saved on this Mac, separately for each League account.
- Community statistics use data from all 10 players in eligible matches. Sharing is on by default after you accept the updated Terms, unless usage statistics are off. You can turn off sharing in History and keep your personal match history.
- The farm overlay now counts minions from the correct wave spawn times. It distinguishes missing CS data from a real zero.
- Champion select gives team builds more room before you pick a champion. Build and rune recommendations appear after you choose.

## 1.5.2 — December 2026

- Overlay dragging recovers more reliably when macOS pauses input.
- New Edit Layout mode lets you move visible panels during a match without Accessibility permission.
- Counter recommendations now make it clearer who counters whom, with a shortcut from revealed enemies in champion select.
- Setup uses a compact grouped layout while keeping all current controls.
- A one-time Home announcement introduces the Windows open beta and shows where to change the app language (Setup > Language).

## 1.5.1 — December 2026

- Rift Companion now speaks 22 languages, with item, champion, rune and spell names in all 28 official Riot languages. Changing the language offers a Restart button that is enabled only when the effective language actually changes.
- Builds now come from Blitz first, with OP.GG as the fallback. Builds, runes and skill guidance shown together come from the same source.
- Experimental: Import Item Set. After you confirm, Rift Companion tries to add one new item set to League and counts it as a success only after reading it back. It never replaces or deletes your own item sets. It may not work on every League client version; if it can't, save the item set as a JSON file and import it yourself.
- Apply Runes is unchanged: it asks before every create or update and only touches the rune page Rift Companion owns.
- Set your own Shop key combination, including Cmd+F.
- Pin any overlay panel individually so it stays visible without holding Tab.
- Fixed outdated Tahm Kench advice about W and Devour.
- Settings cards are balanced across the columns, and opening Settings no longer resizes the window.

## 1.5.0 — November 2026

- Refreshed Mac interface across Live, Home, Setup and What's New.
- Choose a revealed lane opponent during Summoner's Rift champion select to see matchup guidance, with a clearly labeled popular-build fallback when matchup data is unavailable.
- Newer champion-select layout with stable Build, Runes and Counters sections, aligned five-position rosters and layouts that adapt to window width and text size.
- Full OP.GG matchup rune pages are shown when a complete page is available; otherwise popular runes are shown with a clear label.
- Apply Runes: in champion select, review the displayed rune page and apply it yourself. Every create or update asks you to confirm first and only touches the rune page Rift Companion owns; it never deletes or replaces your own pages.
- Save an item set as a JSON file from the draft Build card or Champion Study. It saves where you choose and never changes League; import it yourself in the League client.
- Switching away and back with Cmd+Tab recovers cooldown tracking.
- Live navigation avoids unnecessary repeated layout work.
- Improved layouts for narrow windows and larger text sizes.
- Cooldowns now appear in Practice Tool without holding Tab, just as they do in a normal Summoner’s Rift game.

## 1.4.2 — October 2026

- Reduced repeated window work when you press and release Tab.
- Overlays now stay mouse-transparent, while manual cooldown clicks and panel dragging still work.
- ARAM now moves to the loading screen earlier and works out its build mode sooner.
- The live roster now shows all five teammates.
- When rank data isn't available, players are no longer mislabeled Unranked.

## 1.4 — October 2026

- New Live tab: browse every champion any time, even with League closed. Filter by position and open a champion to see its popular build, runes and counters.
- Your last champion select stays on screen after you quit League, so you can look back at the draft.
- Champ-select cards arrange themselves neatly as you resize the window, and resizing is much smoother.
- Team builds in champ select: click a teammate's pick to open their champion's build and runes for their position.
- In game, Live now shows the popular build and rune guide for your champion.
- The keystone rune is back front and center, and each card sizes itself to what it shows instead of stretching across the window.
- Drag your overlay panels anywhere in game. Positions are saved separately for Summoner's Rift, ARAM and Arena. Dragging needs macOS Accessibility permission; the app asks once, outside a match.
- Reposition Mode is gone — dragging in game replaces it, and your saved panel positions carry over.
- Tab always shows the overlay with no permissions needed; the old fallback show key has been removed.
- Expand a player row to see the champions they've been playing recently.
- One text size setting now covers the app window and every in-game overlay.
- Smoother scrolling in the champion list, and less background work while League is idle.
- A larger default window.
- New Support button: if you'd like to back Rift Companion, it opens our Patreon page in your browser.
- Updated privacy policy and terms to cover in-game dragging and the Support link.

## 1.3.2 — August 2026

- Fixed: the popular-runes card had vanished from champ select after op.gg changed its data format behind the scenes. Runes are back — and the app now reads the format op.gg declares, so this kind of silent change can't hide the card again.
- Fixed: champ-select counter win rates come straight from op.gg's own numbers again instead of a derived fallback.

## 1.3.1 — July 2026

- Fixed: the in-app What's New tab wasn't showing recent updates.

## 1.3 — July 2026

- Redesigned Live view: a wider window with a champ-select dashboard and per-player
  loading-screen cards for both teams.
- New Home tab: a position-by-position tier list and a patch-summary image (click to preview).
- Tap a loading-screen player to see if they're a one-trick or their most-played champions.
- Send feedback right from the app — no email client required.
- Fixed: hovering a champion in champ select now shows ally and enemy picks before they lock in,
  not just after.
- If Rift Companion ever needs to pause for an update, it now waits until your game ends instead
  of interrupting a match, and shows a clear "Update Required" screen with a download button
  instead of a dead end.
- Rift Companion now updates itself — when a new version is ready you'll get a "Relaunch to
  update" prompt right in the app. No more downloading from the site by hand.
- This 1.3 is the last version you'll install manually — from here on, updates come to you.

## 1.2 — June 2026

- Gold panel now pairs you against your direct lane opponent, colors who's ahead, and underlines
  the lane winner.
- The team ahead on total gold is called out more clearly; team labels now read BLUE / RED.
- Behind the scenes: Apple-notarized distribution (Developer ID signing + notarization, so the
  app opens cleanly on macOS) and single-source versioning across all builds.

## 1.1 — June 2026 — First public release

- Read-only in-game overlays: popular build, matchup-adapted build, gold tracking, and
  summoner-spell cooldowns.
- Champ-select window reads the League client and shows popular runes plus a build for your
  champion.
- Main window with Live, Home, What's New, and Settings tabs, launched from the menu-bar icon.
- ARAM support, resolution-aware scaling, and brand polish (logo violet, hextech gold).
- Anonymous, opt-out usage ping — never your Riot ID, summoner name, or game data.

# Windows open beta changelog

This section is separate from the Mac timeline above. The Mac release helper prepends only new Mac
versions at the top of the file; a manual Windows docs sync must preserve this section.

## Windows 1.0.0 open beta — December 2026

- First open beta of Rift Companion for Windows 10 and 11 (64-bit x64): Live, Home, What's New and Setup. Free, with no sign-up. It is a separate native app, not the Mac app running on Windows.
- The installer and app are **unsigned**, so Windows may warn about an unknown publisher or show a SmartScreen prompt, and some PCs that use Smart App Control or an organization policy can block an unsigned app. Verify the download by SHA-256.
- Builds come from Blitz first, with OP.GG as the fallback. Pick the app language in Setup, set a shop key chord such as Ctrl+Alt+P, and set each overlay panel to Always visible.
- Apply Runes asks before every create or update. Item sets export to a JSON file you choose; the Windows beta does not import item sets directly into League.
- Not in the Windows beta: the iPhone companion, phone pairing, accounts and payments. Not yet verified in an actual League or Vanguard match.

---

Not affiliated with or endorsed by Riot Games. League of Legends and Riot Games are trademarks of
Riot Games, Inc.
