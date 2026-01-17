#Java #EffectiveJava #BestPractice #Lambdas #FunctionalInterfaces #API_Design

Now that Java has lambdas, you will be writing more methods and constructors that take function objects as parameters. When doing so, it is generally best to use the standard functional interfaces provided in `java.util.function`.

If one of the standard functional interfaces does the job, you should use it in preference to a purpose-built one. This makes your API easier to learn by reducing its conceptual surface area and provides interoperability benefits, as many standard interfaces have useful default methods.

For example, a hypothetical `EldestEntryRemovalFunction<K, V>` with the signature `boolean remove(Map<K, V> map, Map.Entry<K, V> eldest)` would work, but the standard `BiPredicate<Map<K, V>, Map.Entry<K, V>>` interface should be used instead.

---

## The Six Basic Standard Functional Interfaces

There are forty-three interfaces in `java.util.function`. If you remember six basic interfaces that operate on object reference types, you can derive the rest.

| Interface | Function Signature | Example |
| :--- | :--- | :--- |
| `UnaryOperator<T>` | `T apply(T t)` | `String::toLowerCase` |
| `BinaryOperator<T>` | `T apply(T t1, T t2)` | `BigInteger::add` |
| `Predicate<T>` | `boolean test(T t)` | `Collection::isEmpty` |
| `Function<T, R>` | `R apply(T t)` | `Arrays::asList` |
| `Supplier<T>` | `T get()` | `Instant::now` |
| `Consumer<T>` | `void accept(T t)` | `System.out::println` |

### Variants of the Basic Interfaces

-   **Primitive Type Variants:** There are three variants of each of the six basic interfaces to operate on `int`, `long`, and `double`. Their names are prefixed with the primitive type (e.g., `IntPredicate`, `LongBinaryOperator`, `DoubleFunction<R>`).
-   **Primitive Return Type `Function` Variants:** There are nine additional variants of `Function` for when the result type is primitive (e.g., `LongToIntFunction`, `DoubleToObjFunction`).
-   **Two-Argument Variants:** There are two-argument versions of `Predicate`, `Function`, and `Consumer` (`BiPredicate<T, U>`, `BiFunction<T, U, R>`, `BiConsumer<T, U>`), as well as variants of these that involve primitives.
-   **`BooleanSupplier`:** A variant of `Supplier` that returns `boolean` values.

> [!warning]
> Do not use basic functional interfaces with boxed primitives instead of primitive functional interfaces (e.g., prefer `IntPredicate` over `Predicate<Integer>`). The performance consequences of using boxed primitives for bulk operations can be deadly (Item 61).

---

## When to Write Your Own Functional Interface

You should write your own functional interface if none of the standard ones does what you need (e.g., if you require three parameters or a checked exception).

You should also seriously consider writing a purpose-built functional interface, even if a standard one is structurally identical, if it shares one or more of the following characteristics with `Comparator<T>`:

-   **It will be commonly used and could benefit from a descriptive name.** A good name provides excellent documentation.
-   **It has a strong contract associated with it.** By implementing the interface, a class pledges to adhere to its contract.
-   **It would benefit from custom default methods.**

If you elect to write your own functional interface, design it with great care (Item 21).

### The `@FunctionalInterface` Annotation
Always annotate your functional interfaces with the `@FunctionalInterface` annotation. This is a statement of intent that serves three purposes:
1.  It tells readers that the interface was designed to enable lambdas.
2.  It ensures the interface won't compile unless it has exactly one abstract method.
3.  It prevents maintainers from accidentally adding abstract methods to the interface as it evolves.

---

## A Note on Overloading

Do not provide a method with multiple overloadings that take different functional interfaces in the same argument position if it could create an ambiguity for the client. The `ExecutorService.submit` method, which can take a `Callable<T>` or a `Runnable`, is an example of this problem, as some client code may require a cast to indicate the correct overloading. This is a special case of the advice to use overloading judiciously (Item 52).

---

## Conclusion

Now that Java has lambdas, it is imperative that you design your APIs with lambdas in mind. Accept functional interface types on input and return them on output. It is generally best to use the standard interfaces provided in `java.util.function`, but keep your eyes open for the relatively rare cases where you would be better off writing your own functional interface.