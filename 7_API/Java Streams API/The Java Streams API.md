#CoreConcept #Java #FunctionalProgramming #Streams #API

>  A **Stream** is a sequence of elements that supports powerful, functional-style operations for processing data. Streams allow you to write concise, readable, and efficient code for filtering, transforming, and collecting data from a source.

---

## 1. 📜 Core Characteristics of Streams

-   **Immutable Flow:** A stream is a flow of elements from a source. The source itself is **never modified**. Intermediate operations produce a new stream.
-   **Single-Use:** Once an element has been processed by a terminal operation, the stream is considered "consumed" and cannot be reused.
-   **Chained Pipeline:** You process streams by creating a **pipeline** of operations. This is a common use of [[🔗 Method Chaining in Java|method chaining]].
-   **Lazy Evaluation:** Intermediate operations are **lazy**. They don't actually do any work until a terminal operation is invoked.
-   **Short-Circuiting:** Some operations can stop processing early if the final result is determined before all elements have been traversed. This allows streams to safely process infinite data sources.
-   **Sequential or Parallel:** Streams can be processed sequentially (on a single thread, the default) or in parallel (on multiple threads) by simply calling `.parallelStream()`.

---

## 2. 🏗️ Structure and Sources of Streams

### The `Stream` Hierarchy

-   `BaseStream`: The top-level interface defining core behaviors like `.sequential()` and `.parallel()`.
-   `Stream<T>`: The generic stream for processing objects.
-   **Primitive Variants:** `IntStream`, `LongStream`, and `DoubleStream` are specialized streams for working with primitive types. They are much more efficient as they avoid the performance overhead of [[🎁 Wrapper Classes for Primitives in Java|boxing and unboxing]].

### Creating a Stream

You can create a stream from various sources:
-   **From a Collection:**
    ```java
    List<Product> products = new ArrayList<>();
    Stream<Product> productStream = products.stream(); // or .parallelStream()
    ```
-   **From an Array:**
    ```java
    String[] names = {"Alice", "Bob"};
    Stream<String> nameStream = Arrays.stream(names);
    ```
-   **From Static Factory Methods:**
    ```java
    Stream<String> singleElement = Stream.of("one");
    IntStream range = IntStream.range(1, 10); // Numbers 1 through 9
    ```

---

## 3. 🛠️ Stream Operations: The Pipeline

A stream pipeline consists of a source, zero or more intermediate operations, and a terminal operation.

### Intermediate Operations

> These are operations that transform a stream into another stream. They are always lazy.

-   **`filter(Predicate<T> predicate)`:** Selects elements that match a condition.
-   **`map(Function<T, R> mapper)`:** Transforms each element into a new element (potentially of a different type).
-   **`sorted()` / `sorted(Comparator<T> comparator)`:** Sorts the elements.
-   **`peek(Consumer<T> action)`:** Performs an action on each element as it flows through (useful for debugging).
-   **`distinct()`:** Removes duplicate elements.
-   **`limit(long maxSize)`:** (Short-circuiting) Truncates the stream to be no longer than `maxSize`.
-   **`takeWhile(Predicate<T> predicate)`:** (Short-circuiting) Returns elements as long as the predicate is true, then stops.

### Terminal Operations

> These are operations that trigger the processing of the stream pipeline and produce a result or a side-effect.

-   **`forEach(Consumer<T> action)`:** Performs an action for each element.
-   **`collect(Collector<T, A, R> collector)`:** Gathers the stream elements into a collection, like a `List`, `Set`, or `Map`. (e.g., `Collectors.toList()`).
-   **`reduce(...)`:** Combines the stream elements into a single summary value.
-   **`sum()`, `average()`, `count()`, `min()`, `max()`:** Common aggregation operations.
-   **`anyMatch()`, `allMatch()`, `noneMatch()`:** (Short-circuiting) Check if elements match a predicate.

---

## 4. 🧩 Functional Interfaces in Streams

The power of streams comes from passing behavior into the operations using [[🚀 Lambda Expressions in Java|lambda expressions]], which implement these key functional interfaces.

1.  **`Predicate<T>`:** `(T t) -> boolean`
    -   **Used for:** Filtering and matching (`filter`, `anyMatch`, `takeWhile`).
2.  **`Function<T, R>`:** `(T t) -> R`
    -   **Used for:** Transformation (`map`).
    -   `UnaryOperator<T>` is a special case where `T` and `R` are the same type.
3.  **`Consumer<T>`:** `(T t) -> void`
    -   **Used for:** Performing an action on an element (`forEach`, `peek`).
4.  **`Supplier<T>`:** `() -> T`
    -   **Used for:** Generating elements for a stream (`Stream.generate`).

---

## 5. 💡 Example Pipelines

**Processing a List of Products:**
```java
List<Product> products = // ... list of products

double totalCostOfDiscountedFood = products.stream() // 1. Create stream
    .filter(p -> p.getCategory().equals("FOOD"))       // 2. Intermediate: filter for food
    .filter(p -> p.isDiscounted())                     // 3. Intermediate: filter for discounted
    .mapToDouble(Product::getPrice)                    // 4. Intermediate: map to a DoubleStream of prices
    .sum();                                            // 5. Terminal: calculate the sum
```

**Generating Random Numbers:**
```java
// Create an infinite stream of random ints between 1 and 10
IntStream randomInts = new Random().ints(1, 11);

int sumUntilThree = randomInts
    .takeWhile(n -> n != 3) // Intermediate (short-circuiting): take numbers until we see a 3
    .sum();                 // Terminal: sum the numbers that were taken
```