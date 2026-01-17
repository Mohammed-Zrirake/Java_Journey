#CoreConcept #Java #OOP #DesignPattern #Polymorphism #Factory

>  The **Factory Method pattern** uses a dedicated method (often `static`) to handle the logic of creating and returning objects. It is a powerful pattern that, when combined with **Polymorphism**, allows you to create flexible systems where the client code doesn't need to know the specific subclass of the object it's working with.

---

## 1. ⚙️ The Factory Method Pattern

Instead of calling a constructor directly with `new`, which tightly couples your code to a specific class, you call a factory method. This method encapsulates the creation logic.

-   It often accepts parameters and uses them to decide which specific subclass to instantiate.
-   It typically returns a reference of the **superclass or interface type**, not the concrete subclass type.

> [!danger] 🚨 The Problem: Instantiating Subclasses Directly
> Without a factory, the client code must contain logic to decide which class to create. This is rigid and hard to maintain.
> ```java
> // Client code has to know about Food and Drink.
> Product p;
> if (productType.equals("FOOD")) {
>     p = new Food();
> } else if (productType.equals("DRINK")) {
>     p = new Drink();
> }
> // What happens when we add a 'Snack' type? We have to change this code!
> ```

> [!success] ✅ The Solution: The Factory Method
> The creation logic is moved into a single factory method. The client code is now much simpler and decoupled from the concrete classes.

**💡 Example: A `ProductFactory`**

```java
public abstract class Product { /* ... */ }
public class Food extends Product { /* ... */ }
public class Drink extends Product { /* ... */ }

public class ProductFactory {
    // This is the factory method.
    public static Product createProduct(String type) {
        switch (type.toUpperCase()) {
            case "FOOD":
                return new Food();
            case "DRINK":
                return new Drink();
            default:
                throw new IllegalArgumentException("Unknown product type: " + type);
        }
    }
}

// Now, the client code is clean and simple.
Product p1 = ProductFactory.createProduct("FOOD");
Product p2 = ProductFactory.createProduct("DRINK");
```

### Why Use This Pattern?

-   **Handles Abstract Classes:** It provides a way to create instances when the base class is `abstract` and cannot be instantiated directly with `new`.
-   **Flexibility and Extensibility:** To add a new `Snack` product, you only need to modify the `switch` statement inside the factory. **No client code needs to change.**
-   **Decoupling:** The client code is completely unaware of the specific subtypes (`Food`, `Drink`). It only knows it's getting a `Product`.

---

## 2. 🎭 The Synergy with Polymorphism

The true power of the Factory Method pattern is realized when combined with [[🚀 Overriding Parent Class Methods|method overriding and polymorphism]].

> Because the factory returns a generic `Product` reference, you can write code that operates on any kind of `Product` without ever needing to know its specific type. The JVM will automatically execute the correct overridden method at runtime.

### 💡 Example: Polymorphic Behavior

Let's assume `Product` has a `getDiscount()` method that is overridden by `Food` and `Drink`.

```java
// In Product (superclass)
public class Product {
    public BigDecimal getDiscount() {
        return BigDecimal.ZERO; // Default discount is 0
    }
}

// In Food (subclass)
public class Food extends Product {
    @Override
    public BigDecimal getDiscount() {
        return new BigDecimal("0.10"); // 10% discount
    }
}

// In Drink (subclass)
public class Drink extends Product {
    @Override
    public BigDecimal getDiscount() {
        return new BigDecimal("0.20"); // 20% discount
    }
}

// Client code that uses the factory and polymorphism
public class PointOfSale {
    public void printDiscount(String productType) {
        Product product = ProductFactory.createProduct(productType);

        // We don't need 'if (product instanceof Food)' or any casting!
        // The JVM automatically calls the correct overridden getDiscount() method.
        System.out.println("Discount is: " + product.getDiscount());
    }
}
```

**Execution:**
-   `printDiscount("FOOD")` → Prints "Discount is: 0.10"
-   `printDiscount("DRINK")` → Prints "Discount is: 0.20"

---

### 🏛️ Good Design Principles in Action

-   The parent class (`Product`) defines a common **contract** or capability (`getDiscount()`).
-   The **factory method** handles the complex logic of creating the correct subtype.
-   The **calling code** is simple, clean, and does not need to differentiate between `Food` or `Drink`.
-   The system is highly **scalable**—adding new product types requires no changes to the `PointOfSale` class.