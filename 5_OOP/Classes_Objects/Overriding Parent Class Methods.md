#CoreConcept #Java #OOP #Inheritance #Polymorphism #Overriding

>  **Overriding** allows a subclass to provide its own specific implementation for a method that is already defined in its superclass. This is the core mechanism that enables **runtime polymorphism**, allowing code to be more flexible, extensible, and free of cumbersome `if/else` or `switch` blocks.

---

## 1. ⚙️ The Core Concept

A superclass can define a generic behavior, and a subclass can then **override** that behavior to make it more specific to its own needs.

> [!note] 📖 The Analogy: The Company Discount Policy
> -   The parent `Product` class has a `getPrice()` method that returns the base price. This is the standard company policy.
> -   The `Food` subclass, which represents perishable goods, overrides `getPrice()` to include a special discount if the item is near its expiration date.
> -   The `Drink` subclass overrides `getPrice()` to include a surcharge during happy hour.
>
> Each subclass alters the standard behavior to fit its specific context.

---

## 2. 🎭 Polymorphism in Action

Overriding is what makes polymorphism powerful. It allows a single method call to behave differently depending on the **actual type of the object at runtime**.

> [!danger] 🚨 The Old Way: `instanceof` Checks
> Without overriding, you would need to write messy `if/else` blocks to handle different product types. This code is brittle and hard to maintain.
> ```java
> public void calculateFinalPrice(Product p) {
>     if (p instanceof Food) {
>         // apply food-specific logic...
>     } else if (p instanceof Drink) {
>         // apply drink-specific logic...
>     } else {
>         // apply generic product logic...
>     }
> }
> ```

> [!success] ✅ The Modern Way: Relying on Overriding
> With polymorphism, the code becomes incredibly clean. The Java Virtual Machine (JVM) automatically selects the correct `getPrice()` method to call based on the object's true type at runtime.
> ```java
> public void printFinalPrice(Product p) {
>     // If 'p' is a Food object, Food's getPrice() is called.
>     // If 'p' is a Drink object, Drink's getPrice() is called.
>     // The JVM handles the "if" check for you!
>     System.out.println(p.getPrice());
> }
> ```

---

## 3. ⚖️ The Rules for Overriding

1.  **Method Signature:** The overriding method in the subclass must have the **exact same name, return type (or a subtype), and parameter list** as the method in the superclass.
2.  **Access Modifier:** You can **widen** the access level, but you can **never narrow** it.
    -   ✅ `protected` in parent → `public` in child. (Wider)
    -   ❌ `public` in parent → `protected` in child. (Narrower - **COMPILE ERROR**)
    -   This rule ensures that the subclass still adheres to the "contract" established by the superclass.
3.  **`@Override` Annotation:**
    -   This annotation is technically optional, but it is a **strong best practice** to always use it.
    -   It tells the compiler, "I intend for this method to override one from a parent class." If you make a typo in the method name or parameters, the compiler will produce an error, saving you from hard-to-find bugs.

---

## 4. 🔗 Enhancing Parent Methods with `super`

When overriding a method, you have two choices for the implementation:

1.  **Completely Replace:** Write entirely new logic that ignores the parent's implementation.
2.  **Augment (Extend):** Use the parent's logic as a base and add more functionality before or after it.

To do this, you use the `super` keyword to explicitly call the parent class's version of the method.

**💡 Example:** Applying a discount on top of the base price.
```java
public class Food extends Product {
    @Override
    public BigDecimal getPrice() {
        BigDecimal basePrice = super.getPrice(); // 1. Call the parent's getPrice() method
        BigDecimal discount = calculateDiscount(); // 2. Perform subclass-specific logic
        return basePrice.subtract(discount);       // 3. Return the modified result
    }

    private BigDecimal calculateDiscount() {
        // ... logic to calculate discount based on best-before date ...
        return new BigDecimal("1.50");
    }
}
```
This pattern is extremely common and powerful, allowing you to reuse the core logic from the superclass while still specializing the behavior.