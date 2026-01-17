#Java #EffectiveJava #BestPractice #API_Design #Serialization

**Do not accept the default serialized form without first considering whether it is appropriate.** Accepting the default serialized form should be a conscious decision that this encoding is reasonable from the standpoint of flexibility, performance, and correctness.

If a class implements `Serializable` and uses the default serialized form, you can never completely escape from its initial implementation. The default serialized form will forever be tied to the class’s original internal representation, making its `private` and `package-private` instance fields part of its exported API.

---

## Default Serialized Form vs. Logical Data

-   The **default serialized form** is a reasonably efficient encoding of the *physical representation* of the object graph. It describes the data in the object and all reachable objects, and the topology of their interconnections.
-   The **ideal serialized form** contains only the *logical data* represented by the object, independent of its physical representation.

The default serialized form is likely to be appropriate only if an object’s physical representation is identical to its logical content.

**Good Candidate for Default Form:**
A `Name` class with `private final` fields for `lastName`, `firstName`, and `middleName` is a good candidate, as its physical representation mirrors its logical content.
```java
public class Name implements Serializable {
    /**
     * Last name. Must be non-null.
     * @serial
     */
    private final String lastName;
    // ... other fields ...
}
```
Even in this case, a `readObject` method is often required to ensure invariants and security (Item 88, 90). The `@serial` Javadoc tag should be used to document the fields that constitute the public API that is the serialized form.

**Awful Candidate for Default Form:**
A `StringList` class backed by a doubly linked list is a terrible candidate.
```java
public final class StringList implements Serializable {
    private int size = 0;
    private Entry head = null;

    private static class Entry implements Serializable {
        String data;
        Entry next;
        Entry previous;
    }
    // ...
}
```

### Disadvantages of the Default Form for a `StringList`
Using the default serialized form when an object’s physical representation differs substantially from its logical content has four disadvantages:

1.  **It permanently ties the exported API to the current internal representation.** The private `StringList.Entry` class becomes part of the public API. If the representation changes in the future, the class will still need to handle the old linked list representation.
2.  **It can consume excessive space.** The serialized form unnecessarily represents every entry and all links, which are mere implementation details.
3.  **It can consume excessive time.** The serialization logic must perform an expensive graph traversal because it has no knowledge of the object graph's topology.
4.  **It can cause stack overflows.** The default serialization procedure performs a recursive traversal of the object graph, which can cause `StackOverflowError` for even moderately sized object graphs.

---

## A Custom Serialized Form

A reasonable serialized form for `StringList` would be the number of strings, followed by the strings themselves. This represents the logical data, stripped of physical implementation details.

This is implemented by providing `writeObject` and `readObject` methods. The `transient` modifier indicates that a field should be omitted from the default serialized form.

```java
public final class StringList implements Serializable {
    private transient int size = 0;
    private transient Entry head = null;

    // Entry class is no longer Serializable
    private static class Entry { /* ... */ }

    /**
     * Serialize this {@code StringList} instance.
     *
     * @serialData The size of the list (the number of strings
     * it contains) is emitted ({@code int}), followed by all of
     * its elements (each a {@code String}), in the proper
     * sequence.
     */
    private void writeObject(ObjectOutputStream s) throws IOException {
        s.defaultWriteObject();
        s.writeInt(size);
        for (Entry e = head; e != null; e = e.next)
            s.writeObject(e.data);
    }

    private void readObject(ObjectInputStream s) throws IOException, ClassNotFoundException {
        s.defaultReadObject();
        int numElements = s.readInt();
        for (int i = 0; i < numElements; i++)
            add((String) s.readObject());
    }
    // ...
}
```
-   The private `writeObject` method's documentation uses the `@serialData` tag to document the custom format for Javadoc.
-   The first thing `writeObject` does is invoke `defaultWriteObject`, and the first thing `readObject` does is invoke `defaultReadObject`, even though all fields are `transient`. This is required by the specification and makes it possible to add non-transient instance fields in a later release while preserving backward and forward compatibility.

Any object whose invariants are tied to implementation-specific details (like a hash table) **must** have a custom serialized form. Accepting the default form would be a serious bug, as deserializing it could yield an object with corrupt invariants.

### `transient` Fields
-   Before deciding to make a field non-`transient`, convince yourself that its value is part of the logical state of the object.
-   Every instance field that can be declared `transient` should be. This includes derived fields (like a cached hash code) and fields tied to a specific JVM run (like a pointer to a native data structure).
-   If you use the default serialized form and have `transient` fields, remember they will be initialized to their default values upon deserialization (`null`, `0`, `false`). If these defaults are unacceptable, you must provide a `readObject` method to restore them to acceptable values.

### Synchronization
If you have a thread-safe object that achieves its thread safety by synchronizing every method, and you use the default serialized form, you must also synchronize your `writeObject` method.
```java
private synchronized void writeObject(ObjectOutputStream s) throws IOException {
    s.defaultWriteObject();
}
```

### `serialVersionUID`
**Declare an explicit `serialVersionUID` in every serializable class you write.**
```java
private static final long serialVersionUID = 123456789L; // Use a random long
```
-   This eliminates the `serialVersionUID` as a potential source of incompatibility.
-   If you do not provide one, an expensive computation is performed to generate one at runtime.
-   If you want to make a new version of a class that is incompatible with existing versions, merely change the value in the `serialVersionUID` declaration.

---

## Conclusion

If a class must be serializable, think hard about what its serialized form should be. Use the default serialized form only if it is a reasonable description of the logical state of the object. Otherwise, design a custom serialized form that aptly describes the object. Allocate as much time to designing the serialized form as you would to designing an exported method. Choosing the wrong serialized form can have a permanent, negative impact on the complexity and performance of a class.