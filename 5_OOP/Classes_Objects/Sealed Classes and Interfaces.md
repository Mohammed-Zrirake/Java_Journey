#CoreConcept #Java #OOP #Inheritance #SealedClass

>  The `sealed` keyword gives a class or interface **precise control over which other classes can extend or implement it**. It's more flexible than `final` (which allows no extension) but more restrictive than being non-`final` (which allows any extension).

---

## ⚙️ The Core Concept: Controlled Inheritance

Before sealed classes, a class author had only two choices for inheritance:
1.  **`final`:** Forbid all extension.
2.  **Not `final`:** Allow extension by *any* class, anywhere, at any time.

`sealed` provides a middle ground, allowing you to create a closed, well-defined inheritance hierarchy.

### Syntax

You use the `sealed` keyword on the superclass and the `permits` keyword to list the *only* allowed direct subclasses.

```java
// Product is a sealed class. Only Food and Drink are permitted to extend it.
public sealed class Product permits Food, Drink {
    // ... common product logic ...
}
```
If any other class (e.g., `Toy`) tries to `extend Product`, a **compile-time error** will occur.

---

## ⚖️ The Rules for Permitted Subclasses

Every class that is permitted to extend a `sealed` class must explicitly declare its own inheritance status. It must choose one of three keywords:

1.  **`final`:** This subclass **cannot be extended any further**. This is the most common choice. It "closes" this branch of the hierarchy.

    ```java
    public final class Drink extends Product {
        // ... drink-specific logic ...
    }
    ```

2.  **`sealed`:** This subclass can be extended, but **only by its own explicitly permitted list** of subclasses. This continues the controlled hierarchy.

    ```java
    // Food itself is sealed, only allowing specific types of food to extend it.
    public sealed class Food extends Product permits Cake, Sandwich {
        // ... food-specific logic ...
    }
    ```

3.  **`non-sealed`:** This subclass **reverts to the old behavior**, allowing itself to be extended by *any* other class. This "opens up" the hierarchy again from this point onwards.

    ```java
    public non-sealed class Food extends Product {
        // Now, any class (e.g., Pizza, Burger) can extend Food.
    }
    ```

---

### 🗺️ Module and Package Restrictions

For the compiler to manage this controlled hierarchy, all permitted subclasses must be "known" at compile time.

-   If the sealed class is in a **named module**, all permitted subclasses must be in the **same module**.
-   If the sealed class is in the **unnamed module** (the default for most simple projects), all permitted subclasses must be in the **same package**.

---

## 🚀 The Synergy with Modern `switch`

Sealed classes are a perfect match for modern `switch` expressions. Because the compiler knows the complete, finite set of all possible subclasses, it can perform **exhaustive checks** without needing a `default` case.

**💡 Example:**
```java
Product product = // ... some product instance

// The compiler knows that a Product can ONLY be a Food or a Drink.
// It can check that both cases are handled.
String message = switch (product) {
    case Food f -> "This is a food item.";
    case Drink d -> "This is a drink item.";
    // NO 'default' case is needed!
};
```
If you later modify the `Product` class to permit a new subclass (e.g., `Snack`), the compiler will flag this `switch` expression with an **error**, forcing you to handle the new `Snack` case. This makes your code more robust and maintainable.