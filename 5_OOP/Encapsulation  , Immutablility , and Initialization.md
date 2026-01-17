#CoreConcept #Java #OOP #Encapsulation #Immutability #final

>  This note covers the principles of protecting and managing an object's state. **Encapsulation** hides data using `private` access. **Immutability** takes this a step further by making an object's state unchangeable after creation using the `final` keyword and removing setters. **Initializer blocks** provide a way to run code during object or class initialization.

---

## 1. 🛡️ Encapsulation: The Protective Barrier

> Encapsulation is the practice of bundling an object's data (fields) and the methods that operate on that data together, while hiding the internal state from the outside world.

-   **Goal:** To protect data from unauthorized access and modification, ensuring its consistency and integrity.

> [!tip] 💡 Best Practice
> Make instance variables **`private`** and provide controlled, **`public`** access to them through **getter and setter methods**.

### Benefits of Encapsulation

-   **Validation:** You can add logic inside a setter to validate incoming data before changing the object's state.
-   **Controlled Access:** You can create a "read-only" property by providing a getter but no setter.
-   **Maintainability:** The public methods of a class form its "contract" or API. By keeping the internal implementation `private`, you can change it freely in the future without breaking the code of other classes that depend on it.

**💡 Example:**
```java
public class Product {
    private double price; // Data is protected

    public double getPrice() {
        return this.price;
    }

    public void setPrice(double price) {
        if (price >= 0) { // Validation logic
            this.price = price;
        }
    }
    
    // Private methods hide internal complexity.
    private void internalCalculation() {
        // ...
    }
}
```

---

## 2. 🧊 Immutability: The Unchanging Object

> An **immutable object** is an object whose state cannot be modified after it has been constructed. It is effectively read-only.

Immutable objects are simpler to reason about, safer to share, and inherently thread-safe.

### How to Achieve Immutability

1.  **Encapsulate:** Mark all instance variables as `private`.
2.  **Use `final`:** Declare all instance variables with the `final` keyword to prevent their reassignment after initialization.
3.  **Initialize in Constructor:** Ensure all `final` variables are initialized, typically in the constructor.
4.  **No Setters:** Do **not** provide any setter methods. Only provide getters.
5.  **Defensive Copies (for mutable fields):** If your class contains a field that is a mutable object (like a `Date` or a `List`), you must return a *copy* of it in the getter, not a reference to the original.

**💡 Example:** An immutable `Circle` class.

```java
public final class Circle { // Class can also be final to prevent subclassing
    private final double radius;
    private final String color;

    public Circle(double radius, String color) {
        this.radius = radius;
        this.color = color;
    }

    public double getRadius() {
        return radius;
    }

    public String getColor() {
        return color;
    }
    // No setters are provided.
}
```

### Key Benefits

-   **Thread Safety:** Since their state can never change, immutable objects are automatically **thread-safe**. Multiple threads can read from them concurrently without any risk of data corruption or need for synchronization.
-   **Well-known Immutable Classes in Java:**
    -   All [[🎁 Wrapper Classes for Primitives in Java|Wrapper Classes]] (`Integer`, `Double`, etc.)
    -   `String`
    -   The `java.time` classes (`LocalDateTime`, `LocalDate`, etc.)
    -   `BigDecimal`

---

## 3. 🧱 Initializer Blocks

> An initializer block is a block of code enclosed in `{}` that is executed during the initialization of an object or a class.

### Instance Initializer Block

> A block of code that runs **every time an object is instantiated**, right **before** its constructor is called.

-   **Use Case:** To share common initialization logic across multiple constructors or to perform setup that is too complex for a simple field declaration.

**💡 Example: Auto-incrementing ID**

```java
public class Product {
    private static int maxId = 0; // Static counter for all products
    private final int id;

    // This instance initializer block runs for every new Product object.
    {
        this.id = ++maxId;
    }
    
    public Product() {
        // The initializer block has already run and set the 'id'.
    }
}
```
