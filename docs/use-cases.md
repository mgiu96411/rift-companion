# What players use Rift Companion for

Real use cases, in the words players search with. Everything below uses official local APIs,
without injection, memory reading, or gameplay automation, and works with zero setup.

## "I don't want to alt-tab to op.gg mid-game on my Mac"

The core use case. Runes and the current-patch build appear in champ select the moment you lock
your champion, and build/matchup panels sit beside the game while you play. No second monitor, no
phone propped against the keyboard, no alt-tabbing out of a fullscreen game.

## "I switched from Windows and miss Porofessor / Blitz / Mobalytics"

Those apps run on Overwolf, which doesn't exist for macOS — they will not run on your Mac.
Rift Companion is the native Mac alternative: champ-select runes and builds, in-game panels, and
summoner-spell timers, built directly for the Mac League client. See the
[comparison in the README](../README.md#rift-companion-vs-the-windows-only-companions-on-mac).
Rift Companion also has a separate, unsigned [Windows open beta](windows.md) (Windows 10/11, x64)
if you want a native League companion on a Windows PC too.

## "Is enemy Flash up?"

Click an enemy's summoner spell in the cooldowns panel when they use it. The timer counts back
up — aware of cooldown-reducing items and summoner levels — so you know when Flash or Ignite is
back. Marking is manual and deliberate: the app never watches the game for you, which is exactly
why it stays clean. (It does not track ability or ultimate cooldowns — there is no honest way to
know them without reading game memory, which the app will never do.)

## "Am I actually ahead in lane?"

Hold Tab: the gold panel pairs you against your direct lane opponent, colors whoever is ahead,
and shows per-champion totals and which team leads overall. Release Tab and it's gone.

## "I play ARAM / Arena, not just Summoner's Rift"

Panels work across Summoner's Rift, ARAM, and Arena, and remember their positions separately per
mode.

## "I want help, but I'm not risking my account"

Rift Companion uses official local Riot APIs with no memory reading, injection, or input
automation; its only macOS permission by default is Accessibility, for dragging panels in game.
The app writes to the client only when you choose Apply Runes and confirm each create or update of
one app-owned rune page, or the experimental Import Item Set adds one new item set (never replacing
or deleting yours); item-set export saves a file you import yourself. It runs alongside the embedded Vanguard anti-cheat
on macOS. Riot's policies can change and your account is your responsibility. Details:
[SECURITY.md](../SECURITY.md) and the [FAQ](../FAQ.md).

---

Something you'd use it for that isn't covered? [Tell us](../../../discussions) — feature ideas
within the product scope are genuinely welcome.
