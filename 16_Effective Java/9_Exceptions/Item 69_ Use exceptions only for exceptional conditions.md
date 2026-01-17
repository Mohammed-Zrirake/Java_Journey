#Java #EffectiveJava #BestPractice #ExceptionHandling #ControlFlow

Exceptions are, as their name implies, to be used only for **exceptional conditions**. They should never be used for ordinary control flow.

---

## The Problem: Exceptions for Loop Termination

You may encounter code that uses exceptions for loop termination. This is a horribly ill-conceived idiom.

**Incorrect - Horrible abuse of exceptions:**
```java
// Horrible abuse of exceptions. Don't ever do this!
try {
    int i = 0;
    while(true)
        range[i++].climb();
} catch (ArrayIndexOutOfBoundsException e) {
}
```
This code attempts to iterate through an array, terminating when an `ArrayIndexOutOfBoundsException` is caught. It is a misguided attempt to improve performance by avoiding the "redundant" bounds check in a standard loop.

**Correct - Standard idiom for looping:**
```java
for (Mountain m : range)
    m.climb();
```

### Why the Exception-Based Loop is Wrong

There are three things wrong with the reasoning behind the exception-based loop:
1.  **Exceptions are not optimized for performance.** Because exceptions are designed for exceptional circumstances, there is little incentive for JVM implementors to make them as fast as explicit tests.
2.  **`try-catch` blocks can inhibit JVM optimizations.**
3.  **The standard idiom is already highly optimized.** Many JVM implementations optimize away the bounds checks in standard loops.

In fact, the exception-based idiom is far slower than the standard one.

### Further Disadvantages
-   **Obfuscation:** The exception-based loop obfuscates the purpose of the code.
-   **Masking Bugs:** If a bug in the loop's body causes an `ArrayIndexOutOfBoundsException` on an unrelated array, the exception will be caught and misinterpreted as a normal loop termination. This can mask the bug and complicate debugging.

---

## Implications for API Design

**A well-designed API must not force its clients to use exceptions for ordinary control flow.**

A class with a **"state-dependent" method** that can be invoked only under certain conditions should generally have a separate **"state-testing" method** indicating whether it is appropriate to invoke the state-dependent method.

### Example: The `Iterator` Interface
The `Iterator` interface has the state-dependent method `next()` and the corresponding state-testing method `hasNext()`. This enables the standard, clear, and performant idiom for iteration.
```java
for (Iterator<Foo> i = collection.iterator(); i.hasNext(); ) {
    Foo foo = i.next();
    // ...
}
```
If `Iterator` lacked the `hasNext()` method, clients would be forced into an exception-based loop, which is wordy, misleading, and performs poorly.
```java
// Do not use this hideous code for iteration over a collection!
try {
    Iterator<Foo> i = collection.iterator();
    while(true) {
        Foo foo = i.next();
        // ...
    }
} catch (NoSuchElementException e) {
}
```

### Alternatives to State-Testing Methods
An alternative to providing a separate state-testing method is to have the state-dependent method return an empty `Optional` (Item 55) or a distinguished value such as `null`.

#### Guidelines for Choosing
-   If an object is accessed concurrently without external synchronization or is subject to externally induced state transitions, you **must** use an `Optional` or distinguished return value. The object's state could change in the interval between the invocation of a state-testing method and its state-dependent method.
-   If a separate state-testing method would duplicate the work of the state-dependent method, performance concerns may dictate using an `Optional` or distinguished return value.
-   All other things being equal, a **state-testing method is mildly preferable** to a distinguished return value. It offers slightly better readability, and incorrect use is easier to detect (if you forget to call it, the state-dependent method will throw an exception, making the bug obvious).

---

## Conclusion

Exceptions are designed for exceptional conditions. Do not use them for ordinary control flow, and do not write APIs that force others to do so.