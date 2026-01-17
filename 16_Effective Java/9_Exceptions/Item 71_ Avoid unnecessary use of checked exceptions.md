#Java #EffectiveJava #BestPractice #API_Design #Exceptions #CheckedExceptions

Used properly, checked exceptions can improve APIs and programs by forcing programmers to deal with problems, enhancing reliability. However, overuse of checked exceptions can make an API far less pleasant to use.

If a method throws checked exceptions, the calling code must handle them in one or more `catch` blocks or declare that it throws them. This places a burden on the user of the API. This burden increased in Java 8, as methods that throw checked exceptions cannot be used directly in streams.

---

## When to Use an Unchecked Exception

This burden on the programmer may be justified if both of the following conditions are met:
1.  The exceptional condition cannot be prevented by proper use of the API.
2.  The programmer using the API can take some useful action once confronted with the exception.

Unless both of these conditions are met, an **unchecked exception** is more appropriate.

As a litmus test, ask yourself how the programmer will handle the exception. If the programmer can do no better than these "empty" `catch` blocks, an unchecked exception is called for.
```java
} catch (TheCheckedException e) {
    throw new AssertionError(); // Can't happen!
}
```
or
```java
} catch (TheCheckedException e) {
    e.printStackTrace(); // Oh well, we lose.
    System.exit(1);
}
```

The burden of a checked exception is substantially higher if it is the **sole** checked exception thrown by a method. It becomes the only reason the method must appear in a `try` block and cannot be used directly in streams. In these circumstances, it pays to ask if there is a way to avoid the checked exception.

---

## Alternatives to Checked Exceptions

### 1. Return an `Optional`
The easiest way to eliminate a checked exception is to return an `Optional` of the desired result type (Item 55). Instead of throwing the exception, the method can simply return an empty `Optional`.
-   **Disadvantage:** The method cannot return any additional information detailing why it was unable to perform the desired computation. Exceptions, by contrast, have descriptive types and can export methods to provide this information.

### 2. Break the Method into a State-Testing Method
You can turn a checked exception into an unchecked exception by breaking the method that throws the exception into two. The first method returns a `boolean` indicating whether the exception *would* be thrown.

This API refactoring transforms the calling sequence from this:
```java
// Invocation with checked exception
try {
    obj.action(args);
} catch (TheCheckedException e) {
    // ... Handle exceptional condition
}
```
into this:
```java
// Invocation with state-testing method and unchecked exception
if (obj.actionPermitted(args)) {
    obj.action(args);
} else {
    // ... Handle exceptional condition
}
```
This refactoring makes the API more flexible. If the programmer knows the call will succeed, or is content to let the thread terminate on failure, it allows for a trivial calling sequence:
```java
obj.action(args);
```

This refactoring may be appropriate if you suspect the trivial calling sequence will be the norm. However, it is inappropriate under two conditions:
-   If the object is accessed concurrently without external synchronization, as its state may change between the calls to `actionPermitted` and `action`.
-   If the `actionPermitted` method would duplicate the work of the `action` method, ruling it out on performance grounds.

---

## Conclusion

When used sparingly, checked exceptions can increase the reliability of programs; when overused, they make APIs painful to use.

-   If callers won't be able to recover from failures, throw **unchecked exceptions**.
-   If recovery may be possible and you want to force callers to handle the exceptional condition, first consider returning an **`Optional`**.
-   Only if an `Optional` would provide insufficient information in the case of failure should you throw a **checked exception**.