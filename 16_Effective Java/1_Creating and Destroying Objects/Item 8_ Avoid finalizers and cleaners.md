#Java #EffectiveJava #BestPractice #MemoryManagement #GarbageCollection #Finalizers #Cleaners

Finalizers are unpredictable, often dangerous, and generally unnecessary. Their use can cause erratic behavior, poor performance, and portability problems. As of Java 9, finalizers have been deprecated.

The Java 9 replacement for finalizers is **cleaners**. Cleaners are less dangerous than finalizers, but are still unpredictable, slow, and generally unnecessary.

> [!warning] Not a C++ Destructor
> Do not think of finalizers or cleaners as Java's analogue of C++ destructors.
> -   In C++, destructors are the normal way to reclaim resources associated with an object.
> -   In Java, the garbage collector reclaims memory, and a `try-with-resources` or `try-finally` block is the correct way to reclaim other non-memory resources (Item 9).

---

## Disadvantages of Finalizers and Cleaners

### 1. No Guarantee of Prompt Execution
There is no guarantee that finalizers or cleaners will be executed promptly. It can take an arbitrarily long time between an object becoming unreachable and its finalizer or cleaner running.

-   **Never do anything time-critical in a finalizer or cleaner.** For example, depending on them to close files is a grave error, as open file descriptors are a limited resource. A program may fail because it can no longer open files if finalizers/cleaners are not run in a timely manner.
-   The promptness of execution is a function of the garbage collection algorithm, which varies widely across JVM implementations. A program that relies on prompt execution may run perfectly on one JVM and fail miserably on another.
-   Providing a finalizer can arbitrarily delay the reclamation of an object's memory. A finalizer thread may run at a lower priority than other application threads, causing objects to queue up for finalization, which can lead to an `OutOfMemoryError`.

### 2. No Guarantee of Execution at All
The language specification provides no guarantee that finalizers or cleaners will run at all. It is entirely possible for a program to terminate without running them on some unreachable objects.

-   **Never depend on a finalizer or cleaner to update persistent state.** For example, relying on one to release a persistent lock on a database is a recipe for system-wide failure.
-   Methods like `System.gc()` and `System.runFinalization()` may increase the odds of execution but do not guarantee it. The `System.runFinalizersOnExit` and `Runtime.runFinalizersOnExit` methods are fatally flawed and have been deprecated for decades.

### 3. Uncaught Exceptions are Ignored
An uncaught exception thrown during finalization is ignored, and the finalization of that object terminates.
-   This can leave other objects in a corrupt state, leading to arbitrary, nondeterministic behavior in other threads.
-   Unlike normal uncaught exceptions which terminate the thread and print a stack trace, an exception in a finalizer will not even print a warning.
-   Cleaners do not have this problem, as the library using a cleaner has control over its thread.

### 4. Severe Performance Penalty
Using finalizers and cleaners comes with a severe performance penalty because they inhibit efficient garbage collection.
-   On one machine, creating and destroying a simple `AutoCloseable` object with `try-with-resources` took ~12 ns.
-   Using a finalizer instead increased the time to ~550 ns (about 50 times slower).
-   Using a cleaner as a safety net (discussed below) is faster than a finalizer but still significantly slower than not using one, taking ~66 ns on the same machine.

### 5. Security Risk: Finalizer Attacks
Finalizers open a class up to finalizer attacks.
-   **The Attack:** If an exception is thrown from a constructor, an object should be prevented from coming into existence. However, a malicious subclass can define a `finalize` method. This method can run on the partially constructed object, record a reference to it in a static field, and prevent it from being garbage collected. This allows arbitrary methods to be called on a malformed object that should never have existed.
-   **Protection:** `final` classes are immune to this attack because they cannot be subclassed. To protect non-final classes, write a `final finalize` method that does nothing.

---

## The Proper Solution for Resource Termination

For a class whose objects encapsulate resources that require termination (such as files or threads), **have your class implement `AutoCloseable`**.

Require clients to invoke the `close` method on each instance when it is no longer needed, typically using a `try-with-resources` block to ensure termination even in the face of exceptions (Item 9).

The instance must keep track of whether it has been closed. Other methods should check this state and throw an `IllegalStateException` if they are called after the object has been closed.

---

## Legitimate Uses of Cleaners and Finalizers

There are two legitimate, though rare, uses for these mechanisms.

### 1. As a Safety Net
They can act as a safety net in case the owner of a resource neglects to call its `close` method. While there is no guarantee of prompt execution, freeing a resource late is better than never. If you are considering this, think long and hard about whether the protection is worth the significant performance cost. Classes like `FileInputStream`, `FileOutputStream`, and `ThreadPoolExecutor` have finalizers that serve as safety nets.

### 2. Objects with Native Peers
A native peer is a non-Java object to which a normal Java object delegates via native methods. The garbage collector doesn't know about native peers and cannot reclaim them.
-   A cleaner or finalizer may be appropriate for this task, assuming the performance is acceptable and the native peer holds no critical resources.
-   If performance is unacceptable or the native peer holds resources that must be reclaimed promptly, the class should have a `close` method.

### Example: A Cleaner as a Safety Net
Cleaners are tricky to use. The following example demonstrates an `AutoCloseable` `Room` class that uses a cleaner as a safety net.

```java
import java.lang.ref.Cleaner;

// An autocloseable class using a cleaner as a safety net
public class Room implements AutoCloseable {
    private static final Cleaner cleaner = Cleaner.create();

    // Resource that requires cleaning. Must not refer to Room!
    private static class State implements Runnable {
        int numJunkPiles; // Number of junk piles in this room

        State(int numJunkPiles) {
            this.numJunkPiles = numJunkPiles;
        }

        // Invoked by close method or cleaner
        @Override public void run() {
            System.out.println("Cleaning room");
            numJunkPiles = 0;
        }
    }

    // The state of this room, shared with our cleanable
    private final State state;

    // Our cleanable. Cleans the room when it’s eligible for gc
    private final Cleaner.Cleanable cleanable;

    public Room(int numJunkPiles) {
        state = new State(numJunkPiles);
        cleanable = cleaner.register(this, state);
    }

    @Override public void close() {
        cleanable.clean();
    }
}
```
-   The static nested `State` class holds the resource that needs cleaning. It must be `static` so it doesn't hold an implicit reference back to the `Room` instance, which would create a circular dependency and prevent garbage collection.
-   The `run()` method in `State` is called either by `Room.close()` or, if the client fails to call `close()`, hopefully by the cleaner when the `Room` instance becomes unreachable.
-   A well-behaved client uses `try-with-resources` and the safety net is never needed. An ill-behaved client that doesn't call `close()` has no guarantee that the cleaning action will be invoked upon program exit.

---

## Conclusion

Do not use cleaners, or (in releases prior to Java 9) finalizers, except as a safety net or to terminate noncritical native resources. Even in these cases, be aware of their indeterminacy and performance consequences. The preferred solution for resource management is `AutoCloseable` with `try-with-resources`.