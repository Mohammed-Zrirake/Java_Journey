#CoreConcept #Java #Utility #Array #Sorting #Searching

>  The `java.util.Arrays` class is a powerful utility that provides a collection of `static` methods for common array operations like sorting, searching, comparing, and filling.

---

## 1. 🖌️ Filling an Array (`Arrays.fill()`)

> This method allows you to quickly assign a specific value to all or a portion of an array's elements.

### Syntax

```java
// Fills the entire array
Arrays.fill(array, value);

// Fills a specific range
Arrays.fill(array, startIndex, endIndex, value); // endIndex is exclusive
```

### 💡 Example

```java
String[] textArray = new String[5];
// textArray is initially: [null, null, null, null, null]

// Fill indices 2 and 3 (from 2 up to 4) with "aaa"
Arrays.fill(textArray, 2, 4, "aaa");

// textArray is now: [null, null, "aaa", "aaa", null]
```

---

## 2. 🔀 Sorting Arrays (`Arrays.sort()`)

> The `sort()` method sorts the elements of an array in place.

### Natural Order Sorting

By default, `sort()` arranges elements in their "natural" order.
-   **Numbers:** Ascending numerical order.
-   **Strings:** Ascending alphabetical order.
-   **Objects:** Requires the class to implement the [[Generics in Java|Comparable]] interface.

**💡 Example:**

```java
String[] names = {"Mary", "John", "Ann", "Tom"};
Arrays.sort(names);
// names is now: ["Ann", "John", "Mary", "Tom"]
```

### Custom Sorting with a `Comparator`

You can provide your own sorting logic by passing a `Comparator`. This is often done concisely using a **lambda expression**.

**💡 Example: Sorting by string length**

```java
String[] names = {"Mary", "John", "Ann", "Tom"};

// Use a lambda to define a Comparator that compares string lengths
Arrays.sort(names, (s1, s2) -> Integer.compare(s1.length(), s2.length()));

// names is now sorted by length: ["Ann", "Tom", "John", "Mary"]
```

---

## 3. 🔍 Searching Arrays (`Arrays.binarySearch()`)

> This method efficiently searches a **sorted** array for a specific element using the binary search algorithm and returns its index.

> [!danger] 🚨 Prerequisite: The array **MUST** be sorted first!
> If you run `binarySearch()` on an unsorted array, the result is unpredictable and will likely be incorrect.

### Syntax & Return Values

-   `int index = Arrays.binarySearch(array, key);`
-   **If found:** It returns the index of the element. If there are duplicate elements, the index returned is not guaranteed to be the first one.
-   **If not found:** It returns a **negative number**. This number is `(-(insertion point) - 1)`, which tells you where the element *would be* inserted to maintain the sorted order.

**💡 Example:**

```java
int[] sortedNumbers = {10, 20, 30, 40, 50};

int index1 = Arrays.binarySearch(sortedNumbers, 30); // returns 2
int index2 = Arrays.binarySearch(sortedNumbers, 25); // returns -3 (would be inserted at index 2)
```

---

## 4. 🤝 Comparing Arrays (`Arrays.equals()`)

> This method performs a deep, element-by-element comparison of two arrays to check if their contents are identical.

-   It checks that both arrays have the same length and that each corresponding pair of elements is equal.

> [!warning] `Arrays.equals()` vs. `==`
> - The `==` operator on arrays only checks if two reference variables point to the **exact same array object** in memory.
> - `Arrays.equals()` checks if two different array objects have the **same content**.

**💡 Example:**
```java
int[] arr1 = {1, 2, 3};
int[] arr2 = {1, 2, 3};
int[] arr3 = arr1;

boolean check1 = Arrays.equals(arr1, arr2); // true (contents are the same)
boolean check2 = (arr1 == arr2);             // false (different objects in memory)
boolean check3 = (arr1 == arr3);             // true (both reference the same object)
```