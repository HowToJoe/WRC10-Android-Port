# WRC 10 on Android - the port's story and its release

A port of **WRC 10** (Nintendo Switch, title `01003E3014AFE000`) to Android, built on
[nx2android], a Switch-to-Android compatibility layer with a Vulkan backend. This page is
the complete record: what was broken, how each bug was found, what was fixed, what was
measured, what remains, and how the release is assembled.

**Tested device:** a POCO F6 Pro (Snapdragon 8 Gen 2, 12 GB RAM, Adreno 740) with the
bundled **Turnip** Vulkan driver. Other Adreno phones on Android 10+ may work but are
untested; a non-Adreno GPU is not supported by the bundled driver.

---

## What the release contains

- `Wrc10_release_v2.apk` - the signed Android build (package
  `org.nx2a.t01003e3014afe000.probe001`) with run-time shader capture.
- `tools\port_gui.bat` - the Windows GUI for every step (back up phone, inspect dump,
  port the game, send data, captures).
- `nx2android\` - the porter (dump extraction, module rewrite, shader translation, host
  build, APK and data pack).
- `python\`, `android-sdk\` (adb + NDK), `dotnet-sdk\`, `tools\dotnet10\` - every toolchain,
  so nothing has to be installed.
- `tools\nx_extract` + `convert_xci.bat` - the XCI/NSP to files converter.
- No game data, no keys, no shader bundles: you supply your own dump and `prod.keys`.

Requirements: a Windows PC with ~45 GB free, an **Adreno** phone on **Android 10+** with
~15 GB free, your own WRC 10 dump and `prod.keys`.

Download: the `WRC10_Release.zip` asset of
https://github.com/HowToJoe/WRC10-Android-Port/releases/tag/v1.0.0. Checksums: the APK is
`a1679e66e4a879c2b16caa9ddb5834100aa20a127c57b3248e69aaf3ce4a0df1`; the archive's SHA-256 is
printed on the release page, and every file inside is in `checksums.sha256`.

---

## The port in one picture

| Layer | What it is |
|---|---|
| The game | WRC 10 for Switch: an NVN game on the KTUR engine, shipped by KT Racing |
| The host | nx2android: recompiles the game's ARM64 modules into an Android native library, replays its NVN calls on Vulkan, and serves Android input, audio, storage and the shared fonts |
| The GPU driver | Mesa **Turnip** (built for Adreno), loaded with adrenotools instead of the phone's own driver |
| The shaders | The game's Maxwell shaders translated to SPIR-V by `dmsh_xlate` (Ryujinx's translator, extended for this port), packed into the `shaders.dmsv` bundle |

---

## Timeline

### 2026-11-09 / 11-10 - bringing it up
The port ran on the phone: the menu drew, the touch gamepad worked, saves were served, and
the first rendering bugs were fixed (dirty-page texture uploads and the frame upload path).
The car, however, rendered **black**: its body albedo was empty on the GPU while the guest
memory held the livery.

### 2026-11-11 - the environment-probe fix (v10/v11) - *verified, never touched again*
The car's ambient light came from environment probes stored as **storage-image views over
block-compressed textures**: the engine described the same memory as `RGBA32UI` for a
dispatch to write and as `BC6H` for the lighting pass to read. The port created two
separate images, so the writes landed in one and the reads in the other. The fix is the
**block-texel alias**: one Vulkan image shared by both descriptions, keyed with the layer and
level counts. This is the port's most delicate fix; later work never touched it.

The same day, the toolchain was restored after the previous PC was lost (the handoff,
`RESTORE_REPORT.md`), and the v11 APK became the reference artifact.

### 2026-11-11 / 12 - the livery hunt
- **Phase A (assets).** The game's `.PKG` files are plaintext `PPKG` containers with a
  directory of paths; the textures inside are `PKGB`/`.PTX` payloads. The livery `.PTX` was
  located, decoded and uploaded byte-exactly.
- **Phase B/C (runtime).** Pass dumps and image readbacks showed the guest memory holding
  the livery while the GPU image stayed empty, and that the host was the side refusing to
  upload it.
- **The wrong theories.** "The bundle lacks shaders" (with the merged bundle, zero draws
  were skipped and the texture stayed empty), and the `gpu_w` flag (it was 0 at the car's
  first use in every measured session).
- **The root cause (verified).** At every livery-apply present, the engine copies a
  **512x512 scratch texture that nobody ever writes** over the car's 4096x4096 albedo
  (levels 0-4). The `.PTX` held the livery all along.
- **The fix** (`gfx_vk_exec.c`, `copy_t2t` + `vkimg_unwritten`): **skip a texture copy whose
  source was never given content** - no upload, no GPU write, and none of its aliased twins
  either - so the destination keeps the game's own data.
- **Verification.** All 11 albedo levels read back **byte-exact against the guest's bytes**
  (level 0 went from 0 to 8.4M non-zero bytes), and the menu showed the white/red Ogier
  livery.

### 2026-11-12 evening - the speckle campaign
The car's paint showed a per-pixel speckle the user called "shadow acne". Measured and
disproved: the shadow maps (identical with shadows off; the PS4 tier crashes the loading
screen), the paint shader's blue-noise `OpKill` (removed: no change), the G-buffer (clean),
the composite/tonemap (cannot invent noise), and the engine TAA (translated 31 more shaders;
it runs but does not remove the speckle).

What **was** wrong: the port ignored **every compute shader's storage-image writes**. The
engine generates its noise volumes and IBL prefilter chain through dispatches that write
storage images; the port believed those images were never written and skipped the copies
that carried them. Marking them written in the bundle **much reduced the speckle** and made
the distant trees **lit instead of black**. A side effect: the livery-apply copy started to
wipe the albedo, which the copy rule above fixed.

Remaining hypothesis (measured, not proven): the IBL probe array's **missing mip chain**.

### 2026-11-12 / 13 - performance
The engine's Switch-tier target is 32 ms (30 fps). The port now serves the engine's own
fast tier (`OptimalFrameDuration_ms = 15.0`, resolution floor 0.66 instead of 0.9):
**33.2 ms -> 20.7 ms per frame** in the same scene. The pause menu gained a **Frame rate**
row (30 / 60 / 120 / Unlock) and a **Shadows** row. A **Render scale** row was built
(probe35) but never deployed, and was dropped from the release.

### 2026-11-14 and later - migrations
The project moved **D: -> E:** (the D: volume was lost) with a hash-verified manifest
(`_migration_verify_20261114.txt`), and later **E: -> M:**. The handoff, the work-state and
every backup moved with it.

### 2026-12-05 / 12-06 - release engineering
- A clean, self-contained release folder with the whole toolchain (no keys, ROM or
  shaders), verified with an empty `APPDATA` so only bundled tools could be found.
- `porter --shaders` packs an existing bundle; a profile may allow an empty shader split;
  the host's capture-all mode saves every shader at creation.
- The porter now sets the storage-image written bit itself (no manual bundle patch).
- The GUI, the converter and the phone-backup/push tools with adb reconnect.
- On the phone: capture-all collected **1,038 shaders**, merged into a **1,048-shader**
  bundle (916 new), and the game rendered its menu with it.

---

## Where the shaders come from

WRC 10's shaders are assembled by the engine at run time; a byte-pattern search of the
whole RomFS (all 60 `PPKG` containers) and the executable modules for real captured shader
code matched **nothing**. So the bundle can only come from:

1. **Run-time capture** (the normal path): the app saves every shader it sets when
   `DM_CAPTURE_ALL=1` (written automatically when the bundle is empty), the GUI's
   **Extra: captures** tab pulls them and merges them into the bundle, and you port again.
   Repeat until complete.
2. **A bundle you already have** (the **Shaders bundle** field, reused automatically from
   the build folder when present).

---

## Verified facts vs. hypotheses

| Statement | Status |
|---|---|
| The livery bug was a never-written scratch copied over the albedo | **Verified** (readback byte-exact, 11 levels) |
| The probe fix (block-texel alias) is correct | **Verified** on the device |
| The compute storage-image writes were ignored | **Verified** (speckle reduced, trees lit) |
| The remaining speckle is the probe array's mip chain | **Hypothesis** (~50-60 %), not measured |
| The PS4 shadow tier is unusable on this build | **Verified** (crashes the loading screen) |
| The 15 ms target halves the frame time | **Verified** (33.2 -> 20.7 ms) |
| Shaders cannot be split from the dump | **Verified** (0 matches over 14 GB + modules) |

---

## Performance on the test device

**60 FPS stable** on the tested **POCO F6 Pro (Snapdragon 8 Gen 2, 12 GB RAM)**,
**Handheld mode**, with the **Turnip 27** driver. Other Adreno phones are untested.

The technical basis is the engine's fast-tier frame target (15 ms) and resolution floor
(0.66) served by the host instead of the Switch tier's 32 ms / 0.9 - measured at
33.2 ms -> 20.7 ms per frame in the Monte Carlo scene before the final tuning.

The 15 ms figure is the **engine's target, not a guarantee of 60 FPS**: the phone decides
what it can sustain. The Frame rate row's 120 and Unlock options only raise the cap; they
do not make the hardware reach those rates.

## Known issues

- Paint speckle on the car remains (much reduced); the probe mip chain hypothesis is not
  proven.
- **Texture swizzling artefacts in some maps**, including **Monte Carlo** (there are more).
- A **small shadow pop-in at the rear of the car** on most maps - cosmetic, nothing
  game-breaking.
- The PS4 shadow tier is not used (it crashes the loading screen); shadows are on (the
  game's own) or off.
- Two architecture-rule test failures in the porter repository predate this release (a
  WRC10 driver path in shared code; another game's profile status).

---

## Documentation map

| File | What it holds |
|---|---|
| `README.md` (in the release) | What the kit contains, requirements, and how to port and install |
| `GITHUB_PAGE.md` | This page |
| `HANDOFF_WRC10_LIVERY.md` | The master technical record: every investigation, measurement, dead end and fix (16 sections, 2026-11-09 to 12-06) |
| `LIVERY_WORK_STATE.md` | The work state after the v11's source was recovered from its binary; the livery fix and later release notes |
| `RECONSTRUCTION_PROBE_ALIAS.md` | How the v11 block-texel alias was reconstructed from a binary and a device log |
| `RESTORE_REPORT.md` | The toolchain restore after the previous PC was lost |
| `NEXT_STEPS.md` | The early project plan (kept for history) |
| `nx2android/docs/ARCHITECTURE.md` | How the porter and the Android host are put together |
| `nx2android/docs/DEVELOPMENT_GUIDE.md` | How to build and use the porter |

---

## Credits and legal

The port stands on [nx2android], Mesa's **Turnip** driver, Ryujinx's shader translator,
LibHac (for the dump reader) and the .NET and Python ecosystems. The licenses of every
included component (nx2android MIT, Turnip MIT, Ryujinx MIT, LibHac MIT, libadrenotools
BSD-2, flip BSD-3, Vulkan-Headers, libvpx, stb_vorbis, bcdec, zstd, the Android NDK, the
.NET SDK, Python and its packages) are listed with their full-text locations in
`THIRD_PARTY_NOTICES.md` in the release kit.

WRC 10 and all game assets are copyrighted by their rights holders. This project
contains **no game data, keys or shaders**, grants no right to the game, and is for use
only with a copy of the game you lawfully own.

[nx2android]: https://github.com/nx2android
