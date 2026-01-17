#Java #EffectiveJava #BestPractice #Concurrency #Utilities #WaitNotify

There is far less reason to use `wait` and `notify` today than in the past. Since Java 5, the platform has provided higher-level concurrency utilities. Given the difficulty of using `wait` and `notify` correctly, you should **use the higher-level concurrency utilities instead.**

The higher-level utilities in `java.util.concurrent` fall into three categories:
1.  The **Executor Framework** (Item 80)
2.  **Concurrent collections**
3.  **Synchronizers**

---

## Concurrent Collections

Concurrent collections are high-performance concurrent implementations of standard collection interfaces like `List`, `Queue`, and `Map`.

-   They manage their own synchronization internally to provide high concurrency.
-   It is impossible to exclude concurrent activity from them; locking a concurrent collection will only slow the program.
-   Because you can't lock them, you can't atomically compose method invocations on them.
-   To compensate, they were outfitted with **state-dependent modify operations**, which combine several primitives into a single atomic operation (e.g., `Map.putIfAbsent`).

Concurrent collections make synchronized collections largely obsolete. **Use `ConcurrentHashMap` in preference to `Collections.synchronizedMap`.** Simply replacing synchronized maps with concurrent maps can dramatically increase the performance of concurrent applications.

**Example: A thread-safe canonicalizing map**
```java
// Concurrent canonicalizing map atop ConcurrentMap - faster!
private static final ConcurrentMap<String, String> map = new ConcurrentHashMap<>();

public static String intern(String s) {
    String result = map.get(s);
    if (result == null) {
        result = map.putIfAbsent(s, s);
        if (result == null)
            result = s;
    }
    return result;
}
```
This implementation is significantly faster than `String.intern`.

### Blocking Operations
Some collection interfaces, like `BlockingQueue`, were extended with **blocking operations**, which wait until they can be successfully performed.
-   `BlockingQueue.take()` removes and returns the head element, waiting if the queue is empty.
-   This allows `BlockingQueue` to be used for work queues (producer-consumer queues). Most `ExecutorService` implementations use a `BlockingQueue`.

---

## Synchronizers

Synchronizers are objects that enable threads to wait for one another, allowing them to coordinate their activities.

-   **Commonly used:** `CountDownLatch`, `Semaphore`
-   **Less commonly used:** `CyclicBarrier`, `Exchanger`
-   **Most powerful:** `Phaser`

`CountDownLatch` is a single-use barrier that allows one or more threads to wait for one or more other threads to do something.

**Example: A framework for timing concurrent execution**
```java
// Simple framework for timing concurrent execution
public static long time(Executor executor, int concurrency,
                        Runnable action) throws InterruptedException {
    CountDownLatch ready = new CountDownLatch(concurrency);
    CountDownLatch start = new CountDownLatch(1);
    CountDownLatch done = new CountDownLatch(concurrency);

    for (int i = 0; i < concurrency; i++) {
        executor.execute(() -> {
            ready.countDown(); // Tell timer we're ready
            try {
                start.await(); // Wait till peers are ready
                action.run();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            } finally {
                done.countDown(); // Tell timer we're done
            }
        });
    }

    ready.await();     // Wait for all workers to be ready
    long startNanos = System.nanoTime();
    start.countDown(); // And they're off!
    done.await();      // Wait for all workers to finish
    return System.nanoTime() - startNanos;
}
```
-   This logic, which would be very messy to implement with `wait` and `notify`, is straightforward with `CountDownLatch`.
-   For interval timing, **always use `System.nanoTime()`** rather than `System.currentTimeMillis()`. It is more accurate, more precise, and unaffected by adjustments to the system clock.

---

## The `wait` and `notify` Idiom (for Legacy Code)

While you should always prefer the concurrency utilities, you might have to maintain legacy code that uses `wait` and `notify`.

`wait` is used to make a thread wait for a condition and must be invoked inside a synchronized region that locks the object on which it is invoked.

**The standard idiom for using the `wait` method:**
```java
// The standard idiom for using the wait method
synchronized (obj) {
    while (<condition does not hold>)
        obj.wait(); // (Releases lock, and reacquires on wakeup)
    
    // ... Perform action appropriate to condition
}
```
**Always use the wait loop idiom** to invoke the `wait` method; never invoke it outside of a loop.
-   **Testing the condition *before* waiting** is necessary to ensure liveness. If `notify` has already been invoked, the thread is not guaranteed to ever wake.
-   **Testing the condition *after* waiting** is necessary to ensure safety. A thread can wake up for several reasons even if the condition does not hold (e.g., another thread changed the state, a malicious notification, or a spurious wakeup).

### `notify` vs. `notifyAll`
-   `notify` wakes a single waiting thread.
-   `notifyAll` wakes all waiting threads.

It is reasonable, conservative advice to **always use `notifyAll`**. It will always yield correct results because it guarantees that you'll wake the threads that need to be awakened. Threads that wake up when their condition is not met will simply check the condition and continue waiting, thanks to the wait loop idiom.

As an optimization, you may use `notify` if all threads are waiting for the same condition and only one thread at a time can benefit from the condition becoming true. However, even then, `notifyAll` can protect against accidental or malicious waits by an unrelated thread that could otherwise "swallow" a critical notification.

---

## Conclusion

Using `wait` and `notify` directly is like programming in "concurrency assembly language." **There is seldom, if ever, a reason to use `wait` and `notify` in new code.** Use the higher-level utilities provided in `java.util.concurrent`. If you must maintain code that uses `wait` and `notify`, ensure it always uses the standard wait loop idiom, and prefer `notifyAll` to `notify`.