#CoreConcept #Java #ProgrammingFundamentals #DataStructures #Array

>  A multi-dimensional array in Java is an **array of arrays**. It allows you to store data in a grid-like structure, such as a matrix or a table, using multiple index values to access an element.

---

## 1. 📜 Declaration and Creation

You declare a multi-dimensional array using multiple sets of square brackets `[]`.

```java
// Declaration of a two-dimensional integer array
int[][] matrix;

// Declaration of a three-dimensional Product array
Product[][][] warehouseStock;
```

Creation is done with the `new` keyword, specifying the size of each dimension.

```java
// Create a 2x3 matrix (2 rows, 3 columns)
matrix = new int[2][3];
```

---

## 2. 🎯 Indexing and Access

You access elements by providing an index for each dimension. Like single-dimensional arrays, indexing is **zero-based**.

-   For a `2x3` array:
    -   First dimension (rows): indices `0` and `1`.
    -   Second dimension (columns): indices `0`, `1`, and `2`.

> [!note] 📖 The Analogy: A Spreadsheet or Matrix
> You can visualize a 2D array as a table with rows and columns.
> `matrix[row][column]`

**💡 Example: Accessing elements**
```java
int[][] matrix = new int[2][3];

// Set the element at row 0, column 1 to the value 5
matrix[0][1] = 5;

// Set the element at row 1, column 2 to the value 7
matrix[1][2] = 7;
```
**Visual Representation:**

| | Column 0 | Column 1 | Column 2 |
| :--- | :---: | :---: | :---: |
| **Row 0** | `0` | `5` | `0` |
| **Row 1** | `0` | `0` | `7` |

---

## 3.  jagged-arrays-non-rectangular-arrays

> A key feature of Java's multi-dimensional arrays is that they do **not** have to be perfectly rectangular. Since a 2D array is an "array of arrays," each inner array can have a different length. This is known as a **jagged array**.

**💡 Example: A jagged array**
```java
int[][] jaggedArray = new int[3][]; // Initialize only the first dimension

jaggedArray[0] = new int[4]; // The first row has 4 columns
jaggedArray[1] = new int[2]; // The second row has 2 columns
jaggedArray[2] = new int[5]; // The third row has 5 columns
```

**Visual Representation:**

| Row 0     | `0` | `0` | `0` | `0` |     |
| :-------- | :-: | :-: | :-: | :-: | :-: |
| **Row 1** | `0` | `0` |     |     |     |
| **Row 2** | `0` | `0` | `0` | `0` | `0` |

---
## 4. 📦 Storing Objects and Higher Dimensions

-   Multi-dimensional arrays can store object references just like single-dimensional arrays. Uninitialized elements will default to `null`.
-   You can declare arrays with more than two dimensions (e.g., `int[][][] cube = new int[3][4][5];`), but practical usage beyond three dimensions is rare due to increasing complexity.