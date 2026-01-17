#Java #EffectiveJava #BestPractice #API_Design #Encapsulation #InformationHiding

The single most important factor that distinguishes a well-designed component from a poorly designed one is the degree to which it hides its internal data and implementation details. This concept, known as **information hiding** or **encapsulation**, is a fundamental tenet of software design.

A well-designed component cleanly separates its API from its implementation. Components then communicate only through their APIs and are oblivious to each other's inner workings.

---

## Benefits of Information Hiding

Information hiding decouples the components of a system, which provides several major benefits:
-   **Parallel Development:** Speeds up system development because components can be developed in parallel.
-   **Easier Maintenance:** Components can be understood, debugged, or replaced more quickly with little fear of harming other components.
-   **Effective Performance Tuning:** Once profiling has identified a performance bottleneck, the responsible component can be optimized in isolation without affecting the correctness of others.
-   **Increased Software Reuse:** Loosely coupled components often prove useful in contexts other than the ones for which they were originally developed.
-   **Reduced Risk:** Individual components may prove successful and reusable even if the larger system does not.

---

## The Rule of Thumb

The rule of thumb is simple: **make each class or member as inaccessible as possible.** Use the lowest possible access level consistent with the proper functioning of the software.

### Top-Level Classes and Interfaces
For top-level (non-nested) classes and interfaces, there are only two possible access levels:
-   **`public`:** The class/interface is part of the exported API.
-   **`package-private` (default):** The class/interface is part of the implementation.

If a top-level class or interface can be made `package-private`, it should be. This allows you to modify, replace, or eliminate it in a subsequent release without fear of harming existing clients. If you make it `public`, you are obligated to support it forever to maintain compatibility.

If a `package-private` top-level class is used by only one other class, consider making it a `private static` nested class of the sole class that uses it (Item 24).

### Members
For members (fields, methods, nested classes/interfaces), there are four access levels, in order of increasing accessibility:

1.  **`private`:** Accessible only from the top-level class where it is declared.
2.  **`package-private` (default):** Accessible from any class in the package where it is declared.
3.  **`protected`:** Accessible from subclasses of the class where it is declared and from any class in the same package.
4.  **`public`:** Accessible from anywhere.

After carefully designing a class's public API, your reflex should be to **make all other members `private`**. Only remove the `private` modifier (making the member `package-private`) if another class in the same package genuinely needs to access it.

For members of public classes, a huge increase in accessibility occurs when the access level goes from `package-private` to `protected`. A `protected` member is part of the class's exported API, must be supported forever, and represents a public commitment to an implementation detail. The need for `protected` members should be relatively rare.

> [!note] Overriding Methods
> A method that overrides a superclass method cannot have a more restrictive access level in the subclass than in the superclass. This is necessary to preserve the Liskov substitution principle. A special case of this is that if a class implements an interface, all methods from the interface must be declared `public` in the class.

---

## Public Fields

Instance fields of public classes should **rarely be public** (Item 16).
-   If an instance field is non-final or refers to a mutable object, making it `public` gives up the ability to enforce invariants or take action when the field is modified. Classes with public mutable fields are not generally thread-safe.
-   Even if a field is `final` and refers to an immutable object, making it `public` gives up the flexibility to change the internal data representation in the future.

The same advice applies to `static` fields, with one exception: you can expose constants via `public static final` fields, provided they contain either primitive values or references to immutable objects.

> [!danger] Do Not Expose Mutable Arrays
> A nonzero-length array is always mutable. It is wrong for a class to have a `public static final` array field or an accessor that returns such a field. Clients will be able to modify the contents of the array, which is a frequent source of security holes.
> 
> **Potential security hole:**
> ```java
> public static final Thing[] VALUES = { ... };
> ```
> **To fix this, you have two options:**
> 1.  Make the array `private` and add a public immutable `List`:
>     ```java
>     private static final Thing[] PRIVATE_VALUES = { ... };
>     public static final List<Thing> VALUES =
>         Collections.unmodifiableList(Arrays.asList(PRIVATE_VALUES));
>     ```
> 2.  Make the array `private` and add a public method that returns a *copy* of the private array:
>     ```java
>     private static final Thing[] PRIVATE_VALUES = { ... };
>     public static final Thing[] values() {
>         return PRIVATE_VALUES.clone();
>     }
>     ```

---

## The Module System (Java 9+)

As of Java 9, the module system introduces two additional, implicit access levels. A module can explicitly export some of its packages.
-   `public` and `protected` members of unexported packages are inaccessible outside the module.
-   Within the module, accessibility is unaffected.

This allows classes to be shared among packages within a module without making them visible to the entire world. However, these access levels are largely advisory; if a module's JAR file is placed on the classpath instead of the module path, the access protection is lost (except for the JDK itself, where it is strictly enforced). Given the complexity of the module system, it seems best to avoid it unless you have a compelling need.

---

## Conclusion

Reduce the accessibility of program elements as much as is practical. After designing a minimal public API, you should prevent any stray classes, interfaces, or members from becoming part of the API. With the exception of `public static final` fields serving as constants, public classes should have no public fields. Ensure that objects referenced by `public static final` fields are immutable.