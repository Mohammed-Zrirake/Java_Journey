#CoreConcept #Java #OOP #Record #PatternMatching #Switch
> 
> **Records** are a concise syntax for creating simple, immutable data-carrier classes, eliminating boilerplate code. **Pattern Matching for `switch`** and `instanceof` leverages records and sealed classes to create more expressive, powerful, and type-safe conditional logic.

---

## 1. 📦 Java Records (Java 16+)

> A `record` is a special kind of class designed to be a transparent and immutable carrier for a fixed set of data.

### Definition and Purpose

Instead of writing a traditional class with private final fields, a constructor, getters, `equals()`, `hashCode()`, and `toString()`, you can declare it all in one line.

**❌ The Old Way (Verbose Class):**

```java
public final class Product {
    private final String name;
    private final double price;
    // ... constructor, getters, equals, hashCode, toString ...
}
```

**✅ The New Way (Concise Record):**

```java
public record Product(String name, double price) {}
```

### 📜 Implicitly Generated Members

When you declare a `record`, the Java compiler automatically generates:
1.  **Private `final` fields** for each component (`name`, `price`).
2.  A **canonical constructor** that takes all components as arguments.
3.  Public **accessor methods** with the same name as the component (e.g., `p.name()`, `p.price()`). Note: no `get` prefix.
4.  Correct implementations of `equals()`, `hashCode()`, and `toString()`.

### Inheritance and Immutability

-   A `record` implicitly extends `java.lang.Record`.
-   Records are implicitly **`final`**; they cannot be extended.
-   Records are **immutable** by design; their state cannot be changed after creation.

### Customizing Records

While records are concise, you can still customize them.
-   You can add your own instance or static methods.
-   You can implement interfaces.
-   You can customize the constructor:
    -   **Conventional Constructor:** An explicit constructor where you can add validation or normalization logic.
    -   **Compact Constructor:** A special, concise syntax for adding logic to the canonical constructor without redeclaring the parameters or assignments.
    ```java
    public record Product(String name, double price) {
        // Compact constructor for validation
        public Product {
            if (price < 0) {
                throw new IllegalArgumentException("Price cannot be negative.");
            }
        }
    }
    ```

---

## 2. 🕵️‍♂️ Record Patterns & Deconstruction (Java 21+)

> Pattern matching allows you to test if an object has a certain structure (the "pattern") and, if it matches, to **deconstruct** it by extracting its components into local variables.

This is most powerfully used with `instanceof`.

**💡 Example:**
```java
// Define nested records
record Product(String name, double price) {}
record Delivery(Product product, LocalDateTime time) {}

// Check and deconstruct in one line
Object obj = new Delivery(new Product("Coffee", 4.99), LocalDateTime.now());

// This pattern checks if 'obj' is a Delivery, which contains a Product,
// and if so, extracts the name, price, and time into new variables.
if (obj instanceof Delivery(Product(String name, double price), var time)) {
    System.out.println("Product: " + name + ", Price: " + price + ", Time: " + time);
}
```

---

## 3. 🗺️ Pattern Matching for `switch`

Modern `switch` can now match against types and patterns, not just constant values. This works especially well with records, enums, and sealed classes.

### Exhaustiveness (`null` vs. `default`)

-   A `switch` expression **must be exhaustive**, meaning all possible cases must be handled.
-   `case null:` explicitly handles the case where the object is `null`.
-   `default:` is a catch-all for any non-null case that isn't explicitly matched.

For **Enums** and **Sealed Classes**, the compiler knows the complete, finite set of all possible subtypes. This allows you to write an exhaustive `switch` *without* a `default` case, which is a powerful safety feature.

### Pattern Matching in `switch` Cases

You can deconstruct records directly in a `case` label and even add a `when` clause for more specific conditions.

**💡 Example:**
```java
void processDelivery(Object obj) {
    switch (obj) {
        // Match a Delivery where the delivery time is in the past
        case Delivery(Product(String name, double price), var time)
            when time.isBefore(LocalDateTime.now()) ->
                System.out.println(name + " was already delivered.");

        // Match any other Delivery
        case Delivery(Product(String name, double price), var time) ->
                System.out.println(name + " is scheduled for " + time);
        
        case null -> System.out.println("Delivery object is null.");
        
        default -> System.out.println("Object is not a delivery.");
    }
}
```

> [!danger] 🚨 Ordering Matters!
> The compiler enforces that more specific `case` labels must come before more generic ones. A `case` that is "swallowed" by a preceding, more general case will cause a compile-time error for "unreachable code."