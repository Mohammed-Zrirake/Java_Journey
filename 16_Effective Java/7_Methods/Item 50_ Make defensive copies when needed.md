#Java #EffectiveJava #BestPractice #Security #Immutability #DefensiveCopying

Even in a safe language like Java, you must program defensively, assuming that clients of your class will try to destroy its invariants. While another class cannot modify an object’s internal state without some assistance from the object, it is surprisingly easy to provide such assistance unintentionally.

---

## The Problem: Mutable Internals

Consider a class that purports to represent an immutable time period.
```java
// Broken "immutable" time period class
public final class Period {
    private final Date start;
    private final Date end;

    /**
     * @param start the beginning of the period
     * @param end the end of the period; must not precede start
     * // ... Javadoc for exceptions
     */
    public Period(Date start, Date end) {
        if (start.compareTo(end) > 0)
            throw new IllegalArgumentException(start + " after " + end);
        this.start = start;
        this.end = end;
    }

    public Date start() { return start; }
    public Date end() { return end; }
    // ...
}
```
At first glance, this class appears immutable. However, its invariants can be easily violated because the `java.util.Date` class is mutable.

### Attack 1: Mutating Constructor Parameters
A client can pass mutable `Date` objects to the constructor and then modify them after the `Period` instance has been created, breaking the class's invariants.
```java
// Attack the internals of a Period instance
Date start = new Date();
Date end = new Date();
Period p = new Period(start, end);
end.setYear(78); // Modifies internals of p! Invariant violated.
```

### Attack 2: Mutating Objects Returned by Accessors
A client can get a reference to an internal mutable object via an accessor and then modify it.
```java
// Second attack on the internals of a Period instance
Date start = new Date();
Date end = new Date();
Period p = new Period(start, end);
p.end().setYear(78); // Modifies internals of p!
```

> [!tip] A Modern Solution
> As of Java 8, the obvious way to fix this specific problem is to use `java.time.Instant`, `LocalDateTime`, or `ZonedDateTime` instead of `Date`, because the `java.time` classes are immutable (Item 17). `Date` is obsolete and should not be used in new code. However, the principles of defensive copying still apply when you must work with mutable types.

---

## The Solution: Defensive Copying

### 1. Make Defensive Copies of Constructor Parameters
To protect the class from Attack 1, it is essential to make a **defensive copy** of each mutable parameter to the constructor and use the copies as components of the instance, not the originals.
```java
// Repaired constructor - makes defensive copies of parameters
public Period(Date start, Date end) {
    this.start = new Date(start.getTime());
    this.end = new Date(end.getTime());

    if (this.start.compareTo(this.end) > 0)
        throw new IllegalArgumentException(this.start + " after " + this.end);
}
```
-   **Check parameters *after* copying:** The validity check is performed on the internal copies, not the originals. This protects against **time-of-check/time-of-use (TOCTOU)** attacks, where a parameter could be modified by another thread in the window of vulnerability between the check and the copy.
-   **Do not use `clone` for defensive copies of parameters:** Because `Date` is non-`final`, its `clone` method is not guaranteed to return a `java.util.Date`. It could return an instance of an untrusted, malicious subclass. To prevent this, do not use `clone` to make a defensive copy of a parameter whose type is subclassable by untrusted parties.

### 2. Make Defensive Copies in Accessors
To protect the class from Attack 2, modify the accessors to return defensive copies of mutable internal fields.
```java
// Repaired accessors - make defensive copies of internal fields
public Date start() {
    return new Date(start.getTime());
}
public Date end() {
    return new Date(end.getTime());
}
```
With the repaired constructor and accessors, the `Period` class is now truly immutable.

> [!note]
> In accessors, it *is* permissible to use `clone` to make the defensive copies if you know the class of the internal objects (e.g., that they are `java.util.Date` and not a subclass). However, using a constructor or static factory is generally better for reasons outlined in Item 13.

---

## General Guidelines for Defensive Copying

-   **Defensive copying of parameters is not just for immutable classes.** Any time you write a method or constructor that stores a reference to a client-provided object in an internal data structure, consider if the object is mutable. If the class cannot tolerate a change in the object after it is stored, you must defensively copy it.
-   **Think twice before returning a reference to a mutable internal component.** Whether or not your class is immutable, you should probably return a defensive copy.
-   **Remember that nonzero-length arrays are always mutable.** You should always make a defensive copy of an internal array before returning it to a client, or alternatively, return an immutable view of the array (e.g., `Collections.unmodifiableList(Arrays.asList(privateArray))`).

The real lesson is to **use immutable objects as components where possible** so you don’t have to worry about defensive copying.

---

## When Defensive Copying May Not Be Justified

-   **Performance Penalty:** Defensive copying can have a performance cost. If a class trusts its clients not to modify an internal component (e.g., because the class and its clients are part of the same package), it may dispense with defensive copying. In this case, the class documentation must make it clear that the caller **must not** modify the affected parameters or return values.
-   **Transfer of Ownership:** Some methods and constructors indicate an explicit handoff of an object. When invoking such a method, the client promises to no longer modify the object. A method that expects to take ownership of a client-provided mutable object must make this clear in its documentation. Such classes cannot defend themselves against malicious clients and are acceptable only when there is mutual trust or when damage would harm no one but the client (e.g., the wrapper class pattern).

---

## Conclusion

If a class has mutable components that it gets from or returns to its clients, the class **must** defensively copy these components. If the cost of the copy would be prohibitive and the class trusts its clients, the defensive copy may be replaced by documentation outlining the client’s responsibility not to modify the affected components.