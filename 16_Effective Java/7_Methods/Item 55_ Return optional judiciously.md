#Java #EffectiveJava #BestPractice #API_Design #Optional

Prior to Java 8, a method that was unable to return a value could either throw an exception or return `null`.
-   **Exceptions** should be reserved for exceptional conditions (Item 69) and are expensive to create.
-   **Returning `null`** requires clients to contain special-case code to handle it. If a client neglects to check for `null`, a `NullPointerException` may result at an arbitrary time and place, far from the source of the problem.

In Java 8, a third approach was introduced: `Optional<T>`.

---

## The `Optional<T>` Class

`Optional<T>` is an immutable container that can hold either a single non-null `T` reference or nothing at all. An `Optional` that contains nothing is said to be *empty*.

A method that conceptually returns a `T` but may be unable to do so can instead be declared to return an `Optional<T>`.
-   This allows the method to return an empty result to indicate that it couldn't return a valid value.
-   An `Optional`-returning method is more flexible and easier to use than one that throws an exception, and less error-prone than one that returns `null`.

**Example: `max` method without `Optional`**
```java
// Throws exception if empty
public static <E extends Comparable<E>> E max(Collection<E> c) {
    if (c.isEmpty())
        throw new IllegalArgumentException("Empty collection");
    // ...
}
```

**Example: `max` method with `Optional`**
```java
// Returns maximum value in collection as an Optional<E>
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {
    if (c.isEmpty())
        return Optional.empty();
    // ...
    return Optional.of(result);
}
```
-   `Optional.empty()` returns an empty optional.
-   `Optional.of(value)` returns an optional containing the given non-null value. Passing `null` to `Optional.of(value)` will throw a `NullPointerException`.
-   `Optional.ofNullable(value)` accepts a possibly `null` value and returns an empty optional if `null` is passed.

> [!danger]
> **Never return a `null` value from an `Optional`-returning method.** It defeats the entire purpose of the facility.

Many terminal operations on streams return optionals. The `max` method can be rewritten using a stream:
```java
// Returns max val in collection as Optional<E> - uses stream
public static <E extends Comparable<E>> Optional<E> max(Collection<E> c) {
    return c.stream().max(Comparator.naturalOrder());
}
```

---

## Consuming `Optional`s

`Optional`s are similar to checked exceptions in that they force the API user to confront the fact that there may be no value returned. The client can choose what action to take.

-   **Provide a default value:**
    ```java
    String lastWord = max(words).orElse("No words...");
    ```
-   **Throw an exception:**
    ```java
    Toy myToy = max(toys).orElseThrow(TemperTantrumException::new);
    ```
-   **Get the value directly (if you can prove it's present):** This will throw `NoSuchElementException` if the optional is empty.
    ```java
    Element lastNobleGas = max(Elements.NOBLE_GASES).get();
    ```
-   **Provide a default via a `Supplier`:** Use `orElseGet` if creating the default value is expensive. The `Supplier` is only invoked if the optional is empty.
-   **More advanced methods:** `filter`, `map`, `flatMap`, `ifPresent`, `or` (Java 9+), `ifPresentOrElse` (Java 9+).

The `isPresent()` method returns `true` if the optional contains a value. While it can be used, many uses can be more idiomatically replaced by the methods above.

**Example using `map` (preferred):**
```java
// Replaces a verbose isPresent()/get() check
System.out.println("Parent PID: " +
    ph.parent().map(h -> String.valueOf(h.pid())).orElse("N/A"));
```

To convert a `Stream<Optional<T>>` to a `Stream<T>`:
-   **Java 8:** `streamOfOptionals.filter(Optional::isPresent).map(Optional::get)`
-   **Java 9+:** `streamOfOptionals.flatMap(Optional::stream)`

---

## When to Return an `Optional`

-   **As a Rule:** Declare a method to return `Optional<T>` if it might not be able to return a result and clients **will have to perform special processing** if no result is returned.
-   **Performance:** Be aware that `Optional`s have a performance cost. They are objects that must be allocated and initialized. For performance-critical methods, returning a `null` or throwing an exception may be better. This can only be determined by careful measurement (Item 67).
-   **Primitive `Optional`s:** Returning an `Optional` of a boxed primitive type is prohibitively expensive (two levels of boxing). Use the primitive analogues `OptionalInt`, `OptionalLong`, and `OptionalDouble` instead.

---

## Inappropriate Uses of `Optional`

Most uses of `Optional` other than as a return value are suspect.
-   **Containers:** Container types, including collections, maps, streams, arrays, and other optionals, **should not be wrapped in optionals**. Instead of returning an empty `Optional<List<T>>`, simply return an empty `List<T>` (Item 54).
-   **Collection/Array/Map elements:** It is almost never appropriate to use an `optional` as a key, value, or element in a collection or array. For map values, it introduces ambiguity between a key being absent and a key being present but mapping to an empty optional.
-   **Instance Fields:** Storing an `Optional` in an instance field is often a "bad smell" and may suggest that a subclass is a better design. However, it can sometimes be justified, for example, in a class with many optional fields of primitive types where getters for these fields should return an optional.

---

## Conclusion

If you write a method that can't always return a value and it is important that users consider this possibility every time, you should probably return an `Optional`. Be aware of the performance consequences. You should rarely use an `Optional` in any other capacity than as a return value.