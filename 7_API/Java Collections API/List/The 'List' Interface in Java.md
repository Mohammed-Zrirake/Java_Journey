
>  The `List` interface represents an **ordered collection** of elements (a sequence) that is indexed by an `int`. Unlike Sets, Lists **allow duplicate elements**. The most common and versatile implementation is `java.util.ArrayList`.

---

## 1. 🏗️ Ways to Instantiate an `ArrayList`

There are several ways to create a `List`, each suited for different use cases.

### 1. Default No-Arg Constructor

> Creates an empty `ArrayList` with a default initial capacity (typically 10 elements). It will expand automatically as you add more elements.

```java
List<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
```

### 2. Constructor with Initial Capacity

> Creates an empty `ArrayList` with a specified initial capacity. This is a **performance optimization** to avoid the overhead of automatic resizing if you know roughly how many elements you will store.

```java
// Pre-allocates space for 1000 elements to avoid multiple resize operations.
List<Product> products = new ArrayList<>(1000); 
```

### 3. From Another Collection

> Creates a new `ArrayList` and populates it with all the elements from an existing collection (which can be any type of `Collection`, not just another `List`).

```java
Set<Integer> numberSet = Set.of(1, 2, 3);
List<Integer> numberList = new ArrayList<>(numberSet); // numberList now contains [1, 2, 3]
```

---

## 2. 💡 Special List Creation Methods from Utility Classes

### 4. `Arrays.asList()`: Fixed-Size List

> The `Arrays.asList(...)` factory method creates a special **fixed-size** list that is backed by the original array.

-   **Fixed-Size:** You **cannot** add or remove elements (`.add()` or `.remove()` will throw an `UnsupportedOperationException`).
-   **Mutable:** You **can** modify the existing elements using `.set()`.

```java
// Creates a fixed-size list. You can't add or remove from this list.
List<String> fixedList = Arrays.asList("Apple", "Banana", "Cherry");

// This is OK:
fixedList.set(0, "Apricot"); // Changes the first element

// This will throw an exception:
// fixedList.add("Date"); // UnsupportedOperationException
```

### 5. `List.of()`: Truly Immutable List (Java 9+)

> The `List.of(...)` factory method creates a **truly immutable** list. Once created, it can never be changed in any way.

-   **Immutable:** You **cannot** add, remove, or modify elements. Any attempt to do so will throw an `UnsupportedOperationException`.
-   **Safe:** This is the best way to create a list that you want to be a read-only constant.

```java
// Creates a completely unchangeable list.
List<String> immutableList = List.of("Apple", "Banana", "Cherry");

// BOTH of these will throw an exception:
// immutableList.set(0, "Apricot"); // UnsupportedOperationException
// immutableList.add("Date");       // UnsupportedOperationException
```

---

> [!summary] At-a-Glance Comparison of Creation Methods
>| Method | Resizable? | Mutable? | Use Case |
>| :--- | :---: | :---: | :--- |
>| **`new ArrayList<>()`** | ✅ Yes | ✅ Yes | The standard for general-purpose, dynamic lists. |
>| **`Arrays.asList()`** | ❌ No | ✅ Yes | When you need a list-view of an array that allows modification. |
>| **`List.of()`** | ❌ No | ❌ No | The best choice for creating safe, read-only constant lists. |