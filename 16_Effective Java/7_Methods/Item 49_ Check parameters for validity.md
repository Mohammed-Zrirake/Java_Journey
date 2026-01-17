#Java #EffectiveJava #BestPractice #API_Design #Validation #Preconditions

Most methods and constructors have restrictions on what values may be passed into their parameters. You should clearly document all such restrictions and enforce them with checks at the beginning of the method body.

This is a special case of the general principle that you should attempt to detect errors as soon as possible after they occur.

---

## The Consequences of Not Validating

If an invalid parameter value is passed to a method that fails to check its parameters, several things could happen:
-   The method could fail with a confusing exception in the midst of processing.
-   Worse, the method could return normally but silently compute the wrong result.
-   Worst of all, the method could return normally but leave an object in a compromised state, causing an error at an unrelated point in the code at some undetermined time in the future. This violates failure atomicity (Item 76).

If a method checks its parameters before execution, it will fail quickly and cleanly with an appropriate exception.

---

## How to Check Parameters

### Public and Protected Methods
For `public` and `protected` methods, use the Javadoc **`@throws`** tag to document the exception that will be thrown if a restriction on a parameter value is violated.
-   Typically, the exception will be `IllegalArgumentException`, `IndexOutOfBoundsException`, or `NullPointerException`.

**Example:**
```java
/**
 * Returns a BigInteger whose value is (this mod m). This method
 * differs from the remainder method in that it always returns a
 * non-negative BigInteger.
 *
 * @param  m the modulus, which must be positive
 * @return this mod m
 * @throws ArithmeticException if m is less than or equal to 0
 */
public BigInteger mod(BigInteger m) {
    if (m.signum() <= 0)
        throw new ArithmeticException("Modulus <= 0: " + m);
    // ... Do the computation
}
```

#### Null Checks
The `Objects.requireNonNull` method, added in Java 7, is a flexible and convenient way to perform null checks. The method returns its input, so you can perform the check inline.
```java
// Inline use of Java's null-checking facility
this.strategy = Objects.requireNonNull(strategy, "strategy");
```
You can also ignore the return value and use it as a freestanding null check.

#### Range Checks
Java 9 added a range-checking facility to `java.util.Objects` with methods like `checkFromIndexSize`, `checkFromToIndex`, and `checkIndex`. These are less flexible than `requireNonNull` (e.g., they don't allow custom messages) and are designed solely for list and array indices, but are a useful convenience when applicable.

### Nonpublic Methods
For an unexported method (`private` or `package-private`), you, as the package author, control the circumstances under which it is called. You can and should ensure that only valid parameter values are ever passed in. Therefore, nonpublic methods can check their parameters using **assertions**.
```java
// Private helper function for a recursive sort
private static void sort(long a[], int offset, int length) {
    assert a != null;
    assert offset >= 0 && offset <= a.length;
    assert length >= 0 && length <= a.length - offset;
    // ... Do the computation
}
```
-   Assertions claim that the asserted condition will be true.
-   They throw `AssertionError` if they fail.
-   They have no effect and essentially no cost unless enabled with the `-ea` (or `-enableassertions`) flag.

---

## Special Considerations

### Parameters Stored for Later Use
It is particularly important to check the validity of parameters that are not used by a method immediately, but are stored for later use. This is especially critical for **constructors**, to prevent the construction of an object that violates its class invariants. Failing to do so can make the origin of an eventual `NullPointerException` or other error difficult to determine.

### Implicit Validity Checks
There are exceptions to the rule that you should explicitly check parameters. An important exception is when the validity check would be expensive or impractical and the check is performed implicitly during the computation.
-   **Example:** A method that sorts a list of objects, like `Collections.sort(List)`. The objects must be mutually comparable. In the process of sorting, objects will be compared. If they aren't comparable, one of these comparisons will throw a `ClassCastException`, which is exactly the behavior the method should have.
-   Indiscriminate reliance on implicit checks can result in the loss of failure atomicity (Item 76).

### Exception Translation
Occasionally, a computation implicitly performs a required validity check but throws the wrong exception if the check fails. In this case, you should use the **exception translation idiom** (Item 73) to translate the natural exception into the correct one documented by your API.

---

## Conclusion

Each time you write a method or constructor, think about the restrictions on its parameters. Document these restrictions and enforce them with explicit checks at the beginning of the method body. Do not infer that arbitrary restrictions are a good thing; methods should be designed to be as general as is practical. However, some restrictions are intrinsic to the abstraction being implemented. The modest work of validating parameters will be paid back with interest the first time a validity check fails.