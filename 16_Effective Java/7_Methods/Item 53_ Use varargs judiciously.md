#Java #EffectiveJava #BestPractice #API_Design #Varargs

Varargs methods, or variable arity methods, accept zero or more arguments of a specified type.

The facility works by first creating an array whose size is the number of arguments passed at the call site, then putting the argument values into the array, and finally passing the array to the method.

**Simple Use of Varargs:**
```java
// Simple use of varargs
static int sum(int... args) {
    int sum = 0;
    for (int arg : args)
        sum += arg;
    return sum;
}
```
The value of `sum(1, 2, 3)` is 6, and the value of `sum()` is 0.

---

## Requiring One or More Arguments

Sometimes a method requires one or more arguments, rather than zero or more. A common but flawed approach is to check the array length at runtime.

**Incorrect Way to Require One or More Arguments:**
```java
// The WRONG way to use varargs to pass one or more arguments!
static int min(int... args) {
    if (args.length == 0)
        throw new IllegalArgumentException("Too few arguments");
    int min = args[0];
    for (int i = 1; i < args.length; i++)
        if (args[i] < min)
            min = args[i];
    return min;
}
```
This solution has several problems:
-   If the client invokes the method with no arguments, it fails at **runtime** rather than at **compile time**.
-   The code is ugly; it requires an explicit validity check and prevents the clean use of a for-each loop without initializing `min` to `Integer.MAX_VALUE`.

### The Correct Approach
A much better way is to declare the method to take two parameters: one normal parameter of the specified type, and one varargs parameter of the same type. This corrects all the deficiencies of the previous one.

**Correct Way to Require One or More Arguments:**
```java
// The right way to use varargs to pass one or more arguments
static int min(int firstArg, int... remainingArgs) {
    int min = firstArg;
    for (int arg : remainingArgs)
        if (arg < min)
            min = arg;
    return min;
}
```

---

## Performance Considerations

Exercise care when using varargs in performance-critical situations. **Every invocation of a varargs method causes an array allocation and initialization.**

If you have determined empirically that you cannot afford this cost, there is a pattern to mitigate it. If you know that most calls to a method have a small number of parameters (e.g., three or fewer), you can declare overloaded versions of the method for zero through three parameters, and a final varargs method for cases with more parameters.

**Example of the Overloading Pattern:**
```java
public void foo() { }
public void foo(int a1) { }
public void foo(int a1, int a2) { }
public void foo(int a1, int a2, int a3) { }
public void foo(int a1, int a2, int a3, int... rest) { }
```
With this pattern, you only pay the cost of array creation for the small percentage of invocations where the number of parameters exceeds the common case. The static factories for `EnumSet` use this technique to provide a performance-competitive replacement for bit fields (Item 36).

Like most performance optimizations, this technique is not always appropriate, but it can be very effective when needed.

---

## Conclusion

Varargs are invaluable when you need to define methods with a variable number of arguments. Precede the varargs parameter with any required parameters, and be aware of the performance consequences of using varargs.