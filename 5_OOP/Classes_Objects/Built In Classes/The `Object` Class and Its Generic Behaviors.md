#CoreConcept #Java #OOP #Object #toString #equals #hashCode

>  Every class in Java implicitly extends `java.lang.Object`, making it the ultimate root of all class hierarchies. It provides a set of fundamental methods like `toString()`, `equals()`, and `hashCode()` that all objects inherit, and which should be overridden to provide meaningful, class-specific behavior.

---

## 1. ✍️ Overriding `toString()`

> The `toString()` method is intended to return a **meaningful textual representation** of an object. It is invaluable for logging and debugging.

### Default Behavior

If you do not override `toString()`, the default implementation from the `Object` class is used, which returns: `fully.qualified.ClassName@HexadecimalHashCode`
-   **Example:** `demo.shop.Product@1a2b3c4d` (This is rarely useful).

### Overriding `toString()`

It is a strong best practice to override `toString()` to provide a useful summary of an object's state.

**💡 Example:**

```java
public class Product {
    private int id;
    private String name;

    @Override
    public String toString() {
        return "Product{id=" + id + ", name='" + name + "'}";
    }
}
```

> [!tip] 💡 `println` and `toString()`
> When you pass an object to `System.out.println(myObject)`, Java automatically calls the `myObject.toString()` method. Thanks to [[🚀 Overriding Parent Class Methods|polymorphism]], the most specific, overridden version of `toString()` will be executed, ensuring the correct representation is printed.

You can also chain `toString()` implementations using `super`:

```java
// In a Food subclass
@Override
public String toString() {
    return super.toString() + ", bestBefore=" + bestBefore;
}
```

---

## 2. 🤝 Overriding `equals()`

> The `equals(Object obj)` method is used to compare two objects for **logical equality** (i.e., do they represent the same data?), as opposed to reference equality.

### `==` vs. `equals()`

-   The `==` operator compares **references**. It returns `true` only if two variables point to the exact same object in memory.
-   The `equals()` method, when overridden, compares the **contents** or state of the objects.

```java
Product p1 = new Product(101, "Tea");
Product p2 = new Product(101, "Tea");

System.out.println(p1 == p2);       // false (they are two different objects in memory)
System.out.println(p1.equals(p2));  // true (if equals() is correctly overridden to check the ID)
```

### 📋 A Standard `equals()` Implementation

A robust `equals()` method typically follows these steps:
```java
@Override
public boolean equals(Object obj) {
    // 1. Reference check: Are they the exact same object?
    if (this == obj) return true;

    // 2. Type check: Is the other object of the correct type?
    if (obj == null || getClass() != obj.getClass()) return false;
    
    // 3. Cast the object to the correct type.
    Product other = (Product) obj;

    // 4. Compare relevant fields for equality.
    return this.id == other.id; // Or use Objects.equals() for object fields
}
```
> [!info] Classes like `String`, `Integer`, and `LocalDate` already have a correct `equals()` implementation, so you can and should use `.equals()` to compare their fields.

---

## 3. #️⃣ Overriding `hashCode()`

> The `hashCode()` method returns an `int` value that serves as a "hash code" or a semi-unique identifier for an object. Its primary purpose is for use in hash-based collections like `HashMap` and `HashSet`.

### ⚖️ The `equals()` / `hashCode()` Contract

This is one of the most important rules in Java:
1.  If two objects are equal according to `equals()`, then they **MUST** have the same `hashCode()`.
2.  If two objects are not equal, they *can* have the same `hashCode()` (this is called a "collision"), but it's better if they don't.
3.  An object must consistently return the same `hashCode()` during an application's execution.

> [!danger] 🚨 **Rule:** If you override `equals()`, you **MUST** also override `hashCode()`.
> Failure to do so will break the functionality of `HashMap`, `HashSet`, and other hash-based collections.

### 💡 A Simple `hashCode()` Implementation

The `java.util.Objects.hash(...)` helper method is the easiest and safest way to generate a good hash code from one or more fields.

```java
import java.util.Objects;

@Override
public int hashCode() {
    // Generate a hash code based on the same fields used in the equals() method.
    return Objects.hash(id); 
}
```

---

## ✍️ The `String` Class: A Special Case

-   The `String` class is `final`, so it cannot be extended.
-   Its `equals()` method works as expected, comparing the character sequences.
-   The `==` operator on strings can be confusing due to [[✍️ Strings in Java|string interning]]. String literals are often pooled, so `==` *might* return `true`, but strings created with `new String()` will not.
-   **Best Practice:** **ALWAYS use `.equals()`** to compare strings for content equality. Use `.equalsIgnoreCase()` to compare strings while ignoring case differences.