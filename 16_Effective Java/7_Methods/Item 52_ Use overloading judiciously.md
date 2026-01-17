#Java #EffectiveJava #BestPractice #API_Design #Overloading #Overriding

Overloading can be a source of confusion because the choice of which overloading to invoke is made at **compile time**. This is in contrast to overriding, where the choice is made at **runtime**.

---

## Overloading vs. Overriding

-   **Overloading:** Multiple methods in the same class share the same name but have different parameter lists. The selection is **static**, based on the *compile-time type* of the arguments.
-   **Overriding:** A subclass provides a specific implementation for a method that is already defined in its superclass. The selection is **dynamic**, based on the *runtime type* of the object on which the method is invoked.

Overriding is the norm in object-oriented programming and sets developers' expectations. Overloading can easily confound these expectations. It is bad practice to write code whose behavior is likely to confuse programmers, especially in APIs.

### The `CollectionClassifier` Example
Consider a class with three overloaded `classify` methods.
```java
public class CollectionClassifier {
    public static String classify(Set<?> s) { return "Set"; }
    public static String classify(List<?> lst) { return "List"; }
    public static String classify(Collection<?> c) { return "Unknown Collection"; }

    public static void main(String[] args) {
        Collection<?>[] collections = {
            new HashSet<String>(),
            new ArrayList<BigInteger>(),
            new HashMap<String, String>().values()
        };
        for (Collection<?> c : collections)
            System.out.println(classify(c)); // Prints "Unknown Collection" 3 times
    }
}
```
The program prints "Unknown Collection" three times. This happens because the `classify` method is overloaded. The choice of which overloading to invoke is made at compile time. For all three iterations, the **compile-time type** of the loop variable `c` is `Collection<?>`. The runtime type changes, but this does not affect the choice. Therefore, the `classify(Collection<?>)` overloading is selected in every iteration.

The intent was to dispatch based on the runtime type, which is a feature of **overriding**, not overloading. The correct way to fix this program is to replace the overloads with a single method that uses `instanceof` tests.
```java
public static String classify(Collection<?> c) {
    return c instanceof Set  ? "Set" :
           c instanceof List ? "List" : "Unknown Collection";
}
```

---

## Guidelines for Safe Overloading

### The Safe, Conservative Policy
**Never export two overloadings with the same number of parameters.** If a method uses varargs, a conservative policy is not to overload it at all. Adhering to these restrictions means programmers will never be in doubt as to which overloading applies. You can always give methods different names instead. For example, `ObjectOutputStream` uses distinct method names like `writeBoolean(boolean)`, `writeInt(int)`, and `writeLong(long)` instead of overloading a single `write` method.

### Overloading Constructors
For constructors, you do not have the option of using different names. You may have occasion to export multiple constructors with the same number of parameters. This is safe if it is always clear which overloading will apply. This is the case when at least one corresponding formal parameter in each pair of overloadings has a **"radically different"** type.

Two types are radically different if it is clearly impossible to cast any non-null expression to both types.

### The Dangers of Autoboxing
Prior to Java 5, primitive types and reference types were radically different. Autoboxing has blurred this line and can cause real trouble. Consider the `List<E>` interface, which has both `remove(E element)` and `remove(int index)` methods.
```java
public class SetList {
    public static void main(String[] args) {
        Set<Integer> set = new TreeSet<>();
        List<Integer> list = new ArrayList<>();

        for (int i = -3; i < 3; i++) {
            set.add(i);
            list.add(i);
        }

        for (int i = 0; i < 3; i++) {
            set.remove(i);    // Invokes remove(Object), removes Integer values 0, 1, 2
            list.remove(i);   // Invokes remove(int), removes elements at indices 0, 1, 2
        }
        System.out.println(set + " " + list); // Prints [-3, -2, -1] [-2, 0, 2]
    }
}
```
The behavior is confusing. The call to `set.remove(i)` selects `remove(Object)`, autoboxing `i` to `Integer`. The call to `list.remove(i)` selects the `remove(int index)` overload. To fix the problem, you must cast the argument to `Integer` to force the correct overload for the list: `list.remove((Integer) i)`.

### The Dangers of Lambdas and Method References
The addition of lambdas in Java 8 further increased the potential for confusion.
```java
new Thread(System.out::println).start(); // Compiles

ExecutorService exec = Executors.newCachedThreadPool();
exec.submit(System.out::println);      // Does NOT compile
```
The `submit` method has an overloading that takes a `Callable<T>`, while the `Thread` constructor does not. The overload resolution algorithm in Java considers `System.out::println` an "inexact method reference" and cannot choose between the `Runnable` and `Callable<T>` overloads for `submit`, leading to a compile error.

**Do not overload methods to take different functional interfaces in the same argument position.** Different functional interfaces are not radically different.

---

## Evolving APIs with Overloading
There may be times when you feel the need to violate these guidelines, especially when evolving existing classes. For example, `String` has both `contentEquals(StringBuffer)` and a later-added overload `contentEquals(CharSequence)`. This is acceptable because both methods do exactly the same thing.

A standard way to ensure this behavior is to have the more specific overloading forward to the more general one:
```java
// Ensuring that 2 methods have identical behavior by forwarding
public boolean contentEquals(StringBuffer sb) {
    return contentEquals((CharSequence) sb);
}
```

---

## Conclusion

Just because you can overload methods doesn’t mean you should.
-   It is generally best to refrain from overloading methods with the same number of parameters.
-   If you must, at least avoid situations where the same set of parameters can be passed to different overloadings by the addition of casts.
-   If even that cannot be avoided, ensure that all overloadings behave identically when passed the same parameters.
If you fail to do this, programmers will be hard-pressed to make effective use of the overloaded method or constructor.