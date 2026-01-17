#Java #EffectiveJava #BestPractice #Concurrency #Synchronization #volatile #MemoryModel

The `synchronized` keyword is commonly thought of as a means of mutual exclusion to prevent inconsistent object states. This is correct, but it's only half the story.

**Without synchronization, one thread’s changes might not be visible to other threads.** Synchronization ensures that each thread entering a synchronized method or block sees the effects of all previous modifications that were guarded by the same lock.

---

## The Java Memory Model and Atomicity

The language specification guarantees that reading or writing a variable is atomic, unless the variable is of type `long` or `double`. This means reading a variable (other than `long` or `double`) is guaranteed to return a value that was stored into it by some thread, not an arbitrary value.

However, the specification **does not guarantee that a value written by one thread will be visible to another.** Synchronization is required for reliable communication between threads, not just for mutual exclusion. This is due to the **Java Memory Model**, which specifies when and how changes made by one thread become visible to others.

### Example of a Visibility Problem
Consider a program that attempts to stop a background thread by polling a boolean flag.
```java
// Broken! - How long would you expect this program to run?
public class StopThread {
    private static boolean stopRequested;

    public static void main(String[] args) throws InterruptedException {
        Thread backgroundThread = new Thread(() -> {
            int i = 0;
            while (!stopRequested)
                i++;
        });
        backgroundThread.start();
        TimeUnit.SECONDS.sleep(1);
        stopRequested = true;
    }
}
```
This program may never terminate. In the absence of synchronization, the background thread is not guaranteed to see the change to `stopRequested` made by the main thread. A JVM optimization known as **hoisting** can transform the `while` loop into an infinite loop if `!stopRequested` is true initially. This results in a **liveness failure**.

**Properly Synchronized Version:**
```java
public class StopThread {
    private static boolean stopRequested;
    private static synchronized void requestStop() { stopRequested = true; }
    private static synchronized boolean stopRequested() { return stopRequested; }

    public static void main(String[] args) throws InterruptedException {
        Thread backgroundThread = new Thread(() -> {
            int i = 0;
            while (!stopRequested())
                i++;
        });
        backgroundThread.start();
        TimeUnit.SECONDS.sleep(1);
        requestStop();
    }
}
```
> [!important]
> Both the write method (`requestStop`) and the read method (`stopRequested`) must be synchronized. Synchronization is not guaranteed to work unless both read and write operations are synchronized.

---

## The `volatile` Modifier

For the communication-only effect of synchronization, the `volatile` modifier can be used. While `volatile` performs no mutual exclusion, it guarantees that any thread that reads the field will see the most recently written value.

**Cooperative Thread Termination with `volatile`:**
```java
// Cooperative thread termination with a volatile field
public class StopThread {
    private static volatile boolean stopRequested;
    public static void main(String[] args) throws InterruptedException {
        Thread backgroundThread = new Thread(() -> {
            int i = 0;
            while (!stopRequested)
                i++;
        });
        backgroundThread.start();
        TimeUnit.SECONDS.sleep(1);
        stopRequested = true;
    }
}
```

### Limitations of `volatile`
You must be careful when using `volatile`. It does not guarantee atomicity for compound operations like the increment operator (`++`).
```java
// Broken - requires synchronization!
private static volatile int nextSerialNumber = 0;
public static int generateSerialNumber() {
    return nextSerialNumber++;
}
```
The increment operator is not atomic; it performs a read followed by a write. If a second thread reads the field between the read and write of the first thread, both threads will see the same value and return the same serial number. This is a **safety failure**.

To fix this, you could add the `synchronized` modifier to `generateSerialNumber()`. Better still, use the `java.util.concurrent.atomic` package, which provides primitives for lock-free, thread-safe programming on single variables.
```java
// Lock-free synchronization with java.util.concurrent.atomic
private static final AtomicLong nextSerialNum = new AtomicLong();
public static long generateSerialNumber() {
    return nextSerialNum.getAndIncrement();
}
```
This package provides atomicity and is likely to outperform the `synchronized` version.

---

## The Best Way: Avoid Shared Mutable Data

The best way to avoid these problems is not to share mutable data.
1.  **Share immutable data** (Item 17).
2.  **Don’t share at all.** Confine mutable data to a single thread.

It is acceptable for one thread to modify a data object and then share it with other threads, synchronizing only the act of sharing the object reference. This is called **safe publication**. Other threads can then read the object without further synchronization, as long as it isn't modified again. Such objects are **effectively immutable**.

---

## Conclusion

When multiple threads share mutable data, each thread that reads or writes the data must perform synchronization. In the absence of synchronization, there is no guarantee that one thread's changes will be visible to another. The penalties for failing to synchronize are liveness and safety failures, which are among the most difficult to debug. If you need only inter-thread communication and not mutual exclusion, the `volatile` modifier is an acceptable form of synchronization, but it can be tricky to use correctly.