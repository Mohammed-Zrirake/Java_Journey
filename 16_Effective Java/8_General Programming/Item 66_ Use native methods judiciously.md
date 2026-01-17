#Java #EffectiveJava #BestPractice #JNI #NativeMethods #Performance

The **Java Native Interface (JNI)** allows Java programs to call **native methods**, which are methods written in native programming languages such as C or C++.

---

## Legitimate and Illegitimate Uses of Native Methods

Historically, native methods have had three main uses.

### 1. Accessing Platform-Specific Facilities
This involves using native methods to access platform-specific features like registries.
-   **This use is legitimate but seldom necessary.** As the Java platform has matured, it has provided access to many features previously found only in host platforms. For example, the Process API, added in Java 9, provides access to OS processes.

### 2. Accessing Existing Native Libraries
This involves using native methods to access existing libraries of native code, including legacy libraries that provide access to legacy data.
-   **This use is legitimate** when no equivalent libraries are available in Java.

### 3. Improving Performance
This involves writing performance-critical parts of applications in native languages.
-   **It is rarely advisable to use native methods for improved performance.**
-   In early releases of Java, this was often necessary, but JVMs have gotten much faster. For most tasks, it is now possible to obtain comparable performance in Java.
-   For example, `BigInteger` initially relied on a fast native library. In Java 3, it was reimplemented in pure Java and became faster than the original native implementation.
-   However, work continued on native libraries like the GNU Multiple Precision arithmetic library (GMP). For truly high-performance multiprecision arithmetic, using GMP via native methods may now be justified.

---

## Serious Disadvantages of Native Methods

The use of native methods has serious drawbacks that should be carefully considered.

-   **Loss of Safety:** Native languages are not memory-safe. Applications using native methods are no longer immune to memory corruption errors.
-   **Reduced Portability:** Native languages are more platform-dependent than Java, so programs using native methods are less portable.
-   **Difficult to Debug:** Debugging native code and its interaction with Java code is harder.
-   **Performance Costs:**
    -   The garbage collector cannot automate or track native memory usage (Item 8).
    -   There is a cost associated with the transition into and out of native code.
-   **Tedious Glue Code:** Native methods require "glue code" that is difficult to read and tedious to write.

---

## Conclusion

Think twice before using native methods. It is rare that you need to use them for improved performance.

If you must use native methods to access low-level resources or native libraries, follow these guidelines:
-   Use as little native code as possible.
-   Test the native code thoroughly.

A single bug in the native code can corrupt your entire application.