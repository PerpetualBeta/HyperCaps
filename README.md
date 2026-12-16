# HyperCaps

A macOS utility that turns Caps Lock into a Hyper Key — one key that sends `control` `option` `shift` `command` simultaneously. Create powerful, conflict-free keyboard shortcuts for any app.

## Requirements

- macOS 14 (Sonoma) or later

## Installation

Two formats on every release — both signed and notarised, pick whichever suits:

- **[Installer (`.pkg`)](https://github.com/PerpetualBeta/HyperCaps/releases/latest/download/HyperCaps.pkg)** — recommended for first-time installs. Double-click to run; macOS Installer places the app in `/Applications` without quarantine or App Translocation.
- **[Download (`.zip`)](https://github.com/PerpetualBeta/HyperCaps/releases/latest)** — unzip and drag `HyperCaps.app` to your Applications folder.

Or install it with [Homebrew](https://brew.sh):

```sh
brew install --cask perpetualbeta/jorvik/hypercaps
```

After installation:

1. Launch HyperCaps — a Caps Lock icon appears in your menu bar
2. Grant the Accessibility permission. Below macOS 27.3 the system prompt appears; on macOS 27.3 and later macOS shows no prompt, so follow the explainer behind **Grant Access** in Settings

## How It Works

HyperCaps remaps Caps Lock at the HID level so it acts as a modifier key rather than a toggle. Hold Caps Lock and press any other key to send a shortcut that includes all four modifier keys at once — a combination no application will ever conflict with.

| You press | macOS receives |
|-----------|----------------|
| Caps Lock + E | `control` `option` `shift` `command` `E` |
| Caps Lock + Space | `control` `option` `shift` `command` `space` |
| Caps Lock + ⏮ (a media key) | `control` `option` `shift` `command` `F7` |
| Caps Lock alone | Nothing (consumed silently) |
| `shift` + Caps Lock | Toggles Caps Lock on/off |

Caps Lock alone does nothing. It sits silently until you combine it with another key, giving you a completely new layer of keyboard shortcuts.

Media keys work too. Brightness, keyboard backlight, playback and volume keys are not ordinary key presses, and no app can bind them as a shortcut. With Caps Lock held, HyperCaps sends the function key printed on each one instead, so Caps Lock + ⏮ reaches your apps as a Hyper + `F7` shortcut and the track does not change.

## Caps Lock Toggle

Traditional Caps Lock isn't gone. Hold Shift and tap Caps Lock to toggle Caps Lock on and off. A centred HUD appears briefly to confirm the state.

## Menu Bar Icon

The Caps Lock icon in the menu bar reflects the engine state:

- **Outlined**: Engine is starting up (waiting for permission)
- **Filled**: Hyper Key is active

Click the icon to access:

- **Hyper Key Active** — toggle the engine on/off
- **Caps Lock status** — current on/off state
- **Modifier display** — shows which modifiers are being sent
- **Check for Updates…** — Sparkle-driven update check
- **Settings** — configure modifiers and permissions
- **About** — version info

## Settings

### Hyper Key Modifiers

Choose which modifiers the Hyper Key sends. All four are enabled by default, but you can disable any combination. At least one must remain active.

| Modifier | Default |
|----------|---------|
| Command (`command`) | On |
| Control (`control`) | On |
| Option (`option`) | On |
| Shift (`shift`) | On |

### General

- **Accessibility** — permission status and grant button
- **Show icon in menu bar** — hide the Caps Lock status icon while HyperCaps keeps running and remapping keys in the background. Your choice persists across launches, including login auto-start. *Shown only on macOS 14–15 — on macOS 26 (Tahoe) and later, use System Settings → Menu Bar, which provides this natively.*
- **Menu bar icon pill** — optional grey background for stronger contrast on busy or wallpaper-tinted menu bars (off by default)
- **Launch at Login** — start automatically when you log in

If you've hidden the status icon and want it back, simply re-open HyperCaps from your Applications folder — it reappears immediately.

Auto-updates are handled by Sparkle. Use the **Check for Updates…** entry in the menu to check on demand; Sparkle's prompt offers an "Automatically download and install updates in the future" checkbox the first time an update is available.

## Permissions

### Accessibility (required)

Needed to intercept keyboard events and inject modifier flags.

- Below macOS 27.3 the system prompt appears on first launch
- On macOS 27.3 and later there is no system prompt. **Grant Access** in Settings explains the flow: add HyperCaps under **+ → Recently Requested** and choose **Override System Protections**. A grant of **Choose Apps** does not work and shows as **Limited**
- Grant in: **System Settings → Privacy & Security → Accessibility** (macOS 26 and earlier) or **System Settings → Privacy & Security → System & App Protection Override** (macOS 27.3 and later)
- Without this, the Hyper Key will not function

## Important: System Settings Caps Lock

macOS System Settings must have Caps Lock set to its **default behaviour**. If you have previously remapped Caps Lock to Escape, Control, or No Action in **System Settings → Keyboard → Keyboard Shortcuts → Modifier Keys**, reset it to "Caps Lock" before using HyperCaps.

HyperCaps will alert you on launch if it detects a conflicting system-level remap.

## Building from Source

HyperCaps uses Swift Package Manager. No Xcode project is required.

The build is driven by the shared [`release.mk`](https://github.com/PerpetualBeta/jorvik-release) Make include, so `jorvik-release` has to be checked out **beside this repo** — the Makefile looks for it at `../jorvik-release/`. macOS ships GNU Make 3.81 as `make`, which is too old, so `gmake` comes from [Homebrew](https://brew.sh).

```bash
brew install make   # GNU Make 4+, if you do not already have gmake
git clone https://github.com/PerpetualBeta/jorvik-release.git
git clone https://github.com/PerpetualBeta/HyperCaps.git
cd HyperCaps
gmake build
open .build/HyperCaps.app
```

## How It Works (Technical)

HyperCaps operates in three layers:

1. **HID remap** — uses `hidutil` to remap Caps Lock (USB usage `0x39`) to F18 (`0x6D`) at the hardware input level
2. **CGEvent tap** — a global event tap intercepts F18 key events and injects the configured modifier flags into any key pressed while F18 is held. Media keys arrive as system-defined events, so while F18 is held the tap consumes them and posts the matching function key (⏮ → F7, ⏯ → F8, ⏭ → F9, and so on) with the modifier flags added
3. **IOKit** — directly toggles the physical Caps Lock LED state for the Shift+Caps Lock toggle

The `hidutil` remap is cleaned up on quit, and safety handlers ensure cleanup on SIGTERM, SIGINT, and atexit. All blocking operations (process spawning) run on background threads to keep the main run loop responsive.

## Troubleshooting

### The Hyper Key doesn't work

Make sure HyperCaps has **Accessibility** permission in System Settings → Privacy & Security → Accessibility. You may need to remove and re-add it if you've rebuilt the app.

### Caps Lock is set to "No Action" in System Settings

HyperCaps needs the system-level Caps Lock mapping set to its default. Go to **System Settings → Keyboard → Keyboard Shortcuts → Modifier Keys** and set Caps Lock to "Caps Lock". HyperCaps handles the remapping itself.

### The menu bar icon stays outlined

The engine is waiting for Accessibility permission. Check System Settings → Privacy & Security → Accessibility and ensure HyperCaps is listed and enabled.

### Caps Lock LED doesn't toggle

The LED toggle requires Shift + Caps Lock (a bare tap). If you pressed another key while Caps Lock was held, it counts as a Hyper Key combo and the toggle is suppressed.

---

HyperCaps is provided by [Jorvik Software](https://jorviksoftware.cc/). If you find it useful, consider [buying me a coffee](https://jorviksoftware.cc/donate).
