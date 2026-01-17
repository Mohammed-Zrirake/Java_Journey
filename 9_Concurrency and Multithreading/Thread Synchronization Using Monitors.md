#CoreConcept #Java #Concurrency #Multithreading #Synchronization #Lock


>  **Synchronization** is Java's mechanism for preventing multiple threads from accessing a shared resource at the same time, thereby avoiding [[🏃 Concurrency vs. Parallelism|race conditions]] and data corruption. This is primarily achieved using the `synchronized` keyword, which leverages an object's intrinsic "monitor lock."

---

## 1. ⚙️ The `synchronized` Keyword

The `synchronized` keyword can be applied to methods or blocks of code. It ensures that only one thread can execute that code on a given object (or class) at any given time.

### Synchronized Instance Methods

When an instance method is `synchronized`, a thread must acquire the **monitor lock of the specific object instance** (`this`) before it can execute the method.

```java
class SharedResource {
    public synchronized void accessResource() {
        System.out.println(Thread.currentThread().getName() + " has the lock.");
        // ... critical section ...
    }
}

SharedResource resource = new SharedResource();
// Both threads compete for the lock on the 'resource' object.
Thread t1 = new Thread(() -> resource.accessResource());
Thread t2 = new Thread(() -> resource.accessResource());
t1.start();
t2.start();
// Output will show that only one thread executes the method at a time.
```

### Synchronized Static Methods

When a `static` method is `synchronized`, a thread must acquire the **monitor lock of the `Class` object itself**, not an instance.

```java
class SharedResource {
    public synchronized static void accessClassResource() {
        System.out.println(Thread.currentThread().getName() + " has the class lock.");
    }
}

// Both threads compete for the lock on the 'SharedResource.class' object.
Thread t1 = new Thread(SharedResource::accessClassResource);
Thread t2 = new Thread(Shared-Resource::accessClassResource);
t1.start();
t2.start();
```

### Synchronized Blocks

This provides more granular control than synchronizing an entire method. You can lock only the specific lines of code that need protection.

-   You must provide an object to act as the monitor lock in the parentheses.
    -   `synchronized (this)`: Locks on the current instance, equivalent to a synchronized instance method.
    -   `synchronized (MyClass.class)`: Locks on the class object, equivalent to a synchronized static method.
    -   `synchronized (someOtherObject)`: Locks on a specific, separate lock object.

```java
public class SharedResource {
    private final Object lock = new Object();

    public void accessResourcePartially() {
        // Unsynchronized part of the method
        System.out.println("Executing non-critical code.");
        
        // Synchronized block for the critical section
        synchronized (this.lock) {
            System.out.println(Thread.currentThread().getName() + " has the lock.");
            // ... critical section ...
        }
    }
}
```

---

## 2. 🚦 Thread State Coordination: `wait()`, `notify()`, and `sleep()`

### Timed Waiting (`Thread.sleep()`)
-   `Thread.sleep(milliseconds)` pauses the current thread's execution for a specified duration, moving it to the `TIMED_WAITING` state.
-   It **does not** release any locks it holds.
-   The actual sleep duration is not guaranteed to be exact, as it depends on the OS thread scheduler.
-   It can be interrupted, which throws an `InterruptedException`.

### Indefinite Waiting (`wait()` and `notify()`)
These methods allow for more complex coordination between threads. They **must** be called from within a `synchronized` block on the object being used as the monitor.

-   **`wait()`**:
    1.  Immediately **releases the monitor lock** it is holding.
    2.  Puts the current thread into the `WAITING` state.
    3.  It will remain in this state until another thread, holding the *same monitor lock*, calls `notify()` or `notifyAll()`.
-   **`notify()`**:
    -   Wakes up **one single, randomly chosen thread** that is currently waiting on that same monitor.
    -   The awakened thread moves to the `BLOCKED` state, waiting to re-acquire the lock before it can proceed.
-   **`notifyAll()`**:
    -   Wakes up **all** threads waiting on that monitor. They will then all compete to acquire the lock.

**💡 Example: Producer-Consumer Scenario**
```java
class MessageQueue {
    private final Object monitor = new Object();
    private String message;

    public void produceMessage(String msg) {
        synchronized (monitor) {
            System.out.println("Producer is setting the message...");
            this.message = msg;
            monitor.notify(); // Wakes up the consumer
        }
    }

    public void consumeMessage() {
        synchronized (monitor) {
            try {
                System.out.println("Consumer is waiting for a message...");
                monitor.wait(); // Releases the lock and waits
                System.out.println("Consumer received: " + this.message);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }
}
```