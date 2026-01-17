#Java #EffectiveJava #BestPractice #API_Design #Exceptions

Expert programmers strive for a high degree of code reuse, and exceptions are no exception to this rule. The Java libraries provide a set of standard exceptions that covers most of the exception-throwing needs of most APIs.

---

## Benefits of Reusing Standard Exceptions

-   **Easier to Learn and Use:** Reusing standard exceptions makes your API easier to learn and use because it matches established conventions that programmers are already familiar with.
-   **Improved Readability:** Programs using your API are easier to read because they aren’t cluttered with unfamiliar exceptions.
-   **Smaller Footprint:** Fewer exception classes means a smaller memory footprint and less time spent loading classes.

---

## Commonly Reused Exceptions

-   **`IllegalArgumentException`:** This is the most commonly reused exception. It is generally the exception to throw when the caller passes in an argument whose value is inappropriate. For example, a negative number for a parameter that must be positive.

-   **`IllegalStateException`:** This is generally the exception to throw if a method invocation is illegal because of the current state of the receiving object. For example, attempting to use an object before it has been properly initialized.

-   **`NullPointerException`:** By convention, this should be thrown rather than `IllegalArgumentException` if a caller passes `null` in a parameter for which `null` values are prohibited.

-   **`IndexOutOfBoundsException`:** This should be thrown rather than `IllegalArgumentException` if a caller passes an out-of-range value for a parameter representing an index into a sequence.

-   **`ConcurrentModificationException`:** This should be thrown if an object designed for single-threaded use (or with external synchronization) detects that it is being modified concurrently. This is at best a hint, as it is impossible to reliably detect concurrent modification.

-   **`UnsupportedOperationException`:** This is the exception to throw if an object does not support an attempted operation. It is used by classes that fail to implement one or more *optional* operations defined by an interface they implement (e.g., an append-only `List` implementation would throw this on a `remove` call).

> [!danger] Do Not Reuse General-Purpose Exception Classes
> Do not reuse `Exception`, `RuntimeException`, `Throwable`, or `Error` directly. Treat these classes as if they were abstract. You cannot reliably test for these exceptions because they are superclasses of other exceptions that a method may also throw.

---

## Summary of Commonly Reused Exceptions

| Exception | Occasion for Use |
| :--- | :--- |
| **`IllegalArgumentException`** | Non-null parameter value is inappropriate |
| **`IllegalStateException`** | Object state is inappropriate for method invocation |
| **`NullPointerException`** | Parameter value is `null` where prohibited |
| **`IndexOutOfBoundsException`**| Index parameter value is out of range |
| **`ConcurrentModificationException`**| Concurrent modification of an object has been detected where it is prohibited |
| **`UnsupportedOperationException`**| Object does not support method |

---

## General Guidelines for Reuse

Other exceptions may be reused where circumstances warrant (e.g., `ArithmeticException`, `NumberFormatException`). If a standard exception fits your needs, you should use it, but only if the conditions under which you would throw it are consistent with the exception’s documentation. **Reuse must be based on documented semantics, not just on name.**

Feel free to subclass a standard exception if you want to add more detail (Item 75). Remember that exceptions are serializable, which is a reason not to write your own exception class without good cause.

### Choosing Between `IllegalArgumentException` and `IllegalStateException`
Sometimes it can be unclear which exception to throw. For example, if a method to deal a hand of cards is passed a hand size larger than the number of cards remaining in the deck. This could be construed as an invalid argument or an invalid state of the deck.

The rule is: **throw `IllegalStateException` if no argument values would have worked; otherwise, throw `IllegalArgumentException`.** In the card deck example, if the deck was empty, no `handSize` would be valid, so `IllegalStateException` would be appropriate. If the deck had cards, but the requested `handSize` was simply too large, `IllegalArgumentException` would be correct.