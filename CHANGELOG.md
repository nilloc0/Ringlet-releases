# Changelog

## Ringlet 5.2 (build 22)

Bug fixes and small improvements under the hood.

### Fixed

- General stability and reliability fixes.

## Ringlet 5.1 (build 21)

Every app gets its own volume.

### New

- **Per-app volume.** Each app playing sound gets its own slider in the panel, right under the main volume. Turn a loud video down without touching your music. Click an app's icon to mute it, and click again to bring it back. The Sound page lists every app that has used audio. Your levels are remembered, even after an app quits. The first time you move a slider, macOS asks you to allow System Audio Recording. Ringlet uses that only to change the volume, and never records or saves any audio. Needs macOS 14.2 or later.

### Better

- **Works with VoiceOver.** Buttons, pickers and controls now have proper labels.
- **Respects Reduce Motion.** With Reduce Motion on in System Settings, Ringlet's animations stay calm.
- **Focus permission from Settings.** You can allow Focus access right where the Focus options are.
- **Safer feedback reports.** Your name, network names and other personal details are removed before a report is copied.

### Fixed

- Open at login works reliably. If macOS still needs your approval, Ringlet opens Login Items for you.

## Ringlet 5.0 (build 20)

A fresh look, and a Ringlet that's yours.

### New

- **Make it yours.** Pick any color for the ring, make your own profiles with their own names and icons, and choose which pieces show when the icon unfolds, in your order.
- **Share your look.** Copy your setup as a short code. A friend pastes it in and gets your ring, colors and all.
- **A new Settings.** A sidebar with everything in its place, and visual pickers for style, color, profile and hover.
- **One panel for everything.** Colored icons and only what matters up front. Mute, Keep Awake and Energy Mode now live in a row at the bottom of the panel, and right-click opens the panel too. Option-click the icon for Settings and Quit.
- **Pop the panel out.** Drag the panel away from the menu bar and it becomes its own floating window.

### Better

- **Lighter in the background.** Ringlet idles at about half the CPU it used before and slows right down while your displays sleep.
- **Steadier numbers.** CPU and memory no longer flicker between nearby values.
- **Your monitor's real name** shows next to its brightness slider.
- The panel always stays fully on screen.

### Fixed

- Ringlet no longer freezes at launch while macOS waits for Bluetooth permission.
- The lock screen stops its timers while your displays sleep.

## Ringlet 4.1 (build 18)

### Fixed
- Energy Mode works on desktop Macs (it was changing the battery setting on Macs without one) and on Macs without High Power, which use the older Low Power switch.
- The Energy Mode switch no longer asks the system for the current mode every second while the Battery page is open.
- Keep Awake ends on time even if the Mac slept in between, and keeps counting while a menu is open.
- "Using the Most Energy" stops checking as soon as the panel closes, even if macOS never told the page it went away.
- One-click headphones now really lists the ones you used last. macOS reports the same "last used" time for every device, so Ringlet keeps track itself.
- External monitor brightness picks up changes made with the monitor's own buttons, reconnects after the monitor wakes from sleep, and won't show the wrong monitor's name when AirPlay or Sidecar screens are connected.
- Quitting Ringlet from Activity Monitor or an installer is no longer reported as a crash on the next launch.
- Checks your Focus status every 6 seconds instead of every 2.5 while the panel is closed, a little less work in the background.

## Ringlet 4.0 (build 17)

### New
- **Energy Mode switcher.** Low Power, Automatic and High Power (on Macs that have it), like Apple's battery menu: on the Battery page and in the right-click menu. It sets the mode for what you're running on right now, battery or power adapter, so each keeps its own. macOS asks for your password or Touch ID to change it. Replaces the old Low Power Mode switch.
- **Keep Awake.** Right-click > Keep Awake keeps your Mac and its screen from sleeping for 30 minutes, 1, 2 or 5 hours, or until you turn it off. The menu shows how long is left, and it lets go on its own.
- **Using the Most Energy.** The Battery page shows the three apps using the most energy right now (Chrome's helpers count as Chrome), the same measure as Activity Monitor. It only checks while the page is open.
- **External monitor brightness.** Monitors that support DDC (most do) get their own brightness slider in the right-click menu, next to the Mac's. Hover a slider to see which screen it controls.
- **Battery health history.** Ringlet saves your battery's capacity and cycle count once a day, and the Battery page shows the trend as a small chart: "Since Aug 1: 99% to 96%, 46 cycles".
- **One-click headphones.** Your two most-used headphones show up in the right-click menu: Connect AirPods Max, Disconnect AirPod pro 3s. Other people's AirPods you paired once are left out.

### Improved
- **Lighter on your battery.** Ringlet uses about a third of the CPU it did at idle: Wi-Fi signal is checked every 5 seconds instead of every second while the panel is closed (instantly when you change networks), and the icon only redraws when a change is big enough to see.

## Ringlet 3.6 (build 16)

### Fixed
- No more dark square around the lock screen ring: its shadow is soft and follows the ring, and the green charging glow isn't clipped.
- At your Charge Limit the lock screen reads "Charge limit reached" instead of cutting off, and the greyed-out Charge to Full Now button shows up on light wallpapers.
- The lock screen ring sits a little lower, away from the clock.

### New
- **What's New.** After an update, Ringlet shows that version's release notes once. Open them again from Settings > General > Help.

## Ringlet 3.5 (build 15)

### New
- **Liquid Glass.** The panel's cards and profile buttons are Liquid Glass on macOS 26 and later, tinted with your ring's color. A Glass tint slider in Settings > Icon goes from clear to tinted, and each profile keeps its own tint, so the glass shifts color when you plug into a display or leave.
- **Ringlet on the lock screen (beta).** While your Mac is locked, your ring shows between the clock and the password field, with battery status and your AirPods and keyboard levels underneath. Moments play there too. Click the ring and it rolls back to the middle and swallows everything; click again and it rolls out, with your status beside it and the rest popping out underneath. It's built into Ringlet, no extra app, never takes your typing away from the password field, and goes away the moment you unlock. Turn it on in Settings > General. It's still in beta: report anything odd on GitHub.
  - **Charge to Full Now** on the lock screen when your battery is on hold, for when you lock up and leave.
  - **While you were away:** "Locked 2h 14m · used 6%", so you can see if something drained your battery while you were gone.
  - **Now Playing** from Apple Music and Spotify, with artwork, play/pause, skip and a bar showing how far into the song you are. A switch hides song names and artwork if you'd rather not show them.
  - **Plugging in while locked** makes the ring swell with a green glow, like iPhone StandBy.
- **OLED Care.** A setting near the top of Settings > General that slowly moves the lock screen ring a few points every few minutes, so nothing sits in one spot all night. Off by default.
- The lock screen steps aside while a screen saver is running.

### Improved
- **Charge to Full Now respects your Charge Limit.** If you capped charging at, say, 95% in System Settings > Battery, the button charges to 95%, not 100%, and greys out once you're there. The status reads "Charged to your 95% limit" in the panel and "Charge limit reached" on the lock screen.
- The lock screen ring now centers on every display you have connected, shows up reliably on all of them (even a display that wakes up late), re-centers if you plug in or unplug a display while locked, and updates twice a second.
- **Sharper unfolded icons.** The battery is drawn to its real level instead of jumping in quarters, glows green on power, and shows a bolt while charging. Volume shows its percentage like the others, and headphones show which ones (AirPods, AirPods Max) in blue. Ethernet gets its own icon instead of a globe. CPU, memory and disk stay monochrome until they're worth noticing, then turn orange or red.

## Ringlet 3.2 (build 10)

### New
- **Charge to Full Now.** When macOS is holding your battery at 80% (Optimized Battery Charging or a Charge Limit), the Battery page and the right-click menu show a Charge to Full Now button. It's Apple's own override, so it lasts until you unplug and doesn't change your settings. No need to keep Apple's battery icon around just for this.

### Improved
- **A simpler right-click menu.** It's down to quick actions: volume and brightness sliders, switch profiles, mute sound or the microphone, open Settings, quit. Wi-Fi and outputs are in the panel (left click), and everything else (icon size, fold delay, hover, alerts, moments, license, updates, troubleshooting) is in the Settings window.
- The Welcome Tour moved to Settings > General.

## Ringlet 3.1 (build 9)

### New
- **Make the profiles your own.** Desk, On the Go and Quiet are now yours to set up. Pick a profile in Settings > Icon and change the ring, center, dots, color or ring style: the changes save to that profile, so it comes back exactly that way next time, whether you pick it or automatic profiles switch to it. A Reset button puts any profile back to how it shipped.
- If you had a custom setup from an older version, a Save as menu lets you keep it as one of the three profiles.

### Improved
- The last DuoBar names are gone: Ringlet's logs and support files now live in folders named Ringlet. They move over by themselves the first time 3.1 opens.

## Ringlet 3.0 (build 8)

The biggest update since the first release. Ringlet now adapts to where you are, shows more of what's going on inside your Mac, and the whole app got a polish pass.

### New
- **Automatic profiles.** Turn it on in Settings > Icon and Ringlet switches to Desk when you plug into a display or Ethernet, On the Go when you leave, and Quiet during a Focus. Pick a profile yourself and it sticks until your setup changes. The new profile swipes through the middle of the ring when it switches.
- **Live power draw.** The Battery page shows how many watts your Mac is using, what the charger is delivering, and how fast the battery is charging or draining.
- **Running Hot moment.** When macOS starts slowing your Mac down to cool it, a flame rises through the ring. A snowflake shows when it cools off. The CPU page shows the current heat level too.
- **Accessory battery alerts.** Get a notification when AirPods, a keyboard or a mouse drops to 20% and again at 10%. On by default, with a switch in Settings > General.
- **Welcome window.** New installs get a quick setup: Wi-Fi names, hiding Apple's duplicate icons, automatic profiles and open at login. Open it any time from the right-click menu (Welcome Tour).
- **App icon.** Ringlet has its own icon: the ring on dark glass. It shows in Finder, Launchpad, Settings and on the installer disk.

### Improved
- **Wi-Fi names.** The Wi-Fi page and Settings > General explain why macOS needs Location access to show your network name, with an Allow button. Ringlet no longer asks out of nowhere at launch.
- **Centered moments.** Every symbol in a moment (Focus, AirPods, drives, mute and the rest) now sits dead center in the ring.
- **Device icons.** iPhone, iPad, Apple Watch, Mac and Apple Pencil get their own icons in Bluetooth, and renamed AirPods are recognized. Sound outputs show what they are: built-in speakers, a display, AirPlay, Bluetooth or USB.
- **Sound outputs update instantly** when you plug something in, and hidden virtual devices from meeting apps are left out of the list.
- **Top apps.** The busiest apps on the CPU and Memory pages are grouped by name, so a browser's helper processes count as one app.
- **Calmer network moments.** Waking from sleep or switching networks no longer plays Network Lost and Back. Ringlet waits a few seconds before calling the connection lost, and only says Back if it said Lost.
- **Lighter on your Mac.** Ringlet checks the Wi-Fi name every 15 seconds instead of every second, and still idles under 1% CPU with about 14 MB of memory.

### Fixed
- The icon could be drawn taller than the menu bar on some screens. It now sizes itself to the bar.
- AirPods battery levels now show in the panel and in the headphones moment.
- Mounting a disk image (an installer, or Ringlet's own update) no longer plays the drive moment.
- A Focus whose symbol macOS doesn't share now shows the moon instead of nothing.
- "This Session" network totals could be up to three times too high. They now count real bytes.
- Scrolling on the icon to change the volume went the wrong way with natural scrolling. Fingers up is now always louder.
- The Wi-Fi page showed your Ethernet IP address when docked. It now shows the Wi-Fi address.
- With Location off, the Wi-Fi page said "No other networks found" when macOS was just hiding them. It now tells you to allow Location.
- Disconnected Bluetooth devices no longer show an old battery level.
- Speeds and sizes said "Zero KB" instead of "0 KB".
- The Low Power Mode and Mute Microphone switches now line up with every other switch.
- The bottom of Settings > General was cut off.
- If Ringlet launched while offline, it waited six hours to check for updates again. It now retries at the next check.
- The Buy button pointed at the wrong website.

## Ringlet 2.3 (build 6)

### Fixed
- Settings showed the wrong choices for the ring, center and dots (for example "Battery" while the ring was showing memory). They now always match the icon and update the moment anything changes.
- The selected profile and color stayed highlighted after picking a different one.

## Ringlet 2.2 (build 5)

### New
- **Updates install themselves.** When a new version is out, click Install in the panel, the right-click menu or Settings > License. Ringlet downloads it, checks it's genuine, swaps itself out and restarts. No browser, no DMG, no Terminal command.
- Every update is signed. If a download doesn't match what was published, Ringlet refuses to install it.

## Ringlet 2.1 (build 4)

### New
- When an update is out, a banner at the top of the panel says so. Click it to download.
- Ringlet checks for updates every few hours and when your Mac wakes up, not just once a day.

### Fixed
- The update check now reads from the Ringlet releases page on GitHub.

## Ringlet 2.0 (build 3)

DuoBar is now **Ringlet**. Your license key and settings carry over. Quit DuoBar and drag it to the Trash before installing.

### New
- **Unfold.** Hover over the icon (or click it, your choice) and the ring spins open into separate battery, Wi-Fi, network and sound icons. Click one to open its page right under it.
- **Moments.** The icon plays a short animation when something changes, then goes back to normal: Focus on and off, charger in and out, mute, volume, network lost and back, AirPods connecting, low battery and drives plugging in.
- **Stats panel.** Pages for Wi-Fi (nearby networks, join saved ones), Bluetooth (devices with battery levels, connect and disconnect), Sound (output picker, mic mute), Battery (health, cycle count, Low Power Mode), Network, CPU and Memory (live graphs and top apps) and Disk (free space, eject).
- **Make it yours.** Put any of 8 readings in the ring, center or dots. Three ring styles (solid, gradient, segmented), nine colors and three profiles: Desk, On the Go and Quiet.
- **Settings window.** A real window with General, Icon, Moments and License tabs. It stays open when you click into other apps.
- **Brightness slider** and a **Bluetooth on/off switch** in the panel.
- **Updates.** Ringlet now checks for new versions and shows a Download button in Settings > License.

### Fixed
- Battery health now matches System Settings. The measured capacity in mAh is shown under it.
- Network dots now follow your actual traffic: one dot when idle, full while downloading.
- The center showed the Ethernet icon while on Wi-Fi.
- The volume slider in the panel lagged.
- The Wi-Fi icon flickered when the signal sat between two bars.

### Performance
- About 0% CPU when idle and around 15 MB of memory. The panel and Settings window use nothing once closed.

### Installing
This build isn't notarized by Apple yet. After dragging Ringlet to Applications, run this once in Terminal:

```
xattr -dr com.apple.quarantine /Applications/Ringlet.app
```

## DuoBar 1.1 (build 2)
- First tester build: battery ring, Wi-Fi glyph and volume dots in one icon, click to expand, license keys and a 14-day trial.
