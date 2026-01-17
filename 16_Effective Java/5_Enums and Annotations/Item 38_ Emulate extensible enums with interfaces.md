#Java #EffectiveJava #BestPractice #Enums #Interfaces

`enum` types in Java are not extensible; one `enum` cannot extend another. This is an intentional design decision. Extensibility of enums can be confusing, as elements of an extension type would be instances of the base type but not vice versa, and there is no good way to enumerate over all elements of a base type and its extensions.

However, there is a compelling use case for extensible enumerated types, which is for **operation codes (opcodes)**. Sometimes it is desirable to let API users provide their own operations, effectively extending the set of operations provided by the API.

---

## The Solution: An Interface with an `enum` Implementation

There is a way to achieve the effect of an extensible enum by taking advantage of the fact that `enum` types can implement arbitrary interfaces.

The basic idea is to:
1.  Define an **interface** for the opcode type.
2.  Define an **`enum`** that is the standard implementation of the interface.

**Example: An extensible `Operation` type**

First, define the interface that represents the operation. APIs will be written to accept this interface type.
```java
// Emulated extensible enum using an interface
public interface Operation {
    double apply(double x, double y);
}
```

Next, define a "base" `enum` that implements this interface.
```java
public enum BasicOperation implements Operation {
    PLUS("+") {
        public double apply(double x, double y) { return x + y; }
    },
    MINUS("-") {
        public double apply(double x, double y) { return x - y; }
    },
    TIMES("*") {
        public double apply(double x, double y) { return x * y; }
    },
    DIVIDE("/") {
        public double apply(double x, double y) { return x / y; }
    };

    private final String symbol;
    BasicOperation(String symbol) { this.symbol = symbol; }

    @Override public String toString() { return symbol; }
}
```
While the `enum` type (`BasicOperation`) is not extensible, the **interface type (`Operation`) is**.

### Creating an "Extension"
A client can now define another `enum` type that also implements the `Operation` interface.
```java
// Emulated extension enum
public enum ExtendedOperation implements Operation {
    EXP("^") {
        public double apply(double x, double y) { return Math.pow(x, y); }
    },
    REMAINDER("%") {
        public double apply(double x, double y) { return x % y; }
    };

    private final String symbol;
    ExtendedOperation(String symbol) { this.symbol = symbol; }

    @Override public String toString() { return symbol; }
}
```
Instances of `ExtendedOperation` can now be used anywhere an `Operation` is expected, provided that APIs are written to take the interface type, not the `enum` implementation type.

---

## Using the Extended Operations

You can pass an entire extension `enum` type and use its elements.

### Alternative 1: Pass the `Class` Object
The `Class` object can be used as a bounded type token to describe the set of extended operations.
```java
public static void main(String[] args) {
    double x = Double.parseDouble(args[0]);
    double y = Double.parseDouble(args[1]);
    test(ExtendedOperation.class, x, y);
}

private static <T extends Enum<T> & Operation> void test(
        Class<T> opEnumType, double x, double y) {
    for (Operation op : opEnumType.getEnumConstants())
        System.out.printf("%f %s %f = %f%n",
            x, op, y, op.apply(x, y));
}
```
The complex declaration for `opEnumType` ensures that the `Class` object represents both an `enum` and a subtype of `Operation`.

### Alternative 2: Pass a `Collection`
A second alternative is to pass a `Collection<? extends Operation>`, which is a bounded wildcard type.
```java
public static void main(String[] args) {
    double x = Double.parseDouble(args[0]);
    double y = Double.parseDouble(args[1]);
    test(Arrays.asList(ExtendedOperation.values()), x, y);
}

private static void test(Collection<? extends Operation> opSet,
        double x, double y) {
    for (Operation op : opSet)
        System.out.printf("%f %s %f = %f%n",
            x, op, y, op.apply(x, y));
}
```
-   This approach results in a less complex `test` method signature.
-   It is more flexible, as it allows the caller to combine operations from multiple implementation types.
-   However, it forgoes the ability to use `EnumSet` (Item 36) and `EnumMap` (Item 37) on the specified operations.

### Disadvantage of the Interface Pattern
A minor disadvantage of this pattern is that implementation code cannot be inherited from one `enum` type to another. If there is a large amount of shared functionality, it can be encapsulated in a helper class or a static helper method to eliminate code duplication. If the implementation code does not rely on any state, it can be placed in the interface itself using default implementations.

---

## Conclusion

While you cannot write an extensible `enum` type directly, you can **emulate it by writing an interface to accompany a basic `enum` type that implements the interface**. This allows clients to write their own `enum`s (or other types) that implement the interface. Instances of these types can then be used wherever instances of the basic `enum` type can be used, assuming APIs are written in terms of the interface.