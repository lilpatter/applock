# App Lock

Lock the apps you choose behind Touch ID. A small native app for macOS 14 and later, by PG.

**[Download the latest release](https://github.com/lilpatter/applock/releases/latest)**: open `AppLock_<version>_universal.dmg` and drag App Lock to Applications. The `.zip` holds the same app.

More at [lilpatter.github.io/applock](https://lilpatter.github.io/applock/).

<p align="center"><img src="screenshots/lock.jpg" width="100%" alt="Calendar's window covered by App Lock: Calendar Is Locked, with the Touch ID sensor glyph, Use Password… and Quit Calendar." /></p>

## What it does

- **Like Require Face ID on iPhone.** The apps you choose stay covered until you unlock them with Touch ID or your password.
- **Touch ID right on the lock screen.** Touch the sensor and the app opens, with no dialog in the way.
- **Every window, wherever it goes.** On every display, in full screen, in the Stage Manager strip, and back from being minimized or hidden. New windows are covered from their first frame.
- **Menus too.** A locked app's menus are hidden behind a cover that blends into your wallpaper, until it's unlocked. With Accessibility access, a menu opened anyway is closed at once. The Apple menu, Control Center and Spotlight stay available.
- **Notifications, if you want.** An optional setting blurs notifications from locked apps (needs Accessibility access).
- **Locks when you leave.** Right away, after 1, 5, 15 or 60 minutes, or only when the Mac locks. Every app locks when the Mac sleeps or its screen locks.
- **Hard to switch off.** Turning App Lock off, removing an app, and quitting all ask for Touch ID or your password.
- **Updates itself.** From this page's releases, checked against GitHub's SHA-256 checksum, once your Mac has been idle for a few minutes. Turn it off in Settings › Updates.
- **Feels like part of macOS.** A System Settings-style window, a menu bar extra, Open at Login, and English and Danish.

## Screenshots

<p align="center"><img src="screenshots/main.jpg" width="100%" alt="App Lock's window: the App Lock switch above the protected apps, Calendar and Journal, each with its own switch." /></p>

## Installing

App Lock isn't notarized by Apple yet, so the first time you open it macOS says it can't check it. Choose **Done**, open **System Settings › Privacy & Security**, and click **Open Anyway** next to App Lock. You only do this once: from version 1.1, App Lock installs its own updates.

Coming from 1.0? Install 1.1 over it once, and allow Accessibility access again if you use notification covers. Later updates keep it.

To check a download is the real one, compare its SHA-256 hash with the one on the release page:

```bash
shasum -a 256 ~/Downloads/AppLock_1.1.0_universal.dmg
```

## Good to know

App Lock is a privacy feature, not a security boundary enforced by macOS.

- It can't cover a minimized window's thumbnail in the Dock, or window previews in Mission Control and App Exposé.
- Notification covers are best effort: a banner may show for a moment before it's covered.
- Someone with an administrator account can force it to quit with Activity Monitor or `kill`. Locking Activity Monitor and Terminal as well makes that harder.

## Requirements

macOS 14 Sonoma or later, on Apple silicon or Intel. Touch ID is optional; without it, App Lock asks for your password.

## Credits

Made by [PG](https://lilpatter.github.io).

---

© 2026 PG. All rights reserved. App Lock is free to download and use. Its source code is not public.
