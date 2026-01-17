#Java #EffectiveJava #BestPractice #Concurrency #Documentation #ThreadSafety

How a class behaves when its methods are used concurrently is an important part of its contract with its clients. If you fail to document this, users will be forced to make assumptions. If these assumptions are wrong, the resulting program may perform insufficient or excessive synchronization, leading to serious errors.

> [!warning]
> You cannot tell if a method is thread-safe by looking for the `synchronized` modifier. The `synchronized` modifier is an **implementation detail**, not a part of a method's API, and it does not reliably indicate that a method is thread-safe.

---

## Levels of Thread Safety

Thread safety is not an all-or-nothing property. A class must clearly document which level of thread safety it supports. The common levels are:

-   **Immutable:** Instances of this class appear constant. No external synchronization is necessary.
    -   *Examples:* `String`, `Long`, `BigInteger`.
-   **Unconditionally thread-safe:** Instances of this class are mutable, but the class has sufficient internal synchronization that its instances can be used concurrently without external synchronization.
    -   *Examples:* `AtomicLong`, `ConcurrentHashMap`.
-   **Conditionally thread-safe:** Like unconditionally thread-safe, except that some methods require external synchronization for safe concurrent use.
    -   *Example:* The collections returned by `Collections.synchronized` wrappers, whose iterators require external synchronization on the collection instance.
-   **Not thread-safe:** Instances of this class are mutable. To use them concurrently, clients must surround each method invocation (or sequence of invocations) with external synchronization.
    -   *Examples:* General-purpose collection implementations like `ArrayList` and `HashMap`.
-   **Thread-hostile:** This class is unsafe for concurrent use even if all method invocations are surrounded by external synchronization. This usually results from modifying static data without synchronization. Such classes are typically the result of an error and are fixed or deprecated when discovered.

These categories correspond roughly to the thread safety annotations in *Java Concurrency in Practice*: `Immutable`, `ThreadSafe` (covering unconditionally and conditionally thread-safe), and `NotThreadSafe`.

---

## Documenting Thread Safety

The description of a class's thread safety generally belongs in the class's doc comment. Methods with special thread safety properties should describe them in their own documentation.

### Documenting Conditionally Thread-Safe Classes
This requires special care. You must indicate:
-   Which invocation sequences require external synchronization.
-   Which lock (or locks) must be acquired to execute these sequences.

**Example from `Collections.synchronizedMap`:**
> It is imperative that the user manually synchronize on the returned map when iterating over any of its collection views:
> ```java
> Map<K, V> m = Collections.synchronizedMap(new HashMap<>());
> Set<K> s = m.keySet();
> ...
> synchronized(m) { // Synchronizing on m, not s!
>     for (K key : s)
>         key.f();
> }
> ```

---

## The Private Lock Object Idiom

When a class commits to using a publicly accessible lock (such as synchronizing on `this`, which is the default for `synchronized` methods), it enables clients to execute sequences of method invocations atomically. However, this has drawbacks:
-   It is incompatible with high-performance internal concurrency control, like that used by `java.util.concurrent` collections.
-   A client can mount a denial-of-service attack by holding the publicly accessible lock for a prolonged period.

To prevent this, you can use a **private lock object** instead of using `synchronized` methods.

**The Private Lock Object Idiom:**
```java
// Private lock object idiom - thwarts denial-of-service attack
private final Object lock = new Object();

public void foo() {
    synchronized(lock) {
        // ...
    }
}
```
Because the `lock` object is private and inaccessible outside the class, it is impossible for clients to interfere with the object's synchronization.

-   The lock field should always be declared `final`. This prevents you from inadvertently changing its contents, which could result in catastrophic unsynchronized access.
-   The private lock object idiom can be used only on **unconditionally thread-safe** classes. Conditionally thread-safe classes cannot use it because they must document which lock their clients are to acquire.
-   This idiom is particularly well-suited to classes designed for inheritance, as it prevents a subclass from unintentionally interfering with the synchronization of the base class (and vice-versa).

---

## Conclusion

-   Every class should clearly document its thread safety properties with a carefully worded prose description or a thread safety annotation. The `synchronized` modifier plays no part in this documentation.
-   Conditionally thread-safe classes must document which method invocation sequences require external synchronization and which lock to acquire.
-   If you write an unconditionally thread-safe class, consider using a **private lock object** in place of `synchronized` methods. This protects you against synchronization interference by clients and subclasses and provides more flexibility for future concurrency control strategies.