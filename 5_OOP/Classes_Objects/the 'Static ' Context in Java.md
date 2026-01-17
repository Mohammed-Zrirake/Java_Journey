#CoreConcept #Java #OOP #Static

>  The `static` keyword in Java creates members that belong to the **class itself**, not to any individual object instance. `static` variables are shared across all instances, and `static` methods can be called without creating an object.

---

> [!note] 📖 The Core Analogy: The Restaurant
> -   **Instance Members:** Think of the specific orders on a waiter's notepad. Each order (`name`, `price`) is unique to that specific instance.
> -   **`static` Members:** Think of the "Special of the Day" written on a single chalkboard for the entire restaurant. There is only **one** chalkboard (`static` variable), and it is **shared** by all waiters and customers. If the chef changes the special, it changes for everyone at the same time.

---

## 1. 📋 `static` Variables

> A `static` variable is a single piece of data that is shared among all instances of a class. There is only one copy of a static variable per class, regardless of how many objects are created.

-   **Instance Variables:** `name`, `price`, `bestBefore` belong to a specific object.
-   **Static Variable:** `defaultExpiryPeriod` is a shared setting for all `Product` objects.

```java
public class Product {
    private String name; // Instance variable
    private static int defaultExpiryPeriod = 3; // Static variable
}
```

- A `static` variable can be changed (unless marked `final`). Changing it through one reference affects all other instances.

---

## 2. 🏃 `static` Methods

> A `static` method operates at the class level and is not tied to any particular object instance.

### Key Rules for `static` Methods
-   A `static` method **cannot** access instance variables or instance methods directly, because it doesn't know *which* instance to operate on. The `this` keyword is not available.
-   A `static` method **can** access `static` variables and call other `static` methods.

```java
public class Product {
    private String name; // Instance
    private static int defaultExpiryPeriod = 3; // Static

    // Static method
    public static void setDefaultExpiryPeriod(int days) {
        defaultExpiryPeriod = days; // OK: Accessing static variable
        // name = "default"; // COMPILE ERROR: Cannot access instance variable 'name'
    }

    // Instance method
    public String getName() {
        // OK: Instance method can access both instance and static members
        System.out.println("Default expiry: " + defaultExpiryPeriod);
        return this.name;
    }
}
```

---

## 3. ⚡ Accessing `static` Members
You can access `static` members in two ways:

-   **Using the Class Name (⭐ Recommended Best Practice):** This is the clearest and most conventional way. It makes it obvious that you are interacting with a class-level member.

    ```java
    Product.setDefaultExpiryPeriod(4);
    ```

-   **Using an Instance Reference:** This is allowed by the compiler but is highly discouraged as it can be misleading. It makes it look like you are changing the state of a single object when you are actually changing a shared class-level variable.

    ```java
    Product p1 = new Product();
    p1.setDefaultExpiryPeriod(4); // Works, but is confusing.
    ```

---

## 4. 🧱 The `static` Initializer Block
> A `static { ... }` block is used to initialize `static` variables, especially if the initialization logic is complex. It executes **exactly once**, when the class is first loaded into the JVM.

-   It does **not** run when new instances are created.

```java
public class Product {
    private static int defaultExpiryPeriod;

    // Static initializer block
    static {
        // This code runs only once, when the Product class is first loaded.
        System.out.println("Product class is being initialized...");
        defaultExpiryPeriod = 3;
    }
}
```

---

## 5. 🧊 `static` and `final`: The Global Constant
> The combination of `static` and `final` creates a true, unchangeable constant that is associated with a class.

-   Such constants are often declared `public` because they are read-only and provide a useful, globally accessible value.
-   **Naming Convention:** Use `ALL_CAPS_WITH_UNDERSCORES`.

```java
public class Constants {
    public static final double PI = 3.14159;
    public static final int DEFAULT_TIMEOUT_MS = 5000;
}
```

---

## 6. 📥 `static` Imports
> A `static` import allows you to import the `static` members of a class directly into your code, so you can use them without prefixing them with the class name.

-   **Without static import:**
    ```java
    double r = Math.random();
    long rounded = Math.round(10.5);
    ```
-   **With static import:**
    ```java
    import static java.lang.Math.random;
    import static java.lang.Math.round;
    // Or: import static java.lang.Math.*;

    double r = random();
    long rounded = round(10.5);
    ```
-   This is also how methods like `LocalDateTime.now()` and `ResourceBundle.getBundle()` are used. The `main` method itself is `static` so the JVM can run it without first creating an object.