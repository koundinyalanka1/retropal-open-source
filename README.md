# RetroPal Open Source Components

This repository contains the source code, build scripts, native wrappers, and modifications for the open-source emulator cores used by the **RetroPal** Android application. 

In compliance with the GNU General Public License (GPL) and other applicable open-source licenses, we are providing the source code and build instructions used to compile the emulator cores bundled with RetroPal.

## Included Cores & Upstream Sources

The following emulator cores are used. Source code for each can be found in the `cores/` directory, which link to their original upstream repositories:

* **mGBA** (GB/GBC/GBA)
  * Upstream: [https://github.com/mgba-emu/mgba.git](https://github.com/mgba-emu/mgba.git)
  * License: Mozilla Public License 2.0 (MPL-2.0)
* **Snes9x 2010** (SNES)
  * Upstream: [https://github.com/libretro/snes9x2010.git](https://github.com/libretro/snes9x2010.git)
  * License: Non-commercial
* **Genesis Plus GX** (Mega Drive / Genesis)
  * Upstream: [https://github.com/libretro/Genesis-Plus-GX.git](https://github.com/libretro/Genesis-Plus-GX.git)
  * License: Non-commercial
* **FCEUmm** (NES)
  * Upstream: [https://github.com/libretro/libretro-fceumm.git](https://github.com/libretro/libretro-fceumm.git)
  * License: GNU General Public License v2 (GPL-2.0)

## YAGE Libretro Wrappers
To interface the Dart/Flutter frontend of RetroPal with the C/C++ libretro cores, this repository also includes the custom `yage_libretro` bindings (`native/yage_libretro.c` and `native/yage_libretro.h`).

These files are provided under the GPLv2 license to comply with the copyleft requirements of the FCEUmm core and the GPL components of the other cores they dynamically link against.

## Scope of this Repository

**Please note:** This repository *only* contains the source code, build scripts, and native wrappers for the open-source emulator cores. 

The proprietary Android/Flutter application code (Dart files), user interfaces, art assets, and related cloud services of RetroPal are **not** part of this repository. This repository exists solely to satisfy the open-source licensing requirements of the underlying emulator engines.

## Build Instructions (Android)

To build these emulator cores natively for Android, you will need the [Android NDK](https://developer.android.com/ndk). 

A complete build script used by RetroPal is provided in `scripts/build_libretro_cores.sh`. To build all cores for Android (armeabi-v7a, arm64-v8a, x86_64):

1. Set your NDK path inside `scripts/build_libretro_cores.sh`.
2. Run the script:
   ```bash
   ./scripts/build_libretro_cores.sh
   ```
3. Compiled `.so` libraries will be output to your specified `JNI_LIBS` directory and verified for 16 KB page-size alignment.

Alternatively, you can fetch the pre-built nightly binaries automatically using the provided `scripts/fetch_libretro_cores.sh` script.

## License

The emulator core code within this repository retains the original licenses of their respective authors. Please see the individual core directories for exact terms.

The custom `yage_libretro` wrappers in the `native/` directory are licensed under the GNU General Public License v2 (GPLv2).
