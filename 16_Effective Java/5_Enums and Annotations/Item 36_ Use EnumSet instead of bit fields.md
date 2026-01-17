#Java #EffectiveJava #BestPractice #Enums #EnumSet #BitFields

If the elements of an enumerated type are used primarily in sets, it was traditional to use the `int` enum pattern, assigning a different power of 2 to each constant. This is known as a **bit field**.

---

## The Problem: Bit Fields

```java
// Bit field enumeration constants - OBSOLETE!
public class Text {
    public static final int STYLE_BOLD          = 1 << 0; // 1
    public static final int STYLE_ITALIC        = 1 << 1; // 2
    public static final int STYLE_UNDERLINE     = 1 << 2; // 4
    public static final int STYLE_STRIKETHROUGH = 1 << 3; // 8

    // Parameter is bitwise OR of zero or more STYLE_ constants
    public void applyStyles(int styles) { /* ... */ }
}
```
This representation lets you use the bitwise `OR` operation to combine several constants into a set.
```java
text.applyStyles(STYLE_BOLD | STYLE_ITALIC);
```

### Disadvantages of Bit Fields
Bit fields have all the disadvantages of `int` enum constants and more:
-   **Poor Readability:** It is even harder to interpret a bit field than a simple `int` enum constant when printed as a number.
-   **No Iteration:** There is no easy way to iterate over all the elements represented by a bit field.
-   **Fixed Size:** You must predict the maximum number of bits needed when writing the API and choose a type (`int` or `long`). You cannot exceed its width (32 or 64 bits) without changing the API.

---

## The Solution: `EnumSet`

There is no reason to cling to bit fields when a better alternative exists. The `java.util` package provides the `EnumSet` class to efficiently represent sets of values drawn from a single `enum` type.

-   **Type Safety and Richness:** `EnumSet` implements the `Set` interface, providing all the richness, type safety, and interoperability of any other `Set` implementation.
-   **Performance:** Internally, each `EnumSet` is represented as a bit vector. If the underlying `enum` type has 64 or fewer elements, the entire `EnumSet` is represented with a single `long`, making its performance comparable to that of a bit field.
-   **Efficiency:** Bulk operations, such as `removeAll` and `retainAll`, are implemented using efficient bitwise arithmetic.
-   **Ease of Use:** `EnumSet` insulates you from the ugliness and error-proneness of manual bit twiddling.

### Refactored Example
The previous example, when modified to use `enum`s and `EnumSet`, is shorter, clearer, and safer.
```java
// EnumSet - a modern replacement for bit fields
public class Text {
    public enum Style { BOLD, ITALIC, UNDERLINE, STRIKETHROUGH }

    // Any Set could be passed in, but EnumSet is clearly best
    public void applyStyles(Set<Style> styles) { /* ... */ }
}
```

The `EnumSet` class provides a rich set of static factories for easy set creation.
```java
text.applyStyles(EnumSet.of(Style.BOLD, Style.ITALIC));
```

> [!tip]
> Note that the `applyStyles` method takes a `Set<Style>` rather than an `EnumSet<Style>`. While clients will likely pass an `EnumSet`, it is generally good practice to accept the interface type rather than the implementation type (Item 64).

---

## Conclusion

Just because an enumerated type will be used in sets, there is no reason to represent it with bit fields. The `EnumSet` class combines the conciseness and performance of bit fields with all the many advantages of enum types.

The one minor disadvantage of `EnumSet` is that, as of Java 9, it is not possible to create an immutable `EnumSet`. In the meantime, you can wrap an `EnumSet` with `Collections.unmodifiableSet`, though conciseness and performance will suffer.