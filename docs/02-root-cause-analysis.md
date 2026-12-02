# 02 - Root Cause Analysis

## Issue 1: Unity startup failure

The original Lenovo startup logs showed:

`ArgumentException: The Path does not have a valid format`

The stack trace led through:

- `System.IO.Directory.GetFiles`
- `UIManagerOz.HasDarkForestBeenPreviouslyDownloaded`
- `UIManagerOz.NextPrompt`

The inspected managed method enumerated files in
`Application.persistentDataPath` to determine whether previously
downloaded content existed.

A separate `UnauthorizedAccessException` involving
`/lastFriendCheck.txt` was also observed.

These exceptions were recorded as separate observations. The
directory-enumeration workaround described below does not establish
that the separate file-access issue was resolved.

## Investigation and workaround

The relevant managed method was inspected using ILSpy.

A managed assembly modification was tested in which the method returned
`false` instead of enumerating the persistent-data directory.

After rebuilding and installing the modified application, the game
successfully launched on the Lenovo tablet.

This was a targeted workaround that bypassed the directory check. It
did not repair or identify the underlying cause of the invalid path.

## Issue 2: Android 16 JNI bridge crash

On the Samsung Galaxy A15, the application crashed with:

`java.lang.NoSuchMethodError`

The stack trace passed through:

- `bitter.jnibridge.JNIBridge`
- `java.lang.reflect.Proxy`
- `android.app.LoadedApk$ServiceDispatcher`

The inspected bridge used a Java `InvocationHandler` and forwarded
reflected method calls to a native invocation method.

The investigation focused on the `ServiceConnection.onServiceConnected`
callback. The newer callback signature contained three parameters,
while the bridge's native forwarding path was not handling that
signature correctly.

## Compatibility modification

A Smali-level modification was tested in the bridge's invocation
handler.

For the identified three-argument `onServiceConnected` callback, the
modification looked up the two-argument method, constructed an argument
array containing the first two callback arguments, and forwarded that
legacy method representation through the existing native invocation
path.

The rebuilt and signed compatibility APK subsequently launched on the
Samsung Galaxy A15.

This result demonstrates a successful launch after the targeted
modification. It does not prove that every callback signature or every
game feature is compatible with Android 16.

## Limitations

- The persistent-data-path issue was bypassed, not repaired.
- The separate file-access exception was not established as resolved.
- The JNI modification was tested for the identified callback scenario.
- Long-duration stability and complete gameplay testing remain
  outstanding.
- The original proprietary implementation and modified game binaries
  are not included in this repository.
