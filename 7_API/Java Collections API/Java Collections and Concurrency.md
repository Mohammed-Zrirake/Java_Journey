#CoreConcept #Java #Collections #Concurrency #Multithreading #ThreadSafety

>  Standard [[📚 The Java Collections API|Java collections]] like `ArrayList` and `HashMap` are **not thread-safe**. If multiple threads modify a collection concurrently, its internal state can be corrupted. Java provides several strategies to handle this, including creating immutable, synchronized, or copy-on-write collections.

---

## 1. 🚨 The Problem: Concurrent Modification

In a multi-threaded application, multiple threads can execute concurrently and potentially access the same shared object on the [[🧠 Java Memory Allocation|Heap]].

> [!danger] 💥 Data Corruption
> If a collection is mutable, concurrent access can lead to data corruption. A thread can be interrupted by the OS scheduler in the middle of a multi-step operation (like resizing an `ArrayList`), leaving the collection's internal data in an inconsistent, broken state.
>
> **The root problem is partial modification due to thread interruptions.**

-   Objects in the heap are **not thread-safe** unless they are explicitly designed to be.
-   [[🛡️ Encapsulation, Immutability, and Initialization|Immutable objects]] are inherently thread-safe because their state can never be changed, so there's no risk of modification conflicts.

---

## 2. 🛠️ Techniques for Creating Thread-Safe Collections

### 1. Immutable Collections (Read-Only Wrappers)

This is the simplest way to safely share a collection. You make it unmodifiable.
-   **How:** Use the `Collections.unmodifiable...()` or `List.of()` / `Set.of()` / `Map.of()` methods.
-   **Mechanism:** These methods return a read-only "wrapper" or view of your collection. Any attempt to modify it (e.g., `add()`, `remove()`) will throw an `UnsupportedOperationException`.
-   **Use Case:** Safely passing a collection to a method or thread that should only be allowed to read from it.

### 2. Synchronization (Locking)

This approach wraps a collection in a thread-safe decorator that uses locking to ensure that **only one thread can access the collection at a time**.

-   **How:** Use the `Collections.synchronized...()` utility methods.
    -   `Collections.synchronizedList(new ArrayList<>())`
    -   `Collections.synchronizedMap(new HashMap<>())`
-   **Mechanism:** Every method call (`add`, `get`, `remove`, etc.) is wrapped in a `synchronized` block, effectively creating a queue for threads trying to access it.
-   **Pros:** Simple to implement.
-   **Cons:** Can be a major performance bottleneck, as all threads (even those just reading) have to wait in line.

### 3. Copy-on-Write

This is a more advanced strategy primarily for collections that are **read much more often than they are written to**.

-   **How:** Use classes from `java.util.concurrent`, like `CopyOnWriteArrayList`.
-   **Mechanism:**
    -   Reading is lock-free and very fast. Multiple threads can read concurrently without blocking.
    -   When a thread wants to **write** (e.g., `add()`), it creates a **complete copy** of the underlying array, makes the modification on the copy, and then atomically replaces the old array with the new one.
-   **Pros:** Extremely fast for reads.
-   **Cons:** Writes are very expensive due to the copying. It consumes more memory.

---

## 3. 📜 Legacy vs. Modern Collections

The Java Collections Framework's philosophy on thread safety has evolved over time.

-   **Legacy Collections (from Java 1.0):** Classes like `Vector` and `Hashtable` are **synchronized by default**. Every method is thread-safe.
-   **Modern Collections (from Java 1.2+):** Classes like `ArrayList` and `HashMap` are **not thread-safe** by def