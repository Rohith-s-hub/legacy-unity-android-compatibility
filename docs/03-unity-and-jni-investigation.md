# 03 - Unity and JNI Investigation

## Unity managed-code investigation

Tool used: ILSpy / ilspycmd.

The managed assembly was inspected to locate the startup method
responsible for checking whether previously downloaded content existed.

The investigation identified the method:

`UIManagerOz.HasDarkForestBeenPreviouslyDownloaded`

The method used `Directory.GetFiles` with
`Application.persistentDataPath`.

The original Lenovo logs showed an invalid-path exception during this
directory-enumeration operation.

A separate file-access exception involving `/lastFriendCheck.txt` was
also observed.

A managed assembly modification was tested to make the identified
method return `false`, bypassing the directory enumeration. The
modified application subsequently launched on the Lenovo tablet.

This was a workaround, not a repair of the underlying path issue.

## Java investigation

Tool used: JADX.

The APK contained the Java package:

`bitter.jnibridge`

The inspected bridge used:

- `java.lang.reflect.InvocationHandler`
- `java.lang.reflect.Method`
- `java.lang.reflect.Proxy`

The invocation handler forwarded reflected Java method calls to a
native JNI invocation method.

The Samsung crash trace identified the bridge and Java dynamic proxy
as part of the failing callback path.

## ServiceConnection callback investigation

The investigation focused on the callback:

`ServiceConnection.onServiceConnected`

The newer callback signature observed during the investigation had
three parameters:

- `ComponentName`
- `IBinder`
- `IBinderSession`

The bridge's native forwarding path did not correctly handle this
three-argument callback.

The compatibility modification detected the identified callback,
looked up the two-argument `onServiceConnected` method, and forwarded
the first two callback arguments through the existing native bridge.

The modified APK subsequently launched on the Samsung Galaxy A15.

This documents the specific compatibility path tested. It should not
be interpreted as a general fix for every JNI bridge or Android
callback incompatibility.

## Bytecode investigation

Tool used: Apktool.

The bridge's Smali representation was inspected to understand:

- Method parameter handling.
- The callback argument array.
- Java reflection method lookup.
- The native invocation path.

A targeted Smali modification was applied to the invocation handler
for the identified callback scenario.

The APK was rebuilt, aligned, signed, installed, and tested.

## Scope and reproducibility limitations

The repository documents the investigation and the observed results.
It does not include the original proprietary Java implementation,
native libraries, extracted assemblies, modified game binaries,
signing keys, or the game APK.

The documented results establish successful application launches on
the two tested Android 16 devices. Complete gameplay, long-duration
stability, and laptop compatibility have not been verified.
