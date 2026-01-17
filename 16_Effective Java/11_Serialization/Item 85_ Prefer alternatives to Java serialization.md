#Java #EffectiveJava #BestPractice #Security #Serialization

When Java serialization was introduced in 1997, its risks were known. It offered the promise of distributed objects with little effort, but at the cost of invisible constructors and blurred lines between API and implementation, with potential for problems in correctness, performance, security, and maintenance. History has shown that the risks outweighed the benefits.

---

## The Fundamental Problem: An Unmanageable Attack Surface

A fundamental problem with Java serialization is that its attack surface is too big to protect, and it is constantly growing.

`ObjectInputStream.readObject` is essentially a magic constructor that can instantiate objects of almost any `Serializable` type on the classpath. In the process, it can execute code from any of these types. Therefore, the code for all of these types—in your application, in third-party libraries, and in the Java platform libraries—is part of the attack surface.

> [!danger] Deserialization of untrusted data is a clear and present danger.
> As stated by Robert Seacord of the CERT Coordination Center, "Deserialization of untrusted data is inherently dangerous and should be avoided." It can result in remote code execution (RCE), denial-of-service (DoS), and other exploits, even if the application itself did nothing wrong.

### Gadgets, Gadget Chains, and Deserialization Bombs
-   **Gadgets:** Attackers and security researchers look for methods in serializable classes that perform potentially dangerous activities during deserialization.
-   **Gadget Chains:** Multiple gadgets can be used in concert. A sufficiently powerful gadget chain can allow an attacker to execute arbitrary native code on the underlying hardware, given only the opportunity to submit a carefully crafted byte stream for deserialization.
-   **Deserialization Bombs:** These are short byte streams that require a very long time to deserialize, easily causing a denial-of-service attack. For example, a stream representing a deeply nested `HashSet` can cause the `hashCode` method to be invoked an exponential number of times (e.g., 2<sup>100</sup>).

---

## The Solution: Avoid Java Serialization

**"The only winning move is not to play."** There is no reason to use Java serialization in any new system you write.

Instead, use a **cross-platform structured-data representation**. These mechanisms are far simpler than Java serialization. They do not support automatic serialization of arbitrary object graphs. Instead, they support simple, structured data-objects consisting of attribute-value pairs, using only a few primitive and array data types. This simple abstraction is sufficient for building powerful distributed systems and avoids the serious problems that have plagued Java serialization.

### Leading Alternatives
-   **JSON (JavaScript Object Notation):**
    -   Text-based and human-readable.
    -   Originally developed for JavaScript but is language-neutral.
    -   Exclusively a data representation.
-   **Protocol Buffers (protobuf):**
    -   Designed by Google.
    -   Binary and substantially more efficient.
    -   Offers schemas (types) to document and enforce appropriate usage.
    -   Provides an alternative text representation (`pbtxt`) where human-readability is desired.

---

## Mitigating Risk in Legacy Systems

If you cannot avoid Java serialization entirely, perhaps because you are working in a legacy system that requires it, there are alternatives to mitigate the risk.

### 1. Never Deserialize Untrusted Data
This is the next best alternative. Never accept RMI traffic from untrusted sources. The official secure coding guidelines for Java state in large, bold, italic, red type: "Deserialization of untrusted data is inherently dangerous and should be avoided."

### 2. Use Object Deserialization Filtering
If you cannot avoid deserializing untrusted data, use the object deserialization filtering facility (added in Java 9 and backported to earlier releases).
-   This facility (`java.io.ObjectInputFilter`) lets you specify a filter that is applied to data streams *before* they are deserialized.
-   It operates at the class granularity, letting you accept or reject certain classes.
-   **Prefer whitelisting to blacklisting.** Reject classes by default and accept a list of those that are presumed safe. Blacklisting only protects you against known threats.
-   This facility will not protect you against deserialization bombs.

If you are maintaining a system based on Java serialization, seriously consider migrating to a cross-platform structured-data representation.

---

## Conclusion

-   Serialization is dangerous and should be avoided.
-   If you are designing a system from scratch, use a cross-platform structured-data representation such as JSON or protobuf instead.
-   Do not deserialize untrusted data.
-   If you must deserialize untrusted data, use object deserialization filtering.
-   Avoid writing new `Serializable` classes. If you must do so, exercise great caution.