#CoreConcept #Java #OOP #NestedClass

>  An **anonymous inner class** is a class that is declared and instantiated at the same time, **without a name**. It's a concise way to create a one-time-use implementation of an interface or to override the methods of a class for a specific, localized purpose.

---

## 1. ⚙️ Definition and Purpose
An anonymous inner class allows you to create an "on-the-fly" subclass or interface implementation right where you need it. This is useful when you need a specific behavior in only one part of your program and don't want the overhead of creating a separate, named `.java` file for it.

---

## 2. 💡 Use Case 1: Overriding a Class Method

Imagine you have a standard `Order` class, but for one specific use case, you need its `getDiscount()` method to behave differently.

**The Base Class:**

```java
public class Order {
    public BigDecimal getDiscount() {
        return BigDecimal.ZERO; // Standard orders have no discount
    }
}
```

**Using an Anonymous Inner Class:**

Instead of creating a whole new `OnlineOrder.java` file that extends `Order`, you can create an unnamed subclass in place.
```java
public class OrderProcessor {
    public void processOnlineOrder() {
        // Create an instance of an anonymous subclass of Order
        Order onlineOrder = new Order() { // Note the curly braces after the constructor call
            
            // This is the body of the new, unnamed class.
            // We can override methods here.
            @Override
            public BigDecimal getDiscount() {
                return new BigDecimal("0.10"); // Online orders get a 10% discount
            }
        };

        System.out.println(onlineOrder.getDiscount()); // Output: 0.10
    }
}
```

This new object is an instance of an unnamed class that extends `Order`. It exists only within this specific context and cannot be reused elsewhere.

---

## 3. 💡 Use Case 2: Implementing an Interface

This is an extremely common use case, especially in code written before Java 8 and the introduction of lambdas.

**The Interface:**

```java
public interface Rateable {
    int getRating();
}
```

**Using an Anonymous Inner Class:**

Interfaces cannot be instantiated with `new`, but you can create an anonymous class that *implements* the interface.

```java
public class ProductReview {
    public void submitReview() {
        // Create an instance of an anonymous class that implements Rateable
        Rateable fiveStarReview = new Rateable() {
            @Override
            public int getRating() {
                return 5;
            }
        };
        
        System.out.println("Submitted rating: " + fiveStarReview.getRating()); // Output: 5
    }
}
```



> [!tip] 🚀 Modern Alternative: Lambdas
> For **functional interfaces** (interfaces with only one abstract method), this entire syntax is now replaced by the much more concise lambda expression:
> ```java
> Rateable fiveStarReview = () -> 5;
> ```

## 4. ✅ Benefits of Anonymous Inner Classes

1.  **Inline Code Execution:**
    -   You avoid creating separate `.java` class files for one-off implementations.
    -   The logic is kept directly in the context where it is used, which can improve readability for small, localized tasks.
2.  **Encapsulation of Specific Behaviors:**
    -   The modified or implemented method behavior exists only for the specific object instance you create. It doesn't pollute the original class or require creating a new, named subclass.
3.  **Concise Implementation of Functional Interfaces:**
    -   Before lambdas, this was the standard way to implement single-method interfaces like `Comparator`, `Runnable`, or `ActionListener` without unnecessary boilerplate code.
4.  **Flexibility:**
    -   Different implementations of a class or interface can be provided "on the spot" in different parts of your code, without having to modify the existing class structures.

---
## 5. 🗺️ Scope and Restrictions
An anonymous inner class has the same access rules as a [[Nesting-Dolls-Nested-Classes-In-Java|local inner class]].

-   It can access local variables and method parameters of its enclosing scope, but **only if they are `final` or effectively final**. "Effectively final" means the variable's value is never changed after its initial assignment.
-   Methods inside the anonymous class can still accept their own parameters, which provides additional flexibility and does not require those parameters to be final.