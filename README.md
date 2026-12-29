# Theme Park World – Android

An experimental Android port of **Theme Park World (1999)**, based on the original [tpw-port](https://github.com/ThemeParkWorldDecomp/tpw-port) project.

This fork focuses on building, testing and running Theme Park World on Android devices, including Android gaming handhelds.

## Screenshots

![Theme Park World running on Android](docs/screenshots/android-gameplay.png)

## Features

- Native Android application.
- ARM64 (`arm64-v8a`) support.
- Vulkan rendering support.
- On-screen touch controls.
- External game controller support.
- Android-friendly interface.
- Import support for your own original game data.

## Compatibility

**Minimum Android version:** Android 11 (API 30)  
**Architecture:** ARM64 (`arm64-v8a`)  
**Graphics:** Vulkan-compatible GPU required.

### Tested devices

| Device | Result |
|---|---|
| Xiaomi 14T | Successfully tested |

Device compatibility may vary depending on GPU drivers and Vulkan support.

## Building

The Android build was tested using:

- Ubuntu 24.04
- Java 21
- Android SDK Platform 36
- Android NDK 28.2
- CMake 3.28.3
- Ninja 1.11.1
- Python 3

### Build instructions

Clone this repository:

```bash
git clone --recurse-submodules https://github.com/tiagop91/tpw-port-android.git
cd tpw-port-android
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

The generated APK will be located at:

```text
build-android/stp-tpw-arm64-debug.apk
```

For the complete setup and build notes, see [ANDROID_BUILD_NOTES.md](ANDROID_BUILD_NOTES.md).

## Game data

This project does not include the original game files.

You must provide your own legally obtained copy of Theme Park World and import the required game data through the application.

## Project status

This is an experimental Android-focused fork.

The project is being built and tested on Android devices. Compatibility, performance and controls may vary across devices.

Contributions, testing reports and feedback are welcome.

## Credits and acknowledgements

This project is based on the work of the original **tpw-port** contributors.

- [Original repository – ThemeParkWorldDecomp/tpw-port](https://github.com/ThemeParkWorldDecomp/tpw-port)
- [Original contributors](https://github.com/ThemeParkWorldDecomp/tpw-port/graphs/contributors)

All original decompilation, game porting and related development work belongs to their respective authors.

This fork does not claim ownership of the original project or its underlying work.

## License

This project follows the license of the upstream repository.

See the [LICENSE](https://github.com/ThemeParkWorldDecomp/tpw-port/blob/main/LICENSE) file for the applicable licensing terms.

The original game and its assets remain the property of their respective rights holders.
