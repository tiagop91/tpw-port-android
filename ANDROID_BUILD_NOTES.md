# Android Build Notes

This document records my experience building and testing the Android version of Theme Park World.

The original project and Android implementation belong to their respective contributors. This repository is a fork of [ThemeParkWorldDecomp/tpw-port](https://github.com/ThemeParkWorldDecomp/tpw-port).

## Build environment

My successful build environment:

| Component | Version |
|---|---|
| Operating system | Ubuntu 24.04 |
| Java | OpenJDK 21 |
| Android SDK Platform | 36 |
| Android Build Tools | 36.0.0 |
| Android NDK | 28.2.13676358 |
| CMake | 3.28.3 |
| Ninja | 1.11.1 |
| Target architecture | ARM64 (arm64-v8a) |

## Build instructions

Install and configure the Android SDK, NDK, CMake, Ninja, Java and Python 3.

Set the Android SDK environment variables:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
```

Configure the Android build:

```bash
cmake -S . -B build-android -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE="$ANDROID_HOME/ndk/28.2.13676358/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-30 \
  -DANDROID_STL=c++_static
```

Compile:

```bash
cmake --build build-android --target tpw_launcher -j$(nproc)
```

Package the APK:

```bash
python3 launcher/android/package.py \
  --build-dir build-android \
  --android-jar "$ANDROID_HOME/platforms/android-36/android.jar" \
  --build-tools-dir "$ANDROID_HOME/build-tools/36.0.0" \
  --output-apk build-android/stp-tpw-arm64-debug.apk
```

## Installation

With ADB enabled on your Android device:

```bash
adb install -r build-android/stp-tpw-arm64-debug.apk
```

## Testing

- **Xiaomi 14T:** Successfully built, installed and launched.
- **Retroid Pocket 5:** Not yet tested.

## Game data

The APK build does not include the original game data. You must provide your own legally obtained game files.

## Credits and licensing

All original code, assets and Android implementation remain credited to their respective authors.

Please refer to the upstream repository and its GPL-3.0-or-later licence for the applicable licensing terms.
