#Java #EffectiveJava #BestPractice #Enums

All enums have an `ordinal()` method, which returns the zero-based numerical position of each enum constant in its type. You may be tempted to derive an associated `int` value from this ordinal. **Do not do this.**

**Incorrect Example - Abuse of `ordinal()`:**
```java
// Abuse of ordinal to derive an associated value - DON'T DO THIS
public enum Ensemble {
    SOLO, DUET, TRIO, QUARTET, QUINTET,
    SEXTET, SEPTET, OCTET, NONET, DECTET;

    public int numberOfMusicians() { return ordinal() + 1; }
}
```

---

## The Problems with Using `ordinal()`

Relying on the `ordinal()` method to derive an associated value is a maintenance nightmare.

-   **Fragility on Reordering:** If the constants are reordered in the `enum` declaration, the `numberOfMusicians()` method will break and return incorrect values.
-   **Inability to Add Constants with Duplicate Values:** You cannot add a second enum constant associated with an `int` value that is already implicitly used. For example, it would be impossible to add `DOUBLE_QUARTET` (which also has 8 musicians) because its ordinal would conflict with `OCTET`'s derived value.
-   **Inability to Add Constants with Gaps in Values:** You cannot add a constant for a specific `int` value without adding constants for all intervening values. For example, to add a `TRIPLE_QUARTET` for 12 musicians, you would be forced to add a dummy constant for the unused value 11 if no standard term exists.

---

## The Solution: Instance Fields

The correct solution is to **never derive a value associated with an enum from its ordinal; store it in an instance field instead.**

**Correct Example - Using an Instance Field:**
```java
public enum Ensemble {
    SOLO(1), DUET(2), TRIO(3), QUARTET(4), QUINTET(5),
    SEXTET(6), SEPTET(7), OCTET(8), DOUBLE_QUARTET(8),
    NONET(9), DECTET(10), TRIPLE_QUARTET(12);

    private final int numberOfMusicians;

    Ensemble(int size) { this.numberOfMusicians = size; }

    public int numberOfMusicians() { return numberOfMusicians; }
}
```
This approach is robust, flexible, and free from the problems associated with using `ordinal()`.

---

## Conclusion

The `Enum` specification has this to say about the `ordinal()` method:
> “Most programmers will have no use for this method. It is designed for use by general-purpose enum-based data structures such as `EnumSet` and `EnumMap`.”

Unless you are writing code of this character, you are best off **avoiding the `ordinal()` method entirely**. Store any value associated with an enum constant in an instance field.