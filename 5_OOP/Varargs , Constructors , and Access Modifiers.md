 #CoreConcept #Java #OOP #Constructor #Varargs #AccessModifiers 

>  This note covers `varargs` for creating methods with a variable number of arguments, the role of `constructors` in object initialization (including overloading and chaining with `this()`), and a review of the four `access modifiers` that control visibility.

---

## 1. 📦 Varargs (Variable Arguments)
> `Varargs` allows a method to accept a variable number of arguments of the same type. It provides a flexible way to pass multiple values without explicitly creating an array.

-   **Syntax:** Defined using three dots after the type: `type... parameterName`.
-   **Internal Representation:** Inside the method, Java treats the varargs parameter as an **array**. You can access its length with `.length` and its elements with array indices.

> [!warning] 🚨 The Golden Rule of Varargs
> The `varargs` parameter **must be the last parameter** in a method's signature.

### 💡 Example
```java
public class Calculator {
    // This method can accept zero or more integer arguments.
    public int sum(int... numbers) {
        int total = 0;
        // 'numbers' is treated as an int[] array here.
        for (int number : numbers) {
            total += number;
        }
        return total;
    }
}

// How to call it:
Calculator calc = new Calculator();
calc.sum();         // Returns 0
calc.sum(1, 2);     // Returns 3
calc.sum(5, 10, 15, 20); // Returns 50
```

---

## 2. 🏗️ Constructors: The Object Builders
> A **constructor** is a special method that is called when an object is created using the `new` keyword. Its primary job is to initialize the object's state (its instance variables).

-   **Rules:**
    -   It must have the **exact same name** as the class.
    -   It has **no return type**, not even `void`.

### Default Constructor
-   If you do **not** define any constructor in a class, the Java compiler will automatically provide a default, no-argument constructor for you.
-   **Crucial:** If you define *any* constructor (e.g., one that takes arguments), the compiler **will not** generate the default no-argument constructor. You must create one yourself if you need it.

### Overloaded Constructors
A class can have multiple constructors with different parameter lists, allowing for flexible object initialization.

```java
public class Product {
    private String name;
    private double price;

    // 1. No-argument constructor
    public Product() {
        this.name = "Default Product";
        this.price = 0.0;
    }

    // 2. Constructor with one argument
    public Product(String name) {
        this.name = name;
        this.price = 0.0;
    }

    // 3. Constructor with two arguments
    public Product(String name, double price) {
        this.name = name;
        this.price = price;
    }
}
```

### Calling One Constructor from Another (`this()`)
> To avoid code duplication in overloaded constructors, you can use `this()` to call another constructor from within the same class.

-   **Rule 1:** The `this()` call **must be the very first line** in the constructor.
-   **Rule 2:** You cannot create circular constructor calls (e.g., A calls B, and B calls A).

**💡 Example (Refactoring the `Product` class):**
```java
public class Product {
    private String name;
    private double price;

    // The "main" constructor with all the logic
    public Product(String name, double price) {
        this.name = name;
        this.price = price;
    }
    
    // This constructor calls the main one, providing a default price.
    public Product(String name) {
        this(name, 0.0); // Calls the (String, double) constructor
    }

    // This one calls the second constructor, providing a default name.
    public Product() {
        this("Default Product"); // Calls the (String) constructor
    }
}
```

---

## 3. 🛡️ Access Modifiers (A Review)
Access modifiers control the visibility of classes, fields, and methods.

| Modifier | Visibility Scope | Description |
| :--- | :--- | :--- |
| **`public`** | Everywhere | Accessible from any class and any package. |
| **`protected`**| Same Package & Subclasses | Accessible within the same package, and by subclasses even if they are in different packages. |
| **(default)** | Same Package Only | If you use no modifier, it is only accessible within the same package. It is **not** accessible to subclasses in different packages. |
| **`private`** | Same Class Only | Accessible only from within the defining class itself. |