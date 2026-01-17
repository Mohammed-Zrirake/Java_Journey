#Java #EffectiveJava #BestPractice #Security #Serialization #SingletonPattern #InstanceControl

If a singleton class implements `Serializable`, it will no longer be a singleton. The deserialization process, whether using the default form or a custom `readObject`, creates a new instance. This new instance will not be the same one created at class initialization time.

---

## The `readResolve` Feature

The `readResolve` feature allows you to substitute another instance for the one created by `readObject`.
-   If the class of an object being deserialized defines a `readResolve` method with the proper declaration, this method is invoked on the newly created object after it is deserialized.
-   The object reference returned by `readResolve` is then returned in place of the newly created object.
-   In most uses, no reference to the newly created object is retained, so it immediately becomes eligible for garbage collection.

**Example `readResolve` for a Singleton:**
```java
// readResolve for instance control - you can do better!
private Object readResolve() {
    // Return the one true Elvis and let the garbage collector
    // take care of the Elvis impersonator.
    return INSTANCE;
}
```
This method ignores the deserialized object and returns the distinguished singleton instance, seemingly guaranteeing the singleton property.

---

## The `readResolve` Security Vulnerability

If you depend on `readResolve` for instance control, all instance fields with object reference types **must** be declared `transient`. Otherwise, a determined attacker can secure a reference to the partially deserialized object before its `readResolve` method is run.

**Broken Singleton with a non-transient field:**
```java
// Broken singleton - has nontransient object reference field!
public class Elvis implements Serializable {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { }

    private String[] favoriteSongs = { "Hound Dog", "Heartbreak Hotel" };
    
    public void printFavorites() {
        System.out.println(Arrays.toString(favoriteSongs));
    }
    
    private Object readResolve() {
        return INSTANCE;
    }
}
```

### The Attack
An attacker can craft a byte stream containing a "stealer" object.
1.  The stealer class has a `readResolve` method and an instance field that will hold a reference to the singleton.
2.  In the serialization stream, the singleton's non-transient field (`favoriteSongs`) is replaced with an instance of the stealer. This creates a circularity: the singleton contains the stealer, and the stealer will refer to the singleton.
3.  During deserialization, because the singleton contains the stealer, the stealer's `readResolve` method runs first.
4.  At this point, the stealer's instance field refers to the partially deserialized (and as yet unresolved) singleton. The stealer's `readResolve` method can then copy this reference into a `static` field, "stealing" it.
5.  The stealer's `readResolve` method then returns an object of the correct type for the field it was placed in (e.g., a `String[]`), to avoid a `ClassCastException`.

This attack allows an attacker to gain a reference to the "impersonator" instance before it is discarded by the singleton's `readResolve` method, thus breaking the singleton guarantee.

You could fix this specific problem by declaring the `favoriteSongs` field `transient`, but a better solution exists.

---

## The Preferred Solution: `enum` Types

If you write your serializable instance-controlled class as a single-element `enum` type (Item 3), Java guarantees that there can be no instances besides the declared constants.

**Enum Singleton - The Preferred Approach:**
```java
public enum Elvis {
    INSTANCE;

    private String[] favoriteSongs = { "Hound Dog", "Heartbreak Hotel" };
    
    public void printFavorites() {
        System.out.println(Arrays.toString(favoriteSongs));
    }
}
```
This approach is immune to the `readResolve` stealer attack and other sophisticated serialization or reflection attacks.

---

## When `readResolve` is Still Necessary

The use of `readResolve` for instance control is not obsolete. If you have to write a serializable instance-controlled class whose instances are not known at compile time, you will not be able to represent the class as an `enum` type.

### Accessibility of `readResolve`
The accessibility of the `readResolve` method is significant.
-   On a `final` class, it should be `private`.
-   On a non-`final` class:
    -   If `private`, it will not apply to any subclasses.
    -   If `package-private`, it will apply only to subclasses in the same package.
    -   If `protected` or `public`, it will apply to all subclasses that do not override it.
-   If `readResolve` is `protected` or `public` and a subclass does not override it, deserializing a subclass instance will produce a **superclass instance**, which is likely to cause a `ClassCastException`.

---

## Conclusion

-   Use `enum` types to enforce instance control invariants wherever possible.
-   If this is not possible and you need a class to be both `Serializable` and instance-controlled, you must provide a `readResolve` method.
-   When providing a `readResolve` method for instance control, ensure that all of the class’s instance fields are either primitive or `transient`.