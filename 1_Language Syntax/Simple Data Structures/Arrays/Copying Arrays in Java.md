#CoreConcept #Java #ProgrammingFundamentals #Array #Utility

>  Since [[⛓️ Arrays in Java|arrays]] have a fixed size, you cannot resize them. Instead, you create a new, larger (or smaller) array and copy the elements from the old one into it. Java provides several utility methods for this, primarily `System.arraycopy()` and the `Arrays.copyOf()` family.

---

## 1. ⚙️ `System.arraycopy()`

> This is a low-level, high-performance, native method for copying a range of elements from a source array to a destination array.
### Syntax

```java
System.arraycopy(sourceArray, sourceStartIndex,
                 destinationArray, destStartIndex,
                 numberOfElements);
```
-   `sourceArray`: The array to copy **from**.
-   `sourceStartIndex`: The starting index in the source array.
-   `destinationArray`: The array to copy **to**.
-   `destStartIndex`: The starting index in the destination array.
-   `numberOfElements`: The number of elements to copy.

### 💡 Example

```java
// Source array
char[] source = {'a', 'c', 'm', 'e'};

// Destination array (must already be created)
char[] destination = {'p', 'r', 'o', 'j', 'e', 'c', 't'};
// Current state: ['p', 'r', 'o', 'j', 'e', 'c', 't']

// Copy 2 elements from 'source' starting at index 2 ('m', 'e')
// into 'destination' starting at index 3.
System.arraycopy(source, 2, destination, 3, 2);

// Final state: ['p', 'r', 'o', 'm', 'e', 'c', 't']
// The elements 'm' and 'e' have overwritten 'j' and the original 'e'.
```

> [!warning] 🚨 Important Considerations
> - The destination array must already exist and be large enough to hold the copied elements at the specified position.
> - This method does **not** create a new array for you.

---

## 2. 🛠️ `Arrays.copyOf()` and `Arrays.copyOfRange()`

> These are more modern, convenient, and readable methods found in the `java.util.Arrays` utility class. They **create and return a new array** for you, making them generally easier and safer to use.

### `Arrays.copyOf()`

> Creates a new array of a specified length and copies elements from the source into it.

-   **Syntax:** `Arrays.copyOf(sourceArray, newLength);`
-   **Behavior:**
    -   If `newLength` is **larger** than the source, the new array is padded with default values (`0`, `null`, `false`).
    -   If `newLength` is **smaller** than the source, the copy is truncated.

**💡 Example: Resizing an array**

```java
int[] original = {1, 2, 3};

// Create a larger copy
int[] expanded = Arrays.copyOf(original, 5);
// expanded is now: [1, 2, 3, 0, 0]

// Create a smaller copy
int[] truncated = Arrays.copyOf(original, 2);
// truncated is now: [1, 2]
```

### `Arrays.copyOfRange()`

> Copies a specific sub-sequence (a "range") from the source array into a new array.

-   **Syntax:** `Arrays.copyOfRange(sourceArray, startIndex, endIndex);`
-   The range includes the `startIndex` (inclusive) and goes up to the `endIndex` (**exclusive**).

**💡 Example: Extracting a slice**
```java
char[] letters = {'a', 'b', 'c', 'd', 'e', 'f'};

// Copy elements from index 2 ('c') up to (but not including) index 5 ('f')
char[] middle = Arrays.copyOfRange(letters, 2, 5);
// middle is a new array: ['c', 'd', 'e']
```

---

> [!summary] Which Method to Use?
>| Method | Creates New Array? | Use Case |
>| :--- | :---: | :--- |
>| **`System.arraycopy()`** | ❌ No | High-performance copying into a pre-existing array. |
>| **`Arrays.copyOf()`** | ✅ Yes | The standard way to "resize" or create a full copy of an array. |
>| **`Arrays.copyOfRange()`**| ✅ Yes | The standard way to extract a "slice" or sub-array. |