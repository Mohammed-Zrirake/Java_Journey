#Java #EffectiveJava #BestPractice #API_Design #Interfaces #Annotations

A **marker interface** is an interface that contains no method declarations. It merely designates (or "marks") a class that implements it as having some specific property. The `Serializable` interface is a classic example: a class implements it to indicate that its instances can be written to an `ObjectOutputStream`.

It is sometimes said that marker annotations (Item 39) make marker interfaces obsolete. This assertion is incorrect.

---

## Marker Interfaces vs. Marker Annotations

### Advantages of Marker Interfaces

1.  **Marker interfaces define a type; marker annotations do not.**
    This is the foremost advantage. The existence of a marker interface as a type allows you to catch errors at compile time that you couldn't catch until runtime if you used a marker annotation.

    A method can use a marker interface as the type for a parameter. This allows the compiler to enforce that only objects with the specific marking are passed to that method. For example, `ObjectOutputStream.writeObject` could have declared its parameter to be of type `Serializable`. Had it done so, an attempt to serialize an unserializable object would have been detected at compile time.

2.  **Marker interfaces can be targeted more precisely.**
    If an annotation type is declared with `@Target(ElementType.TYPE)`, it can be applied to any class or interface. Suppose you have a marker that is applicable only to implementations of a particular interface. If you define it as a marker interface, you can have it `extend` the sole interface to which it is applicable. This guarantees that all marked types are also subtypes of that specific interface.

    Arguably, the `Set` interface acts as such a restricted marker interface. It is applicable only to `Collection` subtypes but adds no new methods. (It is not generally considered a marker interface because it refines the contracts of several `Collection` methods.)

### The Advantage of Marker Annotations

The chief advantage of marker annotations over marker interfaces is that they are part of the larger annotation facility. Therefore, marker annotations allow for consistency in annotation-based frameworks that already make heavy use of annotations.

---

## When to Use Which

The decision of whether to use a marker interface or a marker annotation depends on the intended use of the marker.

-   You **must** use an **annotation** if the marker applies to any program element other than a class or interface (e.g., methods, fields), because only classes and interfaces can implement or extend an interface.

If the marker applies only to classes and interfaces, ask yourself this question:
> **"Might I want to write one or more methods that accept only objects that have this marking?"**

-   If the answer is **yes**, you should use a **marker interface**. This will allow you to use the interface as a parameter type for those methods, resulting in the significant benefit of compile-time type checking.
-   If you can convince yourself that you’ll never want to write a method that accepts only objects with the marking, then you’re probably better off using a **marker annotation**. If the marking is also part of a framework that makes heavy use of annotations, then a marker annotation is the clear choice.

> [!tip]
> If you find yourself writing a marker annotation type whose target is `ElementType.TYPE`, take the time to figure out whether it really should be an annotation type or whether a marker interface would be more appropriate.

---

## Conclusion

Marker interfaces and marker annotations both have their uses.
-   If you want to define a type that does not have any new methods associated with it, a **marker interface** is the way to go.
-   If you want to mark program elements other than classes and interfaces, or to fit the marker into an annotation-heavy framework, then a **marker annotation** is the correct choice.

In a sense, this item is the inverse of Item 22.
-   **Item 22:** "If you don’t want to define a type, don’t use an interface." (e.g., constant interfaces)
-   **Item 41:** "If you *do* want to define a type, do use an interface."