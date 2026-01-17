#CoreConcept #Java #Annotation #BestPractice

>  Java provides a set of standard, built-in annotations that help developers write safer, cleaner, and more maintainable code. These annotations provide valuable information to the compiler and other tools.

---

## 1. ✅ `@Override`

> This is a marker annotation that asserts that the annotated method is intended to **override** a method from a superclass or implement a method from an interface.

-   **Purpose:** It's a safety check. If the method signature doesn't exactly match a method from a parent class or interface (e.g., due to a typo), the compiler will generate an **error**. This prevents you from accidentally overloading a method when you intended to override it.

**💡 Example:**
```java
// CORRECT: This 'equals' method correctly overrides the one from the Object class.
class Product {
    @Override
    public boolean equals(Object obj) { 
        return super.equals(obj);
    }
}

// INCORRECT: This method overloads 'equals', it does not override it.
class Product {
    // The @Override annotation would cause a COMPILE ERROR here,
    // alerting you that the signature is wrong.
    @Override 
    public boolean equals(Product obj) { // <-- Different parameter type!
        // ...
    }
}
```

---

## 2. ⛔ `@Deprecated`

> This annotation indicates that a class, method, or field is obsolete and **should no longer be used**. The compiler will generate a warning whenever deprecated code is used.

-   **`since` (String):** Specifies the version in which the element became deprecated.
-   **`forRemoval` (boolean):** If `true`, indicates that the element is slated for removal in a future version.

**💡 Example:**
```java
class LegacyCode {
    @Deprecated(since = "1.5", forRemoval = true)
    public void oldMethod() {
        System.out.println("This method is deprecated");
    }
}
```

> [!tip] 📖 Documenting Deprecation
> It's a strong best practice to use the `@deprecated` Javadoc tag to explain *why* the element is deprecated and what should be used instead.
> ```java
> /**
>  * @deprecated This method is inefficient. Use {@link NewCode#newMethod()} instead.
>  */
> @Deprecated
> public void oldMethod() { ... }
> ```

---

## 3. 🤫 `@SuppressWarnings`

> This annotation instructs the compiler to **suppress specific warnings** that it would normally generate. This should be used sparingly and only when you are certain the warning is not applicable.

-   **Common Warnings to Suppress:**
    -   `"deprecation"`: Suppresses warnings for using code marked with `@Deprecated`.
    -   `"unchecked"`: Suppresses warnings related to unsafe operations on raw types in generic collections.

**💡 Example:**
```java
public class SuppressWarningExample {

    @SuppressWarnings("deprecation")
    public void useDeprecatedMethod() {
        LegacyCode legacy = new LegacyCode();
        legacy.oldMethod(); // Compiler will not generate a warning here.
    }
    
    @SuppressWarnings("unchecked")
    public void useRawList() {
        List rawList = new ArrayList(); // This normally causes an 'unchecked' warning
        rawList.add("A String");
        rawList.add(123); // The compiler won't warn you about this potential issue.
    }
}
```

---

## 4. 🗂️ `@FunctionalInterface`

> This annotation is used to indicate that an interface is intended to be a **functional interface** (i.e., it has exactly one abstract method).

-   **Purpose:** It's a compile-time check. If an interface annotated with `@FunctionalInterface` has more than one (or zero) abstract methods, the compiler will generate an **error**.
-   This ensures the interface can be reliably used as a target for a [[🚀 Lambda Expressions in Java|lambda expression]].

**💡 Example:**
```java
@FunctionalInterface
interface MyFunctionalInterface {
    void performTask(); // Only one abstract method is allowed
    // void anotherTask(); // Adding this would cause a COMPILE ERROR
}
```

---

## 5. 🛡️ `@SafeVarargs`

> This is an advanced annotation used to suppress warnings related to **heap pollution** when using generic varargs parameters.

-   **Heap Pollution:** This is a situation where a variable of a parameterized type refers to an object that is not of that parameterized type. It can occur when mixing raw types and generic types, especially with varargs methods.
-   By applying `@SafeVarargs`, the developer is asserting to the compiler that their use of the varargs parameter is type-safe and will not cause heap pollution.
-   **Rule:** To be truly safe, a method annotated with `@SafeVarargs` should be `final`, `static`, or `private` to prevent it from being overridden in an unsafe manner.