#Java #EffectiveJava #BestPractice #DesignPrinciple #Composition #Inheritance #Encapsulation

Inheritance is a powerful way to achieve code reuse, but used inappropriately, it leads to fragile software. Inheriting from ordinary concrete classes across package boundaries is dangerous.

The problems discussed in this item apply to **implementation inheritance** (when one class `extends` another), not to **interface inheritance** (when a class `implements` an interface or when one interface `extends` another).

---

## The Problem with Inheritance

Unlike method invocation, **inheritance violates encapsulation**. A subclass depends on the implementation details of its superclass for its proper function. The superclass's implementation may change from release to release, and if it does, the subclass may break, even though its code has not been touched.

### Example of Fragility: `InstrumentedHashSet`
Suppose we extend `HashSet` to count the number of elements added. `HashSet` has `add` and `addAll` methods, so we override both.

```java
// Broken - Inappropriate use of inheritance!
public class InstrumentedHashSet<E> extends HashSet<E> {
    private int addCount = 0;
    // ... constructors ...

    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
    public int getAddCount() {
        return addCount;
    }
}
```
If we call `s.addAll(List.of("a", "b", "c"))`, we would expect `getAddCount()` to return 3, but it returns 6. This is because `HashSet`'s `addAll` method is implemented on top of its `add` method. Our `addAll` override adds 3, then `super.addAll` calls our overridden `add` method three times, adding 3 more. Each element is double-counted.

This reliance on the superclass's implementation details ("self-use") makes the subclass fragile, as these details are not part of the public API and can change in future releases.

### Other Causes of Fragility
-   **Reimplementing Superclass Methods:** To fix the self-use problem, one might try to reimplement the `addAll` method. This is difficult, time-consuming, error-prone, and may harm performance.
-   **New Superclass Methods:** If a superclass acquires a new method in a subsequent release, it can introduce security holes. For example, if a subclass guarantees a predicate is satisfied on all inserted elements by overriding all insertion methods, a new insertion method in the superclass would bypass this check.
-   **Accidental Overrides:** If you add a new method to a subclass, and a later release of the superclass adds a method with the same signature, your method now becomes an override. It is unlikely that your method will fulfill the new, unwritten contract.

---

## The Solution: Composition and Forwarding

Instead of extending an existing class, give your new class a **private field that references an instance of the existing class**. This design is called **composition**.

Each instance method in the new class then invokes the corresponding method on the contained instance and returns the results. This is known as **forwarding**, and the methods are called **forwarding methods**.

This creates a **wrapper class** (also known as the **Decorator pattern**) that is robust and has no dependencies on the implementation details of the wrapped class.

**Example using Composition:**
The implementation can be split into the wrapper class itself and a reusable forwarding class.
```java
// Wrapper class - uses composition in place of inheritance
public class InstrumentedSet<E> extends ForwardingSet<E> {
    private int addCount = 0;

    public InstrumentedSet(Set<E> s) {
        super(s);
    }

    @Override public boolean add(E e) {
        addCount++;
        return super.add(e);
    }
    @Override public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);
    }
    public int getAddCount() {
        return addCount;
    }
}

// Reusable forwarding class (implements the Set interface)
public class ForwardingSet<E> implements Set<E> {
    private final Set<E> s;
    public ForwardingSet(Set<E> s) { this.s = s; }

    // Forwarding methods for every method in the Set interface
    public void clear()               { s.clear(); }
    public boolean contains(Object o) { return s.contains(o); }
    public int size()                 { return s.size(); }
    public boolean add(E e)           { return s.add(e); }
    // ... and so on for all other Set methods ...
    @Override public boolean equals(Object o) { return s.equals(o); }
    @Override public int hashCode()           { return s.hashCode(); }
    @Override public String toString()        { return s.toString(); }
}
```
This design is robust and flexible. The `InstrumentedSet` can be used to "decorate" any `Set` implementation (`HashSet`, `TreeSet`, etc.) with instrumentation functionality.

### Disadvantages of Wrapper Classes
-   **Callbacks:** Wrapper classes are not suited for use in callback frameworks. Because a wrapped object doesn't know about its wrapper, it passes a reference to itself (`this`), and callbacks elude the wrapper. This is known as the **SELF problem**.
-   **Tedium:** Writing forwarding methods is tedious. However, reusable forwarding classes can be written once per interface, and libraries like Guava provide them for all collection interfaces.
-   **Performance:** The performance impact of forwarding and the memory footprint of wrapper objects have little impact in practice.

---

## When to Use Inheritance

Inheritance is appropriate only in circumstances where the subclass really is a **subtype** of the superclass. A class `B` should extend a class `A` only if an **"is-a"** relationship exists between them. Ask yourself: "Is every `B` really an `A`?" If the answer is no, composition is likely the better choice.

There are many violations of this principle in the Java platform libraries (e.g., `Stack` extending `Vector`, `Properties` extending `Hashtable`). In these cases, composition would have been preferable. Using inheritance where composition is appropriate can needlessly expose implementation details and tie your API to a flawed superclass API. Composition allows you to design a new API that hides these flaws.

---

## Conclusion

Inheritance is powerful but problematic because it violates encapsulation. It is appropriate only when a genuine subtype ("is-a") relationship exists. Even then, it can be fragile if the superclass is not designed for extension.

To avoid this fragility, **use composition and forwarding instead of inheritance**, especially if an appropriate interface exists to implement a wrapper class. Not only are wrapper classes more robust than subclasses, they are also more powerful.