# Third-party notices

This kit includes and builds on the components below. Their full license texts are either
inside the kit (the path given) or with the component's official distribution.

## The port's own code and tools

| Component | License | Full text |
|---|---|---|
| nx2android / nxnative (the host and the porter) | MIT, Copyright (c) 2026 seedds | `nx2android\nxnative\LICENSE` |
| Ryujinx shader translator (`dmsh_xlate`) | MIT, Copyright (c) Ryujinx Team and Contributors | `nx2android\nxnative\dm\third_party\ryujinx\LICENSE.txt` |
| Spv.Generator | MIT | `nx2android\nxnative\dm\third_party\ryujinx\src\Spv.Generator\LICENSE` |
| LibHac (the dump reader in `nx_extract`) | MIT, Copyright (c) The LibHac Authors | https://github.com/Thealexbarney/LibHac |

## Graphics and media libraries

| Component | License | Full text |
|---|---|---|
| Mesa Turnip (the Vulkan driver in the APK) | MIT | https://gitlab.freedesktop.org/mesa/mesa |
| libadrenotools (and linkernsbypass) | BSD-2-Clause, Copyright (c) 2021 Billy Laws | `nx2android\nxnative\dm\third_party\libadrenotools\LICENSE` |
| flip | BSD-3-Clause, Copyright (c) NVIDIA | `nx2android\nxnative\dm\third_party\flip\LICENSE` |
| Vulkan-Headers | Apache-2.0 / MIT (Khronos) | `nx2android\nxnative\dm\third_party\vulkan-headers\LICENSE.md` |
| libvpx | BSD, Copyright (c) The WebM Project | `nx2android\nxnative\dm\third_party\libvpx\LICENSE` |
| stb_vorbis | MIT or public domain | `nx2android\nxnative\dm\third_party\stb_vorbis\LICENSE` |
| bcdec | MIT or public domain | `nx2android\nxnative\dm\third_party\bcdec\LICENSE` |
| zstd | BSD, Copyright (c) Meta Platforms | `nx2android\nxnative\dm\third_party\zstd\LICENSE` |

## Toolchains and runtimes

| Component | License | Full text |
|---|---|---|
| Android NDK | Apache-2.0 and others | `android-sdk\ndk\28.2.13676358\NOTICE` and `NOTICE.toolchain` |
| .NET SDK and runtime | MIT, Copyright (c) .NET Foundation | `dotnet-sdk\LICENSE.txt`, `tools\dotnet10\LICENSE.txt` |
| Python 3.11 | PSF License | `python\LICENSE.txt` |
| Tcl/Tk (tkinter) | Tcl/Tk license | with the Python installation |
| Python packages (lz4, capstone, Pillow, fontTools, PyYAML, backports.zstd, pycryptodome and the rest) | each package's own (BSD, MIT, Apache-2.0, HPND...) | `python\Lib\site-packages\<package>-<version>.dist-info\` |

## Not included

WRC 10 and its assets are not part of this kit. You need to own the game; this kit grants
no right to it.
