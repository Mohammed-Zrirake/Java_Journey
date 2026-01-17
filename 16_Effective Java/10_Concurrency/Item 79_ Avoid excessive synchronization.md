#Java #EffectiveJava #BestPractice #Concurrency #Synchronization #Deadlock #Liveness

While insufficient synchronization is dangerous (Item 78), excessive synchronization can cause reduced performance, deadlock, or nondeterministic behavior.

---

## The Core Rule: Do Not Cede Control to Clients in a Synchronized Region

To avoid liveness and safety failures, **never cede control to the client within a synchronized method or block.** In other words, inside a synchronized region, do not invoke a method that is designed to be overridden or one provided by a client in the form of a function object.

From the perspective of the class with the synchronized region, such methods are **alien**. The class has no knowledge of what an alien method does and no control over it. Calling an alien method from a synchronized region can cause exceptions, deadlocks, or data corruption.

### Example: The Observer Pattern
Consider an `ObservableSet` wrapper that allows clients (observers) to subscribe to notifications when elements are added.

**Broken - Invokes an alien method from a synchronized block:**
```java
public class ObservableSet<E> extends ForwardingSet<E> {
    public ObservableSet(Set<E> set) { super(set); }

    private final List<SetObserver<E>> observers = new ArrayList<>();
    public void addObserver(SetObserver<E> observer) {
        synchronized(observers) { observers.add(observer); }
    }
    public boolean removeObserver(SetObserver<E> observer) {
        synchronized(observers) { return observers.remove(observer); }
    }
    private void notifyElementAdded(E element) {
        synchronized(observers) {
            for (SetObserver<E> observer : observers)
                // Alien method invocation inside synchronized block!
                observer.added(this, element);
        }
    }
    // ... other methods that call notifyElementAdded ...
}

@FunctionalInterface public interface SetObserver<E> {
    void added(ObservableSet<E> set, E element);
}
```

#### Problem 1: `ConcurrentModificationException`
If an observer tries to remove itself from the list of observers within its `added` method, a `ConcurrentModificationException` will be thrown. The `notifyElementAdded` method is iterating over the `observers` list while the observer's `added` method is simultaneously trying to modify it.

```java
set.addObserver(new SetObserver<>() {
    public void added(ObservableSet<Integer> s, Integer e) {
        if (e == 23)
            s.removeObserver(this); // Modifies observers list while it's being iterated
    }
});
```

#### Problem 2: Deadlock
If an observer starts a background thread to perform an action (like removing itself), a deadlock can occur.
1.  The main thread calls `notifyElementAdded`, acquiring a lock on `observers`.
2.  The main thread calls the alien `added` method on an observer.
3.  The observer starts a background thread. The main thread waits for this background thread to complete.
4.  The background thread attempts to call `removeObserver`, which tries to acquire the lock on `observers`.
5.  The background thread blocks, because the main thread holds the lock. The main thread continues to wait for the background thread, resulting in a deadlock.

#### Problem 3: Data Corruption (Safety Failure)
If an alien method is invoked from a synchronized region while an invariant is temporarily invalid, the lock can fail to do its job. Because Java's locks are **reentrant**, the alien method can call back into the object and perform another operation. The calling thread already holds the lock, so it will succeed in reacquiring it, even though a conceptually unrelated operation is in progress. Reentrant locks can turn liveness failures (like deadlock) into safety failures (data corruption).

---

## The Solution: Open Calls

Fix this problem by moving alien method invocations **out of** synchronized blocks. An alien method invoked outside of a synchronized region is known as an **open call**.

### Alternative 1: Snapshotting
Take a "snapshot" of the collection inside the synchronized block, then iterate over the snapshot outside the block.

```java
// Alien method moved outside of synchronized block - open calls
private void notifyElementAdded(E element) {
    List<SetObserver<E>> snapshot = null;
    synchronized(observers) {
        snapshot = new ArrayList<>(observers);
    }
    for (SetObserver<E> observer : snapshot)
        observer.added(this, element);
}
```

### Alternative 2: Use a Concurrent Collection
A better way is to use a concurrent collection that is tailor-made for this purpose, such as `CopyOnWriteArrayList`. This `List` implementation is a variant of `ArrayList` in which all modification operations are implemented by making a fresh copy of the entire underlying array. Because the internal array is never modified, iteration requires no locking and is very fast.

This is perfect for observer lists, which are rarely modified and often traversed.
```java
// Thread-safe observable set with CopyOnWriteArrayList
private final List<SetObserver<E>> observers = new CopyOnWriteArrayList<>();

public void addObserver(SetObserver<E> observer) {
    observers.add(observer);
}
public boolean removeObserver(SetObserver<E> observer) {
    return observers.remove(observer);
}
private void notifyElementAdded(E element) {
    for (SetObserver<E> observer : observers)
        observer.added(this, element);
}
```
With `CopyOnWriteArrayList`, no explicit synchronization is required.

> [!tip]
> As a rule, you should do as little work as possible inside synchronized regions. Obtain the lock, examine and transform the shared data, and then drop the lock.

---

## Performance and Concurrency

In a multicore world, the real cost of excessive synchronization is **contention**: lost opportunities for parallelism and delays ensuring a consistent memory view across cores. Oversynchronization can also limit the VM's ability to optimize code.

### To Synchronize or Not?
When writing a mutable class, you have two options:
1.  **Omit all synchronization** and allow the client to synchronize externally. This is the approach taken by `java.util` collections.
2.  **Synchronize internally**, making the class thread-safe. This is the approach taken by `java.util.concurrent` collections.

You should only choose to synchronize internally if you can achieve significantly higher concurrency than a client could by locking the entire object externally (e.g., by using techniques like lock splitting, lock striping, or nonblocking concurrency control).

> [!note]
> `StringBuffer` was supplanted by `StringBuilder` (an unsynchronized version) precisely because its internal synchronization was unnecessary overhead for the common single-threaded use case.

When in doubt, do not synchronize your class, but document that it is not thread-safe.

The exception is `static` fields. If a method modifies a `static` field and may be called from multiple threads, you **must** synchronize access to that field internally.

---

## Conclusion

-   To avoid deadlock and data corruption, **never call an alien method from within a synchronized region.**
-   Keep the amount of work you do inside synchronized regions to a minimum.
-   Synchronize your class internally only if there is a good reason, and document your decision clearly (Item 82).