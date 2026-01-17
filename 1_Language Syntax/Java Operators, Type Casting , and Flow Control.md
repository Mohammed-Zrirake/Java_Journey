#CoreConcept #Java #ProgrammingFundamentals #Operators #ControlFlow

> **TL;DR:** This note covers the fundamental mechanics of Java programming: the operators used to manipulate data, the rules for converting between data types (casting), and the statements used to control the flow of execution (`if`, `switch`).

---

## 1. ⚖️ Java Operators and Precedence
**Operator Precedence** defines the order in which operations are evaluated in a complex expression. Parentheses `()` can always be used to override the default order.

### Order of Precedence (from highest to lowest)
1.  **Postfix:** `a++`, `a--`
2.  **Prefix & Unary:** `++a`, `--a`, `+`, `-`, `~`, `!`
3.  **Multiplicative:** `*`, `/`, `%` (modulus)
4.  **Additive:** `+`, `-`
5.  **Bitwise Shift:** `<<`, `>>`, `>>>`
6.  **Relational & `instanceof`:** `<`, `>`, `<=`, `>=`, `instanceof`
7.  **Equality:** `==`, `!=`
8.  **Bitwise AND:** `&`
9.  **Bitwise XOR:** `^`
10. **Bitwise OR:** `|`
11. **Logical AND:** `&&`
12. **Logical OR:** `||`
13. **Ternary Operator:** `? :`
14. **Assignment:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`

### Assignment and Arithmetic Operators
-   **Assignment (`=`):** Assigns a value to a variable. `int a = 1;`
-   **Arithmetic:** `+`, `-`, `*`, `/`, `%` (modulus, which gives the remainder of a division).
-   **Compound Assignment:** A convenient shorthand.
    -   `a += b;` is the same as `a = a + b;`
    -   Also includes `-=`, `*=`, `/=`, `%=`.

### Increment and Decrement Operators
-   **Postfix (`a++`, `a--`):** The value of the expression is the *original* value, and *then* the variable is incremented/decremented.
-   **Prefix (`++a`, `--a`):** The variable is incremented/decremented *first*, and the value of the expression is the *new* value.

**💡 Example:**
```java
int a = 5;
int b;

b = a++; // b becomes 5, then a becomes 6.
System.out.println("a=" + a + ", b=" + b); // Output: a=6, b=5

b = ++a; // a becomes 7, then b becomes 7.
System.out.println("a=" + a + ", b=" + b); // Output: a=7, b=7
```

---

## 2. 🔄 Type Casting & Promotion

### Automatic Promotion (Widening Conversion)
Java automatically promotes smaller numeric types to larger ones in an expression without data loss.
-   **Promotion Order:** `byte` → `short` → `int` → `long` → `float` → `double`
-   `char` can also be promoted to `int`.

```java
byte b = 10;
int i = b; // OK: byte is automatically promoted to int.
```

### Explicit Type Casting (Narrowing Conversion)
Assigning a larger type to a smaller type requires an explicit cast and may result in data loss.
-   **Syntax:** `(newType) value;`

```java
int i = 100;
byte b = (byte) i; // OK: Explicit cast is required.
```

### 🚨 Overflow and Underflow
If a value is cast to a smaller type and it exceeds that type's maximum or minimum range, it "wraps around."

**💡 Example with `byte` (range -128 to 127):**
```java
byte b = 127;
b++; // b now holds the value -128 (overflow)

byte c = -128;
c--; // c now holds the value 127 (underflow)
```

### Arithmetic Operations on Small Types
A crucial rule to remember: **any arithmetic operation on `byte`, `short`, or `char` types automatically results in an `int`**.

```java
byte x = 5;
byte y = 10;
// byte z = x + y; // COMPILE ERROR! The result of (x + y) is an int.

// You must explicitly cast the result back down.
byte z = (byte) (x + y); // OK
```
-   **Reason:** This rule helps prevent accidental overflows when performing arithmetic on small types.

---

## 3. 🗺️ Flow Control Statements

### `if`/`else` Statement
Used for conditional branching based on a boolean expression.

```java
int x = -5;
if (x > 0) {
    System.out.println("Positive");
} else if (x == 0) {
    System.out.println("Zero");
} else {
    System.out.println("Negative");
}
```

### `switch` Statement
Used for branching based on the value of a single variable. It's often cleaner than a long chain of `if-else if` statements.

```java
int day = 3;
String dayName;
switch (day) {
    case 1: dayName = "Monday";    break;
    case 2: dayName = "Tuesday";   break;
    case 3: dayName = "Wednesday"; break;
    case 4: dayName = "Thursday";  break;
    case 5: dayName = "Friday";    break;
    default: dayName = "Weekend";  break;
}
System.out.println(dayName); // Output: Wednesday
```