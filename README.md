# Ringlet

Battery, Wi-Fi, sound and system stats in one little ring in your Mac's menu bar.

Ringlet swaps a row of menu bar icons for a single animated ring. Click it and a panel opens with everything in one place: Wi-Fi, Bluetooth, sound, battery, network, CPU, memory and disk. It's a small indie app built by one person, currently in a free beta.

**[Download the latest version](https://github.com/nilloc0/Ringlet-releases/releases/latest)** (Ringlet 5.2)

<p align="center">
  <img src="screenshots/settings-look-dark.png" width="720" alt="Ringlet Settings, Look page">
</p>

<p align="center">
  <img src="screenshots/panel-sound-dark.png" width="340" alt="Sound panel with per-app volume, dark mode">
  <img src="screenshots/panel-sound-light.png" width="340" alt="Sound panel, light mode">
</p>

## What it does

**The ring**
- One icon that shows what you pick: a ring (like CPU or battery), a center symbol (like Wi-Fi) and dots (like sound). Hover and it unfolds into the pieces you chose, in your order.
- Any color you want, plus solid, gradient or segmented ring styles.
- **Moments:** short animations when you plug in, mute, lose the network, connect AirPods, turn on a Focus or your Mac starts running hot. They follow Reduce Motion.

**The panel**
- Wi-Fi networks, Bluetooth devices with battery levels, sound output, battery health, network, CPU, memory and disk. Click a row to dig in.
- **Per-app volume.** Every app playing sound gets its own slider. Turn a loud video down without touching your music. (macOS 14.2+)
- Volume and brightness sliders, including external monitors that support DDC.
- Mute, Keep Awake and Energy Mode (Low Power / Automatic / High Power) in one row.
- One-click connect for your most-used headphones.
- Drag the panel off the menu bar and it becomes its own floating window.

**Battery stuff**
- Live power draw: watts in, watts out, how fast you're charging or draining.
- Battery health history chart (capacity and cycle count over time).
- Charge to Full Now when macOS is holding your battery back, and it respects your Charge Limit.
- The apps using the most energy right now.

**Make it yours**
- Profiles with their own names, icons and looks. Automatic profiles can switch for you when you dock, leave, or turn on a Focus.
- Share your whole look as a short code. A friend pastes it in and gets your ring, colors and all.
- Lock screen ring (beta): battery, AirPods and keyboard levels, and Now Playing while your Mac is locked.

**Light on your Mac**
- Idles around half a percent of CPU and slows right down while your displays sleep.

<p align="center">
  <img src="screenshots/settings-profiles-dark.png" width="400" alt="Profiles settings">
  <img src="screenshots/settings-moments-light.png" width="400" alt="Moments settings">
</p>

## Requirements

- **macOS 14 Sonoma or later**
- **Apple Silicon only** (M1 or newer). Intel Macs aren't supported.
- Per-app volume needs macOS 14.2 or later. Liquid Glass styling shows up on macOS 26 and later.

Heads up: Ringlet is built and tested on the macOS 27 beta. It's meant to run on macOS 14, 15 and 26 too, but it hasn't been tested much on those yet. If something's broken on an older version, please [open an issue](https://github.com/nilloc0/Ringlet-releases/issues).

## Not signed by Apple (please read)

Ringlet is **not** signed with an Apple Developer ID and is **not notarized** by Apple. That costs $99 a year through the Apple Developer Program, and this is a solo student project that hasn't paid for it yet.

What that means for you:
- The first time you open it, macOS will say it can't verify the developer or that the app "can't be opened." That's Gatekeeper doing its job, not a sign the app is broken.
- Apple hasn't scanned or approved this build. You're trusting me, not Apple. Only download Ringlet from [this repo's Releases page](https://github.com/nilloc0/Ringlet-releases/releases). Copies from anywhere else aren't official.
- It can't be on the Mac App Store anyway. It uses a few private macOS features (like Bluetooth power and display brightness) that Apple doesn't allow there.

Updates from inside the app are checked against a signature before they install, so an update can't be swapped out for something else along the way.

## Install

1. Download the latest `Ringlet-x.x.dmg` from **[Releases](https://github.com/nilloc0/Ringlet-releases/releases/latest)**.
2. Open the DMG and drag **Ringlet** into **Applications**.
3. Because it isn't notarized, macOS will block it the first time. Pick one:
   - **Terminal (works every time):** open Terminal and run
     ```
     xattr -dr com.apple.quarantine /Applications/Ringlet.app
     ```
   - **System Settings:** try to open Ringlet, close the warning, then go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
4. Open Ringlet from Applications. A short welcome walks you through the rest.

You only have to do step 3 once. After that, updates install from inside Ringlet when it offers them.

**Coming from DuoBar?** Ringlet used to be called DuoBar. Quit DuoBar, drag it to the Trash, then install Ringlet. Your license and settings carry over.

<p align="center">
  <img src="screenshots/welcome-dark.png" width="420" alt="Ringlet welcome window">
</p>

### Permissions

macOS may ask for Bluetooth (your devices and their batteries), Location (only so macOS will show your Wi-Fi network's name), Focus, System Audio Recording (only for per-app volume, nothing is recorded or saved) and control of Music or Spotify (for the lock screen player). Ringlet only asks when you turn on something that needs it. Settings > General > Permissions shows each one.

## The beta and license keys

Ringlet is in a **free beta** right now. There's no store and nothing to pay for.

- Every install gets a **14 day trial** with everything unlocked.
- After that you need a license key. During the beta, keys are free and handed out to a limited number of testers. Want one? [Open an issue](https://github.com/nilloc0/Ringlet-releases/issues/new) and ask.
- Got a key? **Settings > License > Manage License**, paste it, click **Activate**.
- Keys are for one person, on Macs you own. Please don't share them. See [LICENSE.txt](LICENSE.txt) for the full terms.

Ringlet is closed source. This repo only holds the release notes, the update feed and the license, not the app's code.

## Feedback and bugs

Found a bug or have an idea? **[Open an issue](https://github.com/nilloc0/Ringlet-releases/issues)**.

The easiest way to report a bug: in Ringlet, go to **Settings > About > Send Feedback**. It copies a report with the app log and any crash details, with your name, network names, device names and license info stripped out first. Paste that into the issue.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for every version.

---

© 2026 Collin Miller. Ringlet is licensed, not sold. See [LICENSE.txt](LICENSE.txt).
