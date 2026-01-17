#CoreConcept #Java #JDK #Deployment #JPMS #Module

>  The Java Module System is a high-level aggregation of packages that provides strong encapsulation, reliable dependencies, and a clear definition of a module's public API. It replaces the fragile classpath with a robust module path and enforces access rules at compile-time and runtime.

---

## 1. 📜 Module Basics

A module is a self-contained unit that groups together:
-   Java packages (which contain classes).
-   Resources (images, XML files, etc.).
-   A **module descriptor** (`module-info.java`) at its root.

### Module Naming Convention
-   Modules must have universally unique names.
-   The standard convention is reverse DNS notation (e.g., `com.oracle.mymodule`), typically based on the module's primary package.

### Types of Modules
-   **Java SE Modules:** Standard API modules (e.g., `java.base`, `java.sql`).
-   **JDK Modules:** Additional modules specific to the JDK (e.g., `jdk.jshell`, `jdk.httpserver`).
-   **Custom Modules:** Modules created by developers or third-party libraries.

> **To list all modules available in your JDK installation:**
> ```bash
> java --list-modules
> ```

---

## 2. ⛓️ Module Dependencies (`requires` Directive)
Dependencies are declared in `module-info.java` using the `requires` directive.

-   **Implicit Dependency:** All modules implicitly `require java.base`, so this declaration is never needed.

-   **`requires <module>` (Basic Dependency):**
    -   Declares that your module depends on another module.
    -   `module com.some { requires org.acme; }`

-   **`requires transitive <module>` (Transitive Dependency):**
    -   Propagates a dependency. If another module requires your module, it will *also* implicitly gain a dependency on the transitive module.
    -   `module com.some { requires transitive org.acme; }`
    -   If `com.app` requires `com.some`, it automatically gets a "read" on `org.acme` as well.

-   **`requires static <module>` (Static Dependency):**
    -   An optional dependency that is required at **compile-time** but not at **runtime**.
    -   `module com.some { requires static com.foo; }`
    -   If `com.foo` is missing at runtime, the application will still run (unless code that specifically uses `com.foo` is executed).

---

## 3. 📤 Exporting Packages (`exports` Directive)
By default, all packages inside a module are **hidden**. The `exports` directive is used to make a package's `public` types accessible to other modules.

-   **`exports <package>` (Standard Export):**
    -   Makes the `public` types in `<package>` visible to any module that `requires` this module.
    -   `module demos { exports demos.a; }`

-   **`exports <package> to <module1>, <module2>` (Restricted Export):**
    -   A "qualified" export that makes a package visible **only** to the specific modules listed.
    -   `module demos { exports demos.b to other; }`

### 🏛️ Access Control Rules Summary
| Module | Package | Class | Exported? | Visible to Other Modules? |
| :--- | :--- | :--- | :--- | :--- |
| `demos` | `demos.a` | `L` (public) | ✅ Yes | ✅ Yes (any module that `requires demos`) |
| `demos` | `demos.a` | `M` (default)| ✅ Yes | ❌ No (default access is still package-private) |
| `demos` | `demos.b` | `N` (public) | ✅ Yes (to `other`)| ✅ Yes (but only to the `other` module) |
| `demos` | `demos.c` | `O` (public) | ❌ No | ❌ No (package is not exported) |

---

## 4. 💡 A Complete Modular Example
### Deployment Structure
```
/src
├── demos.shop/  # Module 1
│   ├── module-info.java
│   └── demos/shop/ShopApp.java
│
└── demos.pm/    # Module 2
    ├── module-info.java
    ├── demos/pm/model/Product.java
    ├── demos/pm/data/ProductManager.java
    └── demos/pm/util/Database.java  # This package is not exported
```

### Module `demos.pm` (The Library)
```java
// src/demos.pm/module-info.java
module demos.pm {
    // Export only the public API packages
    exports demos.pm.model;
    exports demos.pm.data;
}

// src/demos.pm/demos/pm/model/Product.java
package demos.pm.model;
public class Product { /* ... */ }

// src/demos.pm/demos/pm/data/ProductManager.java
package demos.pm.data;
public class ProductManager { /* ... */ }

// src/demos.pm/demos/pm/util/Database.java
package demos.pm.util;
// This class is NOT public and its package is NOT exported. It is fully encapsulated.
class Database { /* ... */ }
```

### Module `demos.shop` (The Application)
```java
// src/demos.shop/module-info.java
module demos.shop {
    // This module requires the pm module to function.
    requires demos.pm;
}

// src/demos.shop/demos/shop/ShopApp.java
package demos.shop;
import demos.pm.model.Product; // OK: demos.pm.model is exported
import demos.pm.data.ProductManager; // OK: demos.pm.data is exported
// import demos.pm.util.Database; // COMPILE ERROR: package is not exported

public class ShopApp {
    public static void main(String[] args) {
        Product p = new Product("Laptop", 1200.00);
        ProductManager pm = new ProductManager();
        // ...
    }
}
```

---

## 5. 🚀 Compiling and Running a Modular App

1.  **Compile the Modules:**
    ```bash
    # --module-source-path tells the compiler where the module roots are.
    # The find command gathers all .java files for compilation.
    javac -d out --module-source-path src $(find src -name "*.java")
    ```
2.  **Create Modular JARs:**
    ```bash
    # Create the library JAR
    jar --create --file lib/demos.pm.jar -C out/demos.pm .

    # Create the executable application JAR
    jar --create --file app/demos.shop.jar --main-class demos.shop.ShopApp -C out/demos.shop .
    ```
3.  **Run the Modular Application:**
    ```bash
    # --module-path (or -p) tells Java where to find the modules.
    # -m specifies the main module and class to run.
    java --module-path app:lib -m demos.shop/demos.shop.ShopApp
    ```

---

## 6. ⚖️ The 7 Rules of the Java Module System
1.  **Unique Module Names:** Modules must have unique names.
2.  **Hidden by Default:** All packages in a module are hidden unless explicitly exported.
3.  **Explicit Exports:** Use `exports` to define the public API of a module.
4.  **Explicit Dependencies:** Use `requires` to declare dependencies.
5.  **No Split Packages:** A single package (e.g., `com.example.util`) cannot exist in two different modules.
6.  **No Circular Dependencies:** Module A cannot `require` Module B if B also `requires` A.
7.  **Module Path:** The module system uses the `--module-path` instead of the old `-classpath`. Dependencies are checked at startup for reliability.