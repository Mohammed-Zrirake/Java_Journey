#CoreConcept #Java #DataStructures #Collections #Map #HashMap

>  A `HashMap` is a powerful data structure that stores data in **key-value pairs**. It uses a hashing mechanism to provide extremely fast (**average O(1) time complexity**) insertion, deletion, and retrieval of elements based on their key.

---

## 1. 📜 Overview of `HashMap`

-   Stores unique keys mapped to values.
-   Uses the `hashCode()` of keys for fast lookup.
-   Allows **one `null` key** and multiple `null` values.
-   **Not synchronized** (not thread-safe by default).
-   **Does not** maintain any order. For insertion order, use `LinkedHashMap`. For sorted order, use `TreeMap`.

### 🏗️ Constructors

```java
// Default capacity (16) and load factor (0.75)
Map<K, V> map = new HashMap<>();

// With a specified initial capacity
Map<K, V> map = new HashMap<>(32);

// With a specified capacity and load factor
Map<K, V> map = new HashMap<>(32, 0.8f);

// From an existing Map
Map<K, V> anotherMap = new HashMap<>(existingMap);
```

---

## 2. 🛠️ `HashMap` Methods

### A. ➕ Adding and Updating Elements

| Method | Description |
| :--- | :--- |
| `put(K key, V value)` | Inserts a key-value pair. If the key already exists, **it updates the value** and returns the old value. |
| `putIfAbsent(K key, V value)`| Inserts the key-value pair only if the key is not already present. |
| `putAll(Map m)` | Copies all key-value pairs from another map into this one. |

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "Apple");
map.put(2, "Banana");
map.put(1, "Avocado"); // Updates the value for key 1
// map is now: {1=Avocado, 2=Banana}
```

### B. 📥 Retrieving Elements

| Method | Description |
| :--- | :--- |
| `get(K key)` | Returns the value for the given key, or `null` if the key is not found. |
| `getOrDefault(K key, V defaultValue)`| Returns the value for the key if it exists, otherwise returns the specified `defaultValue`. |

### C. ➖ Removing Elements

| Method | Description |
| :--- | :--- |
| `remove(K key)` | Removes the key-value pair for the specified key. |
| `remove(K key, V value)`| Removes the entry only if the key is currently mapped to the specified value. |

### D. ❓ Checking for Presence

| Method | Description |
| :--- | :--- |
| `containsKey(K key)` | Returns `true` if the map contains a mapping for the specified key. (Fast, O(1)) |
| `containsValue(V value)`| Returns `true` if the map maps one or more keys to the specified value. (Slow, O(n)) |

---

## 3. 🚶‍♂️ Iterating Through a `HashMap`

### Using `entrySet()` (Recommended)
This is the most efficient way to iterate over both keys and values.
```java
for (Map.Entry<Integer, String> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

### Using `forEach()` (Java 8+)
A more modern and concise functional approach.

```java
map.forEach((key, value) -> System.out.println(key + " -> " + value));
```

### Other Utility Methods
| Method | Description |
| :--- | :--- |
| `size()` | Returns the number of key-value pairs. |
| `isEmpty()` | Checks if the map is empty. |
| `clear()` | Removes all mappings. |
| `keySet()` | Returns a `Set` view of all the keys in the map. |
| `values()` | Returns a `Collection` view of all the values in the map. |
| `entrySet()`| Returns a `Set` view of all the key-value `Map.Entry` pairs. |

---

## 4. 🚀 Performance of `HashMap`
`HashMap` provides constant-time performance for its basic operations, assuming a good hash function.

| Operation | Average Time Complexity | Worst-Case Time Complexity |
| :--- | :---: | :---: |
| `put` (Insert) | **O(1)** | O(n) |
| `get` (Retrieve) | **O(1)** | O(n) |
| `remove` (Delete) | **O(1)** | O(n) |

> [!warning] 🚨 Hash Collisions
> The worst-case `O(n)` complexity occurs when many different keys produce the same hash code (a "hash collision"). This forces the `HashMap` to store these entries in a list or tree, and it must search through them linearly. A well-distributed hash function (like those in `String` and `Integer`) makes this rare.

---

## 5. 💡 Use Case: Word Frequency Counter

A `HashMap` is perfect for counting occurrences of items.

```java
public class WordCounter {
    public static void main(String[] args) {
        String text = "apple banana apple orange banana apple";
        Map<String, Integer> wordCount = new HashMap<>();
        for (String word : text.split(" ")) {
            wordCount.put(word, wordCount.getOrDefault(word, 0) + 1);
        }
        System.out.println(wordCount); // {apple=3, banana=2, orange=1}
    }
}
```

---

## 6. 🤔 `HashMap` vs. Other `Map` Implementations

| Feature | `HashMap` | `LinkedHashMap` | `TreeMap` |
| :--- | :--- | :--- | :--- |
| **Ordering** | None | Insertion Order | Natural Sorted Order (by key) |
| **Performance**| **O(1)** average | O(1) average | O(log n) |
| **Null Keys?** | ✅ One | ✅ One | ❌ No |
| **Best For** | Fast lookups, no order needed | Caches (LRU), ordered iteration | Sorted maps, range queries |