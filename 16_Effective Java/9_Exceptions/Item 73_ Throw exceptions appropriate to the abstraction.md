#Java #EffectiveJava #BestPractice #ExceptionHandling #API_Design

It is disconcerting when a method throws an exception that has no apparent connection to the task that it performs. This often happens when a method propagates an exception thrown by a lower-level abstraction.

This practice pollutes the API of the higher layer with implementation details. If the implementation of the higher layer changes in a later release, the exceptions it throws will change too, potentially breaking existing client programs.

---

## The Solution: Exception Translation

To avoid this problem, higher layers should catch lower-level exceptions and, in their place, throw exceptions that can be explained in terms of the higher-level abstraction. This idiom is known as **exception translation**.

```java
// Exception Translation
try {
    // ... Use lower-level abstraction to do our bidding
} catch (LowerLevelException e) {
    throw new HigherLevelException(...);
}
```

### Example from `AbstractSequentialList`
The `get` method in `AbstractSequentialList` demonstrates exception translation as mandated by the `List<E>` interface specification.
```java
/**
 * Returns the element at the specified position in this list.
 * @throws IndexOutOfBoundsException if the index is out of range
 *         ({@code index < 0 || index >= size()}).
 */
public E get(int index) {
    ListIterator<E> i = listIterator(index);
    try {
        return i.next();
    } catch (NoSuchElementException e) {
        // Translate the lower-level exception to the one specified by the abstraction
        throw new IndexOutOfBoundsException("Index: " + index);
    }
}
```

---

## Exception Chaining

A special form of exception translation called **exception chaining** is appropriate when the lower-level exception might be helpful for debugging the problem that caused the higher-level exception. The lower-level exception (the *cause*) is passed to the higher-level exception's constructor.

```java
// Exception Chaining
try {
    // ... Use lower-level abstraction to do our bidding
} catch (LowerLevelException cause) {
    throw new HigherLevelException(cause);
}
```
The higher-level exception provides an accessor method (`Throwable.getCause()`) to retrieve the lower-level exception. The constructor of the higher-level exception passes the cause to a chaining-aware superclass constructor, such as `Throwable(Throwable)`.

```java
// Exception with chaining-aware constructor
class HigherLevelException extends Exception {
    HigherLevelException(Throwable cause) {
        super(cause);
    }
}
```
Most standard exceptions have chaining-aware constructors. For those that don't, you can set the cause using `Throwable`'s `initCause` method. Exception chaining integrates the cause's stack trace into that of the higher-level exception.

---

## Alternatives to Exception Translation

While exception translation is superior to mindlessly propagating lower-level exceptions, it should not be overused.

-   **Avoidance:** The best way to deal with exceptions from lower layers is to prevent them by ensuring that lower-level methods succeed. This can sometimes be achieved by checking the validity of the higher-level method’s parameters before passing them on to lower layers.
-   **Silent Handling:** If it is impossible to prevent exceptions from lower layers, the next best thing is to have the higher layer silently work around them, insulating the caller from the problem. In these circumstances, it may be appropriate to log the exception using a logging facility like `java.util.logging`. This allows programmers to investigate the issue while insulating client code and users from it.

---

## Conclusion

If it isn't feasible to prevent or to handle exceptions from lower layers, use **exception translation**.
-   Use **exception chaining** if capturing the underlying cause is useful for failure analysis (Item 75).
-   Avoid exception translation if the lower-level method happens to guarantee that all of its exceptions are already appropriate to the higher level.