#Java #EffectiveJava #BestPractice #API_Design #ExceptionHandling #FailureAtomicity

After an object throws an exception, it is generally desirable that the object still be in a well-defined, usable state. This is especially true for checked exceptions, from which the caller is expected to recover.

Generally speaking, a failed method invocation should leave the object in the state that it was in prior to the invocation. A method with this property is said to be **failure-atomic**.

---

## Methods for Achieving Failure Atomicity

### 1. Design Immutable Objects
This is the simplest way. If an object is immutable (Item 17), failure atomicity is free. An operation's failure may prevent a new object from being created, but it will never leave an existing object in an inconsistent state, because an object's state cannot be modified after creation.

### 2. Check Parameters for Validity Before Performing the Operation
For methods that operate on mutable objects, the most common way to achieve failure atomicity is to check parameters before the operation commences (Item 49). This causes most exceptions to be thrown before any object modification begins.

**Example: `Stack.pop`**
```java
public Object pop() {
    if (size == 0)
        throw new EmptyStackException(); // Precondition check
    Object result = elements[--size];
    elements[size] = null; // Eliminate obsolete reference
    return result;
}
```
If the initial size check were eliminated, an attempt to pop from an empty stack would throw an exception later in the method, but it would also leave the `size` field in an inconsistent (negative) state, causing future method invocations to fail.

### 3. Order the Computation Appropriately
A closely related approach is to order the computation so that any part that may fail takes place *before* any part that modifies the object.

**Example: `TreeMap`**
To add an element to a `TreeMap`, the element must be of a type that can be compared using the map's ordering. Attempting to add an incorrectly typed element will fail with a `ClassCastException` as a result of *searching* for the element in the tree, which happens before the tree has been modified in any way.

### 4. Perform the Operation on a Temporary Copy
Perform the operation on a temporary copy of the object and, once the operation is complete, replace the contents of the original object with the temporary copy.

This approach occurs naturally when the computation can be performed more quickly on a temporary data structure. For example, some sorting functions copy their input list into an array to reduce element access cost. As an added benefit, this ensures the input list will be untouched if the sort fails.

### 5. Write Recovery Code
A last and far less common approach is to write recovery code that intercepts a failure and causes the object to roll back its state to the point before the operation began. This is used mainly for durable (disk-based) data structures.

---

## When Failure Atomicity Is Not Achievable or Desirable

-   **Concurrency:** If two threads attempt to modify the same object concurrently without proper synchronization, the object may be left in an inconsistent state. You should not assume an object is still usable after catching a `ConcurrentModificationException`.
-   **Errors:** Errors (like `AssertionError`) are generally unrecoverable, so you need not attempt to preserve failure atomicity when throwing them.
-   **Cost/Complexity:** For some operations, achieving failure atomicity would significantly increase the cost or complexity of the implementation.

That said, it is often both free and easy to achieve failure atomicity once you are aware of the issue.

---

## Conclusion

As a rule, any generated exception that is part of a method’s specification should leave the object in the same state it was in prior to the method invocation. Where this rule is violated, the API documentation should clearly indicate what state the object will be left in.