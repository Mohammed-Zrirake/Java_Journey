#CoreConcept #Java #Execution #JDK

>  You use `javac` to turn human-readable `.java` files into machine-readable `.class` files (compiling), and then use `java` to execute the `.class` file's `main` method (running).

---

> [!note] 📖 The Core Analogy: The Recipe and the Meal
> 1.  **Writing the Code:** You write a recipe in English (`.java` file).
> 2.  **Compiling (`javac`):** A chef translates your English recipe into a universal, efficient kitchen shorthand that any trained cook can understand (`.class` file).
> 3.  **Running (`java`):** A cook takes the shorthand recipe and follows its instructions to prepare the final meal (executes the program).

---

## 1. 📜 Compiling with `javac`
The `javac` command is the Java compiler. It takes your `.java` source files as input and produces platform-independent Java bytecode (`.class` files) as output.

### Syntax
```bash
javac -cp <classpath> -d <output_directory> YourFile.java
```
-   `javac`: The compiler program.
-   `-d <output_directory>`: Specifies where to place the generated `.class` files. Crucially, it will automatically create a subfolder structure that matches your `package` declarations.
-   `-cp <classpath>`: (or `-classpath`) Tells the compiler where to find other classes that `YourFile.java` might depend on.
-   `YourFile.java`: The source file you want to compile.

## 2. 🚀 Running with `java`
The `java` command starts the Java Virtual Machine (JVM), loads your compiled `.class` files, and executes the `main` method in the class you specify.

### Syntax
```bash
java -cp <classpath> <fully_qualified_classname>
```
-   `java`: The JVM launcher.
-   `-cp <classpath>`: Tells the JVM where to find the `.class` files it needs to run your program.
-   `<fully_qualified_classname>`: The full name of the class you want to run, including its package name (e.g., `com.example.MyApplication`). **Note:** You do *not* include the `.class` extension.

---

### 💡 A Practical Example

Let's say we have the following project structure:
```
project/
└── src/
    └── com/
        └── example/
            └── HelloWorld.java
```
And `HelloWorld.java` contains:
```java
package com.example;

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

#### Step-by-Step Execution from the command line, starting inside the `project/` folder:

1.  **Compile the code:**
    We'll tell `javac` to place the compiled files into a new `bin` directory.
    ```bash
    javac -d bin src/com/example/HelloWorld.java
    ```
    This creates the following structure:
    ```
    project/
    ├── src/
    │   └── com/example/HelloWorld.java
    └── bin/
        └── com/
            └── example/
                └── HelloWorld.class   <-- The compiled output
    ```

2.  **Run the program:**
    We'll tell `java` that our classpath is the `bin` directory and provide the fully qualified class name.
    ```bash
    java -cp bin com.example.HelloWorld
    ```

3.  **Output:**
    ```text
    Hello, World!
    ```