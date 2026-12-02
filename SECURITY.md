# Security & safety

## Design posture

Rift Companion limits its League client access:

- It injects no code and reads no game memory. The app uses local League APIs and writes to the
  client only when you choose Apply Runes and confirm each create or update: one rune page that
  Rift Companion owns, which it selects as current. It never deletes a page or replaces one you
  made. The experimental Import Item Set, also only after you confirm, tries to add one new item
  set, counts it as saved only after reading it back, and never replaces or deletes your own
  sets. Item-set export saves a JSON file you choose and does not change League. Availability
  checks run before previewing and performing a confirmed Rune Apply or experimental Import Item Set. The app keeps a local League
  account identifier, the rune page ID, pending-creation metadata and an update-confirmation state
  flag on your Mac to recognize its own page; the flag does not replace fresh confirmation on every
  Apply. It persists and transmits no LCU credentials.
- It uses only Riot's official **local** client APIs (on `127.0.0.1`), the same ones Riot's
  guidelines permit.
- Default Tab-only use requires **no macOS permissions**. In-game panel dragging requires
  Accessibility; enabling Shop uses a letter key by default and requires Input Monitoring.
- It performs **no automation** — it presses no keys and plays nothing for you.
- Rank lookups send Riot IDs and region to op.gg. The app sends a basic heartbeat at launch and
  roughly every five minutes: a stable per-install identifier, app version, macOS major version
  only, platform (Mac), build channel and CPU architecture, with no in-app off switch. Optional
  detailed usage statistics are on by default (coarse time the app was open per broad League phase,
  daily feature use, and setup and connection status; no Riot IDs, match or champion data); a
  Settings switch turns off and discards only those details. Optional feedback and surveys reuse the identifier. See the
  [privacy policy](https://riftcompanion.com/privacy).

Riot's policies can change, and your account is your responsibility. Rift Companion does not claim
to be Riot-approved or ban-proof.

## Release integrity

Every build is Developer ID-signed and Apple-notarized, releases ship with SHA-256 checksums, and
in-app updates (from 1.3) are EdDSA-signed Sparkle updates served over HTTPS. How to verify all of
it yourself: [docs/verify.md](docs/verify.md).

## Supported versions

Only the [latest release](../../releases/latest) is supported. From version 1.3 the app updates
itself, so staying current is automatic.

## Reporting a vulnerability

Found a security or privacy issue? Please open a
[private security advisory](../../security/advisories/new), or email
**security@riftcompanion.com**. We'll respond as quickly as we can.

Not affiliated with or endorsed by Riot Games.
