
#Java #EffectiveJava #BestPractice #Primitives #Autoboxing #Performance

Java's type system is two-part, consisting of primitives (e.g., `int`, `double`) and reference types (e.g., `String`, `List`). Every primitive type has a corresponding reference type, called a **boxed primitive** (e.g., `Integer`, `Double`).

Autoboxing and auto-unboxing blur but do not erase the distinction between these two. It is important to remain aware of the differences and to choose between them carefully.

---

## Major Differences Between Primitives and Boxed Primitives

1.  **Identity:** Primitives have only their values. Boxed primitives have identities distinct from their values. Two boxed primitive instances can have the same value but different identities.
2.  **Nullability:** Primitive types have only fully functional values. Each boxed primitive type has one nonfunctional value, `null`, in addition to the values of its corresponding primitive.
3.  **Performance:** Primitives are more time- and space-efficient than boxed primitives.

These differences can lead to serious problems.

### Problem 1: Identity Comparisons with `==`
Applying the `==` operator to boxed primitives performs an **identity comparison**, not a value comparison. This is almost always wrong.

**Incorrect Comparator Example:**
```java
// Broken comparator - can you spot the flaw?
Comparator<Integer> naturalOrder =
    (i, j) -> (i < j) ? -1 : (i == j ? 0 : 1);
```
This comparator is deeply flawed. When comparing two distinct `Integer` instances that represent the same value (e.g., `new Integer(42)` and `new Integer(42)`), the `i < j` test correctly auto-unboxes them. However, if they are not less than each other, the `i == j` test performs an identity comparison on the object references. Since they are distinct instances, this returns `false`, and the comparator incorrectly returns `1`, indicating that the first value is greater than the second.

**Corrected Version:**
To fix this, ensure all comparisons are performed on primitive values.
```java
Comparator<Integer> naturalOrder = (iBoxed, jBoxed) -> {
    int i = iBoxed, j = jBoxed; // Auto-unboxing
    return i < j ? -1 : (i == j ? 0 : 1);
};
```
In practice, you should use `Comparator.naturalOrder()` or the static `compare` methods on primitive types (Item 14).

### Problem 2: NullPointerException from Auto-unboxing
When you mix primitives and boxed primitives in an operation, the boxed primitive is auto-unboxed. If a `null` object reference is auto-unboxed, you get a `NullPointerException`.

**Example:**
```java
public class Unbelievable {
    static Integer i;

    public static void main(String[] args) {
        if (i == 42) // Throws NullPointerException
            System.out.println("Unbelievable");
    }
}
```
The `static Integer i` is initialized to `null`. The comparison `i == 42` attempts to unbox a `null` reference, causing a `NullPointerException`. Fixing the problem is as simple as declaring `i` to be an `int` instead of an `Integer`.

### Problem 3: Performance Degradation
When a program boxes primitive values repeatedly, it can result in costly and unnecessary object creations.

**Example from Item 6:**
```java
// Hideously slow program!
public static void main(String[] args) {
    Long sum = 0L; // Accidentally declared as a boxed primitive
    for (long i = 0; i < Integer.MAX_VALUE; i++) {
        sum += i; // Unboxes `sum`, adds `i`, then re-boxes into a new `Long`
    }
    System.out.println(sum);
}
```
This program is much slower than it should be because `sum` is repeatedly boxed and unboxed inside the loop, creating a new `Long` object on each iteration. Changing the declaration of `sum` from `Long` to `long` drastically improves performance.

---

## Legitimate Uses of Boxed Primitives

There are several legitimate uses for boxed primitives where primitives cannot be used.
1.  **As elements, keys, and values in collections.** You cannot put primitives in collections (e.g., `List<int>` is illegal), so you must use boxed primitives (`List<Integer>`).
2.  **As type parameters** in parameterized types and methods (e.g., `ThreadLocal<Integer>`).
3.  **When making reflective method invocations** (Item 65).

---

## Conclusion

**Use primitives in preference to boxed primitives whenever you have the choice.** Primitive types are simpler and faster.

If you must use boxed primitives, be careful. Autoboxing reduces verbosity but not the danger.
-   When you compare two boxed primitives with the `==` operator, it performs an identity comparison.
-   When you perform mixed-type computations, unboxing occurs, which can throw a `NullPointerException`.
-   When your program boxes primitive values, it can result in costly and unnecessary object creations.