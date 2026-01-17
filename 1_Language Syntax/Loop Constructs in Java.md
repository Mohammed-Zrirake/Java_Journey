#CoreConcept #Java #ProgrammingFundamentals #ControlFlow #Loops

>  Loops are fundamental control flow structures that allow you to execute a block of code repeatedly. Java provides several types of loops (`while`, `do-while`, `for`, `for-each`) and operators (`break`, `continue`) to manage the iteration process.

---

### 🏛️ Common Elements of a Loop
Most loops are built around three core components:
1.  **Iterator Declaration:** A variable used to track the progress of the loop (e.g., `int i = 0;`).
2.  **Termination Condition:** A boolean expression that determines when the loop should stop.
3.  **Iterator Modification:** An operation that changes the iterator, ensuring the loop makes progress towards its termination condition (e.g., `i++`).

---

## 1. 📜 Types of Loops

### `while` Loop
> The simplest loop. It executes a block of code **as long as** a specified condition remains `true`. The condition is checked *before* each iteration.

```java
int i = 0; // 1. Iterator Declaration
while (i < 10) { // 2. Termination Condition
    // Loop body
    System.out.println(i);
    i++; // 3. Iterator Modification
}
```

### `do-while` Loop
> Similar to a `while` loop, but the condition is checked *after* the loop body executes. This **guarantees that the loop body will run at least once**.

```java
int i = 10;
do {
    // This will print "10" even though the condition is initially false.
    System.out.println(i);
    i++;
} while (i < 10);
```

### `for` Loop
> A compact and readable loop that combines the iterator declaration, termination condition, and modification into a single line.

-   The three parts are separated by semicolons `;`, which act as position separators, not statement terminators.

```java
//     (1. Declaration; 2. Condition; 3. Modification)
for (int i = 0;       i < 10;        i++) {
    // Loop body
}
```

### `for-each` Loop (Enhanced `for` Loop)
> A simplified syntax for iterating over all elements of an **array or a Collection** without needing to manage an index manually.

```java
int[] values = {10, 20, 30};
for (int value : values) {
    System.out.println(value);
}
```

---

## 2. 🤯 Advanced `for` Loop Constructs

### Syntactic "Unusualities"
-   The sections within a `for` loop's parentheses are optional. If they are omitted, the loop can behave like a `while` loop, but the semicolons must remain.
    ```java
    int i = 0;
    for (; i < 10; ) { // Behaves like: while (i < 10)
        i++;
    }
    ```
### Complex `for` Loops
-   **Loop without a body:** The action can be placed in the modification step. The semicolon `;` signifies an empty loop body.

    ```java
    int sum = 0;
    for (int i = 0; i < 10; sum += i, i++); // sum is now 45
    ```
-   **Multiple Iterators:** You can declare and modify multiple iterators.

    ```java
    // This loop iterates diagonally through a 2D array
    for (int i = 0, j = 2; i < 3 && j >= 0; i++, j--) {
        // ... loop body ...
    }
    ```

### Nested Loops
Any loop type can be placed inside another. This is common for working with multi-dimensional data.

**💡 Example: Iterating a 2D array**
```java
char[][] ticTacToeBoard = {{'X', 'O', 'X'}, {'O', 'X', 'O'}, {'X', 'O', 'X'}};

// Using a classic nested for loop
for (int i = 0; i < ticTacToeBoard.length; i++) {
    for (int j = 0; j < ticTacToeBoard[i].length; j++) {
        System.out.print(ticTacToeBoard[i][j]);
    }
    System.out.println(); // Newline after each row
}

// Using a nested for-each loop (often cleaner)
for (char[] row : ticTacToeBoard) {
    for (char cell : row) {
        System.out.print(cell);
    }
    System.out.println();
}
```

---

## 3. 🛑 Controlling Loop Flow: `break` and `continue`

### `break`
> The `break` statement **terminates the innermost loop immediately**. Execution continues at the first statement *after* the loop block.

### `continue`
> The `continue` statement **skips the remainder of the current iteration** and proceeds to the next iteration of the loop.

### Labeled `break` and `continue`
For nested loops, you can use a **label** to control which loop is affected. A label is an identifier followed by a colon (`:`), placed before a loop.

**💡 Example: Matrix Search**
```java
outerLoop: // Label for the outer loop
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (board[i][j] == 'O') {
            continue; // Skips printing 'O', continues INNER loop
        }
        if (board[i][j] == 'WIN') {
            break outerLoop; // Terminates BOTH loops
        }
        System.out.print(board[i][j]);
    }
}
```
-   `continue;`: Skips only the current inner loop iteration.
-   `continue outerLoop;`: Skips the rest of the current **outer** loop iteration.
-   `break;`: Exits only the inner loop.
-   `break outerLoop;`: Exits both loops completely.

> [!tip] `break` is not `goto`
> A labeled `break` does not allow arbitrary jumps like a `goto` statement. It can only exit a labeled block, and execution will always resume at the statement immediately following that block.