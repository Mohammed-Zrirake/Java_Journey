#Java #EffectiveJava #BestPractice #API_Design #Interfaces #DefaultMethods

Prior to Java 8, it was impossible to add methods to interfaces without breaking existing implementations. If a new method was added, existing implementing classes would lack the method, resulting in a compile-time error. In Java 8, the **default method** construct was added with the intent of allowing methods to be added to existing interfaces.

However, adding new methods to existing interfaces, even with default implementations, is fraught with risk.

---

## The Dangers of Default Methods

The declaration for a default method includes a default implementation that is used by all classes that implement the interface but do not override the new method.

The core issue is that default methods are "injected" into existing implementations without the knowledge or consent of their authors. These implementations were written with the tacit understanding that their interfaces would never acquire new methods. There is no guarantee that a new default method will work correctly in all pre-existing implementations.

It is not always possible to write a default method that maintains all invariants of every conceivable implementation.

### Example: `Collection.removeIf`
In Java 8, the `removeIf` method was added to the `Collection` interface with a default implementation. This implementation iterates over the collection and uses the `iterator`'s `remove` method to remove elements that match a given predicate.

```java
// Simplified default implementation of Collection.removeIf
default boolean removeIf(Predicate<? super E> filter) {
    Objects.requireNonNull(filter);
    boolean result = false;
    for (Iterator<E> it = iterator(); it.hasNext(); ) {
        if (filter.test(it.next())) {
            it.remove();
            result = true;
        }
    }
    return result;
}
```
While this is the best possible general-purpose implementation, it can fail on some real-world `Collection` implementations.

For example, consider `org.apache.commons.collections4.collection.SynchronizedCollection`. This class is a wrapper that synchronizes on a locking object before delegating to the wrapped collection. Its fundamental promise is to automatically synchronize around each method invocation.

When this class is used in a Java 8+ environment, it inherits the default `removeIf` implementation. This default implementation knows nothing about the synchronization protocol of `SynchronizedCollection` and has no access to its locking object. If a client calls `removeIf` on a `SynchronizedCollection` instance while another thread is concurrently modifying the collection, a `ConcurrentModificationException` or other unspecified behavior may result.

To prevent this, the JDK maintainers had to override the default `removeIf` implementation (and other similar methods) in their own `Collections.synchronizedCollection` implementations to perform the necessary synchronization. Pre-existing third-party implementations did not have the opportunity to make these changes in lockstep.

> [!warning]
> In the presence of default methods, existing implementations of an interface may compile without error or warning but **fail at runtime**.

---

## Guidelines for Interface Design

Using default methods to add new methods to existing interfaces should be **avoided unless the need is critical**. If you must do so, you should think long and hard about whether an existing implementation might be broken by your default method.

Default methods are, however, extremely useful for providing standard method implementations when an interface is **first created**, to ease the task of implementing it (Item 20).

It is also worth noting that default methods were not designed to support removing methods from interfaces or changing the signatures of existing methods. Neither of these changes is possible without breaking existing clients.

### The Moral
It is of the utmost importance to design interfaces with great care.
-   If an interface contains a minor flaw, it may irritate its users forever.
-   If an interface is severely deficient, it may doom the API that contains it.

Therefore, it is critically important to **test each new interface before you release it.**
-   Multiple programmers should implement each interface in different ways. Aim for at least three diverse implementations.
-   Write multiple client programs that use instances of each new interface to perform various tasks.

These steps will help you discover flaws in an interface before it is released, when you can still correct them easily. While it may be possible to correct some flaws after release, you cannot count on it.

---

## Conclusion

Even with the addition of default methods to the Java platform, it is still critical to design interfaces for posterity. While default methods make it *possible* to add methods to existing interfaces, there is great risk in doing so.