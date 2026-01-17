#CoreConcept #Java #Execution

>  The `public static void main(String[] args)` method is the mandatory starting point that the Java Virtual Machine (JVM) looks for to begin executing any standalone Java program.

---

> [!note] 📖 The Core Analogy: The Ignition Switch
> Think of your Java application as a car. You can have a powerful engine, a luxurious interior, and a full tank of gas, but the car won't go anywhere until you turn the key in the ignition. The `main` method is that ignition switch.

---

## ⚙️ The `main` Method Signature Explained

The JVM is hard-wired to look for a method with this exact signature. Each keyword has a specific and crucial meaning.

`public static void main(String[] args)`

-   **🚪 `public`:** It must be public so that the JVM can call it from outside of your class. If it were private, the JVM would not have permission to execute it.

-   **🏛️ `static`:** It must be static so that the JVM can execute the method without needing to create an instance (an object) of the class first. The JVM loads the class into memory and calls the `main` method directly on the class itself.

-   **💨 `void`:** The method does not return any value after it finishes executing. Its job is to start the program, not to return a result to the JVM.

-   **📛 `main`:** This specific name is a special convention. The JVM is explicitly programmed to search for a method named `main` to start the application.

-   **📦 `String[] args`:** This is a parameter that accepts an array of strings. It allows you to pass **command-line arguments** to your application when you run it from the terminal.

---

### 💡 A Simple Example in Action

This `HelloWorld` program demonstrates the `main` method and how it can access command-line arguments.

```java
public class HelloWorld {
    // The JVM starts execution here
    public static void main(String[] args) {
        System.out.println("Hello, World!");

        // Check if any command-line arguments were passed
        if (args.length > 0) {
            System.out.println("You provided the following arguments:");
            // Loop through the 'args' array and print each one
            for (String arg : args) {
                System.out.println("- " + arg);
            }
        } else {
            System.out.println("No command-line arguments were provided.");
        }
    }
}
```

#### How to Run from the Command Line
1.  **Compile the code:**
    `javac HelloWorld.java`
2.  **Run without arguments:**
    `java HelloWorld`
    *Output:*
    ```
    Hello, World!
    No command-line arguments were provided.
    ```
3.  **Run with arguments:**
    `java HelloWorld arg1 "second argument"`
    *Output:*
    ```
    Hello, World!
    You provided the following arguments:
    - arg1
    - second argument
    ```