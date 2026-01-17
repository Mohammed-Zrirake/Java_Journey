#Java #EffectiveJava #BestPractice #ObjectContract #Comparable #Comparator

The `compareTo` method is the sole method in the `Comparable` interface. Unlike `equals`, it is not declared in `Object`. By implementing `Comparable`, a class indicates that its instances have a **natural ordering**.

This allows objects of the class to be easily sorted with `Arrays.sort(a)` and used in sorted collections like `TreeSet` and `TreeMap`. You gain a tremendous amount of power for a small amount of effort.

Virtually all of the value classes in the Java platform libraries, as well as all `enum` types, implement `Comparable`. If you are writing a value class with an obvious natural ordering (alphabetical, numerical, chronological), you should implement the `Comparable` interface.

```java
public interface Comparable<T> {
    int compareTo(T t);
}
```

---

## The `compareTo` General Contract

The contract for the `compareTo` method is as follows:

Compares this object with the specified object for order. Returns a negative integer, zero, or a positive integer as this object is less than, equal to, or greater than the specified object. Throws `ClassCastException` if the specified object’s type prevents it from being compared to this object.

In the following description, the notation `sgn(expression)` designates the mathematical signum function, which returns -1, 0, or 1.

-   The implementor must ensure that `sgn(x.compareTo(y)) == -sgn(y.compareTo(x))` for all `x` and `y`. (This implies that `x.compareTo(y)` must throw an exception if and only if `y.compareTo(x)` throws an exception.)
-   The implementor must ensure that the relation is transitive: `(x.compareTo(y) > 0 && y.compareTo(z) > 0)` implies `x.compareTo(z) > 0`.
-   Finally, the implementor must ensure that `x.compareTo(y) == 0` implies that `sgn(x.compareTo(z)) == sgn(y.compareTo(z))`, for all `z`.
-   It is **strongly recommended, but not required**, that `(x.compareTo(y) == 0) == (x.equals(y))`. If this condition holds, the natural ordering is said to be **consistent with equals**. If it does not, you should clearly document this fact (e.g., "Note: This class has a natural ordering that is inconsistent with equals.").

A class that violates the `compareTo` contract can break sorted collections (`TreeSet`, `TreeMap`) and utility classes (`Collections`, `Arrays`).

The equality test imposed by `compareTo` must be reflexive, symmetric, and transitive. Therefore, the same caveat as for `equals` applies: **there is no way to extend an instantiable class with a new value component while preserving the `compareTo` contract.** The workaround is the same: favor composition over inheritance.

### Inconsistent with `equals`
If a class's `compareTo` method is inconsistent with `equals`, sorted collections containing its elements may not obey the general contract of the appropriate collection interface. For example, `BigDecimal`'s `compareTo` is inconsistent with `equals`. `new BigDecimal("1.0")` and `new BigDecimal("1.00")` are unequal according to `equals`, so a `HashSet` will contain two elements. However, they are equal according to `compareTo`, so a `TreeSet` will contain only one element.

---

## Writing a `compareTo` Method

-   The `Comparable` interface is parameterized, so `compareTo` is statically typed. You do not need to type check or cast its argument.
-   If the argument is `null`, the method should throw a `NullPointerException`. This will happen naturally if the method attempts to access its members.
-   Compare object reference fields by invoking `compareTo` recursively.
-   If a field does not implement `Comparable` or you need a nonstandard ordering, use a `Comparator`.

```java
// Single-field Comparable with object reference field
public final class CaseInsensitiveString implements Comparable<CaseInsensitiveString> {
    private String s;
    // ...
    public int compareTo(CaseInsensitiveString cis) {
        return String.CASE_INSENSITIVE_ORDER.compare(s, cis.s);
    }
}
```

### Comparing Primitive Fields
Prior to Java 7, relational operators (`<`, `>`) were used. This is verbose, error-prone, and no longer recommended.

As of Java 7, static `compare` methods were added to all of Java's boxed primitive classes. **Use these static `compare` methods for comparing primitive fields.**

### Comparing Multiple Fields
If a class has multiple significant fields, the order of comparison is critical. Start with the most significant field and work your way down. If a comparison results in anything other than zero, you're done; return the result.

**The Classic Approach:**
```java
// Multiple-field Comparable with primitive fields
public int compareTo(PhoneNumber pn) {
    int result = Short.compare(areaCode, pn.areaCode); // Most significant
    if (result == 0) {
        result = Short.compare(prefix, pn.prefix);     // Next significant
        if (result == 0)
            result = Short.compare(lineNum, pn.lineNum); // Least significant
    }
    return result;
}
```

### The `Comparator` Construction Method Approach (Java 8+)
In Java 8, the `Comparator` interface was outfitted with a set of comparator construction methods, which enable fluent construction of comparators. This approach is more concise, though it may have a modest performance cost.

```java
// Comparable with comparator construction methods
private static final Comparator<PhoneNumber> COMPARATOR =
    comparingInt((PhoneNumber pn) -> pn.areaCode)
        .thenComparingInt(pn -> pn.prefix)
        .thenComparingInt(pn -> pn.lineNum);

public int compareTo(PhoneNumber pn) {
    return COMPARATOR.compare(this, pn);
}
```
-   `comparingInt` is a static method that takes a key extractor function and returns a `Comparator`.
-   `thenComparingInt` is an instance method that takes a key extractor and is used to break ties.
-   The `Comparator` class provides a full set of construction methods for all primitive types (`comparingInt`, `comparingLong`, `comparingDouble`) and for object reference types (`comparing`). The object reference versions can take an additional `Comparator` to specify a non-natural order for the keys.

---

## What to Avoid

Do not use a comparison strategy based on the difference between two values (e.g., `o1.hashCode() - o2.hashCode()`). This technique is dangerous due to integer overflow and floating-point arithmetic artifacts.

**Incorrect - Do NOT use:**
```java
// BROKEN difference-based comparator - violates transitivity!
static Comparator<Object> hashCodeOrder = new Comparator<>() {
    public int compare(Object o1, Object o2) {
        return o1.hashCode() - o2.hashCode();
    }
};
```

**Correct Alternatives:**
```java
// Using a static compare method
static Comparator<Object> hashCodeOrder = new Comparator<>() {
    public int compare(Object o1, Object o2) {
        return Integer.compare(o1.hashCode(), o2.hashCode());
    }
};

// Using a comparator construction method
static Comparator<Object> hashCodeOrder =
    Comparator.comparingInt(o -> o.hashCode());
```

---

## Conclusion

Whenever you implement a value class that has a sensible ordering, you should have the class implement the `Comparable` interface. When comparing field values in the `compareTo` method, avoid the use of the `<` and `>` operators. Instead, use the static `compare` methods in the boxed primitive classes or the comparator construction methods in the `Comparator` interface.