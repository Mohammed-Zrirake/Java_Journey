#CoreConcept #Java #ProgrammingFundamentals #Binary #Bitwise

>  Java represents all whole numbers (`byte`, `short`, `int`, `long`) as **signed** values using a system called **two's complement**. This allows for efficient low-level arithmetic and provides a set of **bitwise operators** (`&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`) for direct manipulation of the underlying bits.

---

## 1. 🔢 Two's Complement: How Java Represents Numbers

-   All of Java's integer types are **signed**, meaning they can be positive, negative, or zero.
-   The value `0` is represented by an all-zero sequence of bits (e.g., `00000000` for a `byte`).
-   **Positive numbers** are represented in standard binary, counting up from 0. The most significant bit (the leftmost one) is `0`.
    -   The largest positive number is `0` followed by all `1`s. (e.g., `01111111` is `127` for a `byte`).
-   **Negative numbers** are where two's complement comes in. The most significant bit is `1`.
    -   `-1` is represented by all `1`s (e.g., `11111111` for a `byte`).
    -   The numbers decrease from there as you move towards the most negative value.

### 🔄 Bit Flipping and Changing Sign
To change the sign of a number in two's complement, you follow two steps:
1.  **Invert all the bits** (change `0`s to `1`s and `1`s to `0`s).
2.  **Add 1** to the result.

The **bitwise complement operator (`~`)** performs only the first step (bit inversion).
-   `~x` is equivalent to `(-x) - 1`.
-   **Example:** `~2` (`...0010`) results in `...1101`, which is `-3`. Applying the complement to `-3` gives `2`.

---

## 2. 🔀 Bitwise Logical Operations
These operators perform logical operations on each pair of corresponding bits in two numbers.

-   **AND (`&`):** The result bit is `1` only if **both** input bits are `1`.
    ```
      1010  (10)
    & 1100  (12)
    ------
      1000  (8)
    ```
-   **OR (`|`):** The result bit is `1` if **at least one** of the input bits is `1`.
    ```
      1010  (10)
    | 1100  (12)
    ------
      1110  (14)
    ```
-   **XOR (`^`):** (Exclusive OR) The result bit is `1` only if the input bits are **different**.
    ```
      1010  (10)
    ^ 1100  (12)
    ------
      0110  (6)
    ```

---

## 3. ⏩ Bitwise Shift Operations
These operators move all the bits in a number to the left or right.

-   **Left Shift (`<<`):**
    -   Moves all bits to the left by a specified number of positions.
    -   Fills the new positions on the right with `0`s.
    -   `x << n` is equivalent to multiplying `x` by 2<sup>n</sup>.

-   **Signed Right Shift (`>>`):**
    -   Moves all bits to the right.
    -   Fills the new positions on the left with the original **sign bit** (`0` for positive, `1` for negative). This preserves the number's sign.
    -   `x >> n` is equivalent to dividing `x` by 2<sup>n</sup>.

-   **Unsigned Right Shift (`>>>`):**
    -   Moves all bits to the right.
    -   **Always** fills the new positions on the left with `0`s, regardless of the sign.
    -   This can cause a negative number to become a large positive number.

---

## 💡 Use Cases of Bitwise Operations
While not common in typical business application code, bitwise operations are critical in performance-sensitive and low-level domains:
-   **Cryptography:** Performing encryption and decryption algorithms.
-   **Graphics Processing:** Manipulating colors, pixels, and masks.
-   **Network Programming:** Packing and unpacking data in network packets.
-   **Low-level System Operations:** Working with permissions (like in Linux file permissions), hardware registers, or embedded systems.
-   **Performance Optimization:** As a faster alternative to multiplication/division by powers of 2.