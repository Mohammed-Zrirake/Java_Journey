#CoreConcept #Java #BestPractice

>  **Keywords** are protected words the Java compiler understands, and you can't use them as names. **Naming Conventions** are the community-agreed style rules for how you *should* name things to make your code clean and readable.

---

## 🚫 Reserved Keywords

Java has a set of reserved words that have a special meaning to the compiler. These words **cannot** be used as identifiers (e.g., names for your variables, methods, or classes).

**Examples of Common Reserved Keywords:**
```java
// Access Modifiers & Class/Method Declarations
public, private, protected, class, interface, extends, implements, static, final, void

// Primitives
int, double, char, boolean, long, short, float, byte

// Control Flow
if, else, switch, case, for, while, do, break, continue, return

// Exception Handling
try, catch, finally, throw, throws

// Object-Related
new, this, super, instanceof, null
```
> [!info] Unused Keywords
> Some words like `goto` and `const` are also reserved but are not currently used in the Java language. You still cannot use them as identifiers.

---

## 📏 Naming Conventions

Following proper naming conventions is a hallmark of a professional developer. It doesn't change how the code runs, but it dramatically improves its readability and maintainability for other humans.

-   **📦 Package Names:**
    -   Written in all **lowercase**.
    -   Uses reverse domain name notation to ensure global uniqueness.
    -   Example: `com.google.common.collect`, `org.springframework.beans`

-   **🏛️ Class & Interface Names:**
    -   Use **UpperCamelCase** (also known as PascalCase), with the first letter of every word capitalized.
    -   Example: `StudentDetails`, `ArrayList`, `SecurityFilterChain`

-   **📋 Variable Names:**
    -   Use **lowerCamelCase**, where the first letter is lowercase and the first letter of subsequent words is capitalized.
    -   Example: `studentName`, `currentUser`, `totalCount`

-   **📌 Constant Names:**
    -   Written in all **uppercase** letters, with underscores (`_`) separating words (SCREAMING_SNAKE_CASE).
    -   These are typically fields marked as `static final`.
    -   Example: `MAX_LENGTH`, `DEFAULT_PORT`, `PI`

-   **🏃 Method Names:**
    -   Use **lowerCamelCase**, similar to variable names.
    -   Should typically be verbs or verb phrases that represent an action.
    -   Example: `calculateSalary()`, `getUserById()`, `toString()`

### ⚠️ Special Naming Rules (Compiler Enforced)
-   Identifiers cannot start with a number.
-   Spaces are not allowed in identifiers.
-   Using a single underscore (`_`) as a variable name was possible in older Java versions but is **disallowed as of Java 9** because `_` is now a keyword.
-   While technically allowed, identifiers should not start with an underscore (`_`) or dollar sign (`$`), as this is conventionally reserved for system-generated names.

---

> [!summary] At-a-Glance Reference
>| Identifier Type | Convention | Example |
>| :--- | :--- | :--- |
>| **Package** | lowercase | `com.example.project` |
>| **Class/Interface** | UpperCamelCase | `MyClassName` |
>| **Variable** | lowerCamelCase | `myVariableName` |
>| **Constant** | SCREAMING_SNAKE_CASE | `MY_CONSTANT_NAME` |
>| **Method** | lowerCamelCase | `doSomething()` |