#Java #EffectiveJava #BestPractice #ObjectContract #hashCode #equals

You **must** override `hashCode` in every class that overrides `equals`. Failure to do so will violate the general contract for `hashCode` and prevent the class from functioning properly in collections such as `HashMap` and `HashSet`.

---

## The `hashCode` General Contract

From the `Object` specification:

-   **Consistent:** When the `hashCode` method is invoked on an object repeatedly during an application execution, it must consistently return the same value, provided no information used in `equals` comparisons is modified. The value does not need to remain consistent between different executions of the application.
-   **Equality:** If two objects are equal according to the `equals(Object)` method, then calling `hashCode` on the two objects must produce the same integer result.
-   **Collisions:** If two objects are unequal according to the `equals(Object)` method, it is **not** required that calling `hashCode` on each of the objects must produce distinct results. However, producing distinct results for unequal objects may improve the performance of hash tables.

The key provision that is violated when you fail to override `hashCode` is the second one: **equal objects must have equal hash codes.**

### The Consequence of Violation
If a class overrides `equals` for logical equality but does not override `hashCode`, it inherits the default implementation from `Object`. `Object`'s `hashCode` method treats two logically equal but distinct instances as different, returning two different hash codes.

This breaks hash-based collections. For example, if you use such an object as a key in a `HashMap`:
```java
Map<PhoneNumber, String> m = new HashMap<>();
m.put(new PhoneNumber(707, 867, 5309), "Jenny");
```
A subsequent call to `m.get(new PhoneNumber(707, 867, 5309))` will likely return `null`. The two `PhoneNumber` instances are logically equal, but because they have different hash codes, the `get` method will look in a different hash bucket from the one where the entry was stored.

---

## Writing a `hashCode` Method

It is trivial to write a bad `hashCode` method. For example, returning a constant value is legal but atrocious, as it causes all objects to hash to the same bucket, degrading hash table performance from linear time to quadratic time.
```java
// The worst possible legal hashCode implementation - never use!
@Override public int hashCode() { return 42; }
```
A good hash function tends to produce unequal hash codes for unequal instances, distributing them uniformly across all `int` values.

### A Recipe for a Good `hashCode` Method

1.  Declare an `int` variable named `result`, and initialize it with the hash code for the first significant field in the object.
2.  For every remaining significant field `f`, compute its `int` hash code `c` and combine it into `result`:
    a.  **Compute the field's hash code `c`:**
        i.  **Primitive type:** Compute `Type.hashCode(f)`, where `Type` is the corresponding boxed primitive class (e.g., `Integer.hashCode(int)`).
        ii. **Object reference:** Recursively invoke `hashCode` on the field. If the field can be `null`, use `0`.
        iii. **Array:** Treat each significant element as a separate field, applying these rules recursively and combining the results as in step 2.b. If all elements are significant, use one of the `Arrays.hashCode` methods.
    b.  **Combine the hash code `c` into `result`:**
        ```java
        result = 31 * result + c;
        ```
3.  Return `result`.

When finished, write unit tests to verify that equal instances produce equal hash codes.

-   You may exclude derived fields from the computation.
-   You **must** exclude any fields that are not used in `equals` comparisons.
-   The multiplication by 31 makes the result order-dependent, which improves the hash function's quality for classes with multiple similar fields. The value 31 is an odd prime, which is traditional and has performance benefits on some architectures.

**Example `hashCode` Method for `PhoneNumber`:**
```java
// Typical hashCode method
@Override public int hashCode() {
    int result = Short.hashCode(areaCode);
    result = 31 * result + Short.hashCode(prefix);
    result = 31 * result + Short.hashCode(lineNum);
    return result;
}
```

---

## Alternative Approaches and Considerations

### The `Objects.hash` Method
The `java.util.Objects` class has a static `hash` method that takes a variable number of arguments and returns a hash code. This allows for one-line `hashCode` implementations.

```java
// One-line hashCode method - mediocre performance
@Override public int hashCode() {
    return Objects.hash(lineNum, prefix, areaCode);
}
```
This style is recommended only where performance is not critical. It runs more slowly because it involves array creation for the varargs and boxing/unboxing for any primitive arguments.

### Caching the Hash Code
If a class is immutable and the cost of computing the hash code is significant, you can consider caching the hash code in an instance field.

-   If most objects of the type will be used as hash keys, calculate and cache the hash code in the constructor.
-   Otherwise, you can **lazily initialize** the hash code the first time `hashCode` is invoked. Care must be taken to ensure thread safety (Item 83).

**Example of a Lazily Initialized `hashCode`:**
```java
// hashCode method with lazily initialized cached hash code
private int hashCode; // Automatically initialized to 0

@Override public int hashCode() {
    int result = hashCode;
    if (result == 0) {
        result = Short.hashCode(areaCode);
        result = 31 * result + Short.hashCode(prefix);
        result = 31 * result + Short.hashCode(lineNum);
        hashCode = result;
    }
    return result;
}
```
The initial value for the cached field (here, `0`) should not be the hash code of a commonly created instance.

---

## Important Caveats

-   **Do not exclude significant fields from the hash code computation to improve performance.** A poor-quality hash function can degrade the performance of hash tables to the point where they become unusable (quadratic time).
-   **Do not provide a detailed specification for the value returned by `hashCode`.** Leaving the exact return value unspecified gives you the flexibility to improve the hash function in future releases. Many classes in the Java libraries violate this by specifying the exact return value, which was a mistake.

## Conclusion

You **must** override `hashCode` every time you override `equals`. Your `hashCode` method must obey the general contract specified in `Object` and do a reasonable job of assigning unequal hash codes to unequal instances. While the recipe provided is effective, consider using libraries like Google's AutoValue or IDE features to generate these methods to avoid careless mistakes.