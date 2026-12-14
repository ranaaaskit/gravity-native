# Gravity Native

An experimental Android ARM64 compatibility project for Gravity Rush on PlayStation Vita. The project uses static recompilation with [nativ-SP](https://github.com/Luufen/nativ-SP).

## Current status

On December 14, 2026, the European release (`PCSF00024`, version 1.00, executable hash starting `e285a58b`) was built, sideloaded, and played on a Samsung Galaxy S24 FE (Exynos 2400e / Xclipse 940). **New Game starts, and Continue loaded the existing Episode 1 autosave and resumed gameplay.** This is an experimental milestone with one tested game build and device.

| Area | Status |
| --- | --- |
| APK build, signing, and in-place ADB install | Verified on the test setup |
| New Game and Continue from the existing autosave | Verified on the Galaxy S24 FE |
| Rendering | Intermittent missing geometry or textures, bright streaks, and see-through surfaces reported |
| Orientation | Portrait layout was observed during gameplay |
| Full playthrough and other devices or regions | Untested |

A diagnostic run recorded 109 draw calls skipped in one frame while the GPU pipelines were being built. A comparison APK with `RECOMP_GPU_ASYNC=0` was exported. The on-device comparison is pending, and the cause of the bright streaks is still open.

## What changed

- Use the game’s bundled `libfios3` for the tested executable. The firmware’s `libfios2` rejected its 88-byte initialization parameters.
- Resolve the shared FIOS import identifiers by name and link only the objects selected for the current build. The linker previously included stale `libfios2` objects after the module switch.
- Load the bundled `steroid.suprx` on demand and provide the loaded-module list and segment metadata it queries. Return newer modules first so the main executable is last in the list.
- Seed four ARM transition entry points in the tested pack. The previous save-load run stopped at one of those entry points.

## Source patch

The [Android compatibility patch](patches/pcsf00024-android.patch) targets nativ-SP commit [`93bf3631a779ec239e2b83d6b92bc3b54a9053b6`](https://github.com/Luufen/nativ-SP/commit/93bf3631a779ec239e2b83d6b92bc3b54a9053b6). It was checked against a clean copy of that revision. The patch carries the upstream [GPL version 2 license text](patches/COPYING).

With `gravity-native` and `nativ-SP` checked out as sibling directories, start inside a clean checkout of `nativ-SP` at the pinned revision:

```sh
git apply --check ../gravity-native/patches/pcsf00024-android.patch
git apply ../gravity-native/patches/pcsf00024-android.patch
```

## Build workflow

The tested setup used macOS on Apple Silicon, Ubuntu 24.04 `linux/amd64` in Docker, Python 3.12, Android NDK r30, CMake, and ADB on the Mac. Use a configured nativ-SP Android toolchain and your own legally obtained game and firmware files. The examples assume the repository is mounted at `/workspace`, the toolchain is at `/opt/ativ-android`, and the imported title is in `/opt/ativ-android/library`.

From `/workspace` in Ubuntu:

```sh
export ATIV_ANDROID_TOOLCHAIN=/opt/ativ-android
export ATIV_DUMP=/opt/ativ-android/library
python="$ATIV_ANDROID_TOOLCHAIN/venv/bin/python"
"$python" pipeline/vitarecomp.py analyze PCSF00024 &&
  "$python" pipeline/vitarecomp.py recompile PCSF00024 &&
  "$python" pipeline/vitarecomp.py export-apk PCSF00024 \
    /opt/ativ-android/GravityRush-arm64.apk --abi arm64 --data apart
```

Copy the resulting private APK and companion data archive to your own device for initial setup. For later builds signed with the same key, `adb install -r` updates the app in place. Keep a backup of any saves you want to keep.

The patch includes checks for FIOS import naming and loaded-module lookup, ordering, and unload behavior. The FIOS, module loader, and image export fixtures passed locally.

## Project principles

Open-source collaboration, reproducible builds, technical transparency, and respect for upstream licenses. This is an independent research and preservation project with no affiliation with Sony Interactive Entertainment. This repository contains documentation and source patches. Game files, firmware, saves, and built APKs stay with their owners.
