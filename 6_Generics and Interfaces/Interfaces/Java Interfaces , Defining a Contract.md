 #CoreConcept #Java #OOP #Interface #Abstract #Polymorphism


>  An `interface` in Java is a fully **abstract type** that defines a **contract** of behaviors (methods) that a class must implement. A class can `implement` multiple interfaces, which is Java's way of achieving a form of multiple inheritance and creating highly decoupled designs.

---

## 1. ⚙️ The Core Concept

An interface is similar to a purely [[🏛️ Abstract Classes and Methods|abstract class]], but with stricter rules. It specifies *what* a class must do, but not *how* it should do it.

-   A class `implements` an interface (it does not `extend` it).
-   A concrete (non-abstract) class that implements an interface **must provide an implementation (override) for all abstract methods** defined in that interface.
-   A class can `extend` only **one** superclass, but it can `implement` **many** interfaces.

### 📝 Interface Definition Syntax

```java
public interface Rateable {
    // 1. Constants (implicitly public static final)
    int MAX_RATING = 5;

    // 2. Abstract methods (implicitly public abstract)
    void setRating(int rating);
    int getRating();

    // 3. Default methods (Java 8+)
    default void printRating() {
        System.out.println("Rating: " + getRating());
    }

    // 4. Static methods (Java 8+)
    static void displayMaxRating() {
        System.out.println("Max possible rating is: " + MAX_RATING);
    }

    // 5. Private methods (Java 9+)
    private void internalHelper() {
        // ... used by default methods ...
    }
}
```

---

## 2. ⚖️ Key Characteristics and Rules

-   **No Instance Variables:** Interfaces **cannot** contain instance variables (state). Their purpose is to define behavior, not to store data.
-   **Constants Only:** Any variable declared in an interface is implicitly `public static final`.
-   **Implicitly `public abstract` Methods:** Unless specified otherwise, any method signature in an interface is assumed to be `public abstract`. You do not need to write these keywords.
    -   **This is a key difference from abstract classes**, where methods require explicit access modifiers and are not public by default.

---

## 3. 🛠️ Non-Abstract Methods in Interfaces (Modern Java)

While interfaces traditionally contained only abstract methods, modern Java allows for methods with implementations to support evolution and utility.

1.  **`default` Methods (Java 8+):**
    -   A `default` method provides a default implementation that implementing classes will inherit.
    -   This allows new methods to be added to an interface without breaking all existing implementing classes.
2.  **`static` Methods (Java 8+):**
    -   A `static` method belongs to the interface itself, not to an implementing class.
    -   It's typically used for utility or factory methods related to the interface.
3.  **`private` Methods (Java 9+):**
    -   A `private` method can only be called from within the interface itself.
    -   It's used to share common code between `default` methods, avoiding code duplication.

---

## 4. 🏛️ Interfaces vs. Abstract Classes: Key Differences

| Feature | `interface` | `abstract class` |
| :--- | :--- | :--- |
| **Multiple Inheritance**| ✅ Yes (a class can implement many) | ❌ No (a class can extend only one) |
| **Instance Variables** | ❌ No (only `public static final` constants)| ✅ Yes (can have any type of field) |
| **Constructors** | ❌ No | ✅ Yes |
| **Default Method Access**| `public` | Package-private (requires explicit modifier) |
| **Primary Purpose** | Defines a **contract** for what a class *can do*. | Provides a **common base** for what a class *is*. |

> [!tip] 💡 When to Use Which?
> -   Use an **`abstract class`** when you want to provide a common base with some shared state (instance variables) and default implementation for a family of closely related classes (e.g., `AbstractProduct`).
> -   Use an **`interface`** when you want to define a capability that can be shared by unrelated classes (e.g., `Serializable`, `Comparable`, `Rateable`).

---

## 5. 🎨 Usage in Design Patterns

Interfaces are crucial for creating loosely coupled and flexible designs.
-   They are the foundation of the **Strategy Pattern**, the **Factory Pattern**, and many others.
-   They are the key to favoring **composition over inheritance**, a core design principle where you build complex functionality by assembling objects that conform to interfaces, rather than by creating deep and rigid inheritance trees.