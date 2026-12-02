# Windows open beta — install guide

Rift Companion for Windows is a separate, native **1.0.0 open beta**. It is free: no account, no
invitation code, no payment. It is a beta, so expect rough edges and updates. It is not the Mac app
running on Windows and is not promised to match the Mac app feature for feature.

## Unsigned beta — read before you install

The installer and app are **not signed**. Windows may warn about an unknown publisher or show a
SmartScreen prompt, and some PCs that use Smart App Control or an organization policy can block an
unsigned app. We do not ask you to turn off any Windows security feature. The Mac app is a separate
download and stays Developer ID-signed and Apple-notarized.

## Requirements

- Windows 10 or Windows 11, 64-bit (x64)
- A physical PC with League of Legends installed
- Not claimed: Windows on ARM, virtual machines, other operating systems

## Install

1. Download the installer from [riftcompanion.com/download#windows](https://riftcompanion.com/download#windows)
   (`RiftCompanion-Windows-Public-Beta-Setup-1.0.0-windows-public-beta.3-win-x64.exe`).
2. Check its SHA-256 — see [Verify a download](verify.md#windows-open-beta).
3. Run the installer. If Windows warns about an unknown publisher, continue only if the checksum
   matches and you are comfortable with an unsigned beta. If your PC blocks it, that is expected
   behavior for an unsigned app on some configurations.
4. Start Rift Companion, then open League of Legends.

## What it does

Live, Home, What's New and Setup tabs. Popular runes and builds (Blitz first, OP.GG as the
fallback). Apply Runes only when you choose it and confirm each create or update. Item sets export
to a JSON file you choose; the Windows beta does not import item sets directly into League. Pick the
app language in Setup. Your shop key can be a chord such as Ctrl+Alt+P, and each overlay panel can
be set to Always visible.

It has not been verified in an actual League or Vanguard match, and Riot has not approved it.

## Updates and remote controls

The app checks a signed update feed (NetSparkle) and shows a prompt when a newer beta is available.
Because this is a beta, a version can also be marked as requiring an update, or the beta can be
switched off remotely if something is wrong (for example a League compatibility problem or a Riot
rule change). If that happens, the app tells you what to do next.

## Not included

The iPhone companion, phone pairing, accounts and payments are not part of the Windows beta.
Mac-specific details elsewhere in this repository (menu bar, Accessibility, Input Monitoring, Apple
notarization) do not apply to Windows.

## Safety and privacy

Same read-only approach as the Mac app: local League APIs, no code injection, no memory reading, no
gameplay automation. Not endorsed by Riot Games; Riot's policies can change and your account is your
responsibility. Data details: [riftcompanion.com/privacy](https://riftcompanion.com/privacy).

## Data

- **Basic check-in (always on):** at launch and about every five minutes while the app runs, it
  sends a random install identifier, the app version, a coarse Windows version (Windows 10 or 11),
  platform, release channel and processor architecture, so we can see which installs are active and
  which versions they run. There is no in-app switch for this basic check-in.
- **Optional details (on by default):** coarse app-open time per League phase, once-per-day flags
  for which fixed features you used, and setup, connection and data-source health results. In
  Settings, the "Share detailed usage statistics" switch turns these off and discards any that were
  not yet sent. It affects only these optional details.
- **These usage checks never include:** Riot IDs, summoner names, champion or match data, or free
  text.
- **Availability checks** record a launch event without the install identifier. Fetching an update
  installer is counted by filename, also without the install identifier.
- In-app feedback, if you choose to send it, includes the message you write and the install
  identifier.

The full details are in the [privacy policy](https://riftcompanion.com/privacy).

## Problems

Email feedback@riftcompanion.com with your Windows version and what happened, or see
[SUPPORT.md](../SUPPORT.md).
