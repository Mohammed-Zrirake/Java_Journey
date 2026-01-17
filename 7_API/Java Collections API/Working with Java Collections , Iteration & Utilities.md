#CoreConcept #Java #Collections #API #Iteration #DataStructures

>  This note covers the primary ways to iterate through collections (`for-each`, `Iterator`), the new `SequencedCollection` interface from Java 21 that standardizes ordered collections, and powerful utility methods for operations like converting to arrays, conditional removal, and sorting.

---

## 1. 🚶‍♂️ Iterating Through Collections

### The `Iterable` Interface

The `Iterable` interface is the root of the collection hierarchy. It defines the capability for a collection to be traversed, most commonly using the `for-each` loop. `List`, `Set`, and `Deque` all implement `Iterable`.

### Using the `for-each` Loop (Enhanced `for`)

This is the simplest and most common way to iterate through the elements of a collection.

```java
List<String> names = List.of("Alice", "Bob", "Charlie");
for (String name : names) {
    System.out.println(name);
}
```

### Using an `Iterator`

This is a more manual but sometimes more powerful way to step through a collection.
-   `hasNext()`: Returns `true` if there is another element.
-   `next()`: Retrieves the next element.
-   `remove()`: Removes the *last element returned by `next()`* from the underlying collection.

```java
Iterator<String> iterator = names.iterator();
while (iterator.hasNext()) {
    String name = iterator.next();
    if (name.equals("Bob")) {
        iterator.remove(); // Safely removes "Bob" during iteration
    }
}
```

### Iterating Through a `HashMap`

A `HashMap` is not directly iterable, but it provides three "collection views" that are:
1.  **Iterating over Keys:** `map.keySet()`
2.  **Iterating over Values:** `map.values()`
3.  **Iterating over Entries (Key-Value Pairs):** `map.entrySet()` (most efficient)

```java
Map<String, Integer> scores = Map.of("Alice", 95, "Bob", 88);

// Iterating over entries is the recommended approach
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

---

## 2. 🆕 Sequenced Collections (Java 21+)

> The `SequencedCollection` interface was introduced to provide a unified API for any collection that has a defined, predictable encounter order.

-   It promotes methods that were previously only on `Deque` (like `addFirst`, `getLast`) to a common interface, making them available on `List` and new sequenced sets/maps.
-   It introduces a powerful `reversed()` method to get a reverse-ordered view of the collection.

### `SequencedSet` and `SequencedMap`

-   **`SequencedSet`:** A `Set` that maintains insertion order (e.g., `LinkedHashSet`).
-   **`SequencedMap`:** A `Map` that maintains insertion order (e.g., `LinkedHashMap`).
-   **Backward Compatibility:** This is a non-breaking change. Old code using `Deque` or `NavigableMap` continues to work perfectly, as these classes now simply implement the new sequenced interfaces.

---

## 3. 🧰 Other Common Collection Operations

### Converting a Collection to an Array (`toArray()`)

Converts a collection into an array.

```java
List<String> list = List.of("A", "B", "C");

// The modern, recommended way
String[] array = list.toArray(String[]::new);
```

> [!tip] 💡 Array Size Note
> If you provide an array to `toArray()` that is too small, it will **ignore the provided array** and create a new one of the correct size.

### Conditional Removal (`removeIf()`)

This method accepts a `Predicate` (a function that returns a boolean) and removes all elements from the collection that match the condition.

```java
List<Integer> numbers = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));

// Remove all even numbers
numbers.removeIf(n -> n % 2 == 0); // numbers is now [1, 3, 5]
```

---

## 4. ✨ The `java.util.Collections` Utility Class

> [!danger] 🚨 `Collections` vs. `Collection`
> Do not confuse the `java.util.Collections` **class** (with an 's') with the `java.util.Collection` **interface**. The `Collections` class is a utility that provides static helper methods for operating on collections.

### Key `Collections` Methods
-   **`fill(List<?> list, T obj)`:** Replaces all elements in a list with a specific value.
-   **`sort(List<T> list)`:** Sorts a list in its natural order. The elements must implement `Comparable`.
-   **`sort(List<T> list, Comparator<? super T> c)`:** Sorts a list using a custom `Comparator`.
-   **`reverse(List<?> list)`:** Reverses the order of elements in a list.
-   **`shuffle(List<?> list)`:** Randomly shuffles the elements in a list.
-   **Search Operations:** Methods like `binarySearch()`, `max()`, and `min()` for finding elements.