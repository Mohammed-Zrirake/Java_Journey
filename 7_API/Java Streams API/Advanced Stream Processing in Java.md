#CoreConcept #Java #FunctionalProgramming #Streams #API #Lambda

>  This note provides a deep dive into the practical application of functional interfaces and advanced operations within the Java Streams API, covering reduction, collection, partitioning, and grouping.

---

## 1. 🧩 Functional Interfaces in Practice

While we've covered the basics of `Predicate`, `Function`, `Consumer`, and `Supplier`, their real power comes from their utility methods and specialized variants.

### Primitive Variants for Performance

To avoid the performance overhead of boxing and unboxing, the Streams API provides primitive-specific functional interfaces.

-   **Output Primitives (Object → primitive):** `ToIntFunction`, `ToLongFunction`, `ToDoubleFunction`.
-   **Input Primitives (primitive → boolean/Object):** `IntPredicate`, `LongFunction`.
-   **Primitive Consumers:** `IntConsumer`, `LongConsumer`.
-   **Primitive-to-Primitive Transformations:** `IntToLongFunction`, `IntToDoubleFunction`.
-   **Primitive Unary Operators:** `IntUnaryOperator`, `LongUnaryOperator`.

> [!tip] 💡 **Best Practice:** When working with streams of numbers, always use the primitive stream variants (`IntStream`, `LongStream`, `DoubleStream`) and their corresponding functional interfaces. Use `mapToInt`, `mapToLong`, or `mapToDouble` to convert an object stream to a primitive one.

### Bi-Argument Variants

These interfaces accept two arguments, making them perfect for operations on `Map` entries or pairs of elements.
-   **`BiPredicate<T, U>`:** `test(T t, U u)`
-   **`BiFunction<T, U, R>`:** `apply(T t, U u)`
-   **`BinaryOperator<T>`:** A special `BiFunction` where `T`, `U`, and `R` are all the same type.
-   **`BiConsumer<T, U>`:** `accept(T t, U u)`

**💡 Use Case: Iterating over a `Map`**
```java
Map<Product, Integer> stock = new HashMap<>();
// The forEach on a Map takes a BiConsumer
stock.forEach((product, quantity) -> {
    System.out.println(product.getName() + ": " + quantity);
});
```

### Chaining Functional Interfaces

-   **`Consumer.andThen(Consumer)`:** Chains two consumers sequentially.
-   **`Predicate.and(Predicate)`, `.or(Predicate)`, `.negate()`:** Combines predicates with logical AND, OR, and NOT.
-   **`Function.andThen(Function)`, `.compose(Function)`:** Chains two functions. `f.andThen(g)` means `f` runs first, then `g`. `f.compose(g)` means `g` runs first, then `f`.

---

## 2. 🛠️ Key Intermediate Operations

| Operation | Description |
| :--- | :--- |
| `distinct()` | Returns a stream consisting of the distinct elements (according to `equals()`). |
| `sorted()` | Sorts the stream according to natural order. |
| `sorted(Comparator)`| Sorts the stream using a custom comparator. |
| `skip(n)` | Discards the first `n` elements of the stream. |
| `limit(n)` | (Short-circuiting) Truncates the stream to be no longer than `n` elements. |
| `takeWhile(Predicate)`| (Short-circuiting) Returns elements as long as the predicate is true. |
| `dropWhile(Predicate)`| (Short-circuiting) Discards elements as long as the predicate is true, then returns the rest. |
| `flatMap(Function)`| Transforms each element into a stream of other elements and then flattens all resulting streams into one single stream. |

**💡 `flatMap` Example: Orders to Items**
```java
// List<Order> orders, where each Order has a List<Item>
Stream<Item> allItems = orders.stream() // Stream<Order>
    .flatMap(order -> order.getItems().stream()); // Stream<Item>
```

---

## 3. 🏁 Terminal Operations: Getting a Result

### Short-Circuiting Terminal Operations

These can produce a result without processing the entire stream, making them safe for infinite streams.
-   `anyMatch(Predicate)`: Stops when the first `true` is found.
-   `allMatch(Predicate)`: Stops when the first `false` is found.
-   `noneMatch(Predicate)`: Stops when the first `true` is found.
-   `findFirst()`: Returns the first element.
-   `findAny()`: Returns any element (optimized for parallelism).

### The `Optional` Object

> `findFirst()` and `findAny()`, as well as reduction operations like `min`, `max`, and `average`, return an `Optional`. This is a container object that may or may not contain a non-null value, forcing you to handle the case where the stream might be empty and preventing `NullPointerException`s.

### Aggregation Operations

These are special cases of reduction that return a single value.
-   `count()`: Returns the number of elements as a `long`.
-   `sum()`: (On primitive streams) Returns the sum.
-   `average()`: (On primitive streams) Returns an `OptionalDouble`.
-   `min()` / `max()`: Return an `Optional` containing the min/max element according to a `Comparator`.

---

## 4. 🔄 Reduction Operations (`reduce`)

> A **reduction** is a general-purpose operation that combines all elements of a stream into a single result. `sum`, `min`, `max`, and `count` are all specialized reductions.

### `reduce` Method Variants

1.  **`reduce(BinaryOperator<T> accumulator)`:**
    -   Combines elements sequentially.
    -   Returns an `Optional<T>` because the stream might be empty.
    ```java
    Optional<String> result = names.stream().reduce((s1, s2) -> s1 + ", " + s2);
    ```
2.  **`reduce(T identity, BinaryOperator<T> accumulator)`:**
    -   Uses an `identity` value as the starting point (and as the result for an empty stream).
    -   Returns a non-optional `T`.
    ```java
    String result = names.stream().reduce("", (s1, s2) -> s1.isEmpty() ? s2 : s1 + ", " + s2);
    ```
3.  **Three-parameter `reduce` (for parallelism):**
    -   Used by the parallel stream framework to combine results from different sub-streams.

---

## 5. 🧺 The `collect` Operation: Mutable Reduction

> The `collect` operation is a **mutable reduction**. Instead of creating a new value at each step, it accumulates elements into a mutable container (like an `ArrayList` or `StringBuilder`). This is often more efficient.

### `reduce` vs. `collect`

-   **`reduce`:** Creates immutable results at each step. Good for simple aggregations.
-   **`collect`:** Modifies a mutable container. Better for complex aggregations and parallel processing.

### The `Collectors` Utility Class

The `java.util.stream.Collectors` class provides a huge number of predefined `Collector` implementations.

#### Basic Collectors

-   `Collectors.toList()`, `Collectors.toSet()`
-   `Collectors.joining(delimiter)`: Joins stream elements into a single `String`.
-   `Collectors.summarizingDouble(ToDoubleFunction)`: Computes count, sum, min, average, and max in a single pass and returns a `DoubleSummaryStatistics` object.

#### Partitioning and Grouping

-   **`Collectors.partitioningBy(Predicate)`:** Divides a stream into a `Map<Boolean, List<T>>` with two groups: `true` and `false`.
-   **`Collectors.groupingBy(Function)`:** Groups stream elements into a `Map<K, List<V>>` based on a classification function. This is extremely powerful for categorization.

#### Advanced Downstream Collectors

`groupingBy` and `partitioningBy` can take a second "downstream" collector to perform a further reduction on each group.
-   **`flatMapping`:** Used within `groupingBy` to collect elements from nested collections into a single downstream collection.
-   **`filtering`:** (Java 9+) Used within `groupingBy` to filter elements *within* each group.
    -   This is different from a top-level `filter`. A top-level `filter` might remove a group entirely if it has no matching elements. `filtering` will keep the group but with an empty list of elements.
-   **`collectingAndThen`:** Applies a final transformation function to the result of a collector.
    -   `collectingAndThen(Collectors.toList(), Collections::unmodifiableList)`: Collects to a list, then wraps it in an unmodifiable view.