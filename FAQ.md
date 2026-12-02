# Rift Companion — FAQ

## Is there a League of Legends overlay for Mac?

Yes — Rift Companion. It's a native macOS overlay that pins build, matchup and cooldown panels to
your live game and shows popular runes and builds in champ select. It's the first native overlay
built for the Mac League client — and still the only one: every other established companion — Porofessor, Blitz, Mobalytics — runs on
Overwolf, which is Windows-only. Free, macOS 14 or newer.

## Do League of Legends overlays work on Mac?

With Rift Companion, yes. Riot shipped embedded Vanguard on the macOS League client in early 2025,
and Rift Companion is built around it: official local APIs only, no memory reading and no injection,
so it runs cleanly alongside Vanguard on Mac. Overwolf-based overlays still don't run on macOS,
which is why Mac players long had no native option.

## Do Overwolf apps (Porofessor, Blitz, Mobalytics) work on Mac?

No. Overwolf is Windows-only, so those companions have no Mac version. The common workaround is a
second monitor or phone for stats. Rift Companion is the native Mac alternative.

## Will it get me banned?

Rift Companion injects nothing and reads no game memory. The app uses local
League APIs and writes to your client only when you choose Apply Runes and confirm each create or
update of one rune page that Rift Companion owns. It never deletes a page or replaces one you
made. The experimental Import Item Set, also only after you confirm, tries to add one new item set
and never replaces or deletes yours; exporting an item-set file never changes League. Riot's policies can change, and your account is your
responsibility.

## What if Import Item Set doesn't work?

It is experimental and not verified on every League client version. It never replaces or deletes
your item sets, and counts as successful only after the app reads the new set back. If it can't
import, save the item set as a JSON file and import it yourself in the League client.

## What permissions does it need?

Showing panels with Tab needs none. In-game panel dragging requires Accessibility, which the
app asks for once, outside a match. Enabling Shop
uses a letter key by default and requires Input Monitoring; the app shows the permission status
and action.

## Does it press keys or play for me?

No. It reads, you play. No automation of any kind.

## Where does the data come from?

Builds come from Blitz first, with [op.gg](https://op.gg) as the fallback, and counters come from
op.gg. Blitz requests carry the champion, queue, role and opposing champion, not account details.
Rank lookups send Riot IDs and
region to op.gg; champion, item and rune data come from Riot Data Dragon; live game state comes
from local client APIs. Expanding a loading-review player row sends game name, tag line, region,
and a recent-match limit to op.gg. The response includes match identifiers and participant
champion names; Rift Companion uses only the champion names for its summary. Rift Companion sends
a basic heartbeat at launch and roughly every five minutes: a random, stable per-install
identifier, app version, macOS major version only, platform (Mac), build channel and CPU
architecture. It has no in-app off switch. Optional detailed usage statistics are on by default
(coarse time the app was open per broad League phase, daily feature use, and setup and connection
status; no Riot IDs, match or champion data); a Settings switch turns off and discards only those
details. Optional feedback and surveys reuse the identifier, and
showing the main window fetches optional survey configuration. Availability checks run at launch
and before previewing and performing a confirmed Rune Apply or experimental Import Item Set. Cloudflare processes requests and can see IP addresses. See the
[privacy policy](https://riftcompanion.com/privacy) for fields and retention.

## What do I need?

macOS 14 (Sonoma) or later, Apple silicon, and League of Legends installed. It's free, no account.

## How do I know my download is genuine?

Every release is Developer ID-signed, Apple-notarized, and ships with SHA-256 checksums you can
check with built-in macOS tools — see [docs/verify.md](docs/verify.md).

## macOS says the app "is damaged" — what now?

That's a stale download from before builds were notarized. Delete it and grab the current version
from [riftcompanion.com/download](https://riftcompanion.com/download) — full install and
troubleshooting steps in [docs/install.md](docs/install.md).

---

Not affiliated with or endorsed by Riot Games. League of Legends and Riot Games are trademarks of
Riot Games, Inc.
