#Java #EffectiveJava #BestPractice #Exceptions #API_Design #Debugging

When a program fails due to an uncaught exception, the system prints the exception's stack trace. The stack trace contains the exception’s `toString()` representation, which includes its class name and detail message. Often, this is the only information available for investigating a failure. If the failure is not easily reproducible, it may be impossible to get more information.

Therefore, it is critically important that the exception’s `toString()` method, and by extension its detail message, returns as much information as possible concerning the cause of the failure.

---

## The Content of a Detail Message

**To capture a failure, the detail message of an exception should contain the values of all parameters and fields that contributed to the exception.**

For example, the detail message of an `IndexOutOfBoundsException` should contain the lower bound, the upper bound, and the index value that failed to lie between the bounds. This information greatly aids in diagnosis, as it can help distinguish between different types of errors, such as:
-   A "fencepost error" (the index is one less than the lower bound or equal to the upper bound).
-   A wild value (the index is far too low or high).
-   A serious internal invariant failure (the lower bound is greater than the upper bound).

> [!warning] A Caveat on Security
> Because stack traces may be seen by many people during the process of diagnosing and fixing software issues, **do not include passwords, encryption keys, and other security-sensitive information** in detail messages.

## Detail Messages vs. User-Level Error Messages

It is important not to confuse an exception's detail message with a user-level error message.

-   **Audience:** The detail message is primarily for the benefit of programmers or site reliability engineers. User-level messages must be intelligible to end users.
-   **Content:** Information content is far more important than readability in a detail message. Lengthy prose descriptions are superfluous, as the stack trace should be analyzed in conjunction with documentation and source code.
-   **Localization:** User-level error messages are often localized, whereas exception detail messages rarely are.

---

## An Idiom for Capturing Failure Information

One way to ensure that exceptions contain adequate failure-capture information is to **require this information in their constructors** instead of a string detail message. The detail message can then be generated automatically from this information.

**Example of a better `IndexOutOfBoundsException` constructor:**
```java
/**
 * Constructs an IndexOutOfBoundsException.
 *
 * @param lowerBound the lowest legal index value
 * @param upperBound the highest legal index value plus one
 * @param index      the actual index value
 */
public IndexOutOfBoundsException(int lowerBound, int upperBound, int index) {
    // Generate a detail message that captures the failure
    super(String.format(
        "Lower bound: %d, Upper bound: %d, Index: %d",
        lowerBound, upperBound, index));

    // Save failure information for programmatic access
    this.lowerBound = lowerBound;
    this.upperBound = upperBound;
    this.index = index;
}
```
This idiom makes it easy for the programmer throwing an exception to capture the failure—in fact, it makes it hard *not* to. It centralizes the code for generating a high-quality detail message within the exception class itself. While the Java libraries do not make heavy use of this idiom, it is highly recommended.

### Providing Accessor Methods
As suggested in Item 70, it may be appropriate for an exception to provide accessor methods for its failure-capture information (e.g., `getLowerBound()`, `getUpperBound()`, `getIndex()`).
-   It is more important to provide such accessors on **checked exceptions**, as the information could be useful in recovering from the failure.
-   Even for **unchecked exceptions**, however, it is advisable to provide these accessors on general principle.

---

## Conclusion

-   Throw **checked exceptions** for recoverable conditions and **unchecked exceptions** for programming errors.
-   When in doubt, throw an unchecked exception.
-   Don’t define any throwables that are neither checked exceptions nor runtime exceptions.
-   Provide methods on your checked exceptions to aid in recovery.
-   **The detail message of an exception should contain the values of all parameters and fields that contributed to the failure.**