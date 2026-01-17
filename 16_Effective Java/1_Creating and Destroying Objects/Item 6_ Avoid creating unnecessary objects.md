#Java #EffectiveJava #BestPractice #Performance #ObjectCreation #Immutability #Autoboxing

It is often appropriate to reuse a single object instead of creating a new, functionally equivalent object each time it is needed. Reuse can be both faster and more stylish. An object can always be reused if it is immutable.

---

## Examples of Unnecessary Object Creation

### 1. `String` Objects
This statement creates a new `String` instance each time it is executed, which is entirely unnecessary.
```java
String s = new String("bikini"); // DON'T DO THIS!
```
The argument to the constructor, `"bikini"`, is itself a `String` instance that is functionally identical to the objects created by the constructor. This usage can lead to the creation of millions of needless `String` instances in loops or frequently invoked methods.

The improved version uses a single `String` instance that is guaranteed to be reused by any other code in the same JVM that contains the same string literal.
```java
String s = "bikini";
```

### 2. Static Factory Methods vs. Constructors
You can often avoid creating unnecessary objects by using static factory methods in preference to constructors on immutable classes that provide both.
-   The factory method `Boolean.valueOf(String)` is preferable to the `Boolean(String)` constructor (deprecated in Java 9).
-   The constructor must create a new object each time it is called.
-   The factory method is never required to do so and can return cached instances.

In addition to reusing immutable objects, you can also reuse mutable objects if you know they won’t be modified.

---

## Reusing Expensive Objects

Some object creations are much more expensive than others. If you need such an "expensive object" repeatedly, it is advisable to cache it for reuse.

### The Problem: `String.matches`
The `String.matches` method is the easiest way to check if a string matches a regular expression, but it is not suitable for repeated use in performance-critical situations. Internally, it creates a new `Pattern` instance for the regular expression on every call, which is then eligible for garbage collection. Compiling a regular expression into a `Pattern` instance is an expensive operation.

**Inefficient Implementation:**
```java
// Performance can be greatly improved!
static boolean isRomanNumeral(String s) {
    return s.matches("^(?=.)M*(C[MD]|D?C{0,3})"
        + "(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");
}
```

### The Solution: Cache the `Pattern` Instance
To improve performance, explicitly compile the regular expression into a `Pattern` instance (which is immutable) as part of class initialization, cache it in a `static final` field, and reuse that same instance for every method invocation.

**Improved Implementation:**
```java
// Reusing expensive object for improved performance
public class RomanNumerals {
    private static final Pattern ROMAN = Pattern.compile(
        "^(?=.)M*(C[MD]|D?C{0,3})"
        + "(X[CL]|L?X{0,3})(I[XV]|V?I{0,3})$");

    static boolean isRomanNumeral(String s) {
        return ROMAN.matcher(s).matches();
    }
}
```
This improved version can be significantly faster (e.g., 6.5 times faster in tests). It also improves clarity by giving a readable name to the compiled pattern.

> [!note] On Lazy Initialization
> While it is possible to lazily initialize the `ROMAN` field to avoid creating it if the method is never called, this is generally not recommended. It complicates the implementation with no measurable performance improvement in most cases.

---

## Less Obvious Cases of Object Reuse

### Adapters (Views)
An adapter is an object that delegates to a backing object, providing an alternative interface. Since an adapter has no state beyond that of its backing object, there’s no need to create more than one instance of a given adapter for a given object.

For example, the `Map.keySet()` method returns a `Set` view of the `Map`. Every call to `keySet` on a given `Map` object may return the exact same `Set` instance. Although the returned `Set` is mutable, all returned objects are functionally identical because they are all backed by the same `Map` instance. Creating multiple instances of the `keySet` view is unnecessary.

### Autoboxing
Autoboxing allows mixing of primitive and boxed primitive types, but it can lead to the unintentional creation of unnecessary objects.

Consider this method to sum numbers:
```java
// Hideously slow! Can you spot the object creation?
private static long sum() {
    Long sum = 0L; // Creates unnecessary Long instances
    for (long i = 0; i <= Integer.MAX_VALUE; i++) {
        sum += i; // Unboxes `sum`, adds `i`, then re-boxes into a new `Long`
    }
    return sum;
}
```
The variable `sum` is declared as a `Long` instead of a `long`. This means that on each iteration of the loop, a new `Long` instance is created. This program constructs about 2<sup>31</sup> unnecessary `Long` instances.

Changing the declaration of `sum` from `Long` to `long` can reduce the runtime dramatically. The lesson is clear: **prefer primitives to boxed primitives, and watch out for unintentional autoboxing.**

---

## Important Counterpoints

### Object Creation Can Be Cheap
This item should not be misconstrued to imply that all object creation is expensive and should be avoided. The creation and reclamation of small objects whose constructors do little explicit work is cheap on modern JVMs. Creating objects to enhance clarity and simplicity is generally a good thing.

### Avoid Custom Object Pools
Avoiding object creation by maintaining your own object pool is a bad idea unless the objects are extremely heavyweight (e.g., database connections). Generally, custom object pools clutter code, increase memory footprint, and harm performance. Modern JVM garbage collectors are highly optimized and easily outperform manual pools for lightweight objects.

### Defensive Copying
This item is the counterpoint to Item 50 on defensive copying.
-   **Item 6 says:** "Don’t create a new object when you should reuse an existing one."
-   **Item 50 says:** "Don’t reuse an existing object when you should create a new one."

The penalty for failing to make a defensive copy when required is far greater (insidious bugs, security holes) than the penalty for needlessly creating a duplicate object (affects style and performance).