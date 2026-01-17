#CoreConcept #Java #Concurrency #Multithreading #Thread

>  **Multithreading** allows a single Java application to execute multiple tasks concurrently, making programs more responsive and efficient. A **`Thread`** is a single path of execution. This note covers how to create threads and the different states they go through in their life cycle.

---

> [!note] 📖 The Core Analogy: The Restaurant Kitchen
> -   **Single-threaded application:** A single, lone cook trying to do everything—take orders, chop vegetables, cook the main course, and wash dishes. If they are busy chopping vegetables, they can't take a new order. The kitchen's productivity is limited to what one person can do sequentially.
> -   **Multi-threaded application:** A full kitchen staff. One person is the head chef (the `main` thread), but they have hired a sous-chef, a pastry chef, and a dishwasher (additional `Thread`s). They can all work at the same time on different tasks, making the entire kitchen much more productive.

---

## 1. 🏗️ Creating Threads in Java

Every Java application has at least one thread: the **`main` thread**, which executes the `main` method. You can create and start additional threads in several ways.

### Option 1: Extending the `Thread` Class
You create a class that inherits directly from `Thread` and overrides the `run()` method.

-   **Analogy:** Hiring a new chef who comes with their own pre-built workstation (`Thread` class). You just need to give them their specific recipe (`run()` method).
-   **Drawback:** This is less flexible because Java does not support multiple inheritance. Your class cannot extend any other class.

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Sous-chef is working...");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.start(); // This tells the sous-chef to start their work.
    }
}
```

### Option 2: Implementing the `Runnable` Interface (⭐ Recommended)

You create a class that implements the `Runnable` interface, which defines a single `run()` method. You then pass an instance of this class to a new `Thread` object.

-   **Analogy:** You write a recipe (`Runnable`), and you can give that recipe to any available chef (`Thread`) in the kitchen to execute. The recipe is separate from the chef.
-   **Benefit:** This is much more flexible, as your class can still extend another class if needed.

```java
class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("Pastry chef is working...");
    }
}

public class Main {
    public static void main(String[] args) {
        MyRunnable recipe = new MyRunnable();
        Thread t1 = new Thread(recipe); // Give the recipe to a new chef
        t1.start();
    }
}
```

### Option 3: Using a Lambda Expression (Modern & Concise)
Since `Runnable` is a [[🧩 Functional Interfaces in Depth|functional interface]], its implementation can be provided by a concise lambda expression.

-   **Analogy:** You quickly write a simple task on a sticky note (`lambda`) and hand it to a chef (`Thread`) to execute immediately.

```java
public class Main {
    public static void main(String[] args) {
        // The lambda () -> { ... } is the implementation of the run() method.
        Thread t1 = new Thread(() -> {
            System.out.println("Dishwasher is working...");
        });
        t1.start();
    }
}
```

---

## 2. 🚦 The Thread Life Cycle

A thread goes through several states from its creation to its termination. You can check a thread's current state with `thread.getState()`.

> [!note] 📖 The Analogy: The Lifecycle of a Chef's Task
> Think of the states a chef goes through when assigned a complex recipe.

1.  **`NEW`:**
    -   **Analogy:** The head chef has written down a new recipe and handed it to a sous-chef, but hasn't told them to start yet. The sous-chef is just holding the recipe, waiting.
    -   **Java State:** The `Thread` object has been created (`new Thread()`), but `start()` has not yet been called.

2.  **`RUNNABLE`:**
    -   **Analogy:** The head chef says, "Start this recipe now!" The sous-chef is now ready and able to work, waiting for an open stove or counter space (CPU time). They are in the pool of "ready" chefs.
    -   **Java State:** The `start()` method has been called. The thread is now managed by the OS scheduler and is either running or ready to run.

3.  **`BLOCKED`:**
    -   **Analogy:** The sous-chef needs to use the single, special spice rack, but another chef is currently using it and has locked the door (`synchronized` block). The sous-chef is stuck, waiting for the other chef to finish and unlock the door.
    -   **Java State:** The thread is waiting to acquire a monitor lock to enter a `synchronized` block/method.

4.  **`WAITING`:**
    -   **Analogy:** The sous-chef's recipe says, "Wait until the pastry chef gives you the signal that the dough has risen." The sous-chef is now idle, waiting indefinitely for that specific signal (`notify()` or `notifyAll()`).
    -   **Java State:** The thread has called `Object.wait()`, `Thread.join()`, or `LockSupport.park()` and is waiting for another thread to wake it up.

5.  **`TIMED_WAITING`:**
    -   **Analogy:** The recipe says, "Let the sauce simmer for exactly 10 minutes." The chef sets a timer and waits, doing nothing else for that specific duration.
    -   **Java State:** The thread has called `Thread.sleep()`, `Object.wait(timeout)`, or `Thread.join(timeout)`. It will wake up after the timeout or if notified.

6.  **`TERMINATED`:**
    -   **Analogy:** The chef has finished the recipe completely, plated the dish, and cleaned their station. Their work on this task is done.
    -   **Java State:** The `run()` method has completed its execution. The thread is dead and **cannot be restarted**. `thread.isAlive()` will return `false`.