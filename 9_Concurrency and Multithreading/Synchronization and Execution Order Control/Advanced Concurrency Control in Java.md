#CoreConcept #Java #Concurrency #Multithreading #Synchronization #Lock #Atomic

>  Beyond simple `synchronized` blocks, Java provides a sophisticated toolkit for managing concurrent access to shared resources. This includes lock-free **Atomic Actions**, wrapper-based **Synchronized Collections**, memory-intensive **CopyOnWrite Collections**, and fine-grained **Read/Write Locks**.

---

## 1. ⚛️ Atomic Actions

> An **atomic action** is an operation that is guaranteed to execute completely and indivisibly, without interruption from other threads.

Even a simple operation like `i++` is not atomic; it's actually three steps (read, increment, write) and can be interrupted. To solve this, Java provides the `java.util.concurrent.atomic` package.

-   **Classes:** `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference`.
-   **Mechanism:** These classes use low-level, hardware-supported **CAS (Compare-and-Swap)** operations to perform updates without using traditional locks.
-   **Visibility:** They provide the same memory visibility guarantees as the `[[🚨 Concurrency Problems and Thread Safety|volatile]]` keyword.

**💡 Example:**
```java
import java.util.concurrent.atomic.AtomicInteger;

// A thread-safe counter without using 'synchronized'
AtomicInteger atomicInt = new AtomicInteger(0);

// Atomically increments the value by one and returns the new value.
atomicInt.incrementAndGet(); // This is a single, uninterruptible operation.
```

---

## 2. 🔒 Intrinsic Locking (`synchronized`)

This is the most basic form of concurrency control. You can use a `synchronized` method or a `synchronized` block to ensure only one thread can execute a critical section of code at a time on a given monitor.

**💡 Example: Protecting an `ArrayList`**
```java
import java.util.ArrayList;
import java.util.List;

public class SynchronizedExample {
    private final List<Integer> list = new ArrayList<>();

    public void addToList(int number) {
        // Only one thread at a time can enter this block for this object instance
        synchronized (this.list) {
            this.list.add(number);
        }
    }
}
```
-   **Drawback:** This can cause significant performance bottlenecks under high contention, as all threads (even readers) must wait in line.

---

## 3. 🎁 Synchronized Collections

The `java.util.Collections` utility class provides "wrapper" methods to create thread-safe versions of standard collections.

-   **Methods:** `Collections.synchronizedList()`, `Collections.synchronizedSet()`, `Collections.synchronizedMap()`.
-   **Mechanism:** Each method in the returned collection (like `add()`, `get()`, `remove()`) is individually wrapped in a `synchronized` block.

> [!danger] 🚨 Iteration Requires Manual Synchronization
> While individual operations are thread-safe, compound operations like iteration are **not**. If one thread is iterating over a synchronized list while another thread modifies it, a `ConcurrentModificationException` can still occur. You must manually synchronize on the collection's lock during iteration.

**💡 Example:**
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

List<Integer> list = Collections.synchronizedList(new ArrayList<>());
list.add(1);

// You MUST synchronize manually for compound operations like iteration.
synchronized (list) {
    for (int i : list) {
        System.out.println(i);
    }
}
```

---

## 4. 📝 Copy-On-Write Collections

These collections provide a highly efficient way to handle concurrent access in scenarios where **reads are far more frequent than writes**.

-   **Classes:** `CopyOnWriteArrayList`, `CopyOnWriteArraySet`.
-   **Mechanism:**
    -   **Reads:** Are completely lock-free and very fast. Multiple threads can read simultaneously.
    -   **Writes (`add`, `set`, `remove`):** Are very expensive. The entire underlying array is **copied**, the modification is made on the new copy, and then the internal reference is atomically swapped to point to the new array.
-   **Benefit:** Provides a thread-safe snapshot-style iterator that will never throw a `ConcurrentModificationException`.

---

## 5. 📖 `ReentrantReadWriteLock`

> This offers a more advanced and granular locking mechanism that distinguishes between **read locks** and **write locks**. It is ideal for read-heavy, write-infrequent scenarios.

-   **Read Lock:** **Multiple threads** can acquire the read lock simultaneously, as long as no thread holds the write lock. This allows for high-concurrency reads.
-   **Write Lock:** **Only one thread** can hold the write lock at a time. No other readers or writers can acquire a lock while the write lock is held.

**💡 Example:**
```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class ReadWriteLockExample {
    private final List<String> list = new ArrayList<>();
    private final ReentrantReadWriteLock lock = new ReentrantReadWriteLock();

    public void add(String value) {
        lock.writeLock().lock(); // Acquire exclusive write lock
        try {
            list.add(value);
        } finally {
            lock.writeLock().unlock(); // ALWAYS release the lock in a finally block
        }
    }

    public String get(int index) {
        lock.readLock().lock(); // Acquire shared read lock
        try {
            return list.get(index);
        } finally {
            lock.readLock().unlock();
        }
    }
}
```