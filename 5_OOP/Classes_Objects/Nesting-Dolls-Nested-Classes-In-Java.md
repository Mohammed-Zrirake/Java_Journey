#CoreConcept #Java #OOP #ClassDesign #NestedClass

>  A **nested class** is a class defined within another class. This is done to logically group classes that are only used in one context, to increase encapsulation, and to create more readable and maintainable code.

---

There are four types of nested classes, each with its own specific use case and set of rules.

## 1. 🏛️ Static Nested Class

> A `static` class nested within another class. It is tied to the **static context** of the outer class, not to a specific instance.

-   **Key Rule:** It can only access `static` members (variables and methods) of the outer class. It cannot access instance members.
-   **Analogy:** Think of an `Order` class. A `static nested class` called `ShippingMode` could define constants like `STANDARD`, `EXPRESS`, etc. These shipping modes are a general concept related to all orders, not to one specific order instance.
-   **Instantiation:** You can create an instance of a static nested class without creating an instance of the outer class.

**💡 Example:**
```java
public class Order {
    private static final double STANDARD_SHIPPING_COST = 5.99;

    // Static nested class
    private static class ShippingMode {
        private String modeName;

        public ShippingMode(String name) {
            this.modeName = name;
            // Can access static members of the outer class
            System.out.println("Standard cost is: " + STANDARD_SHIPPING_COST);
        }
    }
    
    public void process() {
        // You can create an instance without an Order object.
        ShippingMode express = new ShippingMode("EXPRESS");
    }
}
```

---

## 2. 🧩 Member Inner Class

> A non-`static` class that is a member of another class. It is tied to a **specific instance** of the outer class.

-   **Key Rule:** An instance of a member inner class **cannot exist without an instance of the outer class**. It has full access to *all* members (both `static` and instance) of its enclosing object.
-   **Analogy:** An `Order` class contains a member inner class called `Item`. An `Item` only makes sense in the context of a specific `Order`. It cannot exist independently.

**💡 Example:**
```java
public class Order {
    private int orderId; // Instance variable

    // Member inner class
    public class Item {
        private String productName;
        
        public void printOrderDetails() {
            // Can access instance members of the outer class directly
            System.out.println("Item '" + productName + "' belongs to Order #" + orderId);
        }
    }
    
    public void addItem(String name) {
        // You must have an instance of Order to create an instance of Item.
        Item newItem = this.new Item();
        newItem.productName = name;
        newItem.printOrderDetails();
    }
}
```

---

## 3. 📍 Local Inner Class

> A class defined **inside a specific method**. Its scope is limited to that method only.

-   **Key Rule:** It can access local variables and parameters of its enclosing method, but only if they are `final` or **effectively final** (i.e., their value is never changed after initialization).
-   **Use Case:** This is rarely used but can be helpful for creating a complex, one-off helper object that is only needed within a single method.

**💡 Example:**

```java
public class TaxCalculator {
    public void calculateTax(int baseAmount) { // 'baseAmount' is effectively final
        double taxRate = 0.07; // 'taxRate' is effectively final

        // Local inner class defined inside the method
        class TaxProcessor {
            public void process() {
                // Can access the effectively final local variable
                double tax = baseAmount * taxRate;
                System.out.println("Tax is: " + tax);
            }
        }
        
        TaxProcessor processor = new TaxProcessor();
        processor.process();
    }
}
```

---

## 4. 🎭 Anonymous Inner Class

> A class that is declared and instantiated **at the same time**, without a name. It is a concise way to create a one-time-use implementation of an interface or a subclass.

-   **Key Rule:** It follows the same access rules as a local inner class.
-   **Use Case:** Very common for event listeners in older GUI code or for creating simple, one-off implementations of interfaces like `Runnable` or `Comparator` before lambdas became standard.

**💡 Example: Implementing an interface on the fly**
```java
// Comparator is an interface
Comparator<String> lengthComparator = new Comparator<String>() {
    // This is the body of a new, unnamed class that implements Comparator
    @Override
    public int compare(String s1, String s2) {
        return Integer.compare(s1.length(), s2.length());
    }
};

List<String> names = Arrays.asList("Bob", "Alice", "Charlie");
names.sort(lengthComparator); // Sorts the list by string length
```
> [!tip] 💡 Modern Alternative
> In modern Java, anonymous inner classes for functional interfaces have been largely replaced by the much more concise **lambda expression** syntax:
> ```java
> Comparator<String> lengthComparator = (s1, s2) -> Integer.compare(s1.length(), s2.length());
> ```