#Java #EffectiveJava #BestPractice #ObjectContract #Cloning #Cloneable

The `Cloneable` interface was intended as a mixin interface for classes to advertise that they permit cloning, but it fails to serve this purpose. Its primary flaw is that it lacks a `clone` method, and `Object`’s `clone` method is `protected`. Without reflection, one cannot invoke `clone` on an object merely because it implements `Cloneable`.

The facility is fragile, dangerous, and extralinguistic as it creates objects without calling a constructor.

---

## The `Cloneable` Interface and the `clone` Contract

### What `Cloneable` Does
The `Cloneable` interface is a marker interface. It determines the behavior of `Object`'s protected `clone` implementation:
-   If a class implements `Cloneable`, `Object.clone()` returns a field-by-field copy of the object.
-   Otherwise, it throws `CloneNotSupportedException`.
This is a highly atypical use of an interface and should not be emulated.

### The `clone` Method's General Contract
The contract from the `Object` specification is weak and not absolute:
-   `x.clone() != x` will be `true`.
-   `x.clone().getClass() == x.getClass()` will be `true`.
-   `x.clone().equals(x)` will typically be `true`, but this is not a requirement.

By convention, a class's `clone` method should be obtained by calling `super.clone()`. This is vaguely similar to constructor chaining but is not enforced by the compiler. If this convention is violated, a subclass calling `super.clone()` can receive an object of the wrong class.

---

## Implementing a `clone` Method

A class implementing `Cloneable` is expected to provide a properly functioning `public clone` method.

### 1. Classes with Only Primitives and Immutable References
If all fields in a class are of primitive types or are references to immutable objects, then a `super.clone()` call is sufficient.

```java
// Clone method for a class with no references to mutable state
@Override public PhoneNumber clone() {
    try {
        return (PhoneNumber) super.clone();
    } catch (CloneNotSupportedException e) {
        throw new AssertionError(); // Can't happen because we implement Cloneable
    }
}
```
-   This method uses a **covariant return type**, returning `PhoneNumber` instead of `Object`, which eliminates the need for casting in the client code.
-   The call to `super.clone()` is in a `try-catch` block because `Object.clone()` is declared to throw a checked `CloneNotSupportedException`. Since the class implements `Cloneable`, this exception should never be thrown.

> [!note]
> Immutable classes should generally *never* provide a `clone` method, as it would only encourage wasteful copying.

### 2. Classes with Mutable References
If a class contains fields that refer to mutable objects, `super.clone()` alone is disastrous. The resulting clone will share the same mutable objects as the original, breaking invariants in both.

The `clone` method functions as a constructor and must properly establish invariants on the new object without harming the original. This means it must copy the internal "deep structure" of the object.

**Example with a `Stack`:**
```java
// Clone method for a class with references to mutable state
@Override public Stack clone() {
    try {
        Stack result = (Stack) super.clone();
        result.elements = elements.clone(); // Recursively clone the mutable array
        return result;
    } catch (CloneNotSupportedException e) {
        throw new AssertionError();
    }
}
```
-   Arrays are a compelling use of the `clone` facility. Calling `clone` on an array returns a new array with the same runtime and compile-time types.
-   > [!warning] Incompatibility with `final` fields
    > The `Cloneable` architecture is incompatible with the normal use of `final` fields referring to mutable objects, because the `clone` method is prohibited from assigning a new value to the field. Making a class cloneable may require removing `final` modifiers.

### 3. Classes with Complex Mutable State
For complex objects like a hash table with linked list buckets, a simple recursive `clone` on the internal array is not enough. The clone would have its own bucket array, but that array would reference the same linked lists as the original.

You must copy the linked list for each bucket. This can be done with a `deepCopy` method.
-   **Recursive `deepCopy`:** Can cause `StackOverflowError` for long lists.
-   **Iterative `deepCopy`:** A safer alternative to recursion.

**A Final, Simpler Approach:**
An alternative to deep copying is to call `super.clone`, reset the state of the new object's fields, and then call higher-level methods to regenerate the state. For a `HashTable`, this would mean creating a new empty bucket array and then calling `put(key, value)` for each mapping in the original.
-   This approach is cleaner but may be slower.
-   It is antithetical to the `Cloneable` architecture as it overwrites the field-by-field copy.
-   The methods it calls (like `put`) must not be overridable, so they should be `final` or `private`.

---

## `Cloneable` and Inheritance

-   If you design a class for inheritance, it **should not implement `Cloneable`**.
-   You have two choices:
    1.  Implement a well-behaved `protected clone()` method that throws `CloneNotSupportedException`, mimicking `Object`'s behavior. This gives subclasses the freedom to implement `Cloneable` or not.
    2.  Do not implement a working `clone` method, and prevent subclasses from implementing one by providing a `final clone` method that always throws `CloneNotSupportedException`.
        ```java
        @Override
        protected final Object clone() throws CloneNotSupportedException {
            throw new CloneNotSupportedException();
        }
        ```

-   If you write a thread-safe class that implements `Cloneable`, its `clone` method must be properly synchronized.

---

## A Better Approach: Copy Constructors and Copy Factories

Given all the problems with `Cloneable`, a better approach to object copying is to provide a **copy constructor** or a **copy factory**.

-   **Copy Constructor:** A constructor that takes a single argument whose type is the class itself.
    ```java
    public Yum(Yum yum) { /* ... */ };
    ```
-   **Copy Factory:** A static factory analogue of a copy constructor.
    ```java
    public static Yum newInstance(Yum yum) { /* ... */ };
    ```

### Advantages over `Cloneable`/`clone`
-   They don't rely on a risk-prone, extralinguistic object creation mechanism.
-   They don't demand adherence to thinly documented conventions.
-   They don't conflict with the proper use of `final` fields.
-   They don't throw unnecessary checked exceptions.
-   They don't require casts.

Furthermore, they can take an argument whose type is an interface implemented by the class (known as **conversion constructors/factories**). This allows the client to choose the implementation type of the copy, which `clone` cannot do. For example:
`HashSet s = new HashSet<>();`
`// Copy s as a TreeSet, not another HashSet`
`TreeSet<E> t = new TreeSet<>(s);`

---

## Conclusion

-   **New interfaces should not extend `Cloneable`**, and new extendable classes should not implement it.
-   For `final` classes, implementing `Cloneable` might be acceptable as a performance optimization in rare cases, but it should be avoided.
-   As a rule, copy functionality is best provided by **constructors or factories**.
-   A notable exception to this rule is **arrays**, which are best copied with the `clone` method.