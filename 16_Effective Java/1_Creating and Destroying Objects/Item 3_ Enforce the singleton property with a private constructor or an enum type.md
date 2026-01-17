#Java #EffectiveJava #BestPractice #DesignPattern #SingletonPattern

A singleton is a class that is instantiated exactly once. Singletons typically represent either a stateless object, such as a function, or a system component that is intrinsically unique.

> [!warning] Testing Considerations
> Making a class a singleton can make it difficult to test its clients. It is impossible to substitute a mock implementation for a singleton unless it implements an interface that can serve as its type.

There are two common ways to implement singletons, both based on keeping the constructor private and exporting a public static member to provide access to the sole instance. A third, often preferred, approach uses an `enum`.

---

## 1. Public Final Field

This approach exposes the sole instance as a `public static final` field.

**Example:**
```java
// Singleton with public final field
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() { /* ... */ }

    public void leaveTheBuilding() { /* ... */ }
}
```
The private constructor is called only once to initialize the `Elvis.INSTANCE` field. The lack of a `public` or `protected` constructor guarantees that only one `Elvis` instance will exist once the class is initialized.

> [!danger] Reflection Attack
> A privileged client can invoke the private constructor reflectively using `AccessibleObject.setAccessible`. To defend against this, the constructor can be modified to throw an exception if it is asked to create a second instance.

### Advantages of the Public Field Approach
-   **Clarity:** The API makes it clear that the class is a singleton. The field is `final`, so it will always contain the same object reference.
-   **Simplicity:** It is the most concise of the non-enum approaches.

---

## 2. Static Factory Method

This approach provides access to the sole instance through a public static factory method.

**Example:**
```java
// Singleton with static factory
public class Elvis {
    private static final Elvis INSTANCE = new Elvis();
    private Elvis() { /* ... */ }
    public static Elvis getInstance() { return INSTANCE; }

    public void leaveTheBuilding() { /* ... */ }
}
```
All calls to `Elvis.getInstance()` return the same object reference. This approach is subject to the same reflection attack as the public field approach.

### Advantages of the Static Factory Approach
-   **Flexibility:** It allows you to change your mind about whether the class is a singleton without changing its API. The factory method could be modified to return a different instance, for example, a separate instance for each thread.
-   **Generics:** You can write a generic singleton factory if your application requires it.
-   **Method Reference as Supplier:** A method reference can be used as a `Supplier`, for example, `Elvis::getInstance` is a `Supplier<Elvis>`.

Unless one of these specific advantages is relevant, the public field approach is generally preferable due to its simplicity.

---

## Handling Serialization for Singletons

For a singleton to be serializable, simply adding `implements Serializable` is not sufficient. Each time a serialized instance is deserialized, a new instance will be created, violating the singleton guarantee.

To maintain the singleton property, you must:
1.  Declare all instance fields `transient`.
2.  Provide a `readResolve` method.

**Example:**
```java
// readResolve method to preserve singleton property
private Object readResolve() {
    // Return the one true Elvis and let the garbage collector
    // take care of the Elvis impersonator.
    return INSTANCE;
}
```

---

## 3. The Enum Singleton (Preferred Approach)

A third way to implement a singleton is to declare a single-element `enum`.

**Example:**
```java
// Enum singleton - the preferred approach
public enum Elvis {
    INSTANCE;

    public void leaveTheBuilding() { /* ... */ }
}
```
This approach is similar to the public field approach but offers several distinct advantages:
-   **Conciseness:** It is more concise.
-   **Built-in Serialization:** It provides the serialization machinery for free, without needing a `readResolve` method.
-   **Ironclad Guarantee:** It provides an ironclad guarantee against multiple instantiations, even in the face of sophisticated serialization or reflection attacks.

While this approach may feel unnatural at first, a single-element `enum` type is often the best way to implement a singleton.

> [!note] Limitation of the Enum Approach
> You cannot use this approach if your singleton must extend a superclass other than `Enum`. You can, however, declare an `enum` to implement interfaces.

---

## Conclusion

A single-element `enum` is often the best way to implement a singleton. If your singleton must extend a superclass, the public field or static factory method approaches are viable alternatives, with the public field approach being preferable for its simplicity unless the flexibility of the static factory is required. Remember to handle serialization correctly if the class must be serializable.