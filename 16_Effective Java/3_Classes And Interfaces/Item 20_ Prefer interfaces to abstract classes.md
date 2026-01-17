#Java #EffectiveJava #BestPractice #API_Design #Interfaces #AbstractClasses

Java has two primary mechanisms to define a type that permits multiple implementations: interfaces and abstract classes. While both can provide implementations for some instance methods (with default methods in interfaces as of Java 8), they have a major difference in how they are used.

---

## The Advantages of Interfaces

### 1. Existing Classes Can Be Easily Retrofitted
Existing classes can be easily modified to implement a new interface. This involves adding the required methods and an `implements` clause to the class declaration. In contrast, existing classes generally cannot be retrofitted to extend a new abstract class. To have two classes extend the same abstract class, it must be placed high up in the type hierarchy, which can cause collateral damage by forcing all descendants to subclass it, whether appropriate or not.

### 2. Interfaces Are Ideal for Defining Mixins
A **mixin** is a type that a class can implement in addition to its "primary type" to declare that it provides some optional behavior. `Comparable` is a classic mixin interface, allowing a class to declare that its instances have a natural ordering.

Abstract classes cannot be used to define mixins because a class cannot have more than one parent, and there is no reasonable place in the class hierarchy to insert a mixin.

### 3. Interfaces Allow for Nonhierarchical Type Frameworks
Type hierarchies are not always a good fit for organizing concepts. Interfaces allow a single class to implement multiple types, enabling the construction of nonhierarchical type frameworks.

For example, a `Singer` interface and a `Songwriter` interface can both be implemented by a single class. A third interface, `SingerSongwriter`, can even extend both.
```java
public interface Singer { /* ... */ }
public interface Songwriter { /* ... */ }

public interface SingerSongwriter extends Singer, Songwriter { /* ... */ }
```
The alternative with classes would be a bloated class hierarchy that contains a separate class for every supported combination of attributes, leading to a combinatorial explosion.

### 4. Interfaces Enable Safe Functionality Enhancements
Interfaces enable safe and powerful functionality enhancements via the **wrapper class idiom** (Item 18). If you use abstract classes to define types, you leave programmers who want to add functionality with no alternative but inheritance, which is more fragile.

---

## Skeletal Implementation Classes

You can combine the advantages of interfaces and abstract classes by providing an **abstract skeletal implementation class** to go with an interface.
-   The **interface** defines the type, possibly providing some default methods.
-   The **skeletal implementation** implements the remaining non-primitive interface methods on top of the primitive ones, taking most of the work out of implementing the interface. This is an example of the **Template Method pattern**.

By convention, skeletal implementation classes are named `AbstractInterface` (e.g., `AbstractCollection`, `AbstractSet`, `AbstractList`).

The beauty of this pattern is that extending the skeletal implementation is the obvious choice for most implementors, but it is strictly optional. If a class cannot extend the skeletal implementation (e.g., because it already extends another class), it can still implement the interface directly. The class can then still benefit from any default methods on the interface.

Furthermore, a class can **simulate multiple inheritance** by containing a private inner class that extends the skeletal implementation and forwarding method calls to it.

### Writing a Skeletal Implementation
1.  Study the interface and decide which methods are the primitives. These will be the `abstract` methods in your skeletal implementation.
2.  Provide `default` methods in the interface for all methods that can be implemented on top of the primitives. You cannot provide default methods for `Object` methods like `equals` and `hashCode`.
3.  If any methods remain, write a class declared to implement the interface, with implementations for those remaining methods. This is your skeletal implementation class.

**Example: `AbstractMapEntry`**
The `Map.Entry` interface's primitives are `getKey`, `getValue`, and optionally `setValue`. The `equals`, `hashCode`, and `toString` methods can be implemented in terms of these primitives. Since `Object` methods cannot be default methods, they must be placed in a skeletal implementation class.
```java
// Skeletal implementation class
public abstract class AbstractMapEntry<K,V> implements Map.Entry<K,V> {
    // Entries in a modifiable map must override this method
    @Override public V setValue(V value) {
        throw new UnsupportedOperationException();
    }
    // Implements the general contract of Map.Entry.equals
    @Override public boolean equals(Object o) {
        if (o == this) return true;
        if (!(o instanceof Map.Entry)) return false;
        Map.Entry<?,?> e = (Map.Entry) o;
        return Objects.equals(e.getKey(), getKey())
            && Objects.equals(e.getValue(), getValue());
    }
    // Implements the general contract of Map.Entry.hashCode
    @Override public int hashCode() {
        return Objects.hashCode(getKey()) ^ Objects.hashCode(getValue());
    }
    // ...
}
```
Because skeletal implementations are designed for inheritance, you must follow all design and documentation guidelines from Item 19.

A minor variant is the **simple implementation** (e.g., `AbstractMap.SimpleEntry`), which is a concrete (non-abstract), simplest-possible working implementation that can be used as-is or subclassed.

---

## Conclusion

-   An **interface** is generally the best way to define a type that permits multiple implementations.
-   If you export a nontrivial interface, you should strongly consider providing a **skeletal implementation** to go with it.
-   To the extent possible, provide the skeletal implementation via **default methods** on the interface so that all implementors can use it.
-   However, restrictions on interfaces (e.g., inability to override `Object` methods or contain instance fields) often mandate that a skeletal implementation take the form of a separate **abstract class**.