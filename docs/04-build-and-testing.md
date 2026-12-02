# 04 - Build and Testing

## Build workflow

Tools used:

- Apktool
- JADX
- ILSpy
- ADB
- Android SDK build tools
- apksigner
- zipalign

The investigation involved inspecting the APK, modifying selected
application components, rebuilding the APK, aligning it and signing
the resulting test build.

## Test devices

| Device | Operating system | Result |
|---|---|---|
| Lenovo TB311XU tablet | Android 16 | Successful launch |
| Samsung Galaxy A15 | Android 16 | Successful launch |
| Laptop | Not yet verified | Testing pending |

## Installation note

The original application targeted SDK 22. Android 16 blocked normal
installation because of its low target SDK.

The test installation used:

`adb install --bypass-low-target-sdk-block`

This is an installation compatibility workaround, not a change to the
application's original target SDK.

## Remaining validation

- Gameplay stability over extended sessions.
- Save-data persistence.
- Audio and graphics behaviour.
- Full-screen and aspect-ratio behaviour.
- Additional Android device testing.
- Laptop compatibility, if applicable.
