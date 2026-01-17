#CoreConcept #Java #Concurrency #Multithreading #Thread

>  This note covers advanced techniques for managing Java threads, including the difference between **daemon** and **user** threads, how to **name** threads for better debugging, the role of thread **priorities**, and how to use `join()` to wait for a thread's completion.

---

## 1. 😈 Daemon vs. User Threads
Java has two types of threads, distinguished by how they affect the life of the Java Virtual Machine (JVM).

-   **User Threads (Default):** These are the standard, foreground threads. The JVM will **not exit** as long as at least one user thread is still running. The `main` thread is a user thread.
-   **Daemon Threads:** These are background threads that provide services to user threads (e.g., garbage collection, monitoring tasks). The JVM **will exit** if only daemon threads are left running. They are automatically terminated when the last user thread finishes.

> You must mark a thread as a daemon **before** you start it using `thread.setDaemon(true)`.

**💡 Example:**
```java
public class DaemonThreadExample {
    public static void main(String[] args) throws InterruptedException {
        Thread daemonThread = new Thread(() -> {
            while (true) { // An infinite loop
                System.out.println("Daemon thread is running in the background...");
                try { Thread.sleep(500); } catch (InterruptedException e) {}
            }
        });

        daemonThread.setDaemon(true); // Mark this as a daemon thread
        daemonThread.start();

        System.out.println("Main (user) thread will now sleep for 2 seconds.");
        Thread.sleep(2000);
        
        System.out.println("Main (user) thread is exiting.");
        // As soon as the main thread finishes, the JVM will exit,
        // automatically terminating the running daemon thread.
    }
}
```

---

## 2. 🏷️ Thread Naming and ID
For easier debugging and logging, it's a best practice to give your threads descriptive names.

-   `thread.setName("MyWorkerThread")`: Sets a custom name for the thread.
-   `Thread.currentThread().getName()`: Retrieves the name of the currently executing thread.
-   `thread.getId()`: Returns a unique `long` identifier for the thread.

**💡 Example:**
```java
public class ThreadNamingExample {
    public static void main(String[] args) {
        Thread worker = new Thread(() -> {
            System.out.println("Running in thread: " + Thread.currentThread().getName());
        });
        
        worker.setName("Custom-File-Processor-Thread");
        worker.start();

        System.out.println("Main thread ID: " + Thread.currentThread().getId());
    }
}
```

---

## 3. 📊 Thread Priorities
Java allows you to give threads a priority, which is a *suggestion* to the OS thread scheduler about how important a thread is.

-   **Range:** `1` (`Thread.MIN_PRIORITY`) to `10` (`Thread.MAX_PRIORITY`).
-   **Default:** `5` (`Thread.NORM_PRIORITY`).
-   `thread.setPriority(int priority)`: Sets the thread's priority.

> [!danger] 🚨 Unreliable and Not Portable
> Thread priority behavior is **highly dependent on the underlying operating system** and is not a reliable way to control execution order. Two threads with different priorities might still run in an unpredictable order. **Do not rely on priorities for program correctness.**

---

## 4. 🤝 Joining Threads (`join()`)
> The `join()` method is a simple and powerful synchronization aid that allows one thread to **wait for another thread to die** (terminate).

When `threadA.join()` is called, the currently executing thread (e.g., the `main` thread) will pause and enter the `WAITING` state until `threadA` has completely finished its execution.

**💡 Example: Waiting for a Worker to Finish**
```java
public class JoinExample {
    public static void main(String[] args) throws InterruptedException {
        Thread workerThread = new Thread(() -> {
            System.out.println("Worker thread starting its task...");
            try {
                Thread.sleep(2000); // Simulate a long-running task
            } catch (InterruptedException e) {
                // ...
            }
            System.out.println("Worker thread has finished.");
        });

        workerThread.start();
        
        System.out.println("Main thread is now waiting for the worker to complete.");
        workerThread.join(); // The main thread pauses here.

        System.out.println("Main thread is resuming because the worker has finished.");
    }
}
```
`join()` is a much simpler alternative to using a shared `wait()` and `notify()` monitor for simple "wait-for-completion" scenarios.