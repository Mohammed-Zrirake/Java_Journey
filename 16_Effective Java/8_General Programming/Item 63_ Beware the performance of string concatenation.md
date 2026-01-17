#Java #EffectiveJava #BestPractice #Performance #Strings #StringBuilder

The string concatenation operator (`+`) is a convenient way to combine a few strings into one. It is fine for generating a single line of output or constructing the string representation of a small, fixed-size object.

However, **it does not scale.** Using the string concatenation operator repeatedly to concatenate *n* strings requires time quadratic in *n* (O(n²)). This is a consequence of the fact that strings are immutable (Item 17). When two strings are concatenated, the contents of both are copied to create a new string.

---

## The Problem: Concatenation in a Loop

Consider a method that constructs the string representation of a billing statement by repeatedly concatenating a line for each item.

**Inappropriate use of string concatenation - Performs poorly!**
```java
public String statement() {
    String result = "";
    for (int i = 0; i < numItems(); i++)
        result += lineForItem(i); // String concatenation in a loop
    return result;
}
```
This method performs abysmally if the number of items is large.

---

## The Solution: `StringBuilder`

To achieve acceptable performance, use a `StringBuilder` in place of a `String` to store the statement under construction.

**Correct Use of `StringBuilder`:**
```java
public String statement() {
    StringBuilder b = new StringBuilder(numItems() * LINE_WIDTH);
    for (int i = 0; i < numItems(); i++)
        b.append(lineForItem(i));
    return b.toString();
}
```
A lot of work has gone into making string concatenation faster since Java 6, but the performance difference between these two methods is still dramatic.

-   If `numItems()` is 100 and `lineForItem()` returns an 80-character string, the `StringBuilder` version runs **6.5 times faster**.
-   Because the first method is quadratic and the second is linear, the performance difference gets much larger as the number of items grows.
-   The improved method preallocates a `StringBuilder` large enough to hold the entire result, eliminating the need for automatic growth. Even without this preallocation, it is still **5.5 times faster** than the first method.

---

## Conclusion

The moral is simple: **Don’t use the string concatenation operator to combine more than a few strings unless performance is irrelevant.**

Use `StringBuilder`’s `append` method instead. Alternatively, consider using a character array or processing the strings one at a time instead of combining them.