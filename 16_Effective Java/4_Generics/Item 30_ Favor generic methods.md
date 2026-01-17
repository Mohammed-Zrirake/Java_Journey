#Java #EffectiveJava #BestPractice #Generics #GenericMethods

Just as classes can be generic, so can methods. Static utility methods that operate on parameterized types are usually generic. For example, all of the "algorithm" methods in `Collections` (like `binarySearch` and `sort`) are generic.

---

## Writing a Simple Generic Method

Consider a method that returns the union of two sets, written using raw types.

**Incorrect - Uses Raw Types:**
```java
// Uses raw types - unacceptable! (Item 26)
public static Set union(Set s1, Set s2) {
    Set result = new HashSet(s1);
    result.addAll(s2);
    return result;
}
```
This method compiles but with unchecked warnings, making it unsafe. To fix this and make the method typesafe, we must modify its declaration to be generic.

The **type parameter list**, which declares the type parameters, goes between a method's modifiers and its return type.

**Correct - Generic Method:**
```java
// Generic method
public static <E> Set<E> union(Set<E> s1, Set<E> s2) {
    Set<E> result = new HashSet<>(s1);
    result.addAll(s2);
    return result;
}
```
-   The type parameter list `<E>` declares the type parameter.
-   `E` is used to represent the element type for the two input sets and the returned set.

This method now compiles without warnings and provides type safety. Client code requires no casts.
```java
public static void main(String[] args) {
    Set<String> guys = Set.of("Tom", "Dick", "Harry");
    Set<String> stooges = Set.of("Larry", "Moe", "Curly");
    Set<String> aflCio = union(guys, stooges);
    System.out.println(aflCio);
}
```
A limitation of this `union` method is that the types of all three sets must be exactly the same. This can be made more flexible with bounded wildcard types (Item 31).

---

## The Generic Singleton Factory Pattern

On occasion, you will need to create a stateless object that is applicable to many different types, such as an identity function. Because generics are implemented by erasure, you can use a single object for all required type parameterizations. A static factory method is used to repeatedly dispense this single instance for each requested type.

Suppose you want to write an identity function dispenser (`Function.identity` now exists in the libraries, but this is instructive). It would be wasteful to create a new object each time. A generic singleton is sufficient.

```java
// Generic singleton factory pattern
private static UnaryOperator<Object> IDENTITY_FN = (t) -> t;

@SuppressWarnings("unchecked")
public static <T> UnaryOperator<T> identityFunction() {
    return (UnaryOperator<T>) IDENTITY_FN;
}
```
-   The cast of `IDENTITY_FN` to `(UnaryOperator<T>)` generates an unchecked cast warning.
-   However, we know this is safe because the identity function is special: it returns its argument unmodified, so it is typesafe to use it as a `UnaryOperator<T>` for any `T`.
-   Therefore, we can confidently suppress the warning.

**Example Usage:**
```java
public static void main(String[] args) {
    String[] strings = { "jute", "hemp", "nylon" };
    UnaryOperator<String> sameString = identityFunction();
    for (String s : strings)
        System.out.println(sameString.apply(s));

    Number[] numbers = { 1, 2.0, 3L };
    UnaryOperator<Number> sameNumber = identityFunction();
    for (Number n : numbers)
        System.out.println(sameNumber.apply(n));
}
```

---

## Recursive Type Bounds

A type parameter can be bounded by some expression involving that type parameter itself. This is known as a **recursive type bound**. A common use is with the `Comparable` interface to express the notion of mutual comparability.
```java
public interface Comparable<T> {
    int compareTo(T o);
}
```
The type parameter `T` defines the type to which elements can be compared. Many methods that operate on a collection of `Comparable` elements require that every element in the collection be comparable to every other element.

This constraint is expressed with a recursive type bound:
```java
// Using a recursive type bound to express mutual comparability
public static <E extends Comparable<E>> E max(Collection<E> c);
```
The type bound `<E extends Comparable<E>>` can be read as "any type `E` that can be compared to itself."

**Example Method:**
```java
// Returns max value in a collection - uses recursive type bound
public static <E extends Comparable<E>> E max(Collection<E> c) {
    if (c.isEmpty())
        throw new IllegalArgumentException("Empty collection");

    E result = null;
    for (E e : c)
        if (result == null || e.compareTo(result) > 0)
            result = Objects.requireNonNull(e);

    return result;
}
```
While recursive type bounds can get more complex, this idiom and its wildcard variant (Item 31) cover most use cases encountered in practice.

---

## Conclusion

Generic methods, like generic types, are safer and easier to use than methods requiring clients to put explicit casts on input parameters and return values. When designing new methods, ensure that they can be used without casts, which often means making them generic. You should also generify existing methods whose use requires casts to make them easier to use for new clients without breaking existing ones.