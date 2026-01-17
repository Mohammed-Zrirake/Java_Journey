#CoreConcept #Java #ProgrammingFundamentals #String

>  A `String` in Java is an object that represents a sequence of characters. Strings are **immutable**, meaning they cannot be changed once created. Java also uses a special memory optimization called **string interning** for string literals.

---

## 1. 📜 String Initialization

A single character in Java is represented by the `char` primitive type. A `String` is an object.

-   **Using a String Literal (Preferred):** This is the most common and efficient way. It takes advantage of string interning.
    ```java
    String s1 = "Hello";
    ```
-   **Using the `new` keyword:** This explicitly creates a new `String` object in memory, bypassing the intern pool.
    ```java
    String s2 = new String("Hello");
    ```

---

## 2. 🏊‍♂️ String Interning and the String Pool

> To save memory, the Java Virtual Machine (JVM) maintains a special memory area called the **string pool**. When you create a string literal, the JVM checks the pool. If an identical string already exists, it simply returns a reference to that existing string instead of creating a new one.

-   **Example:**
    ```java
    String a = "Hello";
    String b = "Hello"; // 'b' now points to the exact same object in memory as 'a'

    // This is why (a == b) is true in this case.
    ```
-   **Explicit Interning:** You can manually add a string to the pool using the `.intern()` method.
    ```java
    String c = new String("World"); // 'c' is a new object, not in the pool
    String d = c.intern();          // 'd' now references the interned version of "World"
    ```
-   **`new String()` Disables Interning:** When you use `new String("text")`, you are forcing Java to create a new memory allocation for the string, even if "text" already exists in the pool.

---

## 3. 🧊 String Immutability

> This is the most important characteristic of Java strings. **Strings are immutable**, meaning that once a `String` object is created, its value (the sequence of characters) cannot be changed. Any "modification" operation actually creates and returns a **new** `String` object.

-   **Example:**
    ```java
    String a = " Hello ";
    String trimmed = a.trim(); // Creates a NEW string "Hello" and assigns it to 'trimmed'

    // The original string 'a' is completely unchanged.
    System.out.println(a);       // Output: " Hello "
    System.out.println(trimmed); // Output: "Hello"
    ```

---

## 4. 🛠️ Common String Operations

### Concatenation
-   **`concat()` method:**
    ```java
    String newText = "Hello".concat("World"); // Returns "HelloWorld"
    ```
-   **`+` operator (Preferred for readability):** The `+` operator is overloaded for string concatenation.
    ```java

    String message = "Hello" + " " + "World"; // Returns "Hello World"
    ```

### Other Useful Methods
| Method | Description | Example |
| :--- | :--- | :--- |
| **`trim()`** | Returns a new string with leading and trailing whitespace removed. | `"  Hi  ".trim()` → `"Hi"` |
| **`toUpperCase()`**| Returns a new string converted to uppercase. | `"hi".toUpperCase()` → `"HI"` |
| **`toLowerCase()`**| Returns a new string converted to lowercase. | `"HI".toLowerCase()` → `"hi"` |
| **`contains()`** | Checks if the string contains a specific substring. Returns `boolean`. | `"HelloWorld".contains("World")` → `true` |
| **`length()`** | Returns the number of characters in the string. | `"Hi".length()` → `2` |
| **`isEmpty()`** | Returns `true` if the length is 0. | `"".isEmpty()` → `true` |
| **`replace()`** | Returns a new string with characters or substrings replaced. | `"Hello".replace('l', 'p')` → `"Heppo"` |

---

## 5. ➕ Order of Operations in Concatenation

> The order of operands matters greatly when using the `+` operator to combine strings and numbers. Java evaluates expressions from left to right.

-   If an operation starts with a `String`, all subsequent `+` operations in that expression will be treated as **string concatenation**, not arithmetic addition.

**💡 Example:**
```java
String s = "";

// Starts with a string, so all '+' are concatenations.
System.out.println(s + 1 + 1); // Output: "11"

// Starts with numbers, so addition is performed first, then concatenation.
System.out.println(1 + 1 + s); // Output: "2"
```