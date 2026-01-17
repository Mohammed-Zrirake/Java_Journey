#Java #EffectiveJava #BestPractice #API_Design #Reflection

The core reflection facility, `java.lang.reflect`, offers programmatic access to arbitrary classes. Given a `Class` object, you can obtain `Constructor`, `Method`, and `Field` instances. These, in turn, let you manipulate their underlying counterparts reflectively—constructing instances, invoking methods, and accessing fields.

Reflection allows one class to use another, even if the latter class did not exist when the former was compiled. This power, however, comes at a price.

---

## The Disadvantages of Reflection

1.  **You lose all benefits of compile-time type checking.** This includes exception checking. If a program attempts to invoke a nonexistent or inaccessible method reflectively, it will fail at runtime.
2.  **The code is clumsy and verbose.** Code required to perform reflective access is tedious to write and difficult to read.
3.  **Performance suffers.** Reflective method invocation is much slower than normal method invocation. On one machine, a simple method invocation was eleven times slower when done reflectively.

There are a few sophisticated applications that require reflection, such as code analysis tools and dependency injection frameworks. However, even these tools have been moving away from reflection. If you have any doubts as to whether your application requires reflection, it probably doesn’t.

---

## A Limited and Preferable Use of Reflection

You can obtain many of the benefits of reflection while incurring few of its costs by using it only in a very limited form: **to instantiate objects, which are then accessed through an interface or superclass known at compile time.**

For many programs that must use a class unavailable at compile time, there exists an appropriate interface or superclass to refer to the class.

### Example: Reflective Instantiation with Interface Access
This program creates a `Set<String>` instance whose class is specified by a command-line argument. The program inserts the remaining arguments into the set and prints it.

```java
// Reflective instantiation with interface access
public static void main(String[] args) {
    // Translate the class name into a Class object
    Class<? extends Set<String>> cl = null;
    try {
        cl = (Class<? extends Set<String>>) // Unchecked cast!
            Class.forName(args[0]);
    } catch (ClassNotFoundException e) {
        fatalError("Class not found.");
    }

    // Get the constructor
    Constructor<? extends Set<String>> cons = null;
    try {
        cons = cl.getDeclaredConstructor();
    } catch (NoSuchMethodException e) {
        fatalError("No parameterless constructor");
    }

    // Instantiate the set
    Set<String> s = null;
    try {
        s = cons.newInstance();
    } catch (IllegalAccessException e) {
        fatalError("Constructor not accessible");
    } catch (InstantiationException e) {
        fatalError("Class not instantiable.");
    } catch (InvocationTargetException e) {
        fatalError("Constructor threw " + e.getCause());
    } catch (ClassCastException e) {
        fatalError("Class doesn't implement Set");
    }

    // Exercise the set normally through its interface
    s.addAll(Arrays.asList(args).subList(1, args.length));
    System.out.println(s);
}

private static void fatalError(String msg) {
    System.err.println(msg);
    System.exit(1);
}
```
This technique is powerful and sufficient to implement a full-blown service provider framework (Item 1). This is often all that is needed in the way of reflection.

This example demonstrates two disadvantages of reflection:
1.  It can generate six different exceptions at runtime, all of which would have been compile-time errors without reflection.
2.  It takes many lines of tedious code to generate an instance, whereas a direct constructor invocation is a single line.

These disadvantages are restricted to the part of the program that instantiates the object. Once instantiated, the set is indistinguishable from any other `Set` instance, and the great bulk of the code is unaffected by the limited use of reflection.

---

## Another Legitimate, Rare Use Case

A legitimate, if rare, use of reflection is to manage a class’s dependencies on other classes, methods, or fields that may be absent at runtime. This can be useful when writing a package that must run against multiple versions of another package.
-   Compile your package against the oldest supported version of the dependency.
-   Access any newer classes or methods reflectively.
-   Take appropriate action if a newer class or method does not exist at runtime (e.g., use an alternate means or operate with reduced functionality).

---

## Conclusion

Reflection is a powerful facility required for certain sophisticated system programming tasks, but it has many disadvantages. If you are writing a program that has to work with classes unknown at compile time, you should, if at all possible, **use reflection only to instantiate objects, and access the objects using some interface or superclass that is known at compile time.**