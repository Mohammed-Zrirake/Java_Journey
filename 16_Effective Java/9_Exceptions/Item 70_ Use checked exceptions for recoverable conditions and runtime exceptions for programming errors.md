#Java #EffectiveJava #BestPractice #Exceptions #CheckedExceptions #RuntimeException

Java provides three kinds of throwables: checked exceptions, runtime exceptions, and errors. The cardinal rule for deciding between a checked or an unchecked exception is:

> **Use checked exceptions for conditions from which the caller can reasonably be expected to recover.**

By throwing a checked exception, you force the caller to handle the exception in a `catch` clause or to propagate it outward. Each checked exception that a method is declared to throw is a potent indication to the API user that the associated condition is a possible outcome.

---

## Unchecked Throwables: `RuntimeException` and `Error`

There are two kinds of unchecked throwables: `RuntimeException` and `Error`. They are identical in their behavior: they are throwables that need not, and generally should not, be caught.

If a program throws an unchecked exception or an error, recovery is generally impossible, and continued execution would do more harm than good. If not caught, the current thread will halt with an appropriate error message.

### Use `RuntimeException` for Programming Errors
**Use runtime exceptions to indicate programming errors.** The great majority of runtime exceptions indicate **precondition violations**. A precondition violation is a failure by the client of an API to adhere to its contract.
-   **Example:** The contract for array access specifies that the index must be within bounds. An `ArrayIndexOutOfBoundsException` indicates this precondition was violated.

It is not always clear whether a condition is recoverable or a programming error. For example, resource exhaustion could be a temporary shortage (recoverable) or a programming error (allocating an unreasonably large array).
-   If you believe a condition is likely to allow for recovery, use a **checked exception**.
-   If not, use a **runtime exception**.
-   If it is unclear, you are probably better off using an **unchecked exception**.

### Do Not Use `Error`
While the Java Language Specification (JLS) does not require it, there is a strong convention that **`Error`s are reserved for use by the JVM** to indicate resource deficiencies, invariant failures, or other conditions that make it impossible to continue execution.
-   It is best not to implement any new `Error` subclasses.
-   All unchecked throwables you implement should subclass `RuntimeException`.
-   With the exception of `AssertionError`, you should not throw `Error`s.

> [!warning]
> It is possible to define a throwable that is not a subclass of `Exception`, `RuntimeException`, or `Error`. The JLS specifies that these behave as ordinary checked exceptions. You should **never** do this. They have no benefits and would only confuse users of your API.

---

## Providing Information for Recovery

Exceptions are full-fledged objects on which arbitrary methods can be defined. The primary use of such methods is to provide the code that catches the exception with additional information about the condition that caused it.

> [!danger]
> Do not parse the string representation of an exception to get more information. This is extremely bad practice. String representations can differ between implementations and releases, making such code nonportable and fragile.

Because checked exceptions generally indicate recoverable conditions, it is especially important for them to provide methods that furnish information to help the caller recover.
-   **Example:** If an exception is thrown for insufficient funds on a gift card, it should provide an accessor method to query the amount of the shortfall. This enables the caller to relay the amount to the user.

---

## Conclusion

-   Throw **checked exceptions** for recoverable conditions.
-   Throw **runtime exceptions** (unchecked) for programming errors.
-   When in doubt, throw an **unchecked exception**.
-   Do not define any throwables that are neither checked exceptions nor runtime exceptions.
-   Provide methods on your checked exceptions to aid in recovery.