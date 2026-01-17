#CoreConcept #Java #ProgrammingFundamentals #ControlFlow #Switch

>  The `switch` construct diverts program flow based on the value of an expression. The classic **`switch` statement** is used to execute blocks of code, while the modern **`switch` expression** is used to compute and return a single value.

---

## ⚙️ The Classic `switch` Statement

The `switch` statement evaluates an expression and jumps to a matching `case` label to execute code.

-   **Supported Types:** `byte`, `short`, `int`, `char`, `String`, `enum`, and their wrapper classes.
-   **Execution Flow:** Once a `case` is matched, execution continues into the subsequent `case` blocks (**fall-through**) until a `break` statement is encountered or the `switch` block ends.

> [!danger] 🚨 The "Fall-Through" Trap
> Forgetting a `break` is a common source of bugs. Execution will "fall through" and continue into the next `case`'s code block, which is rarely the intended behavior.

### 💡 Example: Price Calculation
```java
char status = 'N';
double price = 10;

switch (status) {
    case 'S': // Special
        price += 1;
        break;
    case 'N': // New
        price += 2;
        break;
    case 'D': // Discounted
        price -= 4;
        break;
    case 'E': // Expired
        price = 0;
        break;
    default:
        price = 3;
        break; // Technically optional on the last case
}
// After the switch, price is 12.0
```

### The `default` Case
-   The `default` case executes if no other `case` label matches the expression's value.
-   It can be placed anywhere within the `switch` block, but it is conventionally placed last.

> [!note] 📖 Historical Note
> Early versions of Java had a `goto` operator, which was removed because it created unpredictable, "spaghetti" code. The `switch` statement provides a structured, controlled way to jump to specific code blocks without allowing arbitrary jumps.

---

## 🚀 The Modern `switch` Expression (Java 14+)

The `switch` expression was introduced to compute and **return a single value**. It is used on the right-hand side of an assignment.

### Key Differences and Rules
-   **Exhaustiveness:** All possible values of the expression's type **must** be handled in a `case` label. If not all values are covered, a `default` case is mandatory.
-   **No Fall-Through:** The new "arrow" syntax (`->`) prevents fall-through automatically. `break` is not needed.
-   **Returns a Value:** The expression evaluates to a single value, which is then assigned to a variable. The entire expression ends with a semicolon `;`.

### 💡 Example: Using the Arrow Syntax `->`
This is the cleaner, preferred syntax for `switch` expressions.

```java
int day = 3;

String dayName = switch (day) {
    case 1, 2, 3, 4, 5 -> "Weekday"; // Multiple labels can be comma-separated
    case 6, 7          -> "Weekend";
    default            -> "Invalid day";
}; // Note the semicolon at the end

System.out.println(dayName); // Output: Weekday
```

### The `yield` Keyword
If a `case` block needs to contain multiple statements, you must use curly braces `{}` and the `yield` keyword to return a value from that block.

```java
String result = switch (day) {
    case 1 -> "Monday";
    default -> {
        System.out.println("It's not Monday!");
        yield "Some other day"; // 'yield' returns the value from the block
    }
};
```

---

> [!summary] Statement vs. Expression at a Glance
>| Feature | `switch` Statement (Classic) | `switch` Expression (Modern) |
>| :--- | :--- | :--- |
>| **Purpose** | To execute blocks of code. | To compute and return a single value. |
>| **Returns Value?**| ❌ No | ✅ Yes |
>| **Fall-Through?** | Yes, by default (requires `break`). | No (with `->` syntax). |
>| **Exhaustiveness** | Not required. | Required (all cases or a `default`). |
>| **Ends With** | `}` | `};` |