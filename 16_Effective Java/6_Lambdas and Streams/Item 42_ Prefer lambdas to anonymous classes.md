#Java #EffectiveJava #BestPractice #Lambdas #FunctionalInterfaces #AnonymousClasses

Historically, interfaces with a single abstract method were used as function types, and their instances (function objects) were created using **anonymous classes**.

**Obsolete - Anonymous Class as a Function Object:**
```java
Collections.sort(words, new Comparator<String>() {
    public int compare(String s1, String s2) {
        return Integer.compare(s1.length(), s2.length());
    }
});
```
The verbosity of anonymous classes made functional programming in Java an unappealing prospect.

---

## The Solution: Lambda Expressions

In Java 8, interfaces with a single abstract method were formalized as **functional interfaces**. The language now allows you to create instances of these interfaces using **lambda expressions** (lambdas).

Lambdas are similar in function to anonymous classes but are far more concise.

**Modern - Lambda Expression as a Function Object:**
```java
// Lambda expression as function object (replaces anonymous class)
Collections.sort(words,
    (s1, s2) -> Integer.compare(s1.length(), s2.length()));
```
-   **Type Inference:** The compiler deduces the types of the lambda (`Comparator<String>`), its parameters (`String s1`, `String s2`), and its return value (`int`) from the context. Omit the types of all lambda parameters unless their presence makes your program clearer or the compiler is unable to infer them.
-   **Generics are Key:** This type inference relies heavily on generics. If the `words` variable in the example were a raw `List` instead of `List<String>`, the code would not compile.

The comparator in the snippet can be made even more succinct by using a comparator construction method. As of Java 8, the `List` interface also has a `sort` method.
```java
words.sort(comparingInt(String::length));
```

### Applying Lambdas to Enums
Lambdas make it practical to use function objects where it previously might not have made sense. For example, the `Operation` enum from Item 34 can be refactored to use lambdas instead of constant-specific class bodies.

The lambda implementing each constant's behavior is passed to the constructor and stored in an instance field. The `apply` method then forwards invocations to the lambda.

```java
// Enum with function object fields & constant-specific behavior
public enum Operation {
    PLUS ("+", (x, y) -> x + y),
    MINUS ("-", (x, y) -> x - y),
    TIMES ("*", (x, y) -> x * y),
    DIVIDE("/", (x, y) -> x / y);

    private final String symbol;
    private final DoubleBinaryOperator op;

    Operation(String symbol, DoubleBinaryOperator op) {
        this.symbol = symbol;
        this.op = op;
    }

    @Override public String toString() { return symbol; }
    
    public double apply(double x, double y) {
        return op.applyAsDouble(x, y);
    }
}
```
Here, we use `DoubleBinaryOperator`, one of the many predefined functional interfaces in `java.util.function`.

---

## When to Avoid Lambdas

Constant-specific method bodies have not outlived their usefulness.
-   **Lambdas lack names and documentation.** If a computation isn't self-explanatory or exceeds a few lines, do not put it in a lambda. One line is ideal; three lines is a reasonable maximum.
-   Lambdas in `enum` constructors are evaluated in a static context and cannot access instance members of the `enum`.

Use constant-specific class bodies if an `enum`'s behavior is complex or requires access to instance fields or methods.

## When Anonymous Classes Are Still Necessary

Anonymous classes are not entirely obsolete. There are a few things you can do with them that you cannot do with lambdas.

-   **Lambdas are limited to functional interfaces.** To create an instance of an `abstract class` or an `interface with multiple abstract methods`, you must use an anonymous class.
-   **A lambda cannot obtain a reference to itself.** In a lambda, the `this` keyword refers to the enclosing instance. In an anonymous class, `this` refers to the anonymous class instance itself. If a function object needs access to itself from within its body, you must use an anonymous class.

### Serialization
You cannot reliably serialize and deserialize lambdas (or anonymous class instances) across different implementations. If you have a function object that needs to be serializable, such as a `Comparator`, use an instance of a private static nested class (Item 24).

---

## Conclusion

As of Java 8, **lambdas are by far the best way to represent small function objects.**
-   Don't use anonymous classes for function objects unless you have to create instances of types that are not functional interfaces or the function object needs a reference to itself.
-   Lambdas make it so easy to use function objects that they open the door to functional programming techniques that were not previously practical in Java.