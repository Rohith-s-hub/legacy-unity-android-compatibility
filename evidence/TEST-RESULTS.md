# Test Results

This document records the compatibility tests performed during the
Temple Run: Oz investigation.

These are launch and compatibility smoke tests. They do not establish
that every game feature, gameplay scenario, or display configuration
works correctly.

## Device Test Results

| Test | Device | Result | Evidence |
|---|---|---|---|
| Initial installation | Lenovo TB311XU | Normal installation blocked due to the application's low target SDK | Installation investigation documented |
| Initial startup | Lenovo TB311XU | Black screen caused by a Unity startup exception | Root-cause analysis |
| Modified build launch | Lenovo TB311XU | Successful launch | `screenshots/lenovo-tablet-gameplay.png` |
| Initial Samsung compatibility test | Samsung Galaxy A15 | Application crashed due to a JNI bridge callback incompatibility | JNI investigation documented |
| Patched compatibility build launch | Samsung Galaxy A15 | Successful launch | `screenshots/samsung-a15-gameplay.png` |
| Full-screen rendering | Samsung Galaxy A15 | Display behaviour still under investigation | `screenshots/samsung-a15-fullscreen.png` |
| Laptop compatibility | Laptop | Not tested | Not available |

## Test Environment

### Lenovo tablet

- Model: Lenovo TB311XU
- Android version: Android 16
- API level: 36

### Samsung smartphone

- Model: Samsung Galaxy A15
- Android version: Android 16
- API level: 36

## Important Limitations

- Successful launch does not confirm complete gameplay functionality.
- Full-screen rendering has not been fully resolved.
- Laptop compatibility has not been tested.
- Long-duration stability and performance testing have not been completed.
- Original and modified APK files are not distributed in this repository.

## Evidence and Privacy

Screenshots are included for visual confirmation of the tested launches.
Raw logs and proprietary application files are not distributed.

Personal information, credentials, signing keys, and sensitive device
identifiers must not be included in public evidence.
