#CoreConcept #Java #ProgrammingFundamentals #Operators #ControlFlow

> This note covers the operators used to compare values and combine boolean conditions (`==`, `!=`, `&&`, `||`), the different evaluation strategies (short-circuit vs. full), and the control flow statements (`if`/`else`, ternary) that use these conditions to direct the flow of a program.

---

## 1. 🔄 Comparison and Relational Operators

These operators compare two values and always result in a `boolean` (`true` or `false`) value.

| Operator | Name | Example |
| :--- | :--- | :--- |
| **`==`** | Equal to | `a == b` (True if `a` is equal to `b`) |
| **`!=`** | Not equal to | `a != b` (True if `a` is not equal to `b`) |
| **`>`** | Greater than | `a > b` |
| **`>=`** | Greater than or equal to | `a >= b` |
| **`<`** | Less than | `a < b` |
| **`<=`** | Less than or equal to | `a <= b` |
| **`!`** | Boolean inversion (NOT)| `!isValid` (Converts `true` to `false` and vice versa) |

> [!danger] 🚨 Assignment (`=`) vs. Equality (`==`)
> One of the most common beginner mistakes is using a single `=` for comparison.
> - `if (a = 5)` **assigns** the value `5` to `a` and is almost always a bug.
> - `if (a == 5)` **compares** if `a` is equal to `5`.

---

## 2. 🧠 Logical (Boolean) Operators

These operators combine multiple boolean expressions into a single `true` or `false` result.

| Operator | Name | Example |
| :--- | :--- | :--- |
| **`&&`** | AND | `(a > b) && (c < d)` (True only if **both** conditions are true) |
| **`||`** | OR | `(a > b) || (c < d)` (True if **at least one** condition is true) |
| **`^`** | Exclusive OR (XOR) | `(a > b) ^ (c < d)` (True only if the conditions are **different**) |

### Short-Circuit vs. Full Evaluation

This is a crucial distinction for performance and avoiding `NullPointerException`s.

-   **Short-Circuit (`&&`, `||`):** This is the **standard** and most common form. The JVM stops evaluating as soon as the final result is known.
    -   `false && someMethod()`: `someMethod()` is **never called** because the result is already determined to be `false`.
    -   `true || someMethod()`: `someMethod()` is **never called** because the result is already determined to be `true`.
-   **Full Evaluation (`&`, `|`):** The bitwise operators can also be used for boolean logic. They **always** evaluate all conditions, regardless of the outcome of the first one. This is rarely used for boolean logic.

> [!danger] 🚨 Mixing Actions and Conditions (Bad Practice)
> Avoid modifying variables inside a conditional check. It makes the code confusing and can lead to subtle bugs due to short-circuiting.
>
> ```java
> // BAD: The value of 'b' depends on the value of 'a'.
> if (a > b && ++b == 5) { ... }
>
> // GOOD: Separate the action from the check for clarity.
> if (a > b) {
>     b++;
>     if (b == 5) { ... }
> }
> ```

---

## 3. 🗺️ Flow Control with `if`/`else`

### Basic `if`/`else` Syntax
The `if` block executes if the condition is `true`; otherwise, the `else` block executes.

```java
if (x > 0) {
    System.out.println("Positive");
} else {
    System.out.println("Non-positive");
}
```

### Nested `if`/`else` and the Importance of Braces `{}`
You can nest `if` statements, but this can become confusing without proper formatting.

> [!warning] 💡 Best Practice: Always Use Curly Braces
> Java ignores indentation; it relies on `{}` to define code blocks. Omitting them, even for a single-line statement, can lead to dangerous misinterpretations of which `else` belongs to which `if`. Always use braces for clarity and to prevent bugs.

```java
// Potentially confusing without braces
if (a > b)
    if (c > d)
        System.out.println("A and C are larger");
else // Which 'if' does this belong to? The inner one!
    System.out.println("A is not larger");
```

---

## 4. ❔ The Ternary Operator (`? :`)
This is a concise, inline `if/else` statement used primarily for assigning one of two values to a variable.

-   **Syntax:** `variable = (condition) ? value_if_true : value_if_false;`

**💡 Example:** Find the maximum of two numbers.
```java
// Using if/else
int max;
if (a > b) {
    max = a;
} else {
    max = b;
}

// Using the ternary operator - much more concise
int max = (a > b) ? a : b;
```

> [!tip] When to Use It
> -   **Use it for simple assignments** where it improves readability.
> -   **Avoid nesting ternary operators.** They quickly become unreadable and should be replaced with a standard `if/else` block.
>
> ```java
> // BAD: Very hard to read.
> int c = (a > b) ? a : ((b > c) ? b : c);
> ```