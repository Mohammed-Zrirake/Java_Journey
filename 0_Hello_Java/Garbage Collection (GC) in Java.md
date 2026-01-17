#CoreConcept #Java #JVM #MemoryManagement #Performance #GarbageCollection

>  Garbage Collection (GC) is the **automated background process** in the JVM that finds and reclaims memory from objects that are no longer in use. It is a core feature of Java that frees developers from manual memory management.

---

## ⚙️ The Core Process

1.  **Identification:** The GC runs periodically to identify which objects on the [[🧠 Java Memory Allocation|Heap]] are no longer reachable from the application (i.e., have no live references pointing to them from any [[🧠 Java Memory Allocation|Stack]]).
2.  **Reclamation:** It then removes these "dead" objects, freeing up memory that can be allocated to new objects.

> [!tip] 💡 Deferred Cleanup for Performance
> A crucial feature of the GC is that cleanup **does not happen immediately** the moment an object becomes unreachable. The process is deferred and runs in cycles. This is an optimization to prevent the application from constantly pausing to clean up tiny amounts of memory.

---

## ⚖️ The Performance Balancing Act

The JVM is constantly making a trade-off between CPU usage and memory consumption when deciding when to run the GC.

> [!note] 📖 The Analogy: The Office Cleaning Crew
> -   **Clean Constantly (Frequent GC):** If the cleaning crew runs through the office every 5 minutes, the office will always be spotless (**low memory usage**). However, their constant presence and noise will distract the employees, slowing down their work (**high CPU usage**).
> -   **Clean Once a Day (Infrequent GC):** If the crew only comes in at night, the employees can work completely uninterrupted all day (**low CPU usage**). However, by the end of the day, the trash cans will be overflowing (**high memory consumption**).

The JVM's goal is to find the optimal balance: run the GC just often enough to prevent memory from running out, but not so often that it significantly impacts the application's performance.

---

## 🚨 Memory Leaks in a Garbage-Collected World

Even with automatic GC, it's still possible to have **memory leaks** in Java.

> A memory leak in Java occurs when objects are **no longer needed** by the application, but are **still being referenced**, making them ineligible for garbage collection.

### How It Happens

If a reference to an object is kept for too long (e.g., in a long-lived collection or a static field) and is never removed, it prevents the GC from reclaiming that object's memory, even if it will never be used again. If this happens repeatedly, the amount of used memory will grow indefinitely until the application runs out of memory and crashes with an `OutOfMemoryError`.

### 💡 Design Considerations to Prevent Leaks

-   **Minimize Variable Scope:** Declare variables in the most tightly-scoped block possible (e.g., inside a `for` loop or `if` statement rather than at the top of a method).
-   **Prefer Short-Lived References:** Once you are done with a resource-intensive object, ensure all references to it go out of scope so it can be collected. Avoid storing unnecessary references in long-lived objects or `static` collections.