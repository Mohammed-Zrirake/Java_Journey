#CoreConcept #Java #FunctionalProgramming #Lambda #Interface #API

>  A **functional interface** has exactly one abstract method, making it a perfect target for a [[🚀 Lambda Expressions in Java|lambda expression]]. Modern Java enhances key functional interfaces like `Comparator` and `Predicate` with powerful `default` and `static` methods that allow for easy chaining and composition.

---

## 1. 📜 The Structure of a Functional Interface

A functional interface is defined by a single requirement, but can be enhanced with other non-abstract methods.

-   **Must have exactly one abstract method.**
-   May have any number of:
    -   Constants (`public static final` fields)
    -   `default` methods
    -   `private` methods
    -   `static` methods

---

## 2. ⚖️ The `Comparator<T>` Interface

> The `java.util.Comparator` interface is used to define a custom ordering for a set of objects.

-   **Abstract Method:** `int compare(T o1, T o2)`

### Key Utility Methods

-   **`default` Methods (for chaining):**
    -   `reversed()`: Returns a new `Comparator` that imposes the reverse ordering of the original.
    -   `thenComparing(Comparator<? super T> other)`: Creates a compound comparator. If the first comparator considers two elements equal, the second one is used as a tie-breaker.
-   **`static` Methods (for handling nulls):**
    -   `nullsFirst(Comparator<? super T> comparator)`: A null-safe comparator that considers `null` values to be "less than" non-null values.
    -   `nullsLast(Comparator<? super T> comparator)`: A null-safe comparator that considers `null` values to be "greater than" non-null values.

**💡 Example: Chaining Comparators**

```java
// First, sort by length. If lengths are equal, then sort by name alphabetically.
Comparator<String> byLengthThenByName = 
    Comparator.comparingInt(String::length) // A static factory method
              .thenComparing(Comparator.naturalOrder()); // Chained!

List<String> names = Arrays.asList("Bob", "David", "Alice", "Carl");
names.sort(byLengthThenByName);
// names is now: ["Bob", "Carl", "Alice", "David"]
```

---

## 3. ✅ The `Predicate<T>` Interface

> The `java.util.function.Predicate` interface is used to represent a condition or a test that returns `true` or `false`.

-   **Abstract Method:** `boolean test(T t)`

### Key Utility Methods

-   **`default` Methods (for logical composition):**
    -   `and(Predicate<? super T> other)`: `p1.and(p2)` is true if both `p1` and `p2` are true.
    -   `or(Predicate<? super T> other)`: `p1.or(p2)` is true if either `p1` or `p2` is true.
    -   `negate()`: Returns a predicate that represents the logical negation of this predicate.
-   **`static` Methods:**
    -   `not(Predicate<? super T> target)`: (Java 11+) A static alternative to `negate()`.
    -   `isEqual(Object targetRef)`: Creates a predicate that tests if an object is equal to the provided target.

**💡 Example: Chaining Predicates**

```java
List<String> names = Arrays.asList("Alice", "Anna", "Bob", "Charlie");

Predicate<String> startsWithA = s -> s.startsWith("A");
Predicate<String> hasLength4 = s -> s.length() == 4;

// Find names that start with 'A' AND have a length of 4
List<String> result = names.stream()
                           .filter(startsWithA.and(hasLength4)) // Chained!
                           .collect(Collectors.toList());
// result is: ["Anna"]
```

---

## 4. 🚀 Lambdas and Functional Interfaces

-   Lambda expressions are the ultimate shorthand for implementing functional interfaces, as the compiler can infer the target type and method signature from the context.
-   This direct implementation avoids the multiple inheritance problems that can arise with default methods. Since a lambda implements only **one** functional interface at a time, there is never any ambiguity about which `default` method to use.