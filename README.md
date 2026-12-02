# Legacy Unity Android Compatibility

A reverse-engineering and compatibility engineering case study
investigating an older Unity Android application on modern Android devices.

## Project overview

This project documents the investigation of compatibility failures in
Temple Run: Oz, an older Unity-based Android application.

The objective was to understand why the application failed on modern
Android versions and investigate compatibility changes at the application,
managed-code and Java/JNI layers.

This repository contains original technical documentation and test notes.
It does not distribute the game or its proprietary components.

## Environment

- Game: Temple Run: Oz
- Package: com.disney.TempleRunOz.goo
- Game version: 1.7.0
- Unity version: 5.3.5f1
- Target SDK in original APK: 22
- Test Android version: Android 16, API 36
- Tools: ADB, Logcat, ILSpy, JADX, Apktool, apksigner, zipalign

## Investigation highlights

1. Investigated an initial black-screen startup failure.
2. Examined a persistent-data-path exception in Unity managed code.
3. Inspected the Java JNI bridge and dynamic proxy implementation.
4. Investigated an Android 16 ServiceConnection callback incompatibility.
5. Rebuilt, aligned and signed a modified APK for controlled testing.
6. Tested successful launches on a Lenovo Android tablet and Samsung
   Galaxy A15.

See the documentation for the investigation details and limitations.

## Architecture

This investigation involved two independent compatibility paths.

```mermaid
flowchart TD
    A[Original Unity Android APK]
    A --> B[Lenovo startup investigation]
    A --> C[Samsung Android 16 JNI investigation]

    B --> D[Persistent data path exception]
    D --> E[Managed-code workaround]
    E --> F[Successful Lenovo launch]

    C --> G[ServiceConnection callback crash]
    G --> H[Smali compatibility modification]
    H --> I[Successful Samsung launch]
```

## Device Testing Evidence

### Lenovo TB311XU

![Temple Run Oz running on Lenovo tablet](screenshots/lenovo-tablet-gameplay.png)

### Samsung Galaxy A15

![Temple Run Oz running on Samsung Galaxy A15](screenshots/samsung-a15-gameplay.png)

![Samsung Galaxy A15 display behaviour](screenshots/samsung-a15-fullscreen.png)

**Testing scope:** Successful application launches were verified on
both devices running Android 16. Full-screen behaviour, extended
stability and complete gameplay compatibility remain unverified.

## Repository structure

- `docs/`: Technical investigation and findings.
- `screenshots/`: Original screenshots from device testing.
- `diagrams/`: Original architecture and debugging diagrams.
- `evidence/`: Device test results and verification records.

## Current status

- [x] Initial Unity startup issue investigated.
- [x] JNI bridge compatibility issue investigated.
- [x] Modified application launched on Lenovo tablet.
- [x] Modified application launched on Samsung Galaxy A15.
- [ ] Full-screen rendering investigation.
- [ ] Laptop compatibility testing.
- [ ] Final documentation and evidence review.

A successful launch does not imply that every game feature or display
configuration has been fully validated.

## Intellectual property notice

Temple Run: Oz and its associated software, trademarks and assets belong
to their respective rights holders.

This repository is an independent educational engineering case study.
It is not affiliated with or endorsed by the game's publisher.

No original APKs, proprietary game assets, extracted proprietary source
code, modified game binaries, signing keys or credentials are distributed.

## Reproduction

This repository documents the investigation. It does not provide a
redistributable game build. Use only software copies you are legally
entitled to possess and modify.
