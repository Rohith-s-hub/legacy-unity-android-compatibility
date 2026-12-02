# 03 - Unity and JNI Investigation

## Unity managed-code investigation

Tool used: ILSpy / ilspycmd.

The managed assembly was inspected to locate the startup method
responsible for checking whether previously downloaded content existed.

The investigation identified a directory-enumeration operation that
failed during startup.

## Java investigation

Tool used: JADX.

The APK contained a Java DEX file with the package:

`bitter.jnibridge`

The inspected bridge used:

- java.lang.reflect.InvocationHandler
- java.lang.reflect.Method
- java.lang.reflect.Proxy

The invocation handler forwarded calls to a native JNI method.

## Bytecode investigation

Tool used: Apktool.

The bridge's Smali representation was inspected to understand the
method parameters, argument array and native invocation path.

A compatibility modification was tested for the Android 16 callback
change.

No proprietary Java source, native libraries, extracted assemblies
or modified game binaries are included in this repository.
