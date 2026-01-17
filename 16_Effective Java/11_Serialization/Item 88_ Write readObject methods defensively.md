#Java #EffectiveJava #BestPractice #Security #Serialization #DefensiveCopying

The `readObject` method is effectively another public constructor, and it demands all of the same care as any other constructor. It must check its arguments for validity (Item 49) and make defensive copies of parameters where appropriate (Item 50). If a `readObject` method fails to do these things, it is a relatively simple matter for an attacker to violate the class’s invariants.

---

## The `readObject` Method as a Constructor

Loosely speaking, `readObject` is a constructor that takes a byte stream as its sole parameter. The problem arises when `readObject` is presented with a byte stream that is artificially constructed to generate an object that violates the invariants of its class. Such a byte stream can be used to create an "impossible" object.

Consider the immutable `Period` class from Item 50, which has an invariant that `start` must not be after `end`. If we simply add `implements Serializable` to its declaration, an attacker can construct a byte stream that, when deserialized, creates a `Period` instance where this invariant is violated.

### Step 1: Add Validity Checking
To fix this, provide a `readObject` method that calls `defaultReadObject` and then checks the validity of the deserialized object. If the check fails, the method should throw `InvalidObjectException`.

**`readObject` with validity checking - insufficient!**
```java
private void readObject(ObjectInputStream s)
        throws IOException, ClassNotFoundException {
    s.defaultReadObject();

    // Check that our invariants are satisfied
    if (start.compareTo(end) > 0)
        throw new InvalidObjectException(start + " after " + end);
}
```
While this prevents an attacker from creating an invalid `Period` instance, a more subtle problem still lurks.

---

## The Threat of Mutable Internals

It is possible to create a *mutable* `Period` instance by fabricating a byte stream that begins with a valid `Period` instance and then appends extra references to the `private` `Date` fields internal to the `Period` instance. An attacker can deserialize the `Period` instance and then deserialize the appended "rogue object references," gaining access to the internal `Date` objects. By mutating these `Date` instances, the attacker can mutate the supposedly immutable `Period` instance.

**The Attack:**
1.  Serialize a valid `Period` instance.
2.  Append byte stream data that represents "previous object references" pointing to the internal `start` and `end` `Date` fields of the just-serialized `Period`.
3.  Deserialize the `Period` instance.
4.  Deserialize the rogue `Date` references.
5.  Mutate the `Date` objects via these stolen references, thereby corrupting the state of the `Period` instance.

### Step 2: Add Defensive Copying
The source of the problem is that `Period`’s `readObject` method is not doing enough defensive copying. When an object is deserialized, it is critical to **defensively copy any field containing an object reference that a client must not possess.**

Every serializable immutable class containing private mutable components must defensively copy these components in its `readObject` method.

**Correct `readObject` with defensive copying and validity checking:**
```java
// readObject method with defensive copying and validity checking
private void readObject(ObjectInputStream s)
        throws IOException, ClassNotFoundException {
    s.defaultReadObject();

    // Defensively copy our mutable components
    start = new Date(start.getTime());
    end = new Date(end.getTime());

    // Check that our invariants are satisfied AFTER copying
    if (start.compareTo(end) > 0)
        throw new InvalidObjectException(start + " after " + end);
}
```
**Important Details:**
-   The defensive copy is performed **prior to** the validity check.
-   Do not use `clone` for the defensive copy (Item 50).
-   To use a `readObject` method that modifies fields, those fields cannot be `final`. Removing the `final` modifier is the lesser of two evils in this case.

> [!tip] Litmus Test
> A simple litmus test for deciding if the default `readObject` method is acceptable: would you feel comfortable adding a `public` constructor that took the values for each non-transient field and stored them directly with no validation? If not, you must provide a `readObject` method that performs all the validity checking and defensive copying required of a proper constructor. Alternatively, use the serialization proxy pattern (Item 90).

---

## `readObject` and Overridable Methods

Like a constructor, a `readObject` method **must not invoke an overridable method**, either directly or indirectly (Item 19). If this rule is violated, the overriding method in a subclass will run before the subclass’s state has been deserialized, likely resulting in a program failure.

---

## Summary of Guidelines for `readObject`

When you write a `readObject` method, adopt the mindset that you are writing a public constructor that must produce a valid instance regardless of the byte stream it is given.

-   For classes with object reference fields that must remain private, **defensively copy** each object in such a field. Mutable components of immutable classes fall into this category.
-   **Check any invariants** and throw an `InvalidObjectException` if a check fails. These checks should follow any defensive copying.
-   If an entire object graph must be validated after it is deserialized, use the `ObjectInputValidation` interface.
-   **Do not invoke any overridable methods** in the class, directly or indirectly.