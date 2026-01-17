#Java #EffectiveJava #BestPractice #API_Design #DataTypes #Strings

Strings are designed to represent text. Because they are so common and well-supported, there is a natural tendency to use them for purposes other than those for which they were designed. This should be avoided.

---

## Strings are poor substitutes for other types

When data comes into a program from a file, the network, or keyboard input, it is often in string form. This is only justified if the data is truly textual in nature.

-   If the data is **numeric**, it should be translated into the appropriate numeric type (`int`, `float`, `BigInteger`, etc.).
-   If it's the answer to a **yes-or-no question**, it should be translated into a `boolean` or an appropriate `enum` type.
-   More generally, if there is an appropriate value type, whether primitive or object reference, **you should use it**. If one doesn't exist, you should write one.

### 1. Strings are poor substitutes for `enum` types
As discussed in Item 34, enums make far better enumerated type constants than strings.

### 2. Strings are poor substitutes for aggregate types
If an entity has multiple components, it is usually a bad idea to represent it as a single string.

**Incorrect Example - String as an aggregate type:**
```java
// Inappropriate use of string as aggregate type
String compoundKey = className + "#" + i.next();
```
This approach has many disadvantages:
-   If the separator character (`#`) appears in one of the fields, chaos may result.
-   To access individual fields, you have to parse the string, which is slow, tedious, and error-prone.
-   You cannot provide custom `equals`, `toString`, or `compareTo` methods and are forced to accept the behavior that `String` provides.

A better approach is to write a class to represent the aggregate, often as a `private static` member class (Item 24).

### 3. Strings are poor substitutes for capabilities
Occasionally, strings are used to grant access to some functionality. For example, consider a thread-local variable facility where client-provided string keys are used to identify each thread-local variable.

**Incorrect Example - String as a capability:**
```java
// Broken - inappropriate use of string as capability!
public class ThreadLocal {
    private ThreadLocal() { } // Noninstantiable
    
    // Sets the current thread's value for the named variable.
    public static void set(String key, Object value);
    
    // Returns the current thread's value for the named variable.
    public static Object get(String key);
}
```
The problem with this approach is that the string keys represent a **shared global namespace**.
-   **Collision Risk:** If two clients independently decide to use the same name for their thread-local variable, they unintentionally share a single variable, which will generally cause both clients to fail.
-   **Poor Security:** A malicious client could intentionally use the same string key as another client to gain illicit access to their data.

This API can be fixed by replacing the string with an **unforgeable key** (a capability).
```java
public class ThreadLocal {
    private ThreadLocal() { } // Noninstantiable

    public static class Key { // (Capability)
        Key() { }
    }
    // Generates a unique, unforgeable key
    public static Key getKey() {
        return new Key();
    }
    public static void set(Key key, Object value);
    public static void get(Key key);
}
```
This solves the problems, but it can be improved further. The static methods can become instance methods on the `Key`, at which point the key is no longer just a key: it *is* the thread-local variable. The top-level class can be removed, and the nested class can be renamed to `ThreadLocal`.
```java
public final class ThreadLocal {
    public ThreadLocal();
    public void set(Object value);
    public Object get();
}
```
Finally, this API can be made typesafe by making `ThreadLocal` a parameterized class (Item 29), which is roughly the API that `java.lang.ThreadLocal` provides.
```java
public final class ThreadLocal<T> {
    public ThreadLocal();
    public void set(T value);
    public T get();
}
```
This final version is not only typesafe but also faster and more elegant than the key-based APIs.

---

## Conclusion

Avoid the natural tendency to represent objects as strings when better data types exist or can be written. Used inappropriately, strings are more cumbersome, less flexible, slower, and more error-prone than other types. Types for which strings are commonly misused include primitive types, enums, and aggregate types.