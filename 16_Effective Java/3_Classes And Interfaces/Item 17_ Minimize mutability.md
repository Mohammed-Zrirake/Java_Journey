#Java #EffectiveJava #BestPractice #Immutability #Concurrency #API_Design

An **immutable class** is a class whose instances cannot be modified. All information is fixed for the lifetime of the object. Immutable classes are easier to design, implement, and use than mutable classes. They are less prone to error and are more secure. The Java platform libraries contain many immutable classes, including `String`, the boxed primitive classes, `BigInteger`, and `BigDecimal`.

---

## Rules for Making a Class Immutable

To make a class immutable, follow these five rules:
1.  **Don’t provide methods that modify the object’s state** (mutators, e.g., setters).
2.  **Ensure that the class can’t be extended.** This prevents subclasses from compromising immutability. This is generally accomplished by making the class `final`. An alternative is to make all constructors private and use static factories.
3.  **Make all fields `final`.** This clearly expresses your intent and is necessary to ensure correct behavior in concurrent settings without synchronization.
4.  **Make all fields `private`.** This prevents clients from directly accessing and modifying any mutable objects referred to by the fields.
5.  **Ensure exclusive access to any mutable components.** If your class has fields that refer to mutable objects, ensure that clients cannot obtain references to them. Never initialize such a field with a client-provided object reference, and never return the field from an accessor. Make **defensive copies** (Item 50) in constructors and accessors.

### Example: An Immutable `Complex` Class
```java
// Immutable complex number class
public final class Complex {
    private final double re;
    private final double im;

    public Complex(double re, double im) {
        this.re = re;
        this.im = im;
    }

    public double realPart()      { return re; }
    public double imaginaryPart() { return im; }

    public Complex plus(Complex c) {
        return new Complex(re + c.re, im + c.im);
    }
    public Complex minus(Complex c) {
        return new Complex(re - c.re, im - c.im);
    }
    // ... other arithmetic operations

    @Override public boolean equals(Object o) { /* ... */ }
    @Override public int hashCode() { /* ... */ }
    @Override public String toString() { /* ... */ }
}
```
Notice that the arithmetic operations (`plus`, `minus`, etc.) create and return a **new** `Complex` instance rather than modifying the current one. This is known as the **functional approach**. Method names are often prepositions (like `plus`) rather than verbs (like `add`) to emphasize that they don't change the object's state.

---

## Advantages of Immutability

-   **Simplicity:** An immutable object can be in exactly one state: the state in which it was created. If constructors establish class invariants, those invariants will remain true for all time.
-   **Inherent Thread Safety:** Immutable objects require no synchronization. They cannot be corrupted by multiple threads accessing them concurrently and can be shared freely.
-   **Encourages Reuse:** You can and should encourage clients to reuse existing instances. This can be done by providing public static final constants for commonly used values or by using static factories that cache frequently requested instances.
    ```java
    public static final Complex ZERO = new Complex(0, 0);
    public static final Complex ONE  = new Complex(1, 0);
    public static final Complex I    = new Complex(0, 1);
    ```
-   **No Need for Defensive Copies:** You never have to make defensive copies of immutable objects (Item 50). In fact, you should not provide a `clone` method or copy constructor.
-   **Internals Can Be Shared:** Immutable objects can share their internal components. For example, `BigInteger.negate()` can create a new `BigInteger` that points to the same internal magnitude array as the original, simply flipping the sign field.
-   **Excellent Building Blocks:** Immutable objects make great components for other objects (whether mutable or immutable), as you don't have to worry about their state changing unexpectedly. They also make great map keys and set elements.
-   **Free Failure Atomicity:** Their state never changes, so there is no possibility of a temporary inconsistency if an operation fails midway.

## Disadvantages of Immutability

The major disadvantage is that they require a separate object for each distinct value, which can be costly if the objects are large and operations are frequent.

-   **Example:** Changing one bit in a million-bit `BigInteger` (`moby.flipBit(0)`) creates a new million-bit `BigInteger` instance. In contrast, the mutable `java.util.BitSet` can perform the same operation in constant time.

To cope with performance issues in multi-step operations:
1.  **Provide Complex Primitives:** Guess which multi-step operations will be common and provide them as single, optimized methods. Internally, the immutable class can use a package-private mutable "companion class" to speed up the operation. `BigInteger` does this for modular exponentiation.
2.  **Provide a Public Mutable Companion Class:** If you cannot predict the complex operations clients will need, provide a public mutable companion class. The primary example is `String`, whose mutable companion is `StringBuilder` (and the older `StringBuffer`).

---

## Design Alternatives

### `final` vs. Private Constructors with Static Factories
To guarantee immutability, a class must prevent subclassing.
-   Making the class `final` is the simplest approach.
-   A more flexible alternative is to make all constructors `private` or `package-private` and provide public static factories instead. To clients outside its package, the class is effectively `final`, and this approach allows you to have multiple implementation classes and add object caching later.

### A Note on Caching and `final`
The rule that all fields must be `final` can be relaxed for performance. An immutable class can have non-`final` fields to cache the results of expensive computations. This works because the object's logical state does not change, so the computation will always yield the same result. `String` uses this technique to cache its `hashCode`. This is an example of lazy initialization (Item 83).

### A Note on Serialization
If your immutable class is `Serializable` and contains fields that refer to mutable objects, you must provide an explicit `readObject` or `readResolve` method to prevent attackers from creating a mutable instance of your class (Item 88).

---

## Conclusion

-   **Classes should be immutable unless there’s a very good reason to make them mutable.** Resist the urge to write a setter for every getter.
-   Always make small value objects (like `PhoneNumber`, `Complex`) immutable. Seriously consider making larger value objects (like `String`, `BigInteger`) immutable as well.
-   Provide a public mutable companion class only if it's necessary to achieve satisfactory performance.
-   If a class cannot be made immutable, **limit its mutability as much as possible**. Make every field `private final` unless there is a compelling reason to do otherwise.
-   Constructors should create fully initialized objects with all invariants established. Avoid separate `init()` or `reinitialize()` methods.