#CoreConcept #Java #OOP #Abstract #Polymorphism #final

>  An `abstract` class is a template that **cannot be instantiated** itself but is meant to be extended by other classes. It can contain `abstract` methods—methods with no implementation—that **must be overridden** by its concrete subclasses, thus enforcing a common contract.

---

## 1. ⚙️ The `abstract` Keyword

### Abstract Class

-   **Cannot be instantiated:** You can never write `new MyAbstractClass()`. It's an incomplete blueprint.
-   **Can contain both `abstract` and concrete methods:** It can provide some default, implemented methods while leaving others for subclasses to define.
-   **Acts as a base:** It's designed to provide shared, common behavior and a standardized structure for a family of related subclasses.

### Abstract Method

-   **Defined only in an `abstract` class.**
-   **No method body:** It consists only of a method signature and ends with a semicolon `;`.
-   **Must be overridden:** Any concrete (non-abstract) subclass that extends the abstract class **must** provide an implementation for all inherited abstract methods.

**💡 Example: The `Product` Hierarchy**

```java
// Product is an abstract concept; you can't buy a generic "product".
public abstract class Product {
    private String name;

    // A concrete method with a default implementation, inherited by all subclasses.
    public String getName() {
        return name;
    }

    // An abstract method - a contract that all subclasses MUST fulfill.
    // Every product must have a way to be served, but how it's served is different.
    public abstract void serve(); 
}
```

---

## 2. 🏗️ Extending an Abstract Class

When a class extends an `abstract` class, it has two choices:

1.  **Be a Concrete Class:** It must provide an implementation (override) for **all** abstract methods inherited from the parent.
2.  **Be an Abstract Class Itself:** It can choose *not* to implement some or all of the inherited abstract methods, but then it must also be declared as `abstract`. This passes the responsibility of implementation further down the inheritance chain.

**💡 Example: Implementing the `Product` contract**

```java
public class Food extends Product {
    // This class MUST provide an implementation for the abstract 'serve()' method.
    @Override
    public void serve() {
        System.out.println("Serving food on a plate.");
    }
}

public class Drink extends Product {
    // This class provides its own, different implementation.
    @Override
    public void serve() {
        System.out.println("Serving drink in a glass.");
    }
}
```

---

## 3. 🎭 The Power of Abstract Methods for Polymorphism

Abstract methods are a powerful tool for enabling clean, polymorphic code.

> By defining an abstract method in the superclass, you **guarantee** that every single concrete subclass will have an implementation of that method.

This allows you to write code that works with the generic abstract type, confident that the correct specific behavior will be executed at runtime, without needing `instanceof` checks or casting.

```java
public class Cafe {
    public void prepareOrder(Product p) {
        System.out.println("Preparing " + p.getName());
        
        // This call is safe! We know 'p' has a serve() method because
        // it's a contract from the abstract Product class.
        // If 'p' is a Food, Food's serve() runs.
        // If 'p' is a Drink, Drink's serve() runs.
        p.serve();
    }
}
```

---

## 4. 🧊 The `final` Keyword: Preventing Extension

The `final` keyword is the opposite of `abstract`. It's used to lock down parts of your code and prevent them from being changed or extended.

-   **`final` Variable:** A constant. Its value cannot be reassigned after initialization.
-   **`final` Method:** A method that **cannot be overridden** by any subclass. This is used when you want to ensure a specific behavior is always executed as-is and never altered.
-   **`final` Class:** A class that **cannot be extended**. No other class can be its subclass. `String` is a famous example of a `final` class in Java.

> [!danger] 🚨 `final` and `abstract` are mutually exclusive. A class or method cannot be both `abstract` and `final` at the same time, as this would be a logical contradiction.