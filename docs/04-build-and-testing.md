# 04 - Build and Testing

## Overview

This investigation involved two separate compatibility modifications
to an older Unity-based Android application.

1. A managed-code workaround for a Unity startup failure.
2. A Smali-level compatibility modification for a Java/JNI callback
   failure observed on Android 16.

The resulting APKs were rebuilt, aligned, signed, installed and tested
on physical Android devices.

## Tools Used

| Tool | Purpose |
|---|---|
| ADB | Application installation, launch and device communication |
| Logcat | Runtime exception and crash investigation |
| ILSpy / ilspycmd | Inspection of Unity managed assemblies |
| Mono.Cecil | Managed assembly modification |
| JADX | Inspection of Java and DEX-related application code |
| Apktool | APK decoding, Smali inspection and rebuilding |
| zipalign | APK alignment |
| apksigner | APK signing and signature verification |
| Android SDK build tools | Android application packaging workflow |

## Stage 1: Original APK Inspection

The original APK was inspected to identify:

- Application package and version.
- Unity version and Android target SDK.
- Managed assemblies.
- Java bridge components.
- Startup behaviour on modern Android devices.

The original application targeted SDK 22.

## Stage 2: Lenovo Unity Startup Workaround

The initial Lenovo test produced a black screen.

Logcat identified an invalid-path exception in the Unity managed-code
startup flow.

ILSpy was used to inspect the relevant managed method:

`UIManagerOz.HasDarkForestBeenPreviouslyDownloaded`

The method attempted to enumerate files under
`Application.persistentDataPath`.

A managed assembly modification was tested using Mono.Cecil. The
modified method returned `false` instead of performing the directory
enumeration.

The modified APK was rebuilt and signed for testing.

The application subsequently launched on the Lenovo TB311XU tablet.

This modification bypassed the failing directory check. It did not
repair the underlying persistent-data-path issue.

## Stage 3: Samsung Android 16 JNI Compatibility Workaround

The initial Samsung compatibility test produced a Java
`NoSuchMethodError`.

JADX was used to inspect the Java JNI bridge, and Apktool was used to
inspect its Smali representation.

The investigation focused on the dynamic proxy invocation handler in:

`bitter.jnibridge.JNIBridge`

The identified callback involved the newer three-argument
`ServiceConnection.onServiceConnected` signature.

A targeted Smali modification was tested:

1. Identify the affected callback by method name and parameter count.
2. Look up the corresponding two-argument callback method.
3. Construct a new argument array containing the first two arguments.
4. Forward the legacy method representation through the existing
   native invocation path.

The modified APK was rebuilt, aligned and signed.

The application subsequently launched on the Samsung Galaxy A15.

This was a targeted compatibility workaround. It does not establish
that every callback or JNI interaction is compatible with Android 16.

## Stage 4: APK Packaging and Signing

The modified application builds were processed through the following
packaging stages:

1. Rebuild the decoded or modified application.
2. Align the generated APK using `zipalign`.
3. Sign the APK using `apksigner`.
4. Verify the APK signature.
5. Install the signed APK on the target device.
6. Launch the application and inspect its behaviour.

Signing keys were kept outside the public repository.

The original and modified APK files are not distributed here.

## Stage 5: Installation and Device Testing

The original application targeted SDK 22. Android 16 blocked normal
installation because of its low target SDK.

The installation compatibility option used was:

`adb install --bypass-low-target-sdk-block`

For updating an already installed package, the modified Samsung build
was installed using:

`adb install --bypass-low-target-sdk-block -r`

This installation option bypasses the platform's low-target-SDK
installation restriction. It does not change the application's
original target SDK or guarantee runtime compatibility.

## Test Devices

| Device | Operating system | Result |
|---|---|---|
| Lenovo TB311XU tablet | Android 16, API 36 | Modified build launched successfully |
| Samsung Galaxy A15 | Android 16, API 36 | Modified compatibility build launched successfully |
| Laptop | Not tested | Compatibility not verified |

## Remaining Validation

The following areas have not been fully validated:

- Gameplay stability over extended sessions.
- Save-data persistence.
- Audio and graphics behaviour.
- Full-screen and aspect-ratio behaviour.
- Additional Android device compatibility.
- Laptop compatibility.

A successful launch is not equivalent to complete application
compatibility.

## Reproducibility and Distribution

This repository documents the investigation and its results. It does
not contain the original APK, modified APKs, proprietary game assets,
extracted proprietary assemblies, native libraries, signing keys or
credentials.

The workflow is a technical record, not a complete automated
reproduction package.
