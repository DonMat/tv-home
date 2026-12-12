# tv-home

**Make a slow, ad-filled Android TV fast and clean again.** Debloat it over Wi-Fi and give it a
tiny Apple TV-style home screen with rotating nature wallpapers. You can hand the whole thing to
Claude Code with one prompt, or do it by hand with the scripts here.

![Before: Google TV home with a sponsored hero. After: clean dock over a Lake Louise wallpaper](before-after.png)

On a 2 GB TCL Google TV this disabled 25 bloat apps and cut the home screen's memory use from
192 MB to 83 MB. Everything is reversible: packages are disabled, never uninstalled.

## Do it with Claude Code (easiest)

1. On the TV: Settings → System → About → press OK on **Build** 7 times → back → Developer options
   → turn on **USB debugging**. Keep the TV on, on the same Wi-Fi as your computer.
2. Clone this repo, open Claude Code inside it (so it can reuse the launcher and scripts), and paste:

   ```text
   My Android TV is slow and full of ads. Find it on my Wi-Fi, connect over ADB, and debloat it:
   disable the manufacturer's ads, telemetry and junk (reversibly, never uninstall), asking me first
   about apps and features I might use. Then build and install a fast, minimal Apple TV-style home
   screen with a dock of my favourite apps and rotating nature wallpapers. Back up before changing
   anything, check every step with screenshots from the TV, and give me a restore script.

   Heads-up from people who've done this: use the adb-shell Python package if macOS blocks adb; on
   Google TV also disable com.google.android.tungsten.setupwraith or it hijacks the Home button; and
   test the Home button from inside an app.
   ```

3. Accept "Allow USB debugging?" on the TV when asked, then answer a few questions: which apps you
   use, which go in the dock, whether you want wallpapers.

The prompt is short on purpose; Claude works out the details. The gotchas below are there in case it gets stuck.

## Do it by hand (macOS)

```bash
./setup.sh                                                  # Python ADB client, JDK 17, Android SDK
tools/find-tv.sh                                            # finds the TV, saves its IP
tools/venv/bin/python -I tools/tv.py --probe                # model, Android version
tools/disable.sh examples/tcl-google-tv-g07/debloat.txt     # or your own list, see examples/
launcher/build-and-install.sh                               # build + install the launcher
```

Undo everything with `tools/restore.sh <the same list>`.

The build script reads a few environment variables: `STOCK_LAUNCHER` (classic Android TV sets use
`com.google.android.tvlauncher/.MainActivity`; the default is Google TV's), `JAVA_HOME`, `ANDROID_HOME`
and `BUILD_TOOLS` (set `BUILD_TOOLS=35.0.0` if `d8` from 34.0.0 crashes on JDK 21 class files).

## What's here

| Path | What it is |
|---|---|
| [PROMPT.md](PROMPT.md) | The prompt for Claude Code / any coding agent |
| [launcher/](launcher/) | The home screen. 4.7 MB including the wallpapers; plain Android, no network, no background services |
| [launcher/res/values/config.xml](launcher/res/values/config.xml) | Dock apps, hidden apps, Live TV app, grid columns |
| [tools/tv.py](tools/tv.py) | Pure-Python ADB client: shell, batch, screenshots, chunked APK push |
| [tools/find-tv.sh](tools/find-tv.sh) | Finds Android TVs on your Wi-Fi |
| [tools/type.sh](tools/type.sh) | Type into the TV's on-screen keyboard from your laptop (`tools/type.sh` alone prompts hidden, for passwords) |
| [tools/disable.sh](tools/disable.sh), [tools/restore.sh](tools/restore.sh) | Apply / undo a debloat list |
| [examples/](examples/) | Debloat lists per TV model |

## The launcher

- Clock, greeting and date top-left. Frosted pills top-right for **Inputs** (HDMI/AV/Live TV
  dropdown; the remote's Menu key opens it too), **Wi-Fi** (shows the network name) and **Settings**.
- A dock of your favourite apps. The focused app's name appears above it over a glow coloured from
  its banner. Press Down for every other app in a grid.
- The Wi-Fi pill shows the network name, or **Ethernet** / **Offline**. It reads the connection
  state from `ConnectivityManager`, so it stays right even when Android hides the SSID (Location off).
- The UI follows the TV's language: English and Polish are built in. To add one, copy
  `launcher/res/values/strings.xml` to `launcher/res/values-<lang>/strings.xml` and translate it.
- 12 nature photos crossfade every 10 minutes, with a scrim so text stays readable. To use your own
  photos, put 1920×1080 JPEGs in `launcher/my-wallpapers/` (git-ignored, so they never get committed)
  and rebuild. Credits for the defaults are in `launcher/WALLPAPER-CREDITS.md`.
- Deterministic D-pad focus, remembers the last tile (also after pressing Home from inside an app),
  picks up newly installed apps on return.

Change the dock: edit `config.xml`, then run `launcher/build-and-install.sh`.

## Gotchas we hit

- **macOS blocks the `adb` binary** on the local network ("No route to host"). `tools/tv.py` uses
  the `adb-shell` Python package instead.
- **Google TV hijacks the Home button.** With the stock launcher disabled, the setup app
  (`com.google.android.tungsten.setupwraith`) has a higher HOME priority than any third-party
  launcher. The install script disables it; `restore.sh` re-enables it.
- **Home opened the launcher behind the current app**, because of a stale home task from switching
  launchers. Force-stopping the launcher and `com.android.tv.settings` and pressing Home fixes it.
  The install script does this.
- **Chained `pm` commands** (`pm disable a; pm disable b`) can silently stop after the first. The
  scripts run one per shell call.
- **Apps installed from the Play Store didn't appear**, because the package broadcast was missed
  while another app was in front. The launcher re-checks with `getChangedPackages` on every return.
- **Unsplash blocks scripted downloads** with a bot check. The wallpapers come from Wikimedia
  Commons Featured Pictures instead.

## Supported TVs

Android TV and Google TV: TCL, Xiaomi/Redmi, Hisense, Sony, OnePlus, Realme, Nvidia Shield,
Chromecast with Google TV and most others. Not Samsung (Tizen), LG (webOS) or Fire TV.
Tested on: TCL Google TV (Android 11) and TCL BeyondTV (classic Android TV 11). Add yours to `examples/`.

## Recent changes

- **Translatable UI.** All on-screen text moved to `res/values/strings.xml`, with a Polish translation
  in `res/values-pl/`. AM/PM and the date follow the system locale.
- **Your own wallpapers.** JPEGs in `launcher/my-wallpapers/` (git-ignored) replace the default set at
  build time; the defaults in `assets/wallpapers/` are untouched.
- **Reliable network pill.** Online/offline comes from `ConnectivityManager` plus a network callback,
  so it no longer shows "Offline" while connected with Location off, or right after boot. Ethernet is
  shown as such.
- **Home from inside an app** returns to the last focused tile instead of jumping to the first dock app.
- **New debloat list** for TCL BeyondTV on classic Android TV 11:
  [examples/tcl-beyondtv-android11/debloat.txt](examples/tcl-beyondtv-android11/debloat.txt).
- **Build tweaks.** `BUILD_TOOLS` can be overridden (35.0.0 for JDK 21).
- **Dock config** in `config.xml` now lists this household's apps (YouTube, Disney+, Polsat Go,
  TVP VOD, Live TV); adjust it for yours.

## Credits

Inspired by [Gathin23/tv-vibehack](https://github.com/Gathin23/tv-vibehack). Wallpaper photos are
from Wikimedia Commons under their own licences, see
[launcher/WALLPAPER-CREDITS.md](launcher/WALLPAPER-CREDITS.md). Code is MIT, see [LICENSE](LICENSE).
