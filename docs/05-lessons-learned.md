# 05 - Lessons Learned

## 1. Installation Compatibility and Runtime Compatibility

A successful installation does not guarantee that an application
will run correctly.

The original application targeted SDK 22, which caused Android 16
to block normal installation.

Using the low-target-SDK installation compatibility option allowed
the application to be installed for testing. However, runtime
compatibility problems remained.

**Lesson:** Installation restrictions and application runtime failures
must be investigated as separate problems.

## 2. Unity Managed-Code Debugging

The initial black-screen issue demonstrated the importance of
investigating managed-code exceptions rather than assuming that
every startup failure is caused by graphics or rendering.

Logcat identified the exception and its call path. ILSpy helped
inspect the relevant managed method and understand the directory
enumeration operation.

A targeted managed-code modification bypassed the failing operation.

**Lesson:** Stack traces and managed assembly inspection can help
identify the application logic responsible for a startup failure.

## 3. Java Reflection and JNI Boundaries

The Samsung investigation demonstrated how Java reflection and
dynamic proxies can interact with native code.

The inspected bridge used an `InvocationHandler` to forward reflected
method calls to a native invocation method.

The newer ServiceConnection callback signature exposed a compatibility
problem in that forwarding path.

**Lesson:** Framework callback changes can affect older applications
even when the application itself has not changed.

## 4. Smali-Level Investigation

JADX helped inspect the Java-side bridge, while Apktool exposed its
Smali representation.

Understanding the method parameters, reflected method object and
argument array was important when implementing the targeted callback
compatibility modification.

**Lesson:** Bytecode-level investigation can be useful when the
available application source code is incomplete or unavailable.

## 5. Workarounds Versus Root-Cause Fixes

Both compatibility modifications were targeted workarounds.

- The Unity modification bypassed the failing persistent-data
  directory enumeration.
- The JNI modification adapted the identified callback before
  forwarding it through the existing native invocation path.

Neither result proves that every underlying compatibility issue
has been permanently resolved.

**Lesson:** Engineering documentation should distinguish observed
errors, tested workarounds and confirmed root-cause fixes.

## 6. Rebuilding and Validation

The investigation involved rebuilding, aligning, signing and
installing modified APKs.

Testing on two physical Android 16 devices provided evidence that
the modified applications could launch in those environments.

However, launch success alone does not establish complete gameplay,
long-duration stability, save-data persistence or rendering
compatibility.

**Lesson:** Compatibility claims must be limited to the tests
actually performed.

## Main Takeaway

Legacy Android compatibility is a multi-layer engineering problem.

Failures can originate in installation restrictions, application
logic, managed runtimes, framework APIs, Java reflection, JNI
bridges or rendering behaviour.

A structured investigation using logs, decompilation, bytecode
inspection, targeted modifications and physical-device testing
helps isolate these problems.

The most important outcome of this project was learning how to
trace failures across multiple application layers and validate
targeted compatibility workarounds without overstating their scope.

## Future Work

- Investigate full-screen and aspect-ratio behaviour.
- Perform extended gameplay and stability testing.
- Validate save-data persistence.
- Test additional Android devices and versions.
- Investigate laptop compatibility separately.
