# 02 - Root Cause Analysis

## Issue 1: Unity startup failure

The original Lenovo startup logs showed:

`ArgumentException: The Path does not have a valid format`

The stack trace led through:

- Directory.GetFiles
- UIManagerOz.HasDarkForestBeenPreviouslyDownloaded
- UIManagerOz.NextPrompt

The inspected managed method enumerated files in
Application.persistentDataPath.

A separate UnauthorizedAccessException involving
`/lastFriendCheck.txt` was also observed.

## Investigation and workaround

The relevant method was inspected using ILSpy and a managed assembly
patch was tested.

The modified method returned false instead of enumerating the directory.

The application subsequently launched on the Lenovo tablet.

Important: this workaround bypassed the directory check. It did not
prove that the underlying persistent-data-path issue was repaired.

## Issue 2: Android 16 JNI bridge crash

On the Samsung Galaxy A15, the crash included:

`java.lang.NoSuchMethodError`

The stack trace passed through:

- bitter.jnibridge.JNIBridge
- java.lang.reflect.Proxy
- android.app.LoadedApk$ServiceDispatcher

The JNI bridge used a Java InvocationHandler and forwarded reflected
method calls to a native invocation method.

A compatibility modification was investigated for the newer
ServiceConnection callback signature.

The modified APK subsequently launched on the Samsung device.

The precise behaviour and completeness of this workaround require
further testing. The original proprietary implementation is not
included in this repository.
