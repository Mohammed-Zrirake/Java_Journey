#CoreConcept #Java #DataTypes #ProgrammingFundamentals

>  Java has eight fundamental **primitive types** that are the basic building blocks for all data. They are not objects and store simple values directly. This note covers their categories, how to represent their values, and the rules for declaring and initializing variables.

---

## 📋 The Eight Primitive Types

Java's primitives can be grouped into four categories.

### Whole Number Types (Integers)
| Type | Size | Range |
| :--- | :--- | :--- |
| `byte` | 8-bit | -128 to 127 |
| `short`| 16-bit| -32,768 to 32,767 |
| `int` | 32-bit| -2.1 billion to 2.1 billion |
| `long` | 64-bit| Very large numbers (requires `L` suffix) |

### Floating-Point Types (Decimals)
| Type | Size | Description |
| :--- | :--- | :--- |
| `float`| 32-bit| Smaller precision (requires `F` or `f` suffix) |
| `double`| 64-bit| Default type for decimal numbers, larger precision |

### Character Type
| Type | Size | Description |
| :--- | :--- | :--- |
| `char` | 16-bit| Stores a single Unicode character (0 to 65,535) |

### Boolean Type
| Type | Size | Description |
| :--- | :--- | :--- |
| `boolean`| 1 bit | Stores only `true` or `false` |

---

## ✍️ Value Representation Formats

### Number Formats
-   **Decimal (Base 10):** The default. `int x = 100;`
-   **Binary (Base 2):** Use the `0b` prefix. `int x = 0b1100100;`
-   **Octal (Base 8):** Use the `0` prefix. `int x = 0144;`
-   **Hexadecimal (Base 16):** Use the `0x` prefix. `int x = 0x64;`
-   **Exponential Notation:** For `float` and `double`. `double d = 1.2e3;` // Represents 1200.0
-   **Suffixes:** `long` values **must** end with an `L` or `l`. `float` values **must** end with an `F` or `f`.
    -   `long bigNumber = 9876543210L;`
    -   `float smallDecimal = 3.14F;`

### Character (`char`) Representation
-   Values are enclosed in **single quotes**: `char letter = 'A';`
-   **Escape Sequences:** For special characters.
    -   `\n` (newline), `\t` (tab), `\'` (single quote), `\"` (double quote), `\\` (backslash).
-   **Unicode Notation:** Using `\u` followed by four hex digits. `char omega = '\u03A9';`

### Boolean Representation
-   Boolean values are strictly the lowercase keywords `true` or `false`.
-   They are **not** numbers (like 0 or 1) or strings (`"true"`).
-   All Java keywords, including primitive types and boolean literals, are **lowercase**.

---

## 📝 Variable Declaration and Initialization
-   Variables **must be declared** before they can be used.
-   The format is: `<type> <variableName> = <value>;`
-   Initialization (`= <value>`) is optional at declaration but a variable must be assigned a value before it is read.
-   Multiple variables of the same type can be declared on one line: `int a = 5, b = 3;`
-   **Type Promotion:** Values from smaller numeric types can be automatically assigned to larger types (e.g., `byte` → `short` → `int` → `long`).
-   **Casting:** Assigning a value from a larger type to a smaller type requires an explicit cast. `int i = 100; byte b = (byte) i;`

### 💡 Examples
```java
int x = 10;
float y = 5.5F;
long z = 100L;
char c = 'A';
boolean flag = true;
```

---

## 🚨 Common Errors in Primitive Declarations

| Error Type | Incorrect Code | Reason |
| :--- | :--- | :--- |
| **Uninitialized Variable** | `byte a; byte b = a;` | `a` has no value when it is read. |
| **Out of Range** | `byte c = 128;` | `128` is greater than the max value for `byte` (127). |
| **Implicit Narrowing** | `int d = 42L;` | Cannot assign a `long` to an `int` without an explicit `(int)` cast. |
| **Missing `F` Suffix** | `float e = 1.2;` | `1.2` is a `double` by default. Must be `1.2F`. |
| **Wrong Quotes for `char`**| `char f = "A";` | `char` literals use single quotes. Double quotes are for `String`s. |
| **Multiple Chars in `char`**| `char g = 'AB';` | A `char` can only hold a single character. |
| **Wrong Boolean Value** | `boolean h = "true";` | A `boolean` is not a `String`. Must be the keyword `true` or `false`. |