#Java #EffectiveJava #BestPractice #API_Design #Streams #Collections #Iterables

Prior to Java 8, methods returning a sequence of elements typically returned a `Collection`, `Set`, `List`, `Iterable`, or an array. In Java 8, `Stream` was added, complicating the choice of return type.

---

## The Problem: `Stream` vs. `Iterable`

`Stream` and `Iterable` represent two different ways of accessing a sequence of elements.
-   **`Stream`:** Designed for processing elements in a pipeline.
-   **`Iterable`:** Designed for iteration using a `for-each` loop.

If an API returns only a `Stream`, users who wish to iterate over the elements will be frustrated. The `Stream` interface contains the sole abstract method from the `Iterable` interface (`iterator()`), and its specification is compatible, but `Stream` does not extend `Iterable`. This prevents a `for-each` loop from being used directly on a `Stream`.

A workaround exists, but it is too noisy and opaque for practical use.
```java
// Hideous workaround to iterate over a stream
for (ProcessHandle ph : (Iterable<ProcessHandle>)
        ProcessHandle.allProcesses()::iterator) {
    // ...
}
```

A better workaround is to use an adapter method, though one is not provided by the JDK.
```java
// Adapter from Stream<E> to Iterable<E>
public static <E> Iterable<E> iterableOf(Stream<E> stream) {
    return stream::iterator;
}

// Client code using the adapter
for (ProcessHandle p : iterableOf(ProcessHandle.allProcesses())) {
    // ...
}
```

Conversely, a user who wants to use a stream pipeline will be frustrated by an API that returns only an `Iterable`. An adapter can also be written for this case.
```java
// Adapter from Iterable<E> to Stream<E>
public static <E> Stream<E> streamOf(Iterable<E> iterable) {
    return StreamSupport.stream(iterable.spliterator(), false);
}
```

## `Collection`: The Best of Both Worlds

When writing a public API that returns a sequence, you should provide for users who want to write stream pipelines as well as those who want to use `for-each` loops.

The `Collection` interface is a subtype of `Iterable` and has a `stream()` method, so it provides for both iteration and stream access. **Therefore, `Collection` or an appropriate subtype is generally the best return type for a public, sequence-returning method.**

Arrays also provide easy access to both iteration (via `for-each`) and stream access (via `Arrays.stream` or `Stream.of`).

-   If the sequence you're returning is small enough to fit in memory, you're probably best off returning a standard collection implementation like `ArrayList` or `HashSet`.
-   **Do not** store a large sequence in memory just to return it as a collection.

### Custom Collections
If a sequence is large but can be represented concisely, consider implementing a special-purpose `Collection`. For example, the power set of a set with `n` elements has 2<sup>n</sup> elements. Storing this in a standard collection is infeasible. However, a custom collection can be implemented with the help of `AbstractList`.

The `PowerSet` example demonstrates this by using the index of each element as a bit vector to represent the subsets.
```java
// Returns the power set of an input set as a custom collection
public class PowerSet {
    public static final <E> Collection<Set<E>> of(Set<E> s) {
        // ... implementation using AbstractList ...
    }
}
```
A disadvantage of returning a `Collection` is that its `size()` method returns an `int`, limiting the sequence length to `Integer.MAX_VALUE`.

### When `Collection` Isn't Feasible
If it isn't feasible to implement a `Collection` (perhaps because the contents aren't predetermined before iteration), return a `Stream` or `Iterable`, whichever feels more natural.

---

## Implementation Considerations

Sometimes the choice of return type is based on the ease of implementation. Consider a method that returns all contiguous sublists of an input list.
-   Storing all sublists in a standard collection is easy to write but requires quadratic memory.
-   Implementing a custom collection is tedious.
-   Implementing a `Stream` of all sublists is straightforward.

**Stream-based sublist implementation:**
```java
// Returns a stream of all the sublists of its input list
public class SubLists {
    public static <E> Stream<List<E>> of(List<E> list) {
        return IntStream.range(0, list.size())
            .mapToObj(start ->
                IntStream.rangeClosed(start + 1, list.size())
                    .mapToObj(end -> list.subList(start, end)))
            .flatMap(x -> x);
    }
}
```
While this implementation is fine, it requires some users to employ a `Stream`-to-`Iterable` adapter, which clutters client code and can be slower. A purpose-built `Collection` implementation would be more verbose to write but may offer better performance.

---

## Conclusion

When writing a method that returns a sequence of elements, remember that users may want to process them as a stream or iterate over them.
-   **If it’s feasible to return a `Collection`, do so.** If the elements are already in a collection or the sequence is small, return a standard collection like `ArrayList`. Otherwise, consider implementing a custom collection.
-   If it isn't feasible to return a `Collection`, return a `Stream` or `Iterable`, whichever seems more natural.
-   If, in a future Java release, the `Stream` interface is modified to extend `Iterable`, then you should feel free to return streams, as they will allow for both stream processing and iteration.