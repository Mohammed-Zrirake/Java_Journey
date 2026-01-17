#Java #EffectiveJava #BestPractice #API_Design #MethodSignatures

This item provides a collection of API design hints for method signatures that make an API easier to learn, use, and less prone to errors.

---

## 1. Choose Method Names Carefully
-   **Obey Standard Naming Conventions:** Follow the standard Java naming conventions (Item 68).
-   **Be Understandable and Consistent:** Your primary goal is to choose names that are understandable and consistent with other names in the same package. Your secondary goal is to choose names consistent with the broader Java consensus.
-   **Avoid Long Names:** When in doubt, look to the Java library APIs for guidance.

## 2. Don't Go Overboard with Convenience Methods
-   Every method should "pull its weight." Too many methods make a class or interface difficult to learn, use, document, test, and maintain.
-   This is doubly true for interfaces, as too many methods complicate life for implementors as well as users.
-   For each action, provide one fully functional method. Consider providing a "shorthand" method only if it will be used often.
-   **When in doubt, leave it out.**

## 3. Avoid Long Parameter Lists
-   **Aim for four parameters or fewer.** Most programmers cannot remember longer parameter lists without constant reference to documentation.
-   Long sequences of **identically typed parameters** are especially harmful. Accidentally transposing two such parameters will not be caught by the compiler but will cause the program to misbehave at runtime.

### Techniques for Shortening Parameter Lists
1.  **Break the method up into multiple methods.** Each new method would require only a subset of the parameters. This can also increase orthogonality. For example, instead of a method to find the index of an element in a sublist, the `java.util.List` interface provides a `subList` method. This can be combined with the `indexOf` method to achieve the desired functionality.
2.  **Create helper classes to hold groups of parameters.** This technique is recommended if a frequently occurring sequence of parameters represents a distinct entity. Typically, these helper classes are `static` member classes (Item 24). For example, if you are constantly passing a `rank` and a `suit`, create a `Card` helper class.
3.  **Adapt the Builder pattern to method invocation.** If a method has many parameters, especially optional ones, define an object that represents all the parameters. The client can make multiple setter-like calls on this object to set the parameters and then call an "execute" method to perform the computation.

## 4. For Parameter Types, Favor Interfaces Over Classes
If an appropriate interface exists to define a parameter, use it in favor of a class that implements the interface (Item 64).
-   For example, there is no reason to ever write a method that takes a `HashMap` as input; use `Map` instead.
-   Using an interface allows the client to pass in any implementation (`HashMap`, `TreeMap`, `ConcurrentHashMap`, etc.).
-   Using a class restricts the client to a particular implementation and may force an unnecessary and expensive copy operation if their data exists in another form.

## 5. Prefer Two-Element Enum Types to `boolean` Parameters
Use a two-element `enum` instead of a `boolean` parameter, unless the meaning of the `boolean` is crystal clear from the method name.
-   **Improved Readability:** `Thermometer.newInstance(TemperatureScale.CELSIUS)` is much clearer than `Thermometer.newInstance(true)`.
-   **Extensibility:** You can add more options to the `enum` in the future (e.g., `KELVIN`) without having to add a new static factory or constructor.
-   **Richer Behavior:** You can add methods to the `enum` constants themselves (Item 34).