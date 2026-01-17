#Java #EffectiveJava #BestPractice #Annotations #Override

The `@Override` annotation can be used only on method declarations. It indicates that the annotated method declaration is intended to override a declaration in a supertype. Consistently using this annotation will protect you from a large class of nefarious bugs.

---

## The Problem: Unintentional Overloading

Consider a `Bigram` class that intends to override `equals` and `hashCode`.
```java
// Can you spot the bug?
public class Bigram {
    private final char first;
    private final char second;

    public Bigram(char first, char second) {
        this.first = first;
        this.second = second;
    }

    public boolean equals(Bigram b) { // This is an OVERLOAD, not an OVERRIDE
        return b.first == first && b.second == second;
    }

    public int hashCode() {
        return 31 * first + second;
    }

    public static void main(String[] args) {
        Set<Bigram> s = new HashSet<>();
        for (int i = 0; i < 10; i++)
            for (char ch = 'a'; ch <= 'z'; ch++)
                s.add(new Bigram(ch, ch));
        System.out.println(s.size()); // Prints 260, not 26
    }
}
```
The programmer intended to override `Object.equals(Object o)`, but instead provided an `equals` method with a different signature: `equals(Bigram b)`. This **overloads** the `equals` method instead of overriding it.

As a result, the `Bigram` class inherits the `equals` method from `Object`, which tests for object identity. The `HashSet` uses this inherited `equals` method, and since each of the 260 `new Bigram(ch, ch)` instances is a distinct object, the size of the set becomes 260.

## The Solution: The `@Override` Annotation

The compiler can help find this error, but only if you indicate your intent to override a supertype method.

If you annotate the broken `equals` method with `@Override`:
```java
@Override public boolean equals(Bigram b) {
    return b.first == first && b.second == second;
}
```
The compiler will generate an error message because this method does not override a method from a supertype:
```
Bigram.java:10: method does not override or implement a method from a supertype
@Override public boolean equals(Bigram b) {
^
```
This error message immediately makes the problem clear, prompting the developer to correct the method signature.

**Corrected `equals` method:**
```java
@Override public boolean equals(Object o) {
    if (!(o instanceof Bigram))
        return false;
    Bigram b = (Bigram) o;
    return b.first == first && b.second == second;
}
```

---

## Guidelines for Using `@Override`

**You should use the `Override` annotation on every method declaration that you believe to override a superclass declaration.**

### The Minor Exception
If you are writing a class that is **not** labeled `abstract` and you believe it overrides an `abstract` method, you do not *need* to put the `@Override` annotation on that method. The compiler will emit an error if you fail to override any abstract superclass methods in a concrete class. However, it is still good practice to annotate these methods for clarity and consistency.

### IDE Support
-   Most IDEs can be configured to insert `@Override` annotations automatically when you override a method.
-   Many IDEs can also be configured to generate a warning if a method overrides a superclass method but lacks an `@Override` annotation. This helps detect *unintentional* overriding.

### Use with Interfaces
The `@Override` annotation may be used on method declarations that override declarations from interfaces as well as classes. With the advent of default methods in Java 8, it is good practice to use `@Override` on concrete implementations of interface methods to ensure the signature is correct.

In an `abstract` class or an `interface`, it is worth annotating all methods that you believe to override superclass or superinterface methods, whether they are `concrete` or `abstract`. This ensures you do not accidentally add a new method when you intended to override one.

---

## Conclusion

The compiler can protect you from a great many errors if you use the `@Override` annotation on every method declaration that you believe to override a supertype declaration. The only exception is for concrete implementations of abstract methods in concrete classes, but even there, it is not harmful to do so.