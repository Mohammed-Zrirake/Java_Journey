#CoreConcept #Java #DataStructures #Collections #API #List #Set #Map

>  The Java Collections API is a sophisticated framework of **interfaces** and **classes** for storing and manipulating groups of objects. It provides powerful and flexible alternatives to [[⛓️ Arrays in Java|arrays]], with features like dynamic resizing, uniqueness, ordering, and different indexing methods.

---

## 1. ✅ Key Features of Collections

Collections offer significant advantages over simple arrays.

-   **Dynamic Resizing:** Collections can grow and shrink automatically as elements are added or removed.
-   **Alternative Indexing:** While some collections use integer indices, others (like `Map`) use custom objects as keys.
-   **Uniqueness Validation:** `Set` collections automatically prevent duplicate elements.
-   **Ordering Capabilities:** Some collections (`SortedSet`, `TreeMap`) maintain their elements in a specific, sorted order.
-   **Thread Safety:** The framework provides implementations that are safe for concurrent access in multi-threaded environments.
-   **Iteration:** All collections implement the `Iterable` interface, allowing for easy traversal with the `for-each` loop.

---

## 2. 🏛️ The Core Interfaces

The framework is built around a hierarchy of interfaces that define the "contract" for different types of collections.

| Interface | Key Purpose |
| :--- | :--- |
| `Iterable<E>` | The root interface. Guarantees the collection can be iterated over. |
| `Collection<E>` | The main collection interface. Defines methods for adding, removing, and checking elements. |
| **`List<E>`** | An ordered collection (a sequence) indexed by an `int`. Allows duplicate elements. |
| **`Set<E>`** | A collection that contains **no duplicate** elements. |
| `Queue<E>` | A collection designed for holding elements prior to processing, typically in a FIFO (First-In-First-Out) order. |
| **`Deque<E>`** | A "double-ended queue" that supports element insertion and removal at both ends (FIFO and LIFO). |
| **`Map<K,V>`** | An object that maps unique **keys** to **values**. Keys form a `Set`, but values can be duplicates. *Note: `Map` does not extend `Collection`.* |

### Modern Additions (Java 21+)

-   **`SequencedCollection<E>`:** An interface for any collection that has a defined, predictable encounter order.
-   **`SequencedSet<E>`:** A `Set` that maintains its elements in insertion order.
-   **`SequencedMap<K,V>`:** A `Map` that maintains its key-value pairs in insertion order.

---

## 3. 🏗️ Common Implementation Classes

These are the concrete classes you will instantiate and use most of the time.

| Interface | Common Implementation | Key Characteristics |
| :--- | :--- | :--- |
| **`List<E>`** | `ArrayList` | A resizable array. Fast random access by index. |
| | `LinkedList` | A doubly-linked list. Fast insertions and deletions in the middle. |
| **`Set<E>`** | `HashSet` | Stores unique elements with no guaranteed order. Very fast for `add`, `remove`, and `contains`. |
| | `TreeSet` | A `SortedSet`. Stores unique elements in a sorted order. |
| | `LinkedHashSet` | A `SequencedSet`. Stores unique elements in insertion order. |
| **`Deque<E>`** | `ArrayDeque` | A resizable array implementation of a double-ended queue. Fast and efficient. |
| **`Map<K,V>`** | `HashMap` | Stores key-value pairs with no guaranteed order. Very fast for `get` and `put`. |
| | `TreeMap` | A `SortedMap`. Stores key-value pairs sorted by key. |
| | `LinkedHashMap`| A `SequencedMap`. Stores key-value pairs in insertion order. |

---

## 4. 🗺️ The Collections Hierarchy

This diagram shows the relationship between the key interfaces.

```mermaid
graph TD
    A[Iterable] --> B(Collection);
    
    subgraph "Sequenced Collections (Java 21+)"
        direction LR
        S[SequencedCollection]
    end

    B --> S;
    S --> L(List);
    L --> AL(ArrayList);

    subgraph "Set Hierarchy"
        direction TB
        B --> SET(Set);
        SET --> SS(SortedSet);
        SS --> TS(TreeSet);
        SET -.-> HS(HashSet);
        S --> SSET(SequencedSet);
        SSET --> LHS(LinkedHashSet);
    end

    subgraph "Queue Hierarchy"
        direction TB
        B --> Q(Queue);
        Q --> DQ(Deque);
        S --> DQ;
        DQ --> AD(ArrayDeque);
    end
    
    subgraph "Map Hierarchy (Separate)"
        direction TB
        M(Map) --> HM(HashMap);
        M --> SM(SortedMap);
        SM --> TM(TreeMap);
        SMAP[SequencedMap] --> LHM(LinkedHashMap);
        M --> SMAP;
    end
```