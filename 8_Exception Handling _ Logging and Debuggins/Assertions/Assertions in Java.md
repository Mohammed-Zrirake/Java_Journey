#CoreConcept #Java #ProgrammingFundamentals #Testing #Debugging

>  The `assert` keyword in Java is a language feature that allows you to embed simple, boolean-based checks directly into your code to validate your assumptions about the program's logic. If an assertion fails, it throws an `AssertionError`, halting the program.

---

> [!warning] 🚨 Rarely Used in Modern Practice
> While `assert` is a built-in feature, it is **rarely used** in modern application development. Professional testing is almost always done with dedicated frameworks like **JUnit** and **Mockito**, which provide a much more powerful, flexible, and structured approach to validation.

---

## 1. ⚙️ How Assertions Work

An `assert` statement contains a boolean expression.

-   If the expression evaluates to `true`, the program continues execution normally and silently.
-   If the expression evaluates to `false`, an `AssertionError` is thrown, and the program typically terminates.

### Two Syntaxes

1.  **Simple Assertion:**
    ```java
    assert <boolean_expression>;
    ```
2.  **Assertion with a Message:**
    You can provide a custom message that will be included in the `AssertionError`.
    ```java
    assert <boolean_expression> : "Error message if assertion fails";
    ```

### 💡 Example Use Case

Imagine you have a method that is supposed to calculate a discount, which should never be negative.
```java
public double calculateDiscount(double price) {
    double discount = // ... some complex calculation ...

    // We assert that our internal logic should never produce a negative discount.
    // This is a check on our own code, not on user input.
    assert (discount >= 0) : "Discount cannot be negative! Value was: " + discount;

    return price - discount;
}
```

---

## 2. ⚖️ Key Rules and Behavior

-   **Disabled by Default:** Assertions have **zero performance impact** in a normal production run because they are **disabled by default**. The JVM completely ignores them.
-   **No Side Effects:** An assertion expression **must not change the program's state**. Because they don't run in production, any state change (like `assert (++x > 0);`) would cause the program to behave differently in debug mode versus production, which is a serious bug.
-   **For Internal Logic, Not User Input:** Assertions are for validating the programmer's own assumptions and logic (i.e., finding bugs). They should **never** be used to validate external inputs like user-provided data or API responses. Use standard `if/else` checks and throw exceptions like `IllegalArgumentException` for that.

---

## 3. 🚀 Enabling Assertions

To make `assert` statements active, you must enable them at runtime using a command-line flag.

-   **Flag:** `-ea` or `-enableassertions`

**How to Run from the Command Line:**
```bash
# This will enable assertions for the entire program
java -ea com.example.MyApplication

# You can also enable them for specific packages
java -ea:com.example.utils... com.example.MyApplication
```