#CoreConcept #Java #OOP #Enum

>  An `enum` is a special type of class that represents a **fixed set of constant values**. It provides a type-safe way to work with a group of related constants, like days of the week, product ratings, or status codes.

---

## 1. ⚙️ Definition and Basics

-   An `enum` is a variant of a class, defined using the `enum` keyword instead of `class`.
-   The body of an enum contains a comma-separated list of its constant instances.
-   These constants are implicitly **`public`**, **`static`**, and **`final`**.
-   Each constant is a unique instance of the enum type itself.

**💡 Simple `enum` Example:**

```java
public enum Condition {
    HOT, WARM, COLD, ICY
}
```

This is conceptually similar to creating a class with four predefined, unchangeable instances.

---

## 2. 🛠️ Using Enums in Code

### As Variable Types
Enums can be used as a type for variables, method parameters, and return types.

```java
// Using an enum as a variable type
Condition currentCondition = Condition.WARM;

// Using an enum as an instance variable in a class
public class Product {
    private Condition storageCondition;

    public Product(Condition storageCondition) {
        this.storageCondition = storageCondition;
    }
}
```
> [!tip] 💡 Using Static Imports
> To avoid repeating the enum name, you can use a static import.
> ```java
> import static com.example.Condition.*;
>
> Condition currentCondition = WARM; // No 'Condition.' prefix needed
> ```

### In `switch` Statements
Enums are a perfect fit for `switch` statements, providing type safety and compile-time checks.

-   **Colon Syntax (`:`) :** Requires `break` statements to prevent fall-through.
    ```java
    switch (currentCondition) {
        case HOT:
            System.out.println("Warning: High temperature!");
            break;
        case COLD:
            System.out.println("Keep refrigerated.");
            break;
        default:
            System.out.println("Standard storage.");
    }
    ```
-   **Arrow Syntax (`->`):** The modern, cleaner syntax that prevents fall-through automatically.
    ```java
    switch (currentCondition) {
        case HOT -> System.out.println("Warning: High temperature!");
        case COLD -> System.out.println("Keep refrigerated.");
        default -> System.out.println("Standard storage.");
    }
    ```

### Completeness Check in `switch` Expressions
When a `switch` is used as an **expression** (to return a value), the compiler enforces **exhaustiveness**. You must cover all possible enum constants.
-   **Solutions:**
    1.  Explicitly list a `case` for every single constant.
    2.  Provide a `default` case to handle any unlisted constants.

```java
// COMPILE ERROR if a case is missing and there's no default
String instruction = switch (currentCondition) {
    case HOT -> "High temperature warning";
    case WARM -> "Standard storage";
    case COLD -> "Keep refrigerated";
    case ICY -> "Keep frozen";
    // If a new constant is added to the enum, the compiler will flag this as an error.
};
```

---

## 3. 🚀 Enums as Powerful Classes
Enums are much more than just constants. They can have their own instance variables, methods, and constructors, allowing you to encapsulate logic directly within the enum itself.

### Enums with Members
-   Enum constructors are implicitly **`private`**. You cannot create new instances of an enum with `new`. The instances are fixed at compile time.
-   This is a powerful way to associate data and behavior with each constant.

**💡 Example: Optimizing the `switch`**
Instead of using a `switch` statement to get a message for each condition, we can build that logic directly into the enum.

```java
public enum Condition {
    // Each constant calls the private constructor
    HOT("High temperature warning!"),
    WARM("Standard storage."),
    COLD("Keep refrigerated."),
    ICY("Keep frozen.");

    // Instance variable for each constant
    private final String storageInstruction;

    // Private constructor
    private Condition(String instruction) {
        this.storageInstruction = instruction;
    }
    
    // Public method (getter)
    public String getStorageInstruction() {
        return this.storageInstruction;
    }
}

// Now, the client code is much cleaner:
Condition currentCondition = Condition.HOT;
System.out.println(currentCondition.getStorageInstruction()); // "High temperature warning!"
```

---

## 4. 🎁 Built-in Enum Properties and Methods

Every `enum` in Java automatically comes with several useful built-in methods.

-   `ordinal()`: Returns the zero-based index of the constant in its declaration order.
    -   `Condition.HOT.ordinal()` → `0`
    -   `Condition.WARM.ordinal()` → `1`
-   `name()`: Returns the name of the constant as a `String`.
    -   `Condition.HOT.name()` → `"HOT"`
-   `values()`: A static method that returns an array of all the enum's constants in the order they were declared.
  
   
  
    ```java
    for (Condition c : Condition.values()) {
        System.out.println(c);
    }
    ```
-   `valueOf(String name)`: A static method that returns the enum constant corresponding to the given string name.
    -   `Condition.valueOf("WARM")` → `Condition.WARM`