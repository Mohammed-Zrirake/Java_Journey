tags: #CoreConcept #Java #Execution #Documentation

>  Java provides a simple way to pass arguments to your program from the command line, allows for quick single-file execution for testing, and has a powerful documentation system called **Javadoc** for generating professional API docs directly from your code comments.

---

## 1. ⌨️ Command-Line Arguments
Arguments passed to a Java application from the terminal are captured in the `String[] args` parameter of the `[[Java Application Entry Point|main]]` method.

-   They are passed as a space-separated list.
-   You can access them via array indexing (`args[0]`, `args[1]`, etc.).
-   Use double quotes (`" "`) to treat a string with spaces as a single argument.

### 💡 Example

```java
public class ArgumentPrinter {
    public static void main(String[] args) {
        System.out.println("The program was called with " + args.length + " arguments:");
        for (int i = 0; i < args.length; i++) {
            System.out.println("Argument #" + i + ": " + args[i]);
        }
    }
}
```

**Execution from the command line:**

```bash
java ArgumentPrinter first "second argument" third
```

**Output:**

```text
The program was called with 3 arguments:
Argument #0: first
Argument #1: second argument
Argument #2: third
```

---

## 2. 🚀 Single-File Execution (Java 11+)

For simple programs contained within a single file, Java 11 introduced a feature to compile and run the file in one step.

### Syntax

```bash
java Whatever.java
```

This is a convenient shortcut that performs the compilation in memory before execution.

> [!tip] 💡 Use Case
> This is extremely useful for quick tests, learning exercises, or running simple scripts. It is **not** recommended for multi-file projects or production applications, where an explicit [[Compiling and Running a Java Program|build process]] with Maven or Gradle is standard.

---

## 3. ✍️ Java Comments and Documentation
Java supports three types of comments.

### Single-Line Comment

Starts with `//`. The rest of the line is ignored by the compiler.

```java
// This is a single-line comment.
int x = 10; // This can also be an end-of-line comment.
```

### Multi-Line Comment

Starts with `/*` and ends with `*/`. Can span multiple lines.

```java
/*
 * This is a multi-line comment.
 * It is often used for block comments or
 * to temporarily disable a chunk of code.
 */
```

### 📖 Documentation Comment (Javadoc)

This is a special type of comment that starts with `/**` and ends with `*/`. The `javadoc` tool, included in the JDK, can parse these comments to automatically generate professional HTML API documentation.

#### Generating Javadoc

```bash
javadoc -d <output_directory> -sourcepath <source_path> <package_name>
```

#### Special Javadoc Tags

You use special tags starting with `@` to format the documentation.

| Tag | Purpose |
| :--- | :--- |
| `@author` | Specifies the author of the class or method. |
| `@version` | Provides version information. |
| `@param` | Describes a method parameter. |
| `@return` | Describes the return value of a method. |
| `@throws` | Describes an exception that a method may throw. |
| `@code` | Renders text in a `<code>` font, useful for code snippets. |
| `@snippet`| (Java SE 18+) Adds executable code examples directly into the documentation. |

#### 💡 Example

```java
/**
 * A utility class for performing mathematical operations.
 *
 * @author Jane Doe
 * @version 1.0
 */
public class MathUtils {

    /**
     * Calculates the sum of two integers.
     *
     * @param a The first integer.
     * @param b The second integer.
     * @return The sum of {@code a} and {@code b}.
     */
    public int add(int a, int b) {
        return a + b;
    }
}
```