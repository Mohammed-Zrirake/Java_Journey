#Java #EffectiveJava #BestPractice #ObjectContract #equals

Overriding the `equals` method seems simple, but there are many ways to get it wrong, and the consequences can be dire. The easiest way to avoid problems is not to override `equals` at all.

---

## When to Avoid Overriding `equals`

The default implementation inherited from `Object` is the correct behavior if any of the following conditions apply:

-   **Each instance of the class is inherently unique.** This is true for classes representing active entities rather than values, such as `Thread`.
-   **There is no need for a "logical equality" test.** For some classes, clients may not need or want to know if two instances are logically equivalent. For example, `java.util.regex.Pattern` does not override `equals`.
-   **A superclass has already overridden `equals`, and its behavior is appropriate for this class.** Many collection implementations inherit their `equals` method from their abstract superclasses (e.g., `AbstractSet`, `AbstractList`).
-   **The class is `private` or `package-private`, and you are certain its `equals` method will never be invoked.** In this case, you can be extremely risk-averse and override `equals` to throw an exception to prevent accidental invocation.
    ```java
    @Override public boolean equals(Object o) {
        throw new AssertionError(); // Method should never be called
    }
    ```

## When to Override `equals`

It is appropriate to override `equals` when a class has a notion of **logical equality** that differs from mere object identity, and a superclass has not already provided an appropriate implementation.

This is generally the case for **value classes**, such as `Integer` or `String`. A programmer comparing references to value objects expects to find out if they are logically equivalent, not if they refer to the exact same object. Overriding `equals` is necessary to satisfy this expectation and to allow instances to serve as map keys or set elements with predictable behavior.

> [!note] Instance-Controlled Classes
> One kind of value class that does not require an `equals` override is one that uses instance control to ensure that at most one object exists for each value (e.g., `enum` types). For these classes, logical equality is the same as object identity, so `Object`'s `equals` method suffices.

---

## The `equals` General Contract

When you override the `equals` method, you must adhere to its general contract. The `equals` method implements an **equivalence relation**, which partitions a set of elements into equivalence classes. All elements in an equivalence class must be interchangeable from the user's perspective. The contract has five properties:

-   **Reflexive:** For any non-null reference `x`, `x.equals(x)` must return `true`.
-   **Symmetric:** For any non-null references `x` and `y`, `x.equals(y)` must return `true` if and only if `y.equals(x)` returns `true`.
-   **Transitive:** For any non-null references `x`, `y`, and `z`, if `x.equals(y)` is `true` and `y.equals(z)` is `true`, then `x.equals(z)` must return `true`.
-   **Consistent:** For any non-null references `x` and `y`, multiple invocations of `x.equals(y)` must consistently return `true` or consistently return `false`, provided no information used in the comparison is modified.
-   **Non-nullity:** For any non-null reference `x`, `x.equals(null)` must return `false`.

Violating this contract can cause erratic behavior in other objects, especially collections.

---

## Violating the Contract

### Symmetry
It is easy to violate symmetry unintentionally, especially when trying to interoperate with other types.

**Incorrect Example:**
```java
// Broken - violates symmetry!
public final class CaseInsensitiveString {
    private final String s;
    // ... constructor ...

    @Override public boolean equals(Object o) {
        if (o instanceof CaseInsensitiveString)
            return s.equalsIgnoreCase(((CaseInsensitiveString) o).s);
        if (o instanceof String) // One-way interoperability!
            return s.equalsIgnoreCase((String) o);
        return false;
    }
}
```
If `cis = new CaseInsensitiveString("Polish")` and `s = "polish"`, then `cis.equals(s)` returns `true`. However, `s.equals(cis)` returns `false` because the `String` class's `equals` method does not know about `CaseInsensitiveString`. To fix this, remove the ill-conceived attempt to interoperate with `String`.

### Transitivity
Violations often occur in the context of inheritance when a subclass adds a new "value component."

If `Point` has an `equals` method, and a subclass `ColorPoint` adds a `color` field, attempting to make `ColorPoint.equals` compare color-blindly against a `Point` and fully against another `ColorPoint` breaks transitivity.

```java
ColorPoint p1 = new ColorPoint(1, 2, Color.RED);
Point p2 = new Point(1, 2);
ColorPoint p3 = new ColorPoint(1, 2, Color.BLUE);

// p1.equals(p2) -> true (color-blind)
// p2.equals(p3) -> true (color-blind)
// p1.equals(p3) -> false (color-aware) - TRANSITIVITY VIOLATED
```
**There is no way to extend an instantiable class and add a value component while preserving the `equals` contract.** Using `o.getClass() != getClass()` instead of `instanceof` breaks the Liskov substitution principle, as a subclass instance would no longer function as a superclass instance in collections.

**The Solution:** Favor composition over inheritance (Item 18). Instead of having `ColorPoint` extend `Point`, give `ColorPoint` a private `Point` field.

> [!note]
> You can add a value component to a subclass of an **`abstract`** class without violating the `equals` contract, so long as it is impossible to create an instance of the superclass directly.

### Consistency
Do not write an `equals` method that depends on unreliable resources. For example, `java.net.URL`'s `equals` method relies on network access to compare IP addresses, which can change over time. This violates the consistency requirement. `equals` methods should perform only deterministic computations on memory-resident objects.

### Non-nullity
The check `o.equals(null)` must return `false`. An explicit `if (o == null) return false;` check is unnecessary. The required `instanceof` check will always return `false` if the first operand is `null`, handling this case implicitly.

---

## A Recipe for a High-Quality `equals` Method

1.  **Use the `==` operator** to check if the argument is a reference to this object. If so, return `true`. This is a performance optimization.
2.  **Use the `instanceof` operator** to check if the argument has the correct type. If not, return `false`.
3.  **Cast the argument** to the correct type. This is guaranteed to succeed because of the `instanceof` check.
4.  **For each "significant" field**, check if that field of the argument matches the corresponding field of this object. If all tests succeed, return `true`; otherwise, return `false`.
    -   For primitive fields (except `float` and `double`), use `==`.
    -   For `float` fields, use `Float.compare(float, float)`.
    -   For `double` fields, use `Double.compare(double, double)`.
    -   For object reference fields, call `equals` recursively. For nullable fields, use `Objects.equals(Object, Object)`.
    -   For array fields, apply these guidelines to each element, or use `Arrays.equals` if all elements are significant.
5.  **Order field comparisons** for performance: compare fields that are more likely to differ or are less expensive to compare first.

**Example `equals` Method:**
```java
public final class PhoneNumber {
    private final short areaCode, prefix, lineNum;
    // ... constructor ...

    @Override public boolean equals(Object o) {
        if (o == this)
            return true;
        if (!(o instanceof PhoneNumber))
            return false;
        PhoneNumber pn = (PhoneNumber)o;
        return pn.lineNum == lineNum && pn.prefix == prefix
            && pn.areaCode == areaCode;
    }
    // ...
}
```

---

## Final Caveats
-   **Always override `hashCode` when you override `equals` (Item 11).**
-   **Don't try to be too clever.** Simple field-by-field comparisons are the safest way to adhere to the contract.
-   **Don't substitute another type for `Object` in the `equals` declaration.** Doing so **overloads** the method instead of **overriding** it. Always use the `@Override` annotation to prevent this mistake.
    ```java
    // WRONG! This overloads, not overrides.
    public boolean equals(MyClass o) { /* ... */ }

    // Correct
    @Override
    public boolean equals(Object o) { /* ... */ }
    ```
-   **Consider code generation.** Writing `equals` and `hashCode` methods is tedious. Consider using libraries like Google's AutoValue or IDE features to generate these methods for you.

## Conclusion

Do not override the `equals` method unless you have to. If you do, make sure to compare all of the class’s significant fields in a manner that preserves all five provisions of the `equals` contract.