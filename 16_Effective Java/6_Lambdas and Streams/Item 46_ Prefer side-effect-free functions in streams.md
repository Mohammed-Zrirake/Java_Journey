#Java #EffectiveJava #BestPractice #Streams #FunctionalProgramming #SideEffects

Streams isn't just an API; it's a paradigm based on functional programming. To obtain the expressiveness, speed, and potential for parallelization that streams offer, you must adopt the paradigm as well as the API.

The most important part of the streams paradigm is to structure your computation as a sequence of transformations where the result of each stage is as close as possible to a **pure function** of the result of the previous stage. A pure function's result depends only on its input; it does not depend on any mutable state, nor does it update any state.

To achieve this, any function objects (lambdas, method references) that you pass into stream operations, both intermediate and terminal, should be **free of side-effects**.

---

## The "forEach" Anti-Pattern

A common mistake is to use the `forEach` terminal operation to perform a computation that mutates external state. This is iterative code masquerading as streams code.

**Incorrect - Using streams but not the paradigm:**
```java
// Uses the streams API but not the paradigm--Don't do this!
Map<String, Long> freq = new HashMap<>();
try (Stream<String> words = new Scanner(file).tokens()) {
    words.forEach(word -> {
        freq.merge(word.toLowerCase(), 1L, Long::sum);
    });
}
```
This code does all its work in a terminal `forEach` operation, using a lambda that mutates an external `Map`. It derives no benefits from the streams API and is less readable and maintainable than the corresponding iterative code.

> [!danger] Code Smell
> A `forEach` operation that does anything more than present the result of a stream computation is a "bad smell." The `forEach` operation is explicitly iterative and is not amenable to parallelization.

The `forEach` operation should be used **only to report the result** of a stream computation, not to perform the computation itself.

**Correct - Proper use of streams with a collector:**
```java
// Proper use of streams to initialize a frequency table
Map<String, Long> freq;
try (Stream<String> words = new Scanner(file).tokens()) {
    freq = words
        .collect(groupingBy(String::toLowerCase, counting()));
}
```
This version is shorter, clearer, and makes proper use of the streams API by using a **collector**.

---

## Understanding Collectors

A **collector** encapsulates a reduction strategy, which means combining the elements of a stream into a single object, typically a collection. To use streams properly, you must learn about collectors. It is customary and wise to statically import all members of `java.util.stream.Collectors`.

### Collecting into Collections
These are the most straightforward collectors:
-   `toList()`: Collects elements into a `List`.
-   `toSet()`: Collects elements into a `Set`.
-   `toCollection(collectionFactory)`: Collects elements into a programmer-specified collection type.

**Example:**
```java
// Pipeline to get a top-ten list of words from a frequency table
List<String> topTen = freq.keySet().stream()
    .sorted(comparing(freq::get).reversed())
    .limit(10)
    .collect(toList());
```

### Collecting into Maps
Collecting into maps is more complex as it involves mapping stream elements to keys and values, and handling potential key collisions.

-   **`toMap(keyMapper, valueMapper)`:** Perfect if each stream element maps to a unique key. If multiple elements map to the same key, it will throw an `IllegalStateException`.
    ```java
    // Example: map from an enum's string representation to the enum itself
    private static final Map<String, Operation> stringToEnum =
        Stream.of(values()).collect(toMap(Object::toString, e -> e));
    ```

-   **`toMap(keyMapper, valueMapper, mergeFunction)`:** Provides a `mergeFunction` (a `BinaryOperator<V>`) to handle key collisions.
    -   Example merge function for a last-write-wins policy: `(v1, v2) -> v2`.
    -   Example for finding the "best" value for a key:
        ```java
        // Map from recording artist to their best-selling album
        Map<Artist, Album> topHits = albums.collect(
            toMap(Album::artist, a -> a, maxBy(comparing(Album::sales))));
        ```

-   **`toMap(keyMapper, valueMapper, mergeFunction, mapFactory)`:** Takes a fourth argument to specify a particular map implementation (e.g., `EnumMap`, `TreeMap`).

### Grouping with `groupingBy`
The `groupingBy` method returns collectors that produce maps, grouping elements based on a **classifier function**.

-   **`groupingBy(classifier)`:** The simplest version. The classifier function takes an element and returns its category (the map key). The map values are `List`s of all elements in that category.
    ```java
    words.collect(groupingBy(word -> alphabetize(word)))
    ```

-   **`groupingBy(classifier, downstreamCollector)`:** Allows you to specify a **downstream collector** to produce values other than `List`.
    -   `toSet()`: Creates a map whose values are `Set`s.
    -   `counting()`: Creates a map that associates each category with the number of elements in it.
        ```java
        Map<String, Long> freq = words.collect(groupingBy(String::toLowerCase, counting()));
        ```

-   **`groupingBy(classifier, mapFactory, downstreamCollector)`:** The three-argument version gives you control over the containing map as well as the contained collections.

There is also `partitioningBy`, a relative of `groupingBy` that takes a `Predicate` and returns a `Map<Boolean, ...>`.

### Other Collectors
-   **`minBy(comparator)`** and **`maxBy(comparator)`:** Return the minimum or maximum element in the stream.
-   **`joining(...)`:** Operates on streams of `CharSequence`. In its parameterless form, it concatenates elements. Overloaded forms take a delimiter, and a prefix/suffix.

---

## Conclusion

The essence of programming stream pipelines is **side-effect-free function objects**. The terminal operation `forEach` should only be used to report the result of a computation, not to perform it. To use streams properly, you must become familiar with collectors. The most important collector factories are `toList`, `toSet`, `toMap`, `groupingBy`, and `joining`.