#Java #EffectiveJava #BestPractice #Generics #Wildcards #PECS

Parameterized types are **invariant**. For any two distinct types `Type1` and `Type2`, `List<Type1>` is neither a subtype nor a supertype of `List<Type2>`. While `List<String>` is not a subtype of `List<Object>`, this is correct by design, as it prevents runtime errors by enforcing type safety at compile time.

However, sometimes you need more flexibility than invariant typing provides. This is where **bounded wildcard types** are used.

---

## The PECS Mnemonic: Producer-Extends, Consumer-Super

To maximize flexibility, use wildcard types on input parameters that represent producers or consumers.

**PECS** stands for **Producer-Extends, Consumer-Super**.

-   If a parameterized type represents a **`T` producer**, use `<? extends T>`. This means the collection *produces* items of type `T` (or a subtype of `T`) for your code to use. You can read `T`s from it, but you can't put new elements into it.
-   If it represents a **`T` consumer**, use `<? super T>`. This means the collection *consumes* items of type `T` that your code provides. You can put `T`s into it, but you are not guaranteed what type of object you will get out of it.

If a parameter is both a producer and a consumer, wildcard types are not beneficial; you need an exact type match.

### Example: A `Stack` Class
Consider a `Stack<E>` class.

**1. `pushAll` Method (Producer)**
Suppose we want a method to push a sequence of elements onto the stack. A first attempt is deficient because it is not flexible enough.
```java
// pushAll method without wildcard type - deficient!
public void pushAll(Iterable<E> src) {
    for (E e : src)
        push(e);
}
```
This method will not accept an `Iterable<Integer>` for a `Stack<Number>`, even though `Integer` is a subtype of `Number`, because `Iterable<Integer>` is not a subtype of `Iterable<Number>`.

The `src` parameter is a **producer** of `E` instances. Applying the PECS principle, its type should be `Iterable<? extends E>`.

**Corrected `pushAll` Method:**
```java
// Wildcard type for a parameter that serves as an E producer
public void pushAll(Iterable<? extends E> src) {
    for (E e : src)
        push(e);
}
```
With this change, `numberStack.pushAll(integers)` compiles correctly.

**2. `popAll` Method (Consumer)**
Now, consider a method to pop elements from the stack into a destination collection.
```java
// popAll method without wildcard type - deficient!
public void popAll(Collection<E> dst) {
    while (!isEmpty())
        dst.add(pop());
}
```
This method will not accept a `Collection<Object>` for a `Stack<Number>`, even though you can add a `Number` to a `Collection<Object>`.

The `dst` parameter is a **consumer** of `E` instances. Applying PECS, its type should be `Collection<? super E>`.

**Corrected `popAll` Method:**
```java
// Wildcard type for parameter that serves as an E consumer
public void popAll(Collection<? super E> dst) {
    while (!isEmpty())
        dst.add(pop());
}
```
With this change, `numberStack.popAll(objects)` compiles correctly.

---

## Applying PECS to Method Signatures

### Do Not Use Wildcards as Return Types
Do not use bounded wildcard types as return types. This does not provide flexibility for users and instead forces them to use wildcard types in their own client code. The return type for `union` is still `Set<E>`.

### Revisiting `union` (Item 30)
The `union` method's parameters are both producers, so PECS should be applied.

**Original:**
```java
public static <E> Set<E> union(Set<E> s1, Set<E> s2)
```
**Improved with Wildcards:**
```java
public static <E> Set<E> union(Set<? extends E> s1, Set<? extends E> s2)
```
This revised declaration allows code like the following to compile, where `integers` and `doubles` are subtypes of the target `numbers` set.
```java
Set<Integer> integers = Set.of(1, 3, 5);
Set<Double> doubles = Set.of(2.0, 4.0, 6.0);
Set<Number> numbers = union(integers, doubles);
```
Prior to Java 8, type inference was not powerful enough to handle this, and an explicit type argument would be required: `Union.<Number>union(integers, doubles);`.

### Revisiting `max` (Item 30)
The `max` method can also be made more flexible.

**Original:**
```java
public static <T extends Comparable<T>> T max(List<T> list)
```

**Improved with Wildcards:**
```java
public static <T extends Comparable<? super T>> T max(List<? extends T> list)
```
We apply PECS twice:
1.  The `list` parameter produces `T` instances, so `List<T>` becomes `List<? extends T>`.
2.  `Comparable<T>` is a **consumer** of `T` instances (it consumes them for comparison), so it becomes `Comparable<? super T>`.

This revised declaration is more complex but supports types that do not implement `Comparable` directly but extend a type that does. For example, `ScheduledFuture` does not implement `Comparable<ScheduledFuture>`, but it extends `Delayed`, which extends `Comparable<Delayed>`. The original `max` method would reject a `List<ScheduledFuture>`, but the revised version accepts it.

> [!tip]
> `Comparable` and `Comparator` are always consumers. You should generally use `Comparable<? super T>` and `Comparator<? super T>` in preference to `Comparable<T>` and `Comparator<T>`.

---

## Type Parameters vs. Wildcards

Many methods can be declared using either a type parameter or a wildcard.

**Rule of Thumb:** **If a type parameter appears only once in a method declaration, replace it with a wildcard.**
-   If it’s an unbounded type parameter, use an unbounded wildcard (`?`).
-   If it’s a bounded type parameter, use a bounded wildcard (`? extends T`).

**Example: `swap` method**
```java
// Using a type parameter
public static <E> void swap(List<E> list, int i, int j);

// Using a wildcard (simpler, preferred for a public API)
public static void swap(List<?> list, int i, int j);
```
The wildcard-based declaration is simpler for the user. However, a straightforward implementation of it will not compile because you cannot put a value (other than `null`) into a `List<?>`.

**Incorrect Implementation:**
```java
public static void swap(List<?> list, int i, int j) {
    // Compile error: incompatible types
    list.set(i, list.set(j, list.get(i)));
}
```
The solution is to use a private generic helper method to **capture the wildcard type**.

**Correct Implementation with Helper:**
```java
public static void swap(List<?> list, int i, int j) {
    swapHelper(list, i, j);
}

// Private helper method for wildcard capture
private static <E> void swapHelper(List<E> list, int i, int j) {
    list.set(i, list.set(j, list.get(i)));
}
```
This allows the public API to remain simple and clean, while the more complex generic logic is handled internally.

---

## Conclusion

Using wildcard types in your APIs, while tricky, makes them far more flexible. If you write a library that will be widely used, the proper use of wildcard types should be considered mandatory. Remember the basic rule: **producer-extends, consumer-super (PECS)**.