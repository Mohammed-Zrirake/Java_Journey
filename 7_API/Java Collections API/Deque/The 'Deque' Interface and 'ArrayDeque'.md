#CoreConcept #Java #DataStructures #Collections #Queue #Deque #Stack

>  A **Deque** (pronounced "deck") is a "Double-Ended Queue" that allows efficient insertion and removal of elements from **both ends**. The `java.util.ArrayDeque` class is the standard, high-performance implementation, making it perfect for use as both a **queue (FIFO)** and a **stack (LIFO)**.

---

## 1. 📜 Overview of `ArrayDeque`

`ArrayDeque` is a resizable, array-based implementation of the `Deque` interface.
-   It is generally **faster** than `LinkedList` for stack and queue operations.
-   It does **not** allow `null` elements.
-   It is not thread-safe.

### 🏗️ Constructors

```java
// Default initial capacity (typically 16)
Deque<E> deque = new ArrayDeque<>();

// With a specified initial capacity
Deque<E> deque = new ArrayDeque<>(32);

// From an existing collection
List<Integer> list = List.of(1, 2, 3);
Deque<Integer> deque = new ArrayDeque<>(list);
```

---

## 2. 🛠️ `ArrayDeque` Methods

`ArrayDeque` methods often come in two flavors: one that throws an exception on failure and another that returns a special value (`false` or `null`).

### A. ➕ Adding Elements

| Method | Description | Failure Behavior |
| :--- | :--- | :--- |
| `addFirst(E e)` | Adds an element to the front. | Throws `Exception` if full. |
| `offerFirst(E e)`| Adds an element to the front. | Returns `false` if full. |
| `addLast(E e)` | Adds an element to the end. | Throws `Exception` if full. |
| `offerLast(E e)` | Adds an element to the end. | Returns `false` if full. |

```java
Deque<Integer> deque = new ArrayDeque<>();
deque.addFirst(10);    // deque: [10]
deque.addLast(20);     // deque: [10, 20]
deque.offerFirst(5);   // deque: [5, 10, 20]
deque.offerLast(25);   // deque: [5, 10, 20, 25]
```

### B. ➖ Removing Elements

| Method | Description | Failure Behavior |
| :--- | :--- | :--- |
| `removeFirst()`| Removes and returns the first element. | Throws `NoSuchElementException` if empty. |
| `pollFirst()` | Removes and returns the first element. | Returns `null` if empty. |
| `removeLast()` | Removes and returns the last element. | Throws `NoSuchElementException` if empty. |
| `pollLast()` | Removes and returns the last element. | Returns `null` if empty. |

### C. 📥 Retrieving Elements (Without Removal)

| Method | Description | Failure Behavior |
| :--- | :--- | :--- |
| `getFirst()` | Retrieves the first element. | Throws `NoSuchElementException` if empty. |
| `peekFirst()`| Retrieves the first element. | Returns `null` if empty. |
| `getLast()` | Retrieves the last element. | Throws `NoSuchElementException` if empty. |
| `peekLast()` | Retrieves the last element. | Returns `null` if empty. |

### D. 🥞 Using `ArrayDeque` as a Stack (LIFO)

The `Deque` interface includes methods that directly map to traditional stack operations.

| Stack Method | Equivalent `Deque` Method | Description |
| :--- | :--- | :--- |
| `push(E e)` | `addFirst(E e)` | Pushes an element onto the top of the stack. |
| `pop()` | `removeFirst()` | Removes and returns the element from the top of the stack. |
| `peek()` | `peekFirst()` | Retrieves, but does not remove, the element from the top. |

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(100);
stack.push(200); // stack: [200, 100]
System.out.println(stack.pop()); // Prints 200. stack is now [100]
```

### E. 🧰 Other Utility Methods

| Method | Description |
| :--- | :--- |
| `size()` | Returns the number of elements. |
| `isEmpty()` | Checks if the deque is empty. |
| `contains(Object o)`| Checks if the deque contains the specified element. |
| `clear()` | Removes all elements. |
| `iterator()` | Returns an iterator from **front to back**. |
| `descendingIterator()`| Returns an iterator from **back to front**. |

---

## 3. 🤔 Why and When to Use `ArrayDeque`

-   ✅ **Faster than `LinkedList`:** It's array-based, which avoids the overhead of node creation and garbage collection, leading to better performance for queue and stack operations.
-   ✅ **No Capacity Limit:** It grows automatically when needed.
-   ✅ **Versatile:** It supports both Stack (LIFO) and Queue (FIFO) functionalities in a single, efficient class.

### Performance Comparison
| Operation | `ArrayDeque` | `LinkedList` |
| :--- | :---: | :---: |
| **Add/remove at ends**| Amortized O(1) | O(1) |
| **Get at ends** | O(1) | O(1) |
| **Iteration** | Faster (cache-friendly) | Slower (pointer chasing) |

**Use `ArrayDeque` when:**

-   You need a Stack. `ArrayDeque` is the recommended implementation over the legacy `Stack` class.
-   You need a Queue and performance is important.
-   You do not need to store `null` elements.

---

## 4. 💡 Example Use Case: Palindrome Checker

A `Deque` is perfect for checking for palindromes. You can add all characters and then remove from both ends simultaneously, comparing them as you go.

```java
public static boolean isPalindrome(String str) {
    Deque<Character> deque = new ArrayDeque<>();
    String cleanStr = str.toLowerCase().replaceAll("[^a-z0-9]", "");
    for (char c : cleanStr.toCharArray()) {
        deque.addLast(c);
    }
    while (deque.size() > 1) {
        if (!deque.removeFirst().equals(deque.removeLast())) {
            return false;
        }
    }
    return true;
}
```