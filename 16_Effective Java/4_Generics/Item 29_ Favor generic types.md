#Java #EffectiveJava #BestPractice #Generics #TypeSafety #Generify

Writing your own generic types is a bit more difficult than using those provided by the JDK, but it is worth the effort to learn how.

---

## Generifying an Existing Class

Consider the simple `Stack` implementation from Item 7, which uses `Object` and requires clients to cast elements that are popped off the stack.
```java
// Object-based collection - a prime candidate for generics
public class Stack {
    private Object[] elements;
    // ...
    public void push(Object e) { /* ... */ }
    public Object pop() { /* ... */ }
}
```
This class can be **generified**—parameterized to be type-safe—without harming clients of the original non-parameterized version.

### The Process of Generification

1.  **Add type parameters to the class declaration.** For a stack, there is one type parameter representing the element type. The conventional name is `E`.
    ```java
    public class Stack<E> { /* ... */ }
    ```
2.  **Replace all uses of `Object` with the type parameter.** After this step, try to compile the resulting program.

    ```java
    // Initial attempt to generify Stack - won't compile!
    public class Stack<E> {
        private E[] elements;
        // ...
        public Stack() {
            elements = new E[DEFAULT_INITIAL_CAPACITY]; // <-- GENERIC ARRAY CREATION ERROR
        }
        public void push(E e) { /* ... */ }
        public E pop() { /* ... */ }
        // ...
    }
    ```
    This class generates a "generic array creation" error. As explained in Item 28, you cannot create an array of a non-reifiable type like `E`.

---

## Solving the Generic Array Creation Problem

There are two reasonable ways to solve the generic array creation error that arises when backing a generic type with an array.

### Solution 1: Cast an `Object` Array (Preferred)
Directly circumvent the prohibition by creating an array of `Object` and casting it to the generic array type `E[]`.

```java
// The elements array will contain only E instances from push(E).
// This is sufficient to ensure type safety, but the runtime
// type of the array won't be E[]; it will always be Object[]!
@SuppressWarnings("unchecked")
public Stack() {
    elements = (E[]) new Object[DEFAULT_INITIAL_CAPACITY];
}
```
-   The compiler will emit an "unchecked cast" warning, as it cannot prove the safety of the cast at runtime.
-   You, the programmer, must prove that the cast is safe. In this case, the `elements` array is `private` and is only populated by the `push(E e)` method. Therefore, the array will only ever contain `E` instances, and the cast is safe.
-   Once proven safe, suppress the warning in the narrowest possible scope (Item 27), which here is the entire constructor.

This technique is more readable and concise than the second solution because it requires only a single cast. It does, however, cause **heap pollution** (Item 32): the runtime type of the array (`Object[]`) does not match its compile-time type (`E[]`), unless `E` is `Object`. This is harmless in this situation.

### Solution 2: Use an `Object` Array and Cast on Read
Change the type of the field `elements` from `E[]` to `Object[]` and cast each element to `E` as it is read from the array.

```java
private Object[] elements;

public Stack() {
    elements = new Object[DEFAULT_INITIAL_CAPACITY];
}

// ...

// Appropriate suppression of unchecked warning
public E pop() {
    if (size == 0)
        throw new EmptyStackException();
    // push requires elements to be of type E, so cast is correct
    @SuppressWarnings("unchecked") E result =
        (E) elements[--size];
    elements[size] = null; // Eliminate obsolete reference
    return result;
}
```
-   This approach requires a separate cast each time an array element is read.
-   Each cast will generate an unchecked warning that must be suppressed.

The first technique is preferable and more commonly used in practice.

---

## Using the Generic `Stack`

The client code for the generic `Stack` is now cleaner and safer. No explicit cast is necessary when popping elements, and the automatically generated cast is guaranteed to succeed.

```java
// Little program to exercise our generic Stack
public static void main(String[] args) {
    Stack<String> stack = new Stack<>();
    for (String arg : args)
        stack.push(arg);
    while (!stack.isEmpty())
        System.out.println(stack.pop().toUpperCase());
}
```
Note that you cannot create a `Stack` of a primitive type (e.g., `Stack<int>`). You must use boxed primitive types (e.g., `Stack<Integer>`) instead (Item 61).

## Bounded Type Parameters

Some generic types restrict the permissible values of their type parameters. This is done using a **bounded type parameter**.

**Example from `java.util.concurrent.DelayQueue`:**
```java
class DelayQueue<E extends Delayed> implements BlockingQueue<E>
```
The type parameter list `<E extends Delayed>` requires that the actual type parameter `E` must be a subtype of `java.util.concurrent.Delayed`. This allows the `DelayQueue` implementation and its clients to invoke `Delayed` methods on the queue's elements without casting.

---

## Conclusion

Generic types are safer and easier to use than types that require casts in client code. When you design new types, make sure they can be used without such casts, which often means making them generic. If you have existing types that should be generic but aren't, generify them. This will make them easier to use for new clients without breaking existing ones.