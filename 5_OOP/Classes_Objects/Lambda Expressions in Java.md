#CoreConcept #Java #FunctionalProgramming #Lambda #Interface

>  Lambda expressions are a concise, powerful syntax for providing an implementation for a **[[📜 Java Interfaces and the Multiple Inheritance Problem|functional interface]]** (an interface with a single abstract method). They are the modern evolution of [[🎭 Anonymous Inner Classes]], eliminating boilerplate code and enabling a more functional style of programming.

---

## 1. ⚙️ From Anonymous Class to Lambda

The primary purpose of a lambda expression is to replace the verbose syntax of an anonymous inner class with a short, focused expression.

### The Context: Sorting a `List`

Consider sorting a `List<Product>`. The `sort` method requires a `Comparator<Product>`, which is a functional interface whose single abstract method is `compare(Product o1, Product o2)`.

**❌ The Old Way (Anonymous Inner Class):**

```java
// Verbose, lots of boilerplate code
products.sort(new Comparator<Product>() {
    @Override

    public int compare(Product p1, Product p2) {
        return p1.getName().compareTo(p2.getName());
    }
});
```

**✅ The New Way (Lambda Expression):**

The compiler already knows everything it needs from the context:
-   The implementation must be for `Comparator<Product>`.
-   The method must be `compare`.
-   The parameters must be two `Product` objects.
-   The return type must be an `int`.

So, we only need to provide the parts that are not known: the **parameter names** and the **implementation logic**.

```java
// Concise and focused on the logic
products.sort((p1, p2) -> p1.getName().compareTo(p2.getName()));
```

---

## 2. 📝 Syntax and Features

### The Basic Syntax

`(parameters) -> expression`
-   The `->` is called the **lambda arrow**.
-   If the body is a single expression, the `return` keyword is implicit.

### 💡 Examples

-   **Simple String Comparator:**
    `(s1, s2) -> s1.compareTo(s2)`
-   **Sorting Products by Price:**
    `(p1, p2) -> Double.compare(p1.getPrice(), p2.getPrice())`

### Optional Syntax Elements

-   **Explicit Type Declarations:** Types are usually inferred, but you can state them explicitly if needed.
    `(String s1, String s2) -> s1.compareTo(s2)`
    
-   **Using `var` (Java 11+):**
    `(var s1, var s2) -> s1.compareTo(s2)`
    
-   **Parentheses for a Single Parameter:** Parentheses are optional if there is only one parameter.
    `s -> s.length()`
    
-   **Code Blocks:** If the lambda body requires multiple statements, you must use curly braces `{}` and an explicit `return` statement.


    ```java
    (p1, p2) -> {
        System.out.println("Comparing " + p1.getName() + " and " + p2.getName());
        int result = p1.getName().compareTo(p2.getName());
        return result;
    }; // Note the semicolon
    ```

---

## 3. 🛠️ Advanced Use Cases

### Predefining a Lambda for Reuse

A lambda expression can be assigned to a variable of its functional interface type and then reused.

```java
// Define the sorting logic once
Comparator<Product> byName = (p1, p2) -> p1.getName().compareTo(p2.getName());
Comparator<Product> byPrice = (p1, p2) -> Double.compare(p1.getPrice(), p2.getPrice());

// Reuse it multiple times
Collections.sort(products, byName);
Collections.sort(otherProducts, byName);
Collections.sort(products, byPrice);
```

### Lambdas and Key Functional Interfaces

Lambda expressions always provide an implementation for a functional interface. Some of the most common ones are in the `java.util.function` package:

-   **`Comparator<T>`:** `(T o1, T o2) -> int` (For sorting)
-   **`Predicate<T>`:** `(T t) -> boolean` (For filtering, e.g., `removeIf`)
-   **`Function<T, R>`:** `(T t) -> R` (For transformation/mapping)
-   **`Consumer<T>`:** `(T t) -> void` (For performing an action)
-   **`Runnable`:** `() -> void` (For executing a block of code, often in a new thread)

---

## 4. ✅ Key Benefits of Lambda Expressions

1.  **Eliminates Boilerplate Code:** No more verbose anonymous inner class syntax.
2.  **Improves Readability & Conciseness:** The code focuses on the *what* (the logic) rather than the *how* (the ceremony of implementation).
3.  **Context-Driven Type Inference:** The compiler does the heavy lifting, automatically determining parameter types from the surrounding context.
4.  **Enables Functional Programming:** Lambdas are the foundation for using powerful functional APIs like the Streams API.