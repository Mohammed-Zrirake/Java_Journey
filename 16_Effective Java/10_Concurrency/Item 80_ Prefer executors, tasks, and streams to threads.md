#Java #EffectiveJava #BestPractice #Concurrency #Executors #ThreadPools #Tasks

It is no longer necessary to write your own work queue code. The `java.util.concurrent` package contains the **Executor Framework**, a flexible interface-based task execution facility.

Creating a work queue for asynchronous processing by a background thread can be done in a single line of code:
```java
ExecutorService exec = Executors.newSingleThreadExecutor();
```

---

## The Executor Framework

The Executor Framework decouples the submission of a unit of work from the mechanics of how it is run.

### Submitting and Terminating Tasks
-   **Submit a `Runnable`:**
    ```java
    exec.execute(runnable);
    ```
-   **Terminate Gracefully:**
    ```java
    exec.shutdown();
    ```
    If you fail to call `shutdown()`, it is likely that your VM will not exit.

### Advanced Capabilities
Executor services provide many additional features:
-   Wait for a particular task to complete (e.g., with the `get()` method).
-   Wait for any or all of a collection of tasks to complete (with `invokeAny` or `invokeAll`).
-   Wait for the executor service to terminate (with `awaitTermination`).
-   Retrieve results of tasks as they complete (using `ExecutorCompletionService`).
-   Schedule tasks to run at a particular time or periodically (using `ScheduledThreadPoolExecutor`).

---

## Thread Pools

If you want more than one thread to process requests from the queue, you can use a **thread pool**. The `java.util.concurrent.Executors` class contains static factories that provide most of the executors you'll ever need.

### Choosing an Executor Service
-   **`Executors.newCachedThreadPool`:**
    -   Generally a good choice for a small program or a lightly loaded server. It demands no configuration.
    -   Tasks are not queued but immediately handed off to a thread. If no threads are available, a new one is created.
    -   **Not a good choice for a heavily loaded production server.** If the server is heavily loaded, this policy will create an unbounded number of threads, which can worsen performance.
-   **`Executors.newFixedThreadPool`:**
    -   Gives you a pool with a fixed number of threads.
    -   A much better choice for a heavily loaded production server.
-   **`ThreadPoolExecutor` class:**
    -   For advanced use cases, this class can be used directly for maximum control over a thread pool's operation.

---

## Tasks: The Unit of Work

You should generally refrain from working directly with `Thread`s. When you work with `Thread`s, a `Thread` serves as both a unit of work and the mechanism for executing it. In the Executor Framework, these are separate.

-   **Task:** The key abstraction is the unit of work. There are two kinds:
    1.  `Runnable`: Represents a task that does not return a value.
    2.  `Callable`: Like `Runnable`, but it returns a value and can throw arbitrary exceptions.
-   **Executor Service:** The mechanism for executing tasks.

Thinking in terms of tasks and letting an executor service execute them gives you the flexibility to select an appropriate execution policy and to change it if your needs change. The Executor Framework does for execution what the Collections Framework did for aggregation.

---

## Fork-Join Tasks (Java 7+)

In Java 7, the Executor Framework was extended to support fork-join tasks, which are run by a `ForkJoinPool`.
-   A `ForkJoinTask` may be split into smaller subtasks.
-   Threads in a `ForkJoinPool` "steal" tasks from one another to ensure all threads remain busy, resulting in higher CPU utilization, throughput, and lower latency.
-   Writing and tuning fork-join tasks is tricky. **Parallel streams** (Item 48) are written on top of fork-join pools and allow you to take advantage of their performance benefits with little effort.

---

## Conclusion

Generally refrain from working directly with threads. Instead, think in terms of tasks (`Runnable` and `Callable`) and use the Executor Framework to manage their execution. This decouples the what (the work) from the how (the execution mechanism), providing greater flexibility and control.