#CoreConcept #Java #JDK

>  The foundational package in Java that is **automatically imported** into every class. It contains the most essential classes like `String`, `Object`, and `System`, which are the basic building blocks of any Java program.

---

> [!note] 📖 The Core Analogy: The House's Built-in Utilities
> When you move into a new house, you don't need to "import" electricity, water, or air. These fundamental utilities are already present and available in every room.
>
> The `java.lang` package is like these built-in utilities for your Java code. It's always there, providing the essential services you need without you having to ask for them.

---

## ⚙️ Core Characteristics

-   **Implicitly Imported:** You never need to write `import java.lang.String;`. The Java compiler does this for you automatically and invisibly.
-   **Contains Essential Classes:** This package holds the most fundamental classes that are necessary for even the simplest Java programs to function.
-   **Always Available:** Because they are auto-imported, these classes are always in scope and ready to be used, avoiding the inconvenience of manual imports for the most common types.

---

### 💡 A Simple Java Example

Notice how we can use `String` and `System` without any `import` statements, but we must explicitly import `ArrayList` because it's in a different package (`java.util`).

```java
// We need to import ArrayList because it's in java.util
import java.util.ArrayList; 

public class LangExample {
    public static void main(String[] args) {
        
        // 'String' is from java.lang - no import needed.
        String message = "Hello, World!";
        
        // 'System' is from java.lang - no import needed.
        System.out.println(message);

        // 'Integer' is a wrapper class from java.lang - no import needed.
        Integer number = 100;
        
        // ArrayList is from java.util - import is required.
        ArrayList<Integer> list = new ArrayList<>();
        list.add(number);
    }
}
```

---

## 📋 Key Classes in `java.lang`

| Icon | Class / Category | Purpose |
| :--- | :--- | :--- |
| **👑** | **`Object`** | The ultimate root of the class hierarchy. Every class in Java is a descendant of `Object`. |
| **✍️** | **`String`** | Represents character strings. One of the most used classes in all of Java. |
| **🔢** | **Wrapper Classes** | `Integer`, `Double`, `Boolean`, `Character`, etc. | Provide object representations of primitive data types. |
| **🖥️** | **`System`** | Provides access to system resources, like standard input/output streams (`System.out`). |
| **🧮** | **`Math`** | Contains methods for performing basic numeric operations like `Math.max()` and `Math.sqrt()`. |
| **🏃** | **`Thread`** | A fundamental class for creating and managing threads for concurrent execution. |