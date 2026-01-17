#Java #EffectiveJava #BestPractice #API_Design #UtilityClass

Some classes are designed as groupings of static methods and static fields and are not meant to be instantiated. An instance of such a "utility class" would be nonsensical.

---

## Valid Uses for Utility Classes

While sometimes abused, utility classes have valid uses:
-   Grouping related methods that operate on primitive values or arrays (e.g., `java.lang.Math`, `java.util.Arrays`).
-   Grouping static methods, including factories, for objects that implement an interface (e.g., `java.util.Collections`).
-   Grouping methods that operate on a `final` class, as these methods cannot be placed in a subclass.

## The Problem: Unintentional Instantiability

In the absence of any explicit constructors, the Java compiler provides a public, parameterless **default constructor**. To a user of the API, this constructor is indistinguishable from any other, making the class unintentionally instantiable.

> [!warning] Making the class `abstract` does not work.
> An abstract class can be subclassed, and the subclass can be instantiated. This also misleads users into thinking the class was designed for inheritance.

---

## The Solution: The Private Constructor Idiom

A class can be made noninstantiable by including a private constructor. Since a default constructor is only generated if a class contains no explicit constructors, adding a private one effectively blocks instantiation from outside the class.

**Example:**
```java
// Noninstantiable utility class
public class UtilityClass {
    // Suppress default constructor for noninstantiability
    private UtilityClass() {
        // This code is to prevent instantiation, even from within the class itself.
        throw new AssertionError();
    }

    // ... static methods and fields
}
```

### Breakdown of the Idiom
1.  **Private Constructor:** The constructor is declared `private`, making it inaccessible from outside the class.
2.  **`AssertionError`:** Throwing an `AssertionError` is not strictly required, but it provides insurance against the constructor being accidentally invoked from within the class itself. It guarantees that the class will never be instantiated under any circumstances.

> [!tip]
> This idiom is mildly counterintuitive because a constructor is provided expressly so that it cannot be invoked. It is therefore wise to include a comment explaining its purpose.

## Side Effect: Prevents Subclassing

This idiom also prevents the class from being subclassed. All subclass constructors must invoke a superclass constructor, either explicitly or implicitly. With this idiom, a subclass would have no accessible superclass constructor to invoke, resulting in a compile-time error.