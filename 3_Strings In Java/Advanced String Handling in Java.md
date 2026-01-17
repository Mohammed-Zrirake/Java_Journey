#CoreConcept #Java #ProgrammingFundamentals #String #StringBuilder #TextBlock

>  This note covers how to access and manipulate parts of a `String` using indexing, introduces the mutable `StringBuilder` for efficient string modifications, and explains modern **Text Blocks** for creating multi-line strings cleanly.

---

## 1. 🎯 String Indexing and Substrings

Java strings are **zero-indexed**, meaning the first character is at index `0`.

| H | e | l | l | o |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 1 | 2 | 3 | 4 |

### Accessing Characters and Length

-   `charAt(index)`: Retrieves the `char` at a specific index.
-   `length()`: Returns the total number of characters in the string.
-   The last valid index is always `length() - 1`.

> [!danger] 🚨 Out-of-Bounds Errors
> Accessing an index outside the valid range (e.g., `charAt(10)` on a 10-character string) will throw a `StringIndexOutOfBoundsException`.

### Extracting Substrings

-   `substring(startIndex)`: Extracts from `startIndex` to the end of the string.
-   `substring(startIndex, endIndex)`: Extracts from `startIndex` (inclusive) up to `endIndex` (**exclusive**).

**💡 Example:**
```java
String text = "HelloWorld";
String part = text.substring(0, 5); // Extracts characters at index 0, 1, 2, 3, 4
System.out.println(part); // Output: "Hello"
```

> [!info] 🧊 Immutability Reminder
> The `.substring()` method, like all `String` modification methods, returns a **new** string. The original `text` string remains completely unchanged.

### Finding Character Positions

-   `indexOf(char)`: Returns the index of the **first** occurrence of a character.
-   `indexOf(char, fromIndex)`: Starts searching from a specified index.
-   `lastIndexOf(char)`: Returns the index of the **last** occurrence (searches backwards).
-   If the character is not found, all `indexOf` methods return `-1`.

---

## 2. 🏗️ `StringBuilder`: The Mutable String Alternative

> Since `String` is immutable, performing many modifications (like appending in a loop) is inefficient because it creates a new object for every change. `StringBuilder` is a **mutable** class designed for high-performance string manipulation.

-   **Instantiation:** You must use the `new` keyword.
    ```java
    StringBuilder sb = new StringBuilder(); // Default capacity of 16 characters
    StringBuilder sb2 = new StringBuilder("Initial text");
    ```

### Common `StringBuilder` Operations
| Method | Description |
| :--- | :--- |
| `append(text)` | Adds text to the end. |
| `insert(index, text)` | Inserts text at a specific position. |
| `delete(start, end)` | Removes a portion of the text. |
| `reverse()` | Reverses the order of all characters. |
| `length()` | Returns the current number of characters. |
| `capacity()`| Returns the total allocated memory space (it expands automatically). |
| `toString()` | Converts the final `StringBuilder` back into an immutable `String`. |

**💡 Example:**
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");    // sb is now "Hello World"
sb.insert(5, ",");      // sb is now "Hello, World"
sb.delete(5, 7);        // sb is now "HelloWorld"
sb.reverse();           // sb is now "dlroWolleH"
String finalString = sb.toString();
```

---

## 3. 📜 Text Blocks (Java 15+)

> Text blocks are a modern, more readable way to initialize multi-line strings, avoiding a mess of concatenation (`+`) and escape sequences (`\n`).

-   **Syntax:**
    -   Starts with three double-quotes `"""` followed immediately by a newline.
    -   Ends with three double-quotes `"""`.

### 💡 Example: JSON String

**The Old Way (Painful):**
```java
String json = "{\n" +
              "  \"name\": \"John Doe\",\n" +
              "  \"age\": 30\n" +
              "}";
```

**The New Way (Clean):**
```java
String json = """
              {
                "name": "John Doe",
                "age": 30
              }
              """;
```
The result of a text block is a normal `java.lang.String` object.

### Incidental Whitespace

Java is smart about indentation. It looks at the indentation of the closing `"""` and removes that same amount of leading whitespace from every line.

### Special Characters
-   To keep trailing whitespace, use the `\s` escape character at the end of a line.
-   To prevent a newline from being added, use a backslash `\` at the end of a line.
-   To include `"""` inside the text block, escape the first quote: `\"""`.