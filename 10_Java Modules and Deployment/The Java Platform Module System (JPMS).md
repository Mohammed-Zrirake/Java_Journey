#CoreConcept #Java #JDK #Deployment #JPMS #Module

>  Introduced in Java 9, **modules** are a higher-level grouping mechanism that aggregates related packages into a single, self-contained unit. They provide **strong encapsulation** and **reliable dependencies**, solving the major [[⛓️ Characteristics and Limitations of Non-Modular Java|limitations]] of the traditional classpath system.

---

## 1. ⚙️ What is a Module?

A module is a uniquely named, reusable group of related packages, as well as resources (like images or property files). It is the fundamental unit of a modular application.

### The `module-info.java` Descriptor

Every module is defined by a descriptor file named `module-info.java`, which must be located in the root of the module's source code.

-   **Unique Naming:** Modules must have a unique name, typically following the reverse-DNS convention (e.g., `com.example.mymodule`).

**💡 Example `module-info.java`:**

```java
// Located at: src/com.example.mymodule/module-info.java
module com.example.mymodule {
    // This module depends on the functionalities of another module.
    requires com.example.othermodule;

    // This makes the public types in this package visible to other modules.
    exports com.example.mypackage.api; 
}
```

---

## 2. ⛓️ Dependencies and Encapsulation

### `requires`: Declaring Dependencies

The `requires` keyword is used to declare that your module depends on another module. This creates a reliable, readable graph of dependencies.

### `exports`: Defining the Public API

By default, all packages inside a module are **strongly encapsulated** and hidden from other modules, even if they contain `public` classes.
-   The `exports` keyword is used to explicitly make the `public` types within a specific package accessible to other modules that `require` this module. This creates a well-defined public API for your module.

**💡 Example Dependency Chain:**
-   **`com.example.lib` module:**

    ```java
    // module-info.java for the library
    module com.example.lib {
        // Only the .utils package is visible to the outside world.
        exports com.example.lib.utils; 
    }
    ```

-   **`com.example.app` module:**

    ```java
    // module-info.java for the application
    module com.example.app {
        // This module needs access to the library.
        requires com.example.lib; 
    }
    ```

### `opens`: Allowing Reflection

-   `exports`: Makes a package's `public` members accessible at compile-time and runtime, but **prevents deep reflection** on non-public members.
-   `opens`: Explicitly opens a package to allow other modules to use **reflection** to access all its members, including `private` ones. This is often necessary for frameworks like Spring or Jackson to function.

```java
module com.example.mymodule {
    // Allows other modules to perform deep reflection on this package.
    opens com.example.internal.model;
}
```

---

## 3. 🤝 Java Module Services (SPI)

The module system provides a robust implementation of the **Service Provider Interface (SPI)** pattern, allowing for highly decoupled components.

-   **`provides ... with ...`:** A module can declare that it **provides** an implementation for a specific service interface.
-   **`uses`:** A module can declare that it **uses** (consumes) a specific service interface, without needing to know which module provides the implementation.

### 💡 Example of a Service

1.  **The Service Interface Module (`com.example.spi`):**

    ```java
    // In package com.example.spi
    public interface Printer { void print(String message); }

    // module-info.java
    module com.example.spi { exports com.example.spi; }
    ```

2.  **The Service Provider Module (`com.example.provider`):**

    ```java
    // In package com.example.spi.impl
    public class ConsolePrinter implements Printer { /* ... */ }

    // module-info.java
    module com.example.provider {
        requires com.example.spi;
        // This module PROVIDES an implementation for the Printer service.
        provides com.example.spi.Printer with com.example.spi.impl.ConsolePrinter;
    }
    ```

3.  **The Service Consumer Module (`com.example.consumer`):**

    ```java
    // module-info.java
    module com.example.consumer {
        requires com.example.spi;
        // This module USES the Printer service.
        uses com.example.spi.Printer;
    }
    ```

4.  **Consuming the Service with `ServiceLoader`:**
    The consumer can now discover and use all available implementations of the `Printer` service at runtime.

    ```java
    import java.util.ServiceLoader;

    public class ServiceTest {
        public static void main(String[] args) {
            ServiceLoader<Printer> loader = ServiceLoader.load(Printer.class);
            // The ServiceLoader will find ConsolePrinter (and any other providers).
            for (Printer printer : loader) {
                printer.print("Hello, Modules!");
            }
        }
    }
    ```