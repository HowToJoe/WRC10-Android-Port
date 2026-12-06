# WRC 10 for Android - shippable porting release v1

Everything needed to port and install WRC 10 on Android from your own game dump, in one
folder. **No copyrighted game data is included**: there is no XCI/NSP, no RomFS, no
`prod.keys`/`title.keys` and no `shaders.dmsv` here. You supply your own dump and keys; the
tools in this folder do the rest.

## Download

The kit is the `WRC10_Release.zip` asset of the v1.0.0 release:
https://github.com/HowToJoe/WRC10-Android-Port/releases/tag/v1.0.0

- APK `Wrc10_release_v2.apk` SHA-256:
  `a1679e66e4a879c2b16caa9ddb5834100aa20a127c57b3248e69aaf3ce4a0df1`
- The archive's SHA-256 is printed on the release page; every file inside it is listed in
  `checksums.sha256`.

## What you need

- A Windows PC with about **45 GB** free: the dump (14 GB), the porter's extraction
  (14 GB), the data pack (14 GB) and the build files.
- **Tested device:** a POCO F6 Pro (Snapdragon 8 Gen 2, 12 GB RAM, Adreno 740) on Android,
  Handheld mode, with the bundled Turnip 27 driver. **Other Adreno phones on Android 10 or
  later** may work (the APK's Turnip driver is built for Adreno), but they are untested.
  Phones with a non-Adreno GPU are not supported by the bundled driver.
- About 15 GB free on the phone for the data pack.
- Your own copy of WRC 10 (XCI or NSP) and your console's `prod.keys`.

## Before you start (phone setup)

1. On the phone: Settings > About phone > tap *Build number* 7 times to unlock
   *Developer options*.
2. In Developer options: turn on **USB debugging**, and set *Stay awake* (or keep the
   screen on) while you transfer.
3. Connect the USB cable, set the USB mode to **File transfer**, and accept
   **"Allow USB debugging?"** on the phone (tick *Always allow from this computer*).
4. Keep `android-sdk\platform-tools\adb.exe` as your adb: every command below uses it.
   `adb.exe devices` should list your phone as `device`.

## What is in the box

| Path | What it is |
|---|---|
| `Wrc10_release_v2.apk` | The signed Android build (package `org.nx2a.t01003e3014afe000.probe001`) with the capture-all mode. |
| `tools\port_gui.bat` | The porting GUI: back up phone, inspect dump, port the game, send data, captures. |
| `tools\port_gui.py` | The GUI itself; every step streams into a log with `[RED]` lines on failure. |
| `tools\porter_run.py` | Runs the porter and then the shader patch step (the GUI's auto-patch). |
| `tools\patch_shaders.py` | Marks the shader bundle's storage images as written (a no-op when the porter did). |
| `tools\phone_backup.py` | Pulls APKs and game files off a phone, retrying when adb drops. |
| `tools\push_data.py` | Sends a data pack to the phone for an installed APK, retrying when adb drops. |
| `tools\capture_loop.py`, `tools\merge_captures.py` | Enable capture-all on the phone, pull the captured shaders and merge them into the build's bundle. |
| `tools\convert_xci.bat`, `tools\nx_extract\` | XCI/NSP -> ExeFS + RomFS converter (for inspecting a dump; a port does not need it). |
| `tools\dotnet10\` | The .NET runtime the converter needs. |
| `python\` | Python 3.11 with every dependency the porter and the GUI need. |
| `nx2android\` | The porter (extraction, rewrite, shaders, host, APK, data pack). |
| `android-sdk\platform-tools\` | adb. |
| `android-sdk\ndk\28.2.13676358\` | The Android NDK the host library is built with. |
| `dotnet-sdk\` | The .NET SDK the shader translator is built with. |

Nothing has to be installed: double-click `tools\port_gui.bat` and use the bundled Python,
NDK, .NET SDK and adb.

## The main path: port the game, install it

Open `tools\port_gui.bat` and use the **Port the game** tab:

- **Game folder (holds the XCI/NSP)** - the folder with your dump
- **prod.keys** - your own keys
- **Output folder** - where the APK and the data pack go (blank: the game folder)
- **Install on the phone when done** - tick it to install on the connected phone
- **Shaders bundle** - leave blank on the first run (see below)

One porter run extracts the dump, rewrites the modules, produces the Vulkan shaders,
builds the host library with the bundled NDK, makes the APK and writes the data pack
(`<App>-data\` with `mods\`, `RomFS\`, `shaders.dmsv`, `env.txt`).

## The shaders (why the first run can be empty)

WRC 10's shaders are stored inside its `.PKG` containers in a form the split cannot read
(verified: no shader data is readable from the dump), so the porter cannot generate the
bundle from the files alone. The port handles that:

1. The first port finishes with an **empty** shader bundle and writes
   `DM_CAPTURE_ALL=1` into the app's `env.txt`.
2. Install it on the phone and play. The app saves every shader it sets into
   `files\captured_shaders\`.
3. In the GUI, **Extra: captures** -> *Pull and merge captures*: it pulls the folder into
   `<game folder>\<title ID>_build\android\captured_shaders` and merges it into the bundle.
4. Port again with the Shaders bundle field empty: the merged bundle is reused. Play more
   modes and repeat until the captures stop growing.

If you already have a complete `shaders.dmsv`, put it in the **Shaders bundle** field and
skip all of this.

## The shipped APK (if you already have a data pack)

`Wrc10_release_v2.apk` is the same build as a ready-made package. Install it with the
bundled adb:

```bat
android-sdk\platform-tools\adb.exe install -r Wrc10_release_v2.apk
```

then push a data pack to it with the GUI's **Extra: send data** tab (package
`org.nx2a.t01003e3014afe000.probe001`) or:

```bat
python\python.exe tools\push_data.py android-sdk\platform-tools\adb.exe "D:\...\Wrc10-data" org.nx2a.t01003e3014afe000.probe001
```

The porter's own APK (`org.nx2a.t01003e3014afe000`) is a separate package, so it installs
beside the shipped one instead of replacing it.

## The other tabs

- **Back up phone**: pulls the APKs and the app files off the phone into a folder on the PC.
- **Extra: inspect dump**: `nx_extract` writes `ExeFS\`, `RomFS\`, `control.nacp` and
  `icon.jpg` from your dump. Optional: the porter extracts the dump by itself. Tick
  "Manifest only" to list the files without writing 14 GB.
- **2. Patch shaders**: for bundles made by older porter builds; the current porter already
  marks the storage images itself, so it reports "nothing to patch".

## In-game options

Open the ☰ menu, **Game** tab:

- **Frame rate** - 30 (the game's own), 60, 120, Unlock (the next start takes it). 120 and
  Unlock only raise the cap: the phone decides what it can actually sustain, so they do
  not guarantee 120 FPS (or any rate above what the hardware holds).
- **Shadows** - on (the game's own config) or off (all shadows off). The PS4 shadow tier
  is not used: it crashes the Monte Carlo loading screen on this build.

The host serves the engine's fast-tier **15 ms frame target** and 0.66 resolution floor,
and keeps the game's own FXAA. The 15 ms figure is the engine's target, not a guarantee:
the measured result on the tested phone is 60 FPS stable.

## Known state

- Livery: fixed (the car keeps the game's own livery instead of a never-written scratch).
- Ambient: fixed (the probe capture and the engine's noise volumes are written properly).
- Paint speckle: much reduced, not eliminated; the leading hypothesis is the IBL probe
  array's missing mip chain (measured, not proven).
- Performance: 60 FPS stable on the tested POCO F6 Pro (Snapdragon 8 Gen 2, 12 GB RAM),
  Handheld mode, Turnip 27 driver. Other Adreno phones are untested.
- Texture swizzling artefacts in some maps (Monte Carlo among them).
- A small shadow pop-in at the rear of the car on most maps (cosmetic, not game-breaking).
- The project's full record is in `GITHUB_PAGE.md`.

## Legal and notices

WRC 10 is copyrighted by its rights holders. This kit contains no game assets, keys or ROMs
and grants no right to the game. Use it only with a dump you lawfully own.

The kit includes open-source components (nx2android, Mesa Turnip, Ryujinx's translator,
LibHac, the Android NDK, the .NET SDK, Python and its packages); their licenses and the
full-text locations are in `THIRD_PARTY_NOTICES.md`.
