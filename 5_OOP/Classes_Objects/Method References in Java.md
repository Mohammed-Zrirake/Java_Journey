 #CoreConcept #Java #FunctionalProgramming #Lambda

>  A **method reference** is a shorthand syntax for a [[🚀 Lambda Expressions in Java|lambda expression]] that does nothing but call a single, existing method. It allows you to refer to a method by its name, making the code more compact and sometimes more readable.

---

## 1. ⚙️ From Lambda to Method Reference

A method reference can be used whenever a lambda expression's body consists of a single method call that takes the lambda's parameters as its arguments.

> [!note] 📖 The Core Idea
> If your lambda expression looks like `(args) -> someObject.someMethod(args)`, you can simplify it to `someObject::someMethod`.

### 💡 Example: `Predicate` with `removeIf`

The `removeIf` method expects a `Predicate<T>`, which is a functional interface with the method `boolean test(T t)`.

**1. Anonymous Inner Class (The Old Way):**
```java
list.removeIf(new Predicate<String>() {
    @Override
    public boolean test(String s) {
        return s.isEmpty();
    }
});
```
**2. Lambda Expression (The Modern Way):**
```java
list.removeIf(s -> s.isEmpty());
```
**3. Method Reference (The Shorthand):**
The `isEmpty()` method on the `String` class has a compatible signature: it takes no arguments (implicitly the string `s` itself) and returns a `boolean`.
```java
list.removeIf(String::isEmpty);
```

---

## 2. 📜 The Four Types of Method References

### 1. Reference to a Static Method
-   **Syntax:** `ClassName::staticMethodName`
-   **Example:** `Math::abs` is equivalent to the lambda `x -> Math.abs(x)`.

### 2. Reference to an Instance Method of a Particular Object
-   **Syntax:** `instanceReference::instanceMethodName`
-   **Example:**
    ```java
    TextFilter filter = new TextFilter();
    // Lambda: (s1, s2) -> filter.sortText(s1, s2)
    // Method Reference:
    Comparator<String> comp = filter::sortText;
    ```

### 3. Reference to an Instance Method of an Arbitrary Object of a Particular Type
-   **Syntax:** `ClassName::instanceMethodName`
-   This one is a bit different. The first parameter of the lambda becomes the object on which the method is called.
-   **Example:**
    ```java
    // Lambda: (s1, s2) -> s1.compareToIgnoreCase(s2)
    // Method Reference:
    Comparator<String> comp = String::compareToIgnoreCase;
    ```

### 4. Reference to a Constructor
-   **Syntax:** `ClassName::new`
-   This is used when the functional interface's method returns a new object.
-   **Example:**
    ```java
    // Lambda: () -> new ArrayList<>()
    // Method Reference:
    Supplier<List<String>> listFactory = ArrayList::new;
    ```

---

## 3. 🤔 Challenges and Considerations
While powerful, method references come with some trade-offs.

-   **Less Explicit:** A lambda expression `s -> myFilter.removeA(s)` is very clear about what's happening. The method reference `myFilter::removeA` is more abstract. It requires the developer to know (or look up) the signature of the target functional interface to understand how it's being used.
-   **Compiler Magic:** The compiler does the work of ensuring that the referenced method's signature is compatible with the functional interface's abstract method. You are relying on this "semantic identity" rather than an explicit `implements` relationship.
-   **Readability:** For very simple, well-known methods (`String::isEmpty`, `System.out::println`), method references are often more readable. For more obscure or custom methods, a lambda expression can be clearer.

> [!tip] 💡 Rule of Thumb
> If the method reference makes the code's intent clearer and more concise, use it. If it makes the code more obscure, stick with the lambda expression.