#Java #EffectiveJava #BestPractice #API_Design #Interfaces

More generally than just for parameter types (Item 51), you should favor the use of interfaces over classes to refer to objects. **If appropriate interface types exist, then parameters, return values, variables, and fields should all be declared using interface types.** The only time you really need to refer to an object’s class is when you’re creating it with a constructor.

**Good - uses interface as type:**
```java
Set<Son> sonSet = new LinkedHashSet<>();
```

**Bad - uses class as type!**
```java
LinkedHashSet<Son> sonSet = new LinkedHashSet<>();
```

---

## The Benefit of Flexibility

If you get into the habit of using interfaces as types, your program will be much more flexible. If you decide that you want to switch implementations, all you have to do is change the class name in the constructor (or use a different static factory). The surrounding code remains unchanged because it was unaware of the original implementation type.

For example, the declaration could be changed to:
```java
Set<Son> sonSet = new HashSet<>();
```
All of the surrounding code would continue to work.

> [!warning] Caveat
> If the original implementation offered some special functionality not required by the general contract of the interface, and the code depended on that functionality, then it is critical that the new implementation provide the same functionality. For example, if code depended on `LinkedHashSet`’s ordering policy, it would be incorrect to substitute `HashSet`, which makes no guarantee concerning iteration order.

Reasons to change an implementation type include better performance or additional desirable functionality. For example, changing a `HashMap` to an `EnumMap` provides better performance if the key is an enum type. Changing it to a `LinkedHashMap` provides predictable iteration order.

Declaring a variable with its implementation type is risky. If you later change both the declaration and implementation type, there is no guarantee the program will compile. Client code may have used methods specific to the original implementation or passed the instance to methods that require the original implementation type. Declaring the variable with the interface type prevents this.

---

## When It Is Appropriate to Refer to an Object by Its Class

It is entirely appropriate to refer to an object by a class rather than an interface if no appropriate interface exists.

### 1. Value Classes
Value classes, such as `String` and `BigInteger`, are rarely written with multiple implementations in mind. They are often `final` and rarely have corresponding interfaces. It is perfectly appropriate to use such a value class as a parameter, variable, field, or return type.

### 2. Class-Based Frameworks
If an object belongs to a framework whose fundamental types are classes rather than interfaces, it is preferable to refer to it by the relevant base class (which is often `abstract`), rather than by its implementation class. Many `java.io` classes, such as `OutputStream`, fall into this category.

### 3. Classes with Extra Methods Not in the Interface
If a class implements an interface but also provides extra methods not found in that interface, it may be appropriate to refer to instances by the class. For example, `PriorityQueue` has a `comparator` method that is not present on the `Queue` interface. Such a class should be used to refer to its instances only if the program relies on the extra methods, which should be very rare.

---

## Conclusion

In practice, it should be apparent whether a given object has an appropriate interface. If it does, your program will be more flexible and stylish if you use the interface to refer to the object. If there is no appropriate interface, just use the **least specific class in the class hierarchy that provides the required functionality.**