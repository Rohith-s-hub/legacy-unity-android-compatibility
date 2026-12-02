# 05 - Lessons Learned

This investigation provided practical experience in:

1. Reading Android Logcat stack traces.
2. Using ADB to inspect and launch applications.
3. Inspecting Unity managed assemblies.
4. Understanding Java dynamic proxies and reflection.
5. Investigating JNI boundaries.
6. Reading DEX and Smali bytecode.
7. Rebuilding and signing APKs.
8. Separating installation failures from runtime failures.
9. Testing application behaviour across devices.

## Main takeaway

Legacy application compatibility is not always solved by changing
an SDK version. Failures can originate in managed application logic,
framework APIs, Java reflection, native bridges or rendering systems.

A structured investigation is essential to identify the actual
failure layer.
