# RetroPal Open Source Components

This repository contains the full source code, build scripts, native wrappers, and Flutter FFI bindings for the open-source emulator cores used by the **RetroPal** Android/Flutter application. 

In compliance with the GNU General Public License (GPL) and other open-source licenses, we are providing the complete "emulator engine" stack used to interact with the GPL-licensed cores bundled with RetroPal. By open-sourcing the C/C++ interface wrappers and the Dart API bindings that link against them, we ensure full compliance with the GPL's boundary requirements.

## Included Cores & Upstream Sources

The following emulator cores are used. Source code for each can be found in the `cores/` directory, which link to their original upstream repositories via Git Submodules:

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

## YAGE Libretro Wrappers & Dart FFI

To interface the Dart/Flutter frontend of RetroPal with the C/C++ libretro cores, this repository also includes the custom `yage_core` stack:

1. **Native C/C++ Wrappers (`native/`)**
   Contains the `yage_libretro.c/h` bindings designed to safely load libretro cores, intercept audio and video via ANativeWindow for zero-copy Android rendering, and handle emulator save states.
   Additionally, it includes `yage_rcheevos.c/h` and the `rcheevos` library as a submodule to provide RetroAchievements integration at the emulation-layer.

2. **Dart FFI Bindings (`lib_core/`)**
   Contains the Flutter/Dart implementations (`mgba_bindings.dart`, `rcheevos_bindings.dart`, etc.) that load the resulting `.so` library via Dart `dart:ffi`.

These files are provided under the GPLv2 license to comply with the copyleft requirements of the FCEUmm core and the GPL components they dynamically load during initialization.

## Scope of this Repository

**Please note:** This repository *only* contains the source code, build scripts, native wrappers, and Dart API bindings for the open-source emulator subsystems. 

The proprietary Flutter application code (UI overlays, cloud syncing, library management, art assets, routing, gamepads, etc.) of RetroPal is **not** part of this repository. This repository exists solely to satisfy the open-source licensing requirements of the underlying emulator engines.

## Build Instructions (Android)

To build these emulator cores natively for Android, you will need the [Android NDK](https://developer.android.com/ndk). 

A complete build script used by RetroPal is provided in `scripts/build_libretro_cores.sh`. To build all cores for Android (armeabi-v7a, arm64-v8a, x86_64):

1. Set your NDK path inside `scripts/build_libretro_cores.sh`.
2. Run the script:
   ```bash
   ./scripts/build_libretro_cores.sh
   ```
3. Compiled `.so` libraries will be output to your specified `JNI_LIBS` directory and verified for 16 KB page-size alignment.

To build the `yage_core` custom shared wrapper library itself, you can use the `CMakeLists.txt` provided in the `native/` folder alongside the standard Android CMake toolchain.

## License

The code within this repository retains the original licenses of their respective authors. Please see the individual core directories for exact terms.

The custom `yage_core` wrappers in the `native/` directory and FFI interfaces in `lib_core/` are licensed under the GNU General Public License v2 (GPLv2).
