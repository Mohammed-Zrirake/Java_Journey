#CoreConcept #Java #Concurrency #Multithreading #Thread

>  A Java `Thread` progresses through a well-defined set of states from creation (`NEW`) to completion (`TERMINATED`). Understanding these states and how a thread transitions between them is key to debugging and managing concurrent applications.

---

## 1. 📜 The States of a Thread

### `NEW`

A thread is in this state after it has been instantiated but before the `start()` method has been called. The thread object exists, but the operating system doesn't know about it yet.
```java
Runnable task = () -> System.out.println("Running...");
Thread t = new Thread(task); // t.getState() would return NEW
```

### `RUNNABLE`

As soon as `t.start()` is called, the thread transitions to the `RUNNABLE` state. This state means the thread is eligible to be run by the thread scheduler. It might be actively running on a CPU core, or it might be waiting in a queue for its turn.
```java
t.start(); // t's state is now RUNNABLE
```

### `BLOCKED`, `WAITING`, and `TIMED_WAITING`

These are three distinct "not runnable" states.

1.  **`BLOCKED`:** The thread is waiting to acquire a monitor lock to enter a `synchronized` block or method because another thread currently holds that lock.
2.  **`WAITING`:** The thread is waiting indefinitely for another thread to perform a specific action. This happens after calling:
    -   `someObject.wait()`
    -   `someThread.join()`
3.  **`TIMED_WAITING`:** The thread is waiting for a specific amount of time. This happens after calling:
    -   `Thread.sleep(milliseconds)`
    -   `someObject.wait(milliseconds)`
    -   `someThread.join(milliseconds)`

### `TERMINATED`

The thread enters this state after its `run()` method has completed execution. The thread is now dead and **cannot be restarted**. `t.isAlive()` will return `false`.

---

## 2. 🗺️ State Transitions

```mermaid
graph TD
    A[NEW] -- start() --> B(RUNNABLE);
    B -- "Scheduler assigns/unassigns CPU" --> B;
    B -- "Tries to enter synchronized block..." --> C(BLOCKED);
    C -- "Acquires lock" --> B;
    B -- "Calls wait() or join()" --> D(WAITING);
    D -- "notify() or other thread terminates" --> B;
    B -- "Calls sleep() or wait(timeout)" --> E(TIMED_WAITING);
    E -- "Timeout expires or notify()" --> B;
    B -- "run() method completes" --> F(TERMINATED);
```

-   You can move from `RUNNABLE` ↔ `BLOCKED`.
-   You **cannot** move from `TERMINATED` to any other state.
-   When a thread moves from a waiting state back to `RUNNABLE`, it must still wait for the scheduler to assign it CPU time before it can execute again.

### Checking Thread State

```java
System.out.println(t.getState());  // Prints the current state enum (e.g., RUNNABLE)
System.out.println(t.isAlive()); // Returns true if the state is not NEW or TERMINATED
```

---

## 3. 🛑 Handling Thread Interruption

Calling `thread.interrupt()` does **not** stop a thread. It simply sets an "interrupted" flag on the thread. It's up to the running thread's code to check this flag and decide how to respond.

### 1. Checking the Interrupted Flag in a Loop

This is the standard pattern for long-running tasks that are not in a waiting state. The loop periodically checks if it has been "asked" to stop.

```java
class MyTask implements Runnable {
    public void run() {
        // Continue working as long as the interrupted flag is false
        while (!Thread.currentThread().isInterrupted()) {
            System.out.println("Working...");
        }
        System.out.println("Work is done, thread was interrupted!");
    }
}

// In main method:
Thread t = new Thread(new MyTask());
t.start();
Thread.sleep(100); // Let it run for a bit
t.interrupt();     // Set the interrupted flag to true
```

### 2. Handling `InterruptedException`

If a thread is in a `WAITING` or `TIMED_WAITING` state (e.g., because it called `sleep()` or `wait()`), calling `interrupt()` on it will cause an `InterruptedException` to be thrown immediately. The `try-catch` block is where you handle the interruption.

```java
class SleepingTask implements Runnable {
    public void run() {
        try {
            System.out.println("Going to sleep for 5 seconds...");
            Thread.sleep(5000); // Moves thread to TIMED_WAITING
        } catch (InterruptedException e) {
            // The 'interrupt()' call triggers this block.
            System.out.println("I was interrupted while sleeping!");
            // It's a good practice to re-set the interrupted flag when catching this
            Thread.currentThread().interrupt(); 
        }
    }
}

// In main method:
Thread t = new Thread(new SleepingTask());
t.start();
Thread.sleep(100);
t.interrupt(); // This will throw the InterruptedException inside the thread's run()
```