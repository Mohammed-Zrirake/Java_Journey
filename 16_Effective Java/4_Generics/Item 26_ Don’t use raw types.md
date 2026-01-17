#Java #EffectiveJava #BestPractice #Generics #TypeSafety #RawTypes

This item covers the distinction between generic types, parameterized types, and raw types, and explains why raw types should be avoided.

---

## Terminology

-   **Generic Type:** A class or interface whose declaration has one or more type parameters. Example: `List<E>`.
-   **Parameterized Type:** An instantiation of a generic type with actual type parameters. Example: `List<String>`.
-   **Raw Type:** The name of a generic type used without any accompanying type parameters. Example: `List`.

Raw types exist primarily for compatibility with pre-generics code.

## The Problem with Raw Types

Using raw types subverts the generic type system, leading to a loss of type safety and expressiveness. Errors that would be caught at compile time are deferred to runtime.

**Incorrect Example - Raw Collection Type:**
```java
// Raw collection type - don't do this!
// Contains only Stamp instances.
private final Collection stamps = new ArrayList();
```
With this declaration, the compiler cannot enforce the constraint mentioned in the comment. An erroneous insertion will compile with only a vague warning.
```java
// Erroneous insertion of a Coin into a Stamp collection
stamps.add(new Coin()); // Emits "unchecked call" warning
```
The error is not detected until an attempt is made to retrieve the element, at which point a `ClassCastException` is thrown. This can happen far from the source of the error, making debugging difficult.
```java
for (Iterator i = stamps.iterator(); i.hasNext(); )
    Stamp stamp = (Stamp) i.next(); // Throws ClassCastException
```

### The Solution: Parameterized Types
With generics, the type information is part of the declaration, allowing the compiler to enforce type safety.
```java
// Parameterized collection type - typesafe
private final Collection<Stamp> stamps = new ArrayList<>();
```
With this parameterized type declaration, an erroneous insertion generates a clear compile-time error.
```java
// Test.java:9: error: incompatible types: Coin cannot be converted to Stamp
stamps.add(new Coin());
```
The compiler also inserts invisible casts when retrieving elements and guarantees that they will not fail.

---

## Raw Types vs. `List<Object>`

It is legal to use raw types, but you should never do it. The raw type `List` is different from the parameterized type `List<Object>`.
-   **`List` (raw type):** Has opted out of the generic type system.
-   **`List<Object>`:** Has explicitly told the compiler that it is capable of holding objects of any type.

While you can pass a `List<String>` to a parameter of type `List`, you **cannot** pass it to a parameter of type `List<Object>`. `List<String>` is a subtype of the raw type `List`, but **not** of the parameterized type `List<Object>`. Using a raw type loses type safety, while using `List<Object>` does not.

**Example of Unsafe Raw Type Usage:**
```java
// Fails at runtime - unsafeAdd method uses a raw type (List)!
public static void main(String[] args) {
    List<String> strings = new ArrayList<>();
    unsafeAdd(strings, Integer.valueOf(42));
    String s = strings.get(0); // Has compiler-generated cast, throws ClassCastException
}

private static void unsafeAdd(List list, Object o) {
    list.add(o); // Emits an "unchecked call" warning
}
```
If you replace `List` with `List<Object>` in `unsafeAdd`, the program will no longer compile, preventing the runtime error.

---

## Raw Types vs. Unbounded Wildcard Types

For a collection whose element type is unknown and doesn't matter, do not use a raw type. Use an **unbounded wildcard type** instead.

-   **Unbounded Wildcard Type:** For a generic type `Set<E>`, the unbounded wildcard type is `Set<?>` (read "set of some type").

**Incorrect - Raw Type:**
```java
// Use of raw type for unknown element type - don't do this!
static int numElementsInCommon(Set s1, Set s2) { /* ... */ }
```

**Correct - Unbounded Wildcard Type:**
```java
// Uses unbounded wildcard type - typesafe and flexible
static int numElementsInCommon(Set<?> s1, Set<?> s2) { /* ... */ }
```
The wildcard type `Set<?>` is safe, and the raw type `Set` is not. You can put any element into a collection with a raw type, easily corrupting its type invariant. You **cannot** put any element (other than `null`) into a `Collection<?>`. The compiler will prevent you from doing so.

---

## Legitimate Uses of Raw Types

There are a few minor exceptions to the rule that you should not use raw types.

### 1. Class Literals
You must use raw types in class literals. The specification does not permit the use of parameterized types in this context.
-   `List.class`, `String[].class`, `int.class` are all legal.
-   `List<String>.class` and `List<?>.class` are **not** legal.

### 2. The `instanceof` Operator
Because generic type information is erased at runtime, it is illegal to use `instanceof` on parameterized types, other than unbounded wildcard types. When using `instanceof` with generics, the preferred syntax uses the raw type for the check.

```java
// Legitimate use of raw type - instanceof operator
if (o instanceof Set) {      // Raw type check
    Set<?> s = (Set<?>) o;   // Cast to wildcard type
    // ...
}
```
After determining that `o` is a `Set`, you must cast it to the wildcard type `Set<?>`, not the raw type `Set`. This is a checked cast and will not cause a compiler warning.

---

## Conclusion

Using raw types can lead to exceptions at runtime, so do not use them. They are provided only for compatibility with legacy code.
-   `Set<Object>`: A parameterized type representing a set that can contain objects of any type (safe).
-   `Set<?>`: A wildcard type representing a set that can contain only objects of some unknown type (safe).
-   `Set`: A raw type, which opts out of the generic type system (unsafe).