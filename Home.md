# Android Application

## [Android Studio](https://developer.android.com/studio)

### install

[Archive](https://developer.android.com/studio/archive)

- [NDK](https://developer.android.com/ndk)
- CMake
- LLDB

### setup

- [Configure]>[Project Defaults]>[Project Structure]
  - [Android SDK location:]
  - [Android NDK location:]

## Libraries

- [Android Jetpack](https://developer.android.com/jetpack)

- [PermissionsDispatcher](https://github.com/permissions-dispatcher/PermissionsDispatcher)

## Tools

- [Apktool](https://ibotpeaches.github.io/Apktool/)

## Android devices

### Root

```sh
adb kill-server # if needed.
adb root
adb remount
```

# Android Framework

## [Android API](https://developer.android.com/reference)

### [Bitmap](https://developer.android.com/reference/android/graphics/Bitmap)

- ARGB
  - getPixel
  - getPixels
  - setPixel
  - setPixels

- ABGR
  - copyPixelsFromBuffer
  - copyPixelsToBuffer

## [Android NDK API](https://developer.android.com/ndk/reference)

### API Level

_<ANDROID_NDK>_/_<ANDROID_NDK_VERSION>_/platforms/android-__\<API Level\>__

```cpp
#if __ANDROID_API__ >= 29
    // API Level 29 and later.
#endif
```
