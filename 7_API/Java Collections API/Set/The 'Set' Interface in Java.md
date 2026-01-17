#CoreConcept #Java #DataStructures #Collections #Set #HashSet

>  The `Set` interface represents a collection that contains **no duplicate elements**. Its primary purpose is to model the mathematical concept of a set, ensuring uniqueness. The most common general-purpose implementation is `java.util.HashSet`.

---

> [!note] 📖 The Core Analogy: A Roster of Unique Attendees
> Think of a `List` as a sign-in sheet where people can sign their name multiple times. A `Set` is like the final, cleaned-up roster of unique attendees for an event. If "John Smith" signs in three times, his name will only appear **once** on the final roster.

---

## 1. 🏗️ Ways to Instantiate a `HashSet`

`HashSet` is the most common implementation of `Set`. It makes no guarantees about the iteration order of its elements and provides very fast performance for adding, removing, and checking for elements.

### 1. Default No-Arg Constructor

> Creates an empty `HashSet` with a default initial capacity (16 elements) and a default load factor (0.75).

```java
Set<String> names = new HashSet<>();
names.add("Alice");
names.add("Bob");
```

### 2. Constructor with Initial Capacity

> Creates an empty `HashSet` with a specified initial capacity. This is a **performance optimization** to avoid resizing if you know how many elements you'll store.

```java
// Pre-allocates space for 1000 elements.
Set<Product> products = new HashSet<>(1000); 
```

### 3. Constructor with Capacity and Load Factor

> Creates an empty `HashSet` with a specified initial capacity and load factor. The **load factor** is a number between 0.0 and 1.0 that determines how full the set can get before its capacity is automatically increased.

-   The default load factor is `0.75`, meaning the set will be resized when it is 75% full.

```java
// For advanced performance tuning.
Set<String> customSet = new HashSet<>(100, 0.8f); 
```

### 4. From Another Collection

> Creates a new `HashSet` and populates it with all the elements from an existing collection. **This is a very common and useful way to remove duplicates from a `List`.**

```java
List<String> namesWithDuplicates = List.of("Alice", "Bob", "Alice", "Charlie");
// The duplicate "Alice" will be automatically discarded.
Set<String> uniqueNames = new HashSet<>(namesWithDuplicates); 
// uniqueNames now contains {"Alice", "Bob", "Charlie"} (order not guaranteed)
```

### 5. `Set.of()`: Truly Immutable Set (Java 9+)

> The `Set.of(...)` factory method creates a **truly immutable** set. Once created, it can never be changed.

-   **Immutable:** You **cannot** add or remove elements. Any attempt will throw an `UnsupportedOperationException`.
-   **Safe:** This is the best way to create a read-only constant set.

```java
// Creates a completely unchangeable set.
Set<String> immutableSet = Set.of("Apple", "Banana", "Cherry");

// This will throw an exception:
// immutableSet.add("Date"); // UnsupportedOperationException
```