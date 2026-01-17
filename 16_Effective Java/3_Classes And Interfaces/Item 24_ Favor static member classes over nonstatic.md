#Java #EffectiveJava #BestPractice #Classes #NestedClasses #InnerClasses

A nested class is a class defined within another class. It should exist only to serve its enclosing class. If a nested class is useful in another context, it should be a top-level class.

There are four kinds of nested classes. All but the first kind are known as **inner classes**.

1.  **Static member classes**
2.  **Nonstatic member classes**
3.  **Anonymous classes**
4.  **Local classes**

---

## 1. Static Member Classes

A static member class is the simplest kind of nested class. It can be thought of as an ordinary class that happens to be declared inside another class and has access to all of the enclosing class's members, even those declared `private`.

-   It is a `static` member of its enclosing class and obeys the same accessibility rules as other static members.
-   One common use is as a `public` helper class, useful only in conjunction with its outer class (e.g., a `Calculator.Operation` enum).
-   A common use of `private static` member classes is to represent components of the object represented by their enclosing class. For example, many `Map` implementations use a `private static` `Entry` class for each key-value pair. The entry is associated with the map, but its methods (`getKey`, `getValue`) do not need access to the map instance itself.

---

## 2. Nonstatic Member Classes

Syntactically, the only difference from a static member class is the absence of the `static` modifier. However, the two are very different.

-   Each instance of a nonstatic member class is **implicitly associated with an enclosing instance** of its containing class.
-   This association is established when the instance is created and cannot be modified.
-   Within its instance methods, you can invoke methods on the enclosing instance or obtain a reference to it using the qualified `this` construct (e.g., `EnclosingClass.this`).
-   The association takes up space in the nonstatic member class instance and adds time to its construction.
-   It is impossible to create an instance of a nonstatic member class without first having an instance of its enclosing class.
-   One common use is to define an **Adapter** that allows an instance of the outer class to be viewed as an instance of some unrelated class. Collection implementations, for example, typically use nonstatic member classes to implement their iterators and collection views (`keySet`, `entrySet`).

```java
// Typical use of a nonstatic member class
public class MySet<E> extends AbstractSet<E> {
    // ...
    @Override public Iterator<E> iterator() {
        return new MyIterator();
    }

    private class MyIterator implements Iterator<E> {
        // ... has implicit access to the MySet instance
    }
}
```

> [!important] The Key Rule
> **If you declare a member class that does not require access to an enclosing instance, always put the `static` modifier in its declaration.** If you omit it, each instance will have a hidden, extraneous reference to its enclosing instance. This wastes time and space and can result in the enclosing instance being retained when it would otherwise be eligible for garbage collection, causing a potentially catastrophic memory leak.

---

## 3. Anonymous Classes

-   An anonymous class has no name. It is not a member of its enclosing class.
-   It is simultaneously declared and instantiated at the point of use.
-   It has an enclosing instance if and only if it occurs in a nonstatic context.
-   It cannot have any `static` members other than constant variables.
-   **Limitations:**
    -   You can't instantiate them except at the point they are declared.
    -   You can't perform `instanceof` tests or anything else that requires naming the class.
    -   You can't declare one to implement multiple interfaces or to extend a class and implement an interface at the same time.
    -   Clients can't invoke any members except those it inherits from its supertype.
-   Because they occur in the midst of expressions, they must be kept short (about ten lines or fewer) to maintain readability.
-   Before lambdas, they were the preferred way to create small function objects on the fly, but lambdas are now preferred (Item 42). They are also commonly used in static factory method implementations.

---

## 4. Local Classes

-   Local classes are the least frequently used of the four kinds.
-   A local class can be declared practically anywhere a local variable can be declared and obeys the same scoping rules.
-   Like member classes, they have names and can be used repeatedly.
-   Like anonymous classes, they have enclosing instances only if defined in a nonstatic context and cannot contain static members.
-   They should be kept short to maintain readability.

---

## Conclusion: A Recap of When to Use Each Type

-   If a nested class needs to be visible outside of a single method, or is too long to fit comfortably inside a method, use a **member class**.
    -   If each instance of the member class needs a reference to its enclosing instance, make it **nonstatic**.
    -   Otherwise, make it **static**.
-   If the class belongs inside a method:
    -   If you need to create instances from only one location and there is a pre-existing type that characterizes the class (an interface or superclass), make it an **anonymous class**.
    -   Otherwise, make it a **local class**.