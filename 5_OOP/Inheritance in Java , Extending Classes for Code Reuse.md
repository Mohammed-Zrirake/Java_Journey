#CoreConcept #Java #OOP #Inheritance #Object

>  Inheritance is a core OOP principle that allows a new class (a **subclass**) to acquire the properties and behaviors of an existing class (a **superclass**). It's Java's primary mechanism for **code reuse** and creating a logical hierarchy of types.

---

## ⚙️ The Core Concept: `extends`

In Java, you create an inheritance relationship using the `extends` keyword.

> [!tip] 💡 The `Object` Superclass
> If a class definition does not include an `extends` clause, it **implicitly extends the `java.lang.Object` class**. `Object` is the ultimate root, the "progenitor," of every single class in Java. Writing `public class Product extends Object` is valid but completely unnecessary.

### 📜 Terminology

-   **Superclass (Parent):** A class that is extended by another class.
-   **Subclass (Child):** A class that extends another class.

**Hierarchy Example:**

```mermaid
graph TD
    A[Object] --> B(Product);
    B --> C(Food);
    B --> D(Drink);
```
-   `Product` is a **subclass** of `Object`.
-   `Food` is a **subclass** of `Product`.
-   `Object` is the **superclass** of `Product`.
-   `Product` is the **superclass** of `Food` and `Drink`.
-   `Object` is an indirect superclass (a "grandparent") of `Food`.

### ⚖️ The Rules of Inheritance

1.  **Single Inheritance:** A class can only have **one** immediate parent. It can only `extend` one other class. Java does **not** support multiple inheritance of classes to avoid complexity.
2.  **Hierarchical:** While a class has only one direct parent, it can have many levels in its hierarchy (grandparent, great-grandparent, etc., all the way up to `Object`).
3.  **Total Inheritance:** A subclass inherits all accessible (non-private) attributes and methods from its parent. It cannot selectively inherit only some parts.
4.  **Specialization:** A subclass can (and usually does) add its own new, more specific methods and properties.

---

## ✅ Why Use Inheritance? The Power of Code Reuse

Inheritance is a powerful tool for avoiding code duplication and creating a logical model.

> [!danger] 🚨 The Problem: Redundant Code
> Imagine you have `Food` and `Drink` classes that both need an ID, a name, and a price. You would be repeating the same field declarations and getter/setter methods in both classes.

```java
// WITHOUT INHERITANCE - BAD
public class Food {
    private int id;
    private String name;
    private BigDecimal price;
    // ...getters and setters...
    private LocalDate bestBefore;
}

public class Drink {
    private int id;

    private String name;
    private BigDecimal price;
    // ...getters and setters...
    private LocalTime expiryTime;
}
```

> [!success] ✅ The Solution: A Common Superclass
> Group the common properties and behaviors into a shared `Product` superclass.

```java
// WITH INHERITANCE - GOOD
public abstract class Product {
    private int id;
    private String name;
    private BigDecimal price;
    // ...getters and setters for common fields...
}

public class Food extends Product {
    // Inherits id, name, price and their methods!
    private LocalDate bestBefore; // Adds a specific field
}

public class Drink extends Product {
    // Inherits id, name, price and their methods!
    private LocalTime expiryTime; // Adds a specific field
}
```
Now, `Food` and `Drink` automatically have all the functionality of `Product` without any duplicate code.

---

## 🎁 Methods Inherited from the `Object` Class

Because every class extends `Object`, every single object in Java is guaranteed to have a default implementation of these generic, fundamental methods.

1.  **`toString()`:** Creates a text representation of the object.
    -   **Default Behavior:** If you don't override it, `toString()` returns `ClassName@HexadecimalHashCode` (e.g., `demos.Product@1a2b3c`).
2.  **`equals(Object obj)`:** Compares two objects for equality.
3.  **`hashCode()`:** Generates an integer "hash code" that represents the object's identity.
4.  **`clone()`:** Creates a copy of the object.
5.  **`wait()`, `notify()`, `notifyAll()`:** Methods used for multi-threading and concurrency control.