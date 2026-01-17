#Java #EffectiveJava #BestPractice #Lambdas #MethodReferences

Java provides a way to generate function objects that is even more succinct than lambdas: **method references**.

---

## The Advantage of Succinctness

Consider a common use case for the `Map.merge` method, which increments the value associated with a key.

**Using a lambda:**
```java
map.merge(key, 1, (count, incr) -> count + incr);
```
The lambda is clear, but the parameters `count` and `incr` are boilerplate that don't add much value. The core of the lambda is that it returns the sum of its two arguments.

As of Java 8, the `Integer` class provides a static `sum` method that does exactly this. We can use a method reference to this method for a more concise and less cluttered implementation.

**Using a method reference:**
```java
map.merge(key, 1, Integer::sum);
```

The more parameters a lambda has, the more boilerplate you can eliminate with a method reference.

---

## When to Prefer a Lambda

There is nothing you can do with a method reference that you can't also do with a lambda. While method references usually result in shorter, clearer code, there are times when a lambda is preferable.

-   **Readability:** In some lambdas, the parameter names provide useful documentation, making the lambda more readable and maintainable than a method reference, even if it is longer.
-   **Succinctness:** Occasionally, a lambda will be more succinct than a method reference. This happens most often when the method is in the same class as the lambda.

**Method reference that is less clear:**
```java
// Presumed to be in a class named GoshThisClassNameIsHumongous
service.execute(GoshThisClassNameIsHumongous::action);
```

**Lambda equivalent that is shorter and clearer:**
```java
service.execute(() -> action());
```
In this case, the lambda should be preferred. Similarly, while `Function.identity()` exists, it is often shorter and clearer to use the equivalent lambda `x -> x` inline.

> [!tip]
> If a lambda gets too long or complex, you can extract its code into a new method. You can then replace the lambda with a reference to that new, well-named, and documented method.

---

## Types of Method References

There are five main kinds of method references.

| Method Reference Type | Example | Lambda Equivalent |
| :--- | :--- | :--- |
| **Static** | `Integer::parseInt` | `str -> Integer.parseInt(str)` |
| **Bound Instance** | `Instant.now()::isAfter` | `Instant then = Instant.now(); t -> then.isAfter(t)` |
| **Unbound Instance**| `String::toLowerCase` | `str -> str.toLowerCase()` |
| **Class Constructor** | `TreeMap<K,V>::new` | `() -> new TreeMap<K,V>()` |
| **Array Constructor** | `int[]::new` | `len -> new int[len]` |

-   **Bound References:** The receiving object is specified in the method reference. The function object takes the same arguments as the referenced method.
-   **Unbound References:** The receiving object is specified when the function object is applied, via an additional first parameter. They are often used as mapping and filter functions in stream pipelines.
-   **Constructor References:** Serve as factory objects.

---

## Conclusion

Method references often provide a more succinct alternative to lambdas. **Where method references are shorter and clearer, use them; where they aren’t, stick with lambdas.**